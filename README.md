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
- No published host port. It joins `nginxNet` only for the optional MCP proxy.
- Idle footprint: `docker stats` measured **2.05 MiB RAM / 0.01 % CPU** for the
  idle `sh`+`sleep` loop; the container layer is just the 8.42 MB `alpine:latest`
  image (the 104 MB binary lives on the host, bind-mounted read-only). A
  short-lived CLI call (`aliyun version`) peaked at **~32 MB RSS** on the host
  and exits immediately; the MCP proxy memory was not measurable before the
  permission blocker below is resolved.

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

`aliyun` 3.7.0 has a built-in MCP authentication proxy:

```sh
aliyun utils mcp-proxy --region-type CN --port 8088 --host 0.0.0.0
```

It authenticates requests to Alibaba Cloud / OpenAPI MCP servers; it supports
either first-time OAuth (browser or `--no-browser` manual code) or
`--skip-mcp-oauth true` using configured CLI credentials. The proxy needs a
configured CLI profile (in `/home/dr/.aliyun/config.json`). For
`--skip-mcp-oauth true` the RAM identity needs the managed policy
**`AliyunOpenAPIMCPServerStaticCredentialAccess`**
(`ram:GenerateAccessToken` + `openapiexplorer:*`); for OAuth mode it needs
RAM OAuth permissions such as `ram:ListApplications`.

**Current status (2026-12-24): not wired to LiteLLM yet.** The only Aliyun
credential on serverhome is the rclone OSS RAM user (`oss`): with it,
`GenerateAccessToken` succeeds, but `ListApiMcpServers` returns 403
`NoPermission` (`openapiexplorer:ListApiMcpServers`) because that RAM user lacks
`AliyunOpenAPIMCPServerStaticCredentialAccess` / `openapiexplorer:*`. No
`~/.aliyun/config.json` was present on x1tablet either. Once a profile with MCP
permission is configured
(e.g. grant that action to the RAM user or run `aliyun configure --mode OAuth`),
start MCP mode and wire it to nginx/LiteLLM:

```sh
# after credentials work:
docker compose -f docker-compose.yml -f docker-compose.mcp.yml up -d --force-recreate aliyun-cli
# check the proxy endpoint/ports it prints, then:
# 1) add an nginx 8081 route -> http://aliyun-cli:8088/
# 2) register the MCP server in LiteLLM (/v1/mcp/server or LiteLLM_MCPServerTable)
```

Until then the default compose command stays an idle sleeper, not a crash loop.

## Related

- `qwen-cli.docker` — Qwen/Bailian quota bridge + `bl` CLI API on serverhome;
  the only place with Bailian credentials now.
- `nginx.docker` — internal 8081 routes.
- LiteLLM — shared policy/entry layer; future MCP server registration target.
