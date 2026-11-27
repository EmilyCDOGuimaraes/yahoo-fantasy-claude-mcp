# Yahoo Fantasy Sports + Claude Desktop (Local MCP Integration)

A personal, locally hosted AI decision-support setup connecting Yahoo Fantasy Sports (NHL & MLB) to Claude Desktop on macOS via the Model Context Protocol (MCP).

## What It Does
- Multi-League Architecture: Runs three isolated MCP server instances (`yahoo-nhl-public`, `yahoo-nhl-private`, `yahoo-mlb-prep`) off a single local Python virtual environment (`uv`).
- Privacy & Safety First: Strictly read-only access (`fspt-r`). Credentials stay local (`oauth2.json` is gitignored).
- Standardized Workflows: Weekly NHL waiver audits and off-season MLB draft prep.

## Project Governance (PRINCE2 Agile)
- [Project Brief & MoSCoW Backlog](docs/01-project-brief.md)
- [RAID Log & Vendor Escalation](docs/02-raid-log.md)
- [Analytical Prompt Playbook](docs/03-prompt-playbook.md)
