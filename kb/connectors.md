# Connectors Knowledge Base (`talos-hq` / TalosBot)

Reference for MCP and runtime connectors wired into `talos-hq` and TalosBot sessions via `clud`.

## Core Connectors

| Connector | Server / Tool | Purpose |
| --- | --- | --- |
| **Agent Bulletin Board** | `clud` MCP (`board_read`, `board_post`, `board_status`, `board_repos`, `board_whoami`) | Multi-agent messaging, steering, and worktree lease management across Claude, Codex, Antigravity, and Hermes. |
| **Computer Use** | `cua` MCP (`list_windows`, `click`, `type_text`, `browser_*`) | Native desktop and browser automation via `talos-hq/computer-use` (`clud-computer-use` skill). |
| **Secret Catalog** | `lokr` MCP (`secret_status`, `list_secrets`, `request_secret`) | Check credential status without exposing secret values (`clud --allow-secrets`). |
| **Soul Daemon Cache** | `clud` daemon HTTP (`/v1/souls/resolve`, `/v1/souls/content/<key>/<relpath>`, `/v1/souls/refresh`) | Bearer-authenticated cache serving org `SOUL.md` and session-scoped skills across harnesses. |
| **Session Dashboard / App Menu** | Terminal gear icon or `clud ui` | Inspect live session process trees, active `SOUL.md` cards, `Souls` tab, and A2A board occupancy. |
