# Features

Detailed documentation for each page in the Vena dashboard.

---

## Dashboard

The main overview page. Shows project health at a glance.

**Components:**
- **Status Cards** — current phase, budget balance, active sessions, total tokens (live-polled)
- **Team Panel** — agent list with real-time status dots (Active / Recently Active / Idle / Unknown)
- **Roadmap Progress** — phase progress bars with completion percentages

**Data sources:** Agent identities, budget ledger, telemetry sessions, roadmap markdown.

**Polling:** Status cards and team panel refresh every 30 seconds via `/api/dashboard`.

---

## Agents

View all agents registered in the project's `.claude/` directory.

**Grid View:**
- Agent cards with name, role, status indicator, and color-coded borders
- Last-seen timestamp derived from memory file modification time or telemetry

**Detail View (click any card):**
- Full identity sections (personality, scope, directives)
- Memory snapshot with section breakdown
- Project scope table
- Key phrases (personality quotes)

**Active Detection:**
- The Orchestrator's status is derived from telemetry sessions (not just memory file mtime)
- If any telemetry session is active (modified within 15 minutes), Orchestrator shows "Active"
- Sub-agents (Nova, Viktor, Silas) use memory file mtime for status

---

## Budget

Dual-panel budget view powered by the Vault & Valve (V&V) system.

**Pro Telemetry Panel:**
- Total tokens used (input, output, cache)
- Session count and total duration
- Model distribution breakdown
- Daily token usage chart

**API Ledger Panel:**
- Remaining balance and usable budget
- Alert level indicator (Normal / Warn / Critical / Locked)
- Transaction history from budget-ledger.json

**Charts:**
- Burn rate chart with 7-day and 30-day toggle
- Tool calls frequency chart
- Average baseline overlays

---

## Roadmap

Interactive phase-by-phase project viewer.

**Phase List:**
- Expand/collapse each phase to see tasks
- Task checkboxes show completion status
- Phase metadata: date, goal, status badge

**Feature Registry:**
- Sortable table of all features with phase, priority, and status

**Plan Browser:**
- Lists all `plans/*.md` files
- Renders plan content inline

---

## Sessions

Session history from Claude Code telemetry.

**Session List:**
- Timeline with model tags, duration, token counts
- Category pills (research, code_build, tests, qa, design, planning, admin, report)
- Phase badges showing which roadmap phase the session belongs to
- Active indicator (green pulsing dot) for live sessions
- Smart titles: git branch name + message/tool count summary

**Daily Activity Chart:**
- Bar chart of daily token usage (input, output, cache)
- Visual trend of project activity over time

**Polling:** Refreshes every 30 seconds via `/api/sessions`.

---

## Chat

Embedded CLI terminal for Claude Code interaction.

**Implementation:**
- xterm.js terminal emulator in the browser
- WebSocket connection to PTY server (port 3001)
- PTY server auto-starts with `npm run dev:full`

**Security:**
- Command allowlist — only permitted commands can execute
- Path confinement — commands restricted to project directory
- No credential exposure through terminal
