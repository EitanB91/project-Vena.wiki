# Budget System (Vault & Valve)

The V&V budget tracking system, managed by Silas Sterling.

## Budget Model

```
Remaining Balance  — goes DOWN with each API use
Usable Budget      — how much can be spent (monthly cap)
Floor              — Remaining Balance minus Usable Budget (untouchable)
```

## Alert Thresholds

| Level | Trigger | Action |
|-------|---------|--------|
| Normal | >30% usable remaining | Monitor and log |
| Warn | <=30% usable remaining | Alert Director |
| Critical | <=10% usable remaining | Loud alert, recommend pausing API work |
| **Locked** | At floor | **ALL API calls locked. Only Director can authorize.** |

## Monitoring Stack (4 Layers)

| Layer | What | Token Cost | How |
|-------|------|------------|-----|
| 1 | **Hooks** — automatic session start/end logging | Zero | Shell script in `.claude/hooks/session-logger.sh` |
| 2 | **Session Bookends** — Orchestrator reads ledger at start, logs at end | ~200-300 tokens | CLAUDE.md protocol rule |
| 3 | **Scheduled Reports** — daily snapshots, weekly full reports | Low-Medium | Claude Code cron |
| 4 | **On-demand `/silas`** — full personality activation, deep analysis | On-demand | Invoke `/silas` |

## Data Files

| File | Format | Contents |
|------|--------|----------|
| `budget-ledger.json` | JSON | Balance, caps, transactions, alert levels |
| `usage-log.jsonl` | JSONL | Per-event entries with categories and phases |

## Usage Log Categories

`research` · `code_build` · `tests` · `qa` · `design` · `planning` · `admin` · `report`

## V&V Enrichment

The usage log contains `SessionSummary` events with `telemetry-sync` source. These entries map telemetry session IDs to categories and phases, enabling the Sessions page to show category pills and phase badges.

## Dashboard Integration

The Budget page shows a dual-panel view:

- **Left panel (Pro Telemetry):** Real token usage from `~/.claude/projects/` telemetry files
- **Right panel (API Ledger):** Budget balance and transactions from `budget-ledger.json`

Charts include burn rate (7d/30d toggle), tool call frequency, and average baseline overlays.
