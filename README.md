# aliyun-cli.docker

Minimal tool container for the **Alibaba Cloud CLI (`aliyun`, v3.7.0)** on
serverhome. Source of truth: `/srv/dockers/aliyun-cli.docker` (submodule of
[`yansinan/dockers`](https://github.com/yansinan/dockers)). Project skill:
[`skills/aliyun-cli/SKILL.md`](skills/aliyun-cli/SKILL.md).

## Why a container

- The official `aliyun` binary is a **static x86-64 Go binary** (~104 MB), no
  libc/runtime dependencies. It was migrated from x1tablet on 2026-12-24 and
  removed from x1tablet (`~/.local/bin/aliyun` + `~/.aliyun`). x1tablet's old
  `bl`/`bailian` CLI and `~/.bailian` were also removed; qwen-cli on serverhome
  is the only Bailian CLI installation now.
- Image: `alpine:latest` (~8.4 MB, already present on serverhome), binary and
  config are bind-mounted from the host (`/home/dr/.local/bin/aliyun`,
  `/home/dr/.aliyun`). No shell tools/data are baked into the image.
- No published host port. It joins `nginxNet`; nginx routes `/aliyun-mcp/` to
  `http://aliyun-cli:8088/` so LiteLLM can reach the MCP proxy.
- Footprint: container layer is just the 8.42 MB `alpine:latest` image (the
  104 MB binary lives on the host, bind-mounted read-only). Idle `sh`+`sleep`
  mode measured **2.05 MiB RAM / 0.01 % CPU**; the MCP proxy process measured
  **~44 MB RSS** (`ps` on host) with near-zero CPU when idle; a short-lived CLI
  call (`aliyun version`) peaked at **~32 MB RSS** and exits immediately.

## Usage

```sh
cd /srv/dockers/aliyun-cli.docker
docker compose up -d
docker exec aliyun-cli aliyun version
# credentials live in the host-mounted /home/dr/.aliyun (not in git)
docker exec aliyun-cli aliyun configure list
# or configure on the host (same config file):
#   /home/dr/.local/bin/aliyun configure --mode OAuth   (browser/manual flow)
#   /home/dr/.local/bin/aliyun configure set --mode AK --profile oss \
#       --region cn-hangzhou --access-key-id ... --access-key-secret ...
docker exec aliyun-cli aliyun ecs DescribeRegions --region cn-hangzhou
```

The host also has `/home/dr/.local/bin/aliyun` directly (same binary) for shell
use without the container.

## MCP (Alibaba Cloud OpenAPI MCP proxy)

`aliyun` 3.7.0 has a built-in MCP authentication proxy and the container runs
it as its main process:

```sh
aliyun utils mcp-proxy --region-type CN --port 8088 --host 0.0.0.0 --no-browser --skip-mcp-oauth true
```

- Credentials: OAuth CLI profile `default` in `/home/dr/.aliyun/config.json`
  (created 2026-12-24 via `aliyun configure --mode OAuth`; identity is the
  Alibaba Cloud account root, region `cn-hangzhou`). `--skip-mcp-oauth true`
  exchanges the profile's temporary STS credentials for an MCP token; the CLI
  refreshes the OAuth/STS token automatically and writes the updated config
  through the bind mount.
- On startup the proxy lists 20 Alibaba Cloud OpenAPI MCP servers; their paths
  look like `/accounts/1485550548588583/system/<Product>/<server>/id/<id>/mcp`
  and are stable across restarts (verified with two instances). Example servers:
  `ecs-basic`, `oss-basic`, `vpc-basic`, `sls-basic`, `actiontrail`,
  `resourcecenter`, `quotas-commonquotasquery`, `cms`, `bss-baisc`,
  `ram-decodeDiagnosticMessage`, `terraform`, `cloudcontrol`, ...
- nginx internal 8081 route: `/aliyun-mcp/` → `http://aliyun-cli:8088/`
  (prefix stripped; full path passed through). LiteLLM MCP server entries use
  `http://serverhome.tail2e6efb.ts.net:8081/aliyun-mcp/accounts/.../mcp`.
- **Registered in LiteLLM (2026-12-24, trimmed to actual usage):**
  `aliyun_ecs` (5 read-only tools) and `aliyun_oss` (10 read-only tools), both
  `allow_all_keys: true`, `auth_type: none`, active. Verified via
  `https://litellm.tail2e6efb.ts.net/hermes/mcp/<server_id>`.
- The earlier 9-server core set (`vpc`, `sls`, `actiontrail`, `resourcecenter`,
  `quotas`, `bss`, `ram`) was removed on request via
  `DELETE /v1/mcp/server/<server_id>`; the proxy still exposes all 20 servers
  (410 tools; `cms` alone 291) if a product is needed later. Add one back with
  `POST /v1/mcp/server` using its path from `docker logs aliyun-cli`, or limit
  the proxy with `--allowed-servers`.
- No dedicated domain/DNS/CDN/traffic MCP server exists in the 20-server list;
  those APIs can be called with the `aliyun` CLI directly when needed.
- DSH side: `litellm-mcp-sync.timer` on x1tablet syncs all active LiteLLM MCP
  servers into the DSH web profile daily at 02:15 (restarting dsh-web if rows
  change). Only `aliyun_ecs` / `aliyun_oss` will be added.
- Earlier checker notes: with the rclone `oss` RAM user, `GenerateAccessToken`
  succeeded but `ListApiMcpServers` returned 403; the OAuth account-root profile
  fixed this, no RAM policy change was needed. (Docs: for AK/static credentials
  the RAM identity needs the managed policy
  `AliyunOpenAPIMCPServerStaticCredentialAccess` = `ram:GenerateAccessToken` +
  `openapiexplorer:*`.) Keep `/home/dr/.aliyun` (0600) out of git.

## Related

- `qwen-cli.docker` — Qwen/Bailian quota bridge + `bl` CLI API on serverhome;
  the only place with Bailian credentials now.
- `nginx.docker` — internal 8081 routes.
- LiteLLM — shared policy/entry layer; future MCP server registration target.
