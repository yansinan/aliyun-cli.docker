---
name: aliyun-cli
description: Operate the minimal Alibaba Cloud CLI container on serverhome and its optional MCP proxy; covers migration from x1tablet, credentials, permissions, and resource profile.
version: 1.0.0
author: yansinan
license: MIT
metadata:
  hermes:
    tags: [aliyun, aliyun-cli, mcp, openapi, serverhome, docker]
    related_skills: [qwen-cli, ai-balance-service]
---

# aliyun-cli 项目技能

仓库：[`yansinan/aliyun-cli.docker`](https://github.com/yansinan/aliyun-cli.docker)，serverhome `/srv/dockers/aliyun-cli.docker`（`yansinan/dockers` 子模块）。目标是给 serverhome 提供一个最小化的阿里云 CLI 容器，并在有凭证权限时把内置 MCP proxy 接入 LiteLLM。

## 当前状态（2026-12-24）

- 官方 **Alibaba Cloud CLI v3.7.0** 静态 Go 二进制（104 MB）已从 x1tablet 迁到 serverhome：
  - 宿主机：`/home/dr/.local/bin/aliyun`（可直接用）
  - 配置目录：`/home/dr/.aliyun`（x1tablet 原样带过来；**没有 config.json / 未配置凭证**）
  - x1tablet 已删除 `aliyun` 二进制、`~/.aliyun`，以及旧的 `bl`/`bailian` + `~/.bailian`（27 个 Hermes `bailian-*` skill 软链也删了）
- 容器：`aliyun-cli`，`alpine:latest`（8.42 MB）镜像 + 绑定挂载宿主机二进制/配置/CA 证书；无 host 端口，仅入 `nginxNet`。现在主进程就是 `aliyun utils mcp-proxy`（监听 0.0.0.0:8088），实测 MCP proxy **~44 MB RSS**；此前 idle sleep 模式为 2.05 MiB RSS / 0.01% CPU；`aliyun version` 单次峰值约 32 MB RSS。
- 凭证：2026-12-24 通过浏览器完成 `aliyun configure --mode OAuth`，profile `default`（OAuth，CN，region cn-hangzhou，语言 en）落在 `/home/dr/.aliyun/config.json`（0600）；身份为阿里云账号 root。`--skip-mcp-oauth true` 用该 profile 的 STS 临时凭证换 MCP token，CLI 自动刷新并写回挂载的 config。
- MCP：CLI 内置 `aliyun utils mcp-proxy`，启动后列出 **20 个**阿里云 OpenAPI MCP Server；路径形如 `/accounts/1485550548588583/system/<Product>/<server>/id/<id>/mcp`，两次启动实测稳定。serverhome nginx 8081 新增 `/aliyun-mcp/` → `http://aliyun-cli:8088/`。
- LiteLLM 目前只注册实际常用的 2 个 MCP server（`POST /v1/mcp/server`，`allow_all_keys: true`，`auth_type: none`，active）：`aliyun_ecs`（5 个只读工具：DescribeInstances/InstanceStatus/Regions/SecurityGroupAttribute/Zones）和 `aliyun_oss`（10 个只读工具：ListBuckets/ListObjectsV2/GetBucketStat/GetBucketInfo 等）；实测 `https://litellm.tail2e6efb.ts.net/hermes/mcp/<server_id>` initialize 正常。此前临时注册的 vpc/sls/actiontrail/resourcecenter/quotas/bss/ram 已按“其他用不到就不注册”用 `DELETE /v1/mcp/server/<id>` 删除（proxy 仍暴露全部 20 个 server，共 410 个工具，`cms` 单个 291 个，按需再加）。20 个列表里没有独立的域名/DNS/CDN/流量 MCP server，这些直接用 `aliyun` CLI 调用。
- 容器实测：`docker stats` MCP proxy ~22–25 MiB RSS（刚启动 21.7 MiB，请求后 25.33 MiB）；宿主机裸跑探测约 44 MB RSS；idle sleep 模式 2.05 MiB。
- DSH 侧：x1tablet 的 `litellm-mcp-sync.timer` 每天 02:15 把 LiteLLM 所有 active MCP server 同步到 DSH web profile（有变更会重启 dsh-web）。新注册的 aliyun_* 需等同步或手动触发后才会出现在 DSH 工具里。
- serverhome 现在只有 `qwen-cli` 里有 `bl`（Bailian CLI）凭证；x1tablet 的 bl 与 `~/.bailian` 已清空。

## 容器操作

```sh
cd /srv/dockers/aliyun-cli.docker
docker compose up -d                    # idle tool container
docker exec aliyun-cli aliyun version   # 3.7.0
docker exec aliyun-cli aliyun --help
docker exec aliyun-cli aliyun configure list
# 宿主机直接使用
/home/dr/.local/bin/aliyun version
```

- 配置文件走 bind mount 到容器 `/home/aliyun/.aliyun`（`HOME=/home/aliyun`）；宿主机是 `/home/dr/.aliyun`。
- 不要往 git 里放凭证；`/home/dr/.aliyun/config.json` 是 0600。
- 容器只读 rootfs + tmpfs `/tmp`；证书从宿主机 `/etc/ssl/certs` 只读挂载（`SSL_CERT_FILE`）。
- 最小化思路：静态二进制不需要 libc/语言运行时，alpine 仅提供 `sh`/`sleep`；二进制与配置挂载，不复制进镜像。容器层只有 ~8.4 MB alpine，宿主机二进制 104 MB；不要在镜像里安装 python/node 等。

## 配置阿里云凭证（MCP 前必须）

1. **OAuth（推荐，CLI v3.5+）**：
   ```sh
   /home/dr/.local/bin/aliyun configure --mode OAuth
   ```
   需要阿里云账号/有 RAM 权限的 AccessKey 先创建/选择 OAuth 应用；`aliyun configure --mode OAuth` 会走浏览器或 `--no-browser` 手动贴回调。

2. **AK（已有 RAM 用户）**：
   ```sh
   /home/dr/.local/bin/aliyun configure set --mode AK --profile oss \
     --region cn-hangzhou --access-key-id <AK> --access-key-secret <SK>
   ```
   当前 serverhome 的 rclone `oss` 用户 AK 在 `/home/dr/.config/rclone/rclone.conf` 的 `[oss.aliyun]`；它只有 OSS 权限，不足以跑 MCP。不要打印/提交密钥。

## MCP proxy（有权限后再接 LiteLLM）

`aliyun utils mcp-proxy` 是**认证代理**：需要启动时用 CLI 凭证换 MCP token，然后代理转发到阿里云 OpenAPI MCP Server。支持两种认证：
- 默认 MCP OAuth：首次要人工 OAuth 授权（需要 `ram:ListApplications` 等权限创建/查询 OAuth 应用），浏览器或用 `--no-browser` 手动输入。
- `--skip-mcp-oauth true`：用 CLI 里配置的 AK/STS 直接换 token；需要给 RAM 身份挂系统策略 **`AliyunOpenAPIMCPServerStaticCredentialAccess`**（内容为 `ram:GenerateAccessToken` + `openapiexplorer:*`），否则即使 token 换成功，`openapiexplorer:ListApiMcpServers` 仍会 403。

已实测：此前用 rclone `oss` RAM 用户时 `GenerateAccessToken` 成功但 `ListApiMcpServers` 403；改用 OAuth 账号 root profile 后正常启动、列出 20 个 server，无需改 RAM 策略。（AK 模式需要 RAM 身份挂系统策略 `AliyunOpenAPIMCPServerStaticCredentialAccess` = `ram:GenerateAccessToken` + `openapiexplorer:*`。）

```sh
cd /srv/dockers/aliyun-cli.docker
docker compose up -d --force-recreate     # 已默认以 MCP proxy 启动
docker logs aliyun-cli --tail 30          # 打印 MCP Proxy Server Started 与 20 个 server 路径
curl -s -m 5 -H 'Accept: application/json, text/event-stream' -X POST   -H 'Content-Type: application/json'   -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'   http://serverhome.tail2e6efb.ts.net:8081/aliyun-mcp/accounts/1485550548588583/system/Ecs/ecs-basic/id/pzyrO4EhBvw3XGkT/mcp
```

接入 LiteLLM：在 LiteLLM 注册 HTTP MCP server（`/v1/mcp/server`，`allow_all_keys: true`，url 用上例 `http://serverhome.tail2e6efb.ts.net:8081/aliyun-mcp/.../mcp`）。注意 DSH 的 `litellm-mcp-sync` 每天 02:15 会把 LiteLLM 所有 active MCP server 同步进 DSH web profile，注册太多 Aliyun 产品会增加工具列表，可按需只注册常用 product（ecs-basic / oss-basic / vpc-basic / sls-basic 等），或用 mcp-proxy 的 `--allowed-servers` 限制。

## 相关

- `qwen-cli.docker`：百炼/Qwen 配额桥与 `bl` CLI API，serverhome 唯一 Bailian 凭证持有者。
- `nginx.docker`：内部 8081 路由与 allowlist。
- x1tablet：旧 `bl`/`bailian`/`aliyun` 均已清理；其 DSH Hermes 不再有 bailian 本地技能。
