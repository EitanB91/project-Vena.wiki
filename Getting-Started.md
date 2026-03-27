# Getting Started

## Prerequisites

- **Node.js** 18+ (LTS recommended)
- **npm** 9+
- A project with a `.claude/` directory (Claude Code generates this automatically)

## Installation

```bash
git clone https://github.com/EitanB91/project-Vena.git
cd project-Vena
npm install
```

## Running

### Development (dashboard only)

```bash
npm run dev
```

Opens at [http://localhost:3000](http://localhost:3000). The dashboard reads your project's `.claude/` directory and `~/.claude/projects/` telemetry files.

### Full mode (dashboard + CLI chat)

```bash
npm run dev:full
```

Starts both the Next.js dev server (port 3000) and the PTY WebSocket server (port 3001) for embedded terminal chat.

### Production build

```bash
npm run build
npm run start
```

## What You'll See

On first load, Vena scans:

1. **`.claude/` in the project root** — agent identity files, budget ledger, usage logs
2. **`~/.claude/projects/{slug}/`** — telemetry session JSONL files (token usage, session activity)
3. **`plans/`** — roadmap and planning documents

If any of these are missing, the relevant dashboard sections show empty states with helpful messages.

## Testing

```bash
npm run test        # 129 unit tests (Vitest)
npm run test:e2e    # 56 e2e tests (Playwright)
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Dashboard shows no agents | Ensure `.claude/` directory exists with `*-identity.md` files |
| Telemetry shows 0 sessions | Check `~/.claude/projects/` for session JSONL files |
| Chat terminal won't connect | Run `npm run dev:full` instead of `npm run dev` |
| Port 3000 in use | Kill the process: `npx kill-port 3000` |
| Port 3001 in use | Kill the process: `npx kill-port 3001` |
