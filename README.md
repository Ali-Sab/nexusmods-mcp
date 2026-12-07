# nexusmods-mcp

[![SafeSkill 92/100](https://img.shields.io/badge/SafeSkill-92%2F100_Verified%20Safe-brightgreen)](https://safeskill.dev/scan/charrdge-nexusmods-mcp)

An MCP server in Go for [Nexus Mods](https://www.nexusmods.com/): REST v1 (games, mods, files, changelog, feeds, tracked mods, rate limits) and GraphQL v2 (search with filters, mod dependencies, extended `mod` details).

- **stdio** (default): `docker run -i` — Cursor, OpenClaw, `mcp-smoke`.
- **HTTP** (`MCP_TRANSPORT=http`): streamable HTTP for clients that support it; see [docs/MCP.md](docs/MCP.md). Do not publish the port without protection.

Code: `cmd/server`, `internal/nexus`, `internal/toolreg`.

**Tools (17):** `nexus_games`, `nexus_search_mods`, `nexus_get_mod`, `nexus_get_mod_graphql`, `nexus_list_mod_files`, `nexus_get_mod_file`, `nexus_get_mod_changelog`, `nexus_get_mod_requirements`, `nexus_get_game`, `nexus_game_categories`, `nexus_mods_latest_updated`, `nexus_mods_latest_added`, `nexus_mods_trending`, `nexus_mods_recently_updated`, `nexus_get_tracked_mods`, `nexus_get_rate_limits`, `nexus_invalidate_cache` — the contract is in [docs/MCP.md](docs/MCP.md).

## Quick start

From the repository directory (under WSL, keep the clone on ext4, for example `~/nexusmods-mcp`):

```bash
cd ~/nexusmods-mcp
docker build -t nexus-mcp:local .
docker run --rm -i \
  -e NEXUSMODS_API_KEY="YOUR_KEY" \
  -e NEXUSMODS_APPLICATION_NAME="nexusmods-mcp-local" \
  -e NEXUSMODS_APPLICATION_VERSION="0.1.0" \
  nexus-mcp:local
```

The `-i` flag is necessary so that the client can connect to the MCP stdin.

Variable template: [.env.example](.env.example). API key: [Account → API](https://www.nexusmods.com/users/myaccount?tab=api). By default, API responses are cached in memory for 24h (`NEXUSMODS_CACHE_TTL`); see [docs/MCP.md](docs/MCP.md).

After you update the code, build the image or binary again. If you do not, Cursor continues to show the old tool list from `tools/list`. See the common errors in [docs/MCP.md](docs/MCP.md).

## Raspberry Pi and other ARM hosts

The image builds for the processor of the build host, for example arm64 on a Raspberry Pi. The `Dockerfile` of the original project always built for amd64, so the binary did not run on a Pi. This fork removes that setting. No extra build flag is necessary.

## Documentation

- [docs/MCP.md](docs/MCP.md) — transports, environment variables, tool contract, Cursor, Claude Desktop, debugging, common errors
- [TESTING.md](TESTING.md) — `go test`, Docker, `mcp-smoke`, failure matrix
- [AGENT-TEST-PLAYBOOK.md](AGENT-TEST-PLAYBOOK.md) — short A→D checklist

## Example MCP client configurations

| File | Purpose |
|------|---------|
| [cursor-mcp.json.example](cursor-mcp.json.example) | Cursor: key in `-e` |
| [cursor-mcp-envfile.example.json](cursor-mcp-envfile.example.json) | Cursor: `--env-file` + absolute path to `.env` |
| [claude_desktop_config.json.example](claude_desktop_config.json.example) | Claude Desktop: Docker + `--env-file` |

Do not commit real keys. [Nexus API acceptable use](https://help.nexusmods.com/article/114-api-acceptable-use-policy).

## Local development (Go 1.26+)

```bash
go build -o nexusmods-mcp ./cmd/server
NEXUSMODS_API_KEY=... ./nexusmods-mcp
```

Smoke test over stdio: see [TESTING.md](TESTING.md).
