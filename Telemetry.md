# Telemetry

How Vena reads and uses Claude Code's native telemetry data.

## Discovery

During Phase 7 research, we discovered that Claude Code writes session telemetry to `~/.claude/projects/`. This was the breakthrough that made live dashboards possible.

## Data Location

```
~/.claude/projects/{project-slug}/sessions/*.jsonl
```

The `project-slug` is derived from the project's working directory path. Each session gets its own JSONL file with one JSON object per line.

## Session JSONL Structure

Each line in a session JSONL file contains fields like:

| Field | Description |
|-------|-------------|
| `type` | Event type (e.g., `assistant`, `user`, `tool_use`) |
| `model` | Model used (e.g., `claude-sonnet-4-20250514`) |
| `costUSD` | Cost in USD for this event |
| `durationMs` | Duration in milliseconds |
| `usage.input_tokens` | Input tokens consumed |
| `usage.output_tokens` | Output tokens generated |
| `usage.cache_creation_input_tokens` | Cache creation tokens |
| `usage.cache_read_input_tokens` | Cache read tokens |

## How Vena Reads Telemetry

### `telemetry.ts` — Core Reader

1. **`getProjectSlug(projectPath)`** — converts the working directory path to the slug format Claude Code uses
2. **`getProjectTelemetry(slug)`** — reads all JSONL files, aggregates into sessions, computes daily usage and totals
3. **`isSessionActive(filePath)`** — checks if a session file was modified within the last 15 minutes

### Active Session Detection

```
File mtime < 15 minutes ago  →  session is "active"
File mtime > 15 minutes ago  →  session is "inactive"
```

The 15-minute threshold accounts for idle time between exchanges during a Claude Code conversation. Previously set to 5 minutes, but this was too aggressive — sessions appeared inactive while the user was still browsing the dashboard.

### Telemetry Enhancement

`enhanceAgentProfiles()` in `agent-status.ts` upgrades the Orchestrator's status based on telemetry:

- **Any active session** → Orchestrator status = "Active" (green dot)
- **No active session, but recent end time** → derives "Recently Active" / "Idle" from elapsed time
- **No telemetry data** → falls back to memory file mtime (original behavior)

This only applies to the Orchestrator. Sub-agents (Nova, Viktor, Silas) don't have their own telemetry sessions.

## Aggregated Data

`getProjectTelemetry()` returns:

| Field | Type | Description |
|-------|------|-------------|
| `sessions` | `TelemetrySession[]` | All sessions with tokens, duration, model, cost |
| `dailyUsage` | `DailyUsage[]` | Per-day token breakdown + tool calls |
| `totals` | `TokenTotals` | Grand totals across all sessions |
| `activeSessionCount` | `number` | Currently active sessions |

## Caching

Telemetry data is cached in memory with a 30-second TTL to avoid re-reading JSONL files on every API poll. The cache key is the project slug.

## V&V Enrichment

Sessions can be enriched with Vault & Valve data via `getSessionEnrichment()` in `sessions.ts`. This cross-references telemetry session IDs with `usage-log.jsonl` entries to add:

- **Categories** — what type of work the session was (research, code_build, qa, etc.)
- **Phase** — which roadmap phase the session belongs to
