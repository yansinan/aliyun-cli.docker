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
- 容器：`aliyun-cli`，`alpine:latest`（8.42 MB）镜像 + 绑定挂载宿主机二进制/配置/CA 证书；无 host 端口，仅入 `nginxNet`。默认命令是 idle sleep，实测 idle **2.05 MiB RSS / 0.01% CPU**；`aliyun version` 单次调用宿主机实测峰值约 32 MB RSS。
- MCP：CLI 内置 `aliyun utils mcp-proxy`（不是独立 MCP server）。当前**未接入 LiteLLM**，因为唯一阿里云凭证（serverhome rclone 的 `oss` RAM 用户）只有 OSS 权限：`GenerateAccessToken` 成功，但 `openapiexplorer:ListApiMcpServers` 403 `NoPermission`，没有可用凭证、也没有 x1tablet 的 `~/.aliyun/config.json`。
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

已实测（`oss` 用户）：`GenerateAccessToken` 成功，但 `ListApiMcpServers` 403 `NoPermission`。
要启用，先在 RAM 控制台给相应 RAM 用户（或专用用户）附加系统策略 `AliyunOpenAPIMCPServerStaticCredentialAccess`（或换有权限的账号完成 OAuth）；然后：

```sh
cd /srv/dockers/aliyun-cli.docker
docker compose -f docker-compose.yml -f docker-compose.mcp.yml up -d --force-recreate aliyun-cli
docker logs aliyun-cli --tail 30
ss -ltnp | grep 8088        # 或 docker exec aliyun-cli ... 看打印的监听地址/路径
```

接入步骤（权限可用后）：确认 proxy 监听路径（帮助/日志会打印 MCP endpoint，例如 `/accounts/<id>` 或 per-server path）→ 在 `/srv/dockers/nginx.docker` 8081 内部 server 加 `/aliyun-mcp/` → `http://aliyun-cli:8088/` 路由 → LiteLLM 里以 HTTP MCP server 注册（`/v1/mcp/server` 或 `LiteLLM_MCPServerTable`），再验证 LiteLLM `/v1/mcp/...` 工具列表。**凭证/权限未解决前不要跑 mcp override，否则 403 重启循环。**

## 相关

- `qwen-cli.docker`：百炼/Qwen 配额桥与 `bl` CLI API，serverhome 唯一 Bailian 凭证持有者。
- `nginx.docker`：内部 8081 路由与 allowlist。
- x1tablet：旧 `bl`/`bailian`/`aliyun` 均已清理；其 DSH Hermes 不再有 bailian 本地技能。
