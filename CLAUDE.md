# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A safety-first local control center for OpenClaw observability. It exposes a Node.js HTTP server (no framework) that serves a single-page UI and API routes, all backed by local filesystem reads and OpenClaw WebSocket/CLI integration. It is **not** a generic agent dashboard — every feature is scoped to an OpenClaw runtime.

## Commands

```bash
# First-time setup
npm install
cp .env.example .env
npm run build          # TypeScript compile to dist/

# Development (start HTTP server + UI on port 4310)
npm run dev:ui         # Preferred cross-platform entry (UI_MODE=true)
npm run dev            # One-shot monitor pass only, no HTTP server

# Tests (uses Node built-in test runner, no Jest/Vitest)
npm test                                    # Run all tests
npm test test/chat-store.test.ts            # Run single test file

# Smoke checks
npm run smoke:ui       # HTTP + UI endpoint smoke
npm run smoke:hall     # Hall collaboration smoke

# Validation scripts
npm run validate:task-store
npm run validate:budget
npm run release:audit  # Pre-publish hygiene check

# CLI commands (one-shot, not UI mode)
npm run command:backup-export
npm run command:import-validate
npm run command:acks-prune
npm run command:task-heartbeat
```

## Architecture

### Entry & modes

`src/index.ts` is the single entry point. Behaviour is controlled by env vars:
- `UI_MODE=true` → starts HTTP server (`src/ui/server.ts`) + one monitor pass
- `MONITOR_CONTINUOUS=true` → repeated monitor polling
- `APP_COMMAND=<cmd>` → one-shot CLI command (backup-export, import-validate, acks-prune, task-heartbeat)
- Plain `npm run dev` → one monitor pass, exits

### Source layout

```
src/
  config.ts            # All env var parsing; single source of truth for runtime flags
  index.ts             # Entry: mode dispatch, startup logging
  clients/             # Low-level I/O
    tool-client.ts     # Interface: read tool/session data from OpenClaw Gateway (WebSocket)
    openclaw-live-client.ts  # Live WebSocket client implementation
    factory.ts         # Creates ToolClient based on config
  adapters/
    openclaw-readonly.ts  # High-level adapter: snapshot(), sessions, approvals, etc.
    openclaw-tools.ts  # OpenClaw tool invocation helpers
    openclaw-mappers.ts # Raw API → typed domain object mapping
    session-status-parser.ts
  contracts/           # Shared TypeScript types / domain interfaces
  mappers/             # Additional mappers (openclaw-mappers.ts mirror)
  runtime/             # Business logic modules (one concern per file)
    monitor.ts         # Health/state polling loop
    server.ts ← NO; server is in src/ui/
    task-store.ts      # Task persistence
    chat-store.ts      # Hall chat message persistence
    collaboration-hall-orchestrator.ts  # Hall multi-agent orchestration
    hall-runtime-dispatch.ts  # Dispatches turns to real `openclaw agent` CLI
    hall-execution-lock.ts    # Prevents concurrent hall execution
    hall-mention-router.ts    # Routes @-mentions to correct agent
    hall-role-resolver.ts     # Heuristic role assignment from roster names
    usage-cost.ts       # Token/spend aggregation
    budget-governance.ts
    approval-action-service.ts
    local-token-auth.ts # x-local-token / Bearer gate
    operation-audit.ts  # Append-only audit log
    ... (one file per capability)
  ui/
    server.ts           # All HTTP routes (no framework, raw node:http)
    collaboration-hall.ts  # SSE streaming for hall
    collaboration-hall-theme.ts
    task-room-workbench.ts
```

### Key design patterns

**No HTTP framework** — `src/ui/server.ts` uses `node:http` directly. Routes are matched with `req.method` + `req.url`. New routes go in the large `handleRequest` function.

**Safety flags are opt-in** — `READONLY_MODE`, `APPROVAL_ACTIONS_ENABLED`, `IMPORT_MUTATION_ENABLED` all default to read-safe. Every mutation route must call `evaluateLocalTokenGate()` from `runtime/local-token-auth.ts`.

**No build output is served from dist/** — the server uses `tsx` (via `--import tsx`) at runtime, so `src/` TypeScript is executed directly. `npm run build` (`tsc`) is for type-checking and distribution only.

**Tests use Node built-in test runner** — `npm test` invokes `scripts/run-tests-isolated.ts` which spawns `node --test` with `tsx`. Each test gets an isolated tmp `OPENCLAW_RUNTIME_DIR`. No Jest, no Vitest.

**Hall collaboration flow** — `HALL.md` at repo root defines the shared collaboration style. The hall stores messages in `runtime/collaboration-hall-store.ts`, dispatches execution turns via `runtime/hall-runtime-dispatch.ts` (calls `openclaw agent` CLI), and streams results as SSE from `ui/collaboration-hall.ts`.

### Critical env vars

See `src/config.ts` for all defaults. The most commonly adjusted:

| Var | Default | Purpose |
|-----|---------|---------|
| `GATEWAY_URL` | `ws://127.0.0.1:18789` | OpenClaw Gateway WebSocket |
| `READONLY_MODE` | `true` | Disables all mutations |
| `LOCAL_TOKEN_AUTH_REQUIRED` | `true` | Protects write routes |
| `LOCAL_API_TOKEN` | `""` | Must be set to use write routes |
| `APPROVAL_ACTIONS_ENABLED` | `false` | Approval mutations |
| `UI_PORT` | `4310` | HTTP server port |
| `HALL_RUNTIME_DISPATCH_ENABLED` | `true` | Real `openclaw agent` execution |

### Data paths (read from env, not hardcoded)

- `OPENCLAW_HOME` — OpenClaw state root (default `~/.openclaw`)
- `OPENCLAW_CONFIG_PATH` — `openclaw.json` location
- `OPENCLAW_WORKSPACE_ROOT` — agent workspace root
- `CODEX_HOME` — Codex state root (default `~/.codex`)

### Hall collaboration (`HALL.md`)

`HALL.md` at the repo root is injected into every discussion/execution/handoff turn. Edit it to change collaboration style for the whole hall. Do not add hard routing rules there — those live in `runtime/hall-speaker-policy.ts` and `runtime/hall-execution-lock.ts`.
