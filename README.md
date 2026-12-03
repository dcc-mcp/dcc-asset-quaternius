# DCC-MCP Quaternius Assets

<p align="center">
  <img src="docs/assets/dcc-asset-quaternius.svg" alt="DCC-MCP · QUATERNIUS-ASSETS" width="600">
</p>

## Agent workflow

AI agents can use `dccmcp` for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available.
IDE users may use the MCP endpoint. Prefer typed skills and tools over raw scripts.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents.
The `dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is
missing, even when an older `dcc-mcp-cli` exists, ask the user before
installing the latest official release:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for the next eligible
launch. Help, version, and read-only inspection commands do not apply a staged
update. This does not update a running `dcc-mcp-server`; update that server in
its own environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions. If a
search returns a `next_step`, follow it to load a skill, describe the tool, or call it as directed. For post-task improvement,
route task calls with `--require-gateway --agent-session-id <task-id>`, then
query `dccmcp stats --range 24h --session-id <task-id>`. Direct local MCP
calls are not included in gateway statistics. Pass the bounded evidence to
the `review_skill_improvement` prompt from `dcc-mcp-skills-creator`.


![Workflow showcase](docs/images/dcc-asset-quaternius-showcase.webp)

Search and inspect free Quaternius asset packs.

## Install

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-quaternius
dccmcp marketplace install dcc-asset-quaternius
```

## License And Usage

Quaternius pack pages mark their free packs as CC0 and describe them as free to
use in personal, educational, and commercial projects. Some pages offer source
kits or extra files through Patreon, itch.io, Discord, or Google Drive. This
skill returns the official pack/download page instead of bypassing those flows.

This skill returns `license_name`, `license_url`, and `usage_notice` in results.
After a user downloads the pack from its official page, `describe_quaternius_asset`
returns a validated `asset_descriptor` with the local file and CC0 attribution
for a DCC adapter import skill.

The tools accept a supplied page URL and `describe_quaternius_asset` accepts a
local path; they do not verify that the URL is an official Quaternius page,
that the file came from it, or that the pack is CC0 before attaching license
metadata. Check the official pack page, license, and file provenance yourself
before using the descriptor.

## Tools

- `search_quaternius_assets`
- `inspect_quaternius_asset`
- `describe_quaternius_asset`
