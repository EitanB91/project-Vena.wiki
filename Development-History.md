# Development History

Phase-by-phase build log from scaffold to MVP.

## Timeline

| Phase | Title | Date | Key Deliverables |
|-------|-------|------|-----------------|
| 0 | Kickoff & Scaffold | 2026-03-19 | Next.js project, team alignment, design tokens |
| 1 | Dashboard Shell & Navigation | 2026-03-19 | Sidebar, dark theme, layout system, placeholder pages |
| 2 | File Readers & Data Layer | 2026-03-19 | Agent/budget/roadmap/session parsers, 39 unit tests |
| 3 | Agent Dashboard | 2026-03-20 | Agent cards, detail pages, status indicators, 47 tests |
| 4 | Charts & Live Pages | 2026-03-20 | Recharts, budget/sessions/roadmap pages, 54 tests |
| 5 | CLI Passthrough Chat | 2026-03-21 | xterm.js + PTY server, 8 security fixes, 9-step QA |
| 6 | Responsive Polish | 2026-03-22 | Mobile sidebar, loading/error states, README, v1.0 |
| 7 | Telemetry Research | 2026-03-23 | Discovered native telemetry, data refresh patterns |
| 8 | Live Telemetry Pipeline | 2026-03-24 | 5 API routes, live polling, charts, V&V sync, 129 tests |
| 9 | Chat & UX Polish | 2026-03-25 | Chatbox UI, VenaOS branding, interactive roadmap |
| 10 | QA & MVP Release | 2026-03-28 | 56 e2e tests, 133-item Director test, v0.2.0 release |

## Sprint Structure

### Sprint 1 (Phases 0-6)

Built the foundation: shell, data layer, all 6 pages, CLI chat, responsive design. Ended with v1.0 internal test — Director found 7 critical bugs. Decision: v1.0 would not release publicly.

### Sprint 2 (Phases 7-10)

Pivoted to MVP. Telemetry research unlocked live data. Built the full telemetry pipeline, overhauled every page, added comprehensive testing. Director's 133-item test plan passed 133/133. Released as v0.2.0.

## Key Decisions

1. **No database** — read `.claude/` files directly. Keeps the app zero-config and portable.
2. **Telemetry discovery** — Phase 7 research found Claude Code's native session JSONL files. This was the project's turning point.
3. **Client-side polling** — 30s refresh with Page Visibility API awareness. Balances freshness with resource usage.
4. **15-minute active threshold** — initially 5 minutes, raised after real-world testing showed sessions appearing inactive during normal use.
5. **Orchestrator name override** — root identity file parsed incorrectly; fixed by hardcoding the Orchestrator name for the root identity.

## Lessons Learned

- **Trace the full data pipeline** before writing name-matching logic (the identity parsing bug cost 3 debugging rounds)
- **Runtime type guards** over TypeScript `as` casts for external data
- **Security review on every push** — Viktor's PTY security audit in Phase 5 caught 8 vulnerabilities
- **Test with real data** — mock tests passed while production failed during Sprint 1
- **Move live data to client components** — server-rendered status cards never update

## Stats at MVP

- **17 commits** on master
- **129 unit tests** + **56 e2e tests**
- **133-item Director test plan** — all passing
- **11 phases** completed in **10 days**
- **$0 API cost** — built entirely on Claude Code Pro subscription
