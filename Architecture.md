# Architecture

## Overview

Vena is a Next.js 16 App Router application. It reads local files and presents them as a web dashboard. There is no database — all state comes from the filesystem.

## Data Flow

```
Filesystem                    Server (src/lib/)              API Routes           Client Components
─────────────────────────────────────────────────────────────────────────────────────────────────
.claude/*-identity.md    →    agents.ts (readAllAgents)   →  /api/agents     →    AgentsClient
.claude/*-memory.md      →    agent-status.ts (enhance)   →  /api/dashboard  →    DashboardClient
budget-ledger.json       →    budget.ts (readBudgetLedger)                   →    BudgetClient
usage-log.jsonl          →    sessions.ts (enrichment)    →  /api/sessions   →    SessionsClient
~/.claude/projects/      →    telemetry.ts (getProject)   →  /api/telemetry  →    (all pages)
plans/Roadmap-*.md       →    roadmap.ts (readProjectRoadmap)                →    RoadmapClient
plans/*.md               →    roadmap.ts (readPlanFiles)  →  /api/budget     →    BudgetClient
```

## Key Patterns

### Server Components by Default

Pages are Server Components that read files at request time. Client Components (`"use client"`) are only used when interactivity is needed (polling, charts, expand/collapse).

```
page.tsx (Server)  →  reads files via src/lib/  →  passes serialized data  →  *Client.tsx (Client)
```

### Data Layer (`src/lib/`)

All filesystem access is in `src/lib/`. No page or component reads files directly. Each reader module has corresponding Vitest tests.

| Module | Purpose |
|--------|---------|
| `agents.ts` | Parse agent identity and memory markdown |
| `agent-status.ts` | Compute agent status, telemetry enhancement |
| `budget.ts` | Parse budget ledger JSON and usage log JSONL |
| `roadmap.ts` | Parse roadmap markdown with vena markers |
| `sessions.ts` | Session enrichment from V&V usage log |
| `telemetry.ts` | Read Claude Code telemetry JSONL files |
| `formatting.ts` | Token formatting, date formatting |
| `security.ts` | Path validation, command allowlists |

### Client-Side Polling

5 API routes serve JSON data. Client components poll every 30 seconds using a custom `usePolling` hook that pauses when the browser tab is hidden (Page Visibility API).

| Route | Data |
|-------|------|
| `/api/dashboard` | Status cards, agents, telemetry summary |
| `/api/agents` | Agent profiles with telemetry-enhanced status |
| `/api/sessions` | Session list, daily usage, V&V enrichment |
| `/api/telemetry` | Raw telemetry data |
| `/api/budget` | Budget ledger + usage log |

### Telemetry Pipeline

```
~/.claude/projects/{slug}/sessions/*.jsonl
    ↓
telemetry.ts → getProjectTelemetry()
    ↓
{ sessions[], dailyUsage[], totals, activeSessionCount }
    ↓
agent-status.ts → enhanceAgentProfiles()
    ↓
Orchestrator status: Active / Recently Active / Idle
```

Active detection uses JSONL file modification time. If any session file was modified within the last 15 minutes, that session is "active."

## Directory Structure

```
src/
├── app/                    — App Router (pages, layouts, API routes)
│   ├── layout.tsx          — root layout (dark theme, fonts, sidebar)
│   ├── page.tsx            — dashboard home (Server Component)
│   ├── DashboardClient.tsx — live status cards + team panel (Client)
│   ├── agents/             — agent pages
│   ├── budget/             — budget pages
│   ├── roadmap/            — roadmap pages
│   ├── sessions/           — session pages
│   ├── chat/               — CLI terminal
│   └── api/                — 5 polling endpoints
├── components/             — shared components (Sidebar, EmptyState, charts)
├── lib/                    — data layer (all fs reads)
└── types/                  — TypeScript interfaces
server/
└── pty-server.ts           — WebSocket PTY server (xterm.js backend)
```

## Security Model

- **Local only** — no authentication, no external network calls
- **Path confinement** — all file reads validate paths stay within project boundaries
- **PTY hardening** — command allowlist, no arbitrary shell execution
- **No secrets in client** — client components only receive serialized data, never file paths
- **Runtime type guards** — external file data validated with `typeof` checks, not `as` casts
