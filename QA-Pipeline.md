# QA Pipeline

Viktor's 9-step QA process. Mandatory before every `git push`.

## The Pipeline

| Step | Action | Blocking? |
|------|--------|-----------|
| 1 | Code structure & organization analysis | No |
| 2 | Bug & edge case check | **Yes** (bugs block) |
| 3 | Security review (S1-S6 checklist) | **Yes** (all findings block) |
| 4 | Readability & maintainability review | No (advise only) |
| 5 | Convention compliance (CLAUDE.md rules) | **Yes** |
| 6 | Build + lint + tests | **Yes** (failures block) |
| 7 | Return issues to responsible team lead; wait for fix | **Yes** |
| 8 | Send Director a summary report | — |
| 9 | Await Director approval → then push | **Yes** |

## Verdicts

- **PASS** — no issues, ready to push
- **PASS WITH NOTES** — minor observations, non-blocking, ready to push
- **BLOCKED** — blocking issues found, must fix before push

## Security Checklist (S1-S6)

| Check | What It Covers |
|-------|----------------|
| S1: Network exposure | No new servers, ports, or external binds |
| S2: Path confinement | All file reads stay within project boundaries |
| S3: No credentials | No new credential access or storage |
| S4: Input validation | All external inputs validated and sanitized |
| S5: Server-only `fs` | Zero filesystem access in client components |
| S6: Safe errors | No path leaks, stack traces, or sensitive data in error responses |

## Convention Checks

Viktor verifies against the full CLAUDE.md ruleset:

- App Router only (no Pages Router)
- Server Components by default
- No `fs` in client components
- TypeScript strict mode, no `any`
- Tailwind design tokens (no hardcoded colors)
- Plan files in `plans/` directory
- Barrel exports in `src/lib/index.ts`
- `node:` protocol for Node.js imports

## History

The QA pipeline evolved during the project:

- **Phase 2:** Introduced as a 6-step process
- **Phase 5:** Expanded to 9 steps after security review proved its value (caught 8 PTY server vulnerabilities)
- **Sprint 2:** Viktor ran 7+ QA rounds across Phases 8-10, catching critical bugs including the agent name parsing root cause
