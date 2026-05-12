# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions.

## Architecture

**6 Lifecycle Hooks**: Setup → SessionStart → UserPromptSubmit → PreToolUse (Read) → PostToolUse → Stop

**Hooks** (`plugin/hooks/hooks.json`) dispatch to built CJS bundles via `bun-runner.js`, invoking subcommands:
- `Setup` → `version-check.js` (standalone, not the worker)
- `SessionStart` (startup/clear/compact) → `worker-service.cjs start` then `hook claude-code context`
- `UserPromptSubmit` → `hook claude-code session-init`
- `PreToolUse` (Read matcher) → `hook claude-code file-context`
- `PostToolUse` (all tools) → `hook claude-code observation`
- `Stop` → `hook claude-code summarize`

**Worker Service** (`src/services/worker-service.ts`) - Express API on the per-user worker port (default `37700 + (uid % 100)`, configurable via `CLAUDE_MEM_WORKER_PORT`), Bun-managed, handles AI processing asynchronously. The built output is `plugin/scripts/worker-service.cjs`.

**Built Artifacts** (produced by `scripts/build-hooks.js` via esbuild):
- `plugin/scripts/worker-service.cjs` — main worker (from `src/services/worker-service.ts`)
- `plugin/scripts/server-beta-service.cjs` — server beta (from `src/server/runtime/ServerBetaService.ts`)
- `plugin/scripts/mcp-server.cjs` — MCP server (from `src/servers/mcp-server.ts`); hard budget of 600KB, must not import bun:sqlite or zod externally
- `plugin/scripts/context-generator.cjs` — context generator (from `src/services/context-generator.ts`)
- `dist/npx-cli/index.js` — NPX CLI (from `src/npx-cli/index.ts`)
- `plugin/ui/viewer.html` — React viewer (from `src/ui/viewer/`)
- `openclaw/dist/index.js` — OpenClaw plugin (from `openclaw/src/index.ts`)
- `dist/opencode-plugin/index.js` — OpenCode plugin (from `src/integrations/opencode-plugin/index.ts`)

**Database** (`src/services/sqlite/`) - SQLite3 at `~/.claude-mem/claude-mem.db`; separate PostgreSQL storage layer in `src/storage/postgres/` for server-beta

**Viewer UI** (`src/ui/viewer/`) - React interface served by the worker on its configured port, built to `plugin/ui/viewer.html`

**MCP Server** (`src/servers/mcp-server.ts`) - Thin HTTP wrapper; must stay lightweight, MUST NOT import worker-service or SQLite code

## Source Directory Layout

```
src/
├── cli/
│   ├── adapters/       # IDE adapters: claude-code, cursor, windsurf, gemini-cli, codex, raw
│   └── handlers/       # Hook handlers: context, file-context, file-edit, observation,
│                       #   session-init, summarize, user-message
├── core/schemas/       # Shared Zod schemas: agent-event, auth, context-pack, memory-item,
│                       #   project, session, team
├── npx-cli/            # NPX CLI commands: install, uninstall, runtime, server, server-jobs,
│                       #   ide-detection
├── sdk/                # SDK exports: parser, prompts
├── server/             # Server-beta implementation
│   ├── auth/           # API key service, Better Auth routes
│   ├── generation/     # AI generation providers and services
│   ├── jobs/           # BullMQ job queue management
│   ├── middleware/
│   ├── mcp/
│   ├── queue/
│   ├── routes/v1/      # ServerV1Routes, ServerV1PostgresRoutes
│   └── runtime/        # ServerBetaService
├── services/
│   ├── context/        # Context injection logic
│   ├── domain/
│   ├── hooks/
│   ├── infrastructure/ # ProcessManager, HealthMonitor, GracefulShutdown,
│   │                   #   WorktreeAdoption, CleanupV12_4_3
│   ├── sqlite/         # SQLite layer: Database, Observations, SessionStore,
│   │                   #   Prompts, Summaries, Timeline, SessionSearch,
│   │                   #   PendingMessageStore, Import, migrations, transactions
│   ├── sync/           # ChromaSync, ChromaMcpManager
│   ├── transcripts/
│   ├── worker/         # Worker process: agents, events, http routes (Corpus, Viewer,
│   │                   #   Logs, Chroma, Settings, Search, Session, Data, Memory),
│   │                   #   knowledge, search, session, validation
│   ├── worker-service.ts  # Main worker entry point (46KB)
│   ├── worker-spawner.ts
│   └── worker-types.ts
├── shared/             # Shared utilities: SettingsDefaultsManager, EnvManager,
│                       #   paths, path-utils, hook-constants, hook-settings,
│                       #   platform-source, plugin-state, spawn, transcript-parser,
│                       #   timeline-formatting, uptime, worker-utils
├── storage/
│   ├── postgres/       # PostgreSQL schema, pool, auth, jobs, memory-items, observations,
│   │                   #   projects, sessions, teams
│   └── sqlite/
├── supervisor/         # Process supervision: health-checker, env-sanitizer,
│                       #   process-registry, shutdown
├── types/              # TypeScript declarations
├── ui/viewer/          # React viewer app (components, hooks, constants, utils, assets)
├── utils/              # Utilities: logger, tag-stripping, context-injection, project-filter,
│                       #   project-name, claude-md-utils, agents-md-utils, cursor-utils,
│                       #   worktree, json-utils
└── integrations/
    └── opencode-plugin/
```

## Plugin Skills

Skills live in `plugin/skills/` and are loaded by Claude Code automatically:

| Skill | Purpose |
|---|---|
| `mem-search/` | HTTP API for searching past work; auto-invoked when users ask about history |
| `make-plan/` | Orchestrator instructions for phased implementation plans with documentation discovery |
| `do/` | Orchestrator instructions for executing phased plans using subagents |
| `smart-explore/` | Fast codebase exploration with semantic context |
| `learn-codebase/` | Deep codebase learning workflows |
| `knowledge-agent/` | Knowledge corpus building and querying |
| `timeline-report/` | Timeline-based session reporting |
| `how-it-works/` | Onboarding explainer (source: `src/services/worker/onboarding-explainer.md`, copied at build time) |
| `pathfinder/` | Navigation and path resolution |
| `version-bump/` | Release version management |
| `babysit/` | PR monitoring and auto-fix |
| `wowerpoint/` | One-doc kawaii NotebookLM-style slide deck generation |

## Privacy Tags

- `<private>content</private>` - Prevents storage of wrapped content

Tag stripping happens at the hook layer (edge processing) before data reaches the worker or database. See `src/utils/tag-stripping.ts`.

## Build Commands

```bash
npm run build-and-sync        # Build all targets, sync to marketplace, restart worker
npm run build                 # Build targets + sync manifests (no worker restart)
npm run typecheck             # TypeScript check (root + viewer)
npm run test                  # Run all tests (bun test)
npm run test:sqlite            # SQLite tests only
npm run test:server            # Server tests only
npm run worker:start          # Start worker manually
npm run worker:restart        # Restart worker
npm run worker:status         # Check worker status
npm run worker:logs           # View today's worker log
```

### What `build-and-sync` does

1. `scripts/sync-plugin-manifests.js` — syncs manifests
2. `scripts/build-hooks.js` — esbuild bundles all CJS/ESM artifacts, builds React viewer, copies onboarding explainer, validates distribution files
3. `scripts/sync-marketplace.cjs` — copies plugin to `~/.claude/plugins/marketplaces/thedotmack/`
4. `worker:restart` — restarts the running worker to pick up new code

## Configuration

Settings are managed in `~/.claude-mem/settings.json`, auto-created with defaults on first run. Canonical defaults and all supported keys are in `src/shared/SettingsDefaultsManager.ts`.

**Key env vars / settings keys**:
- `CLAUDE_MEM_WORKER_PORT` — override worker HTTP port
- `CLAUDE_MEM_DATA_DIR` — override data directory (database, chroma, logs, settings, pid)
- `CLAUDE_MEM_PROVIDER` — `claude` (default), `gemini`, or `openrouter`
- `CLAUDE_MEM_MODEL` — model override
- `CLAUDE_MEM_CHROMA_ENABLED` — enable/disable Chroma vector search
- `CLAUDE_MEM_TRANSCRIPTS_ENABLED` — enable transcript watching
- `CLAUDE_MEM_EXCLUDED_PROJECTS` — comma-separated project paths to skip

## Multi-account

Switch profiles per shell using env vars — no CLI subcommand needed:

```bash
export CLAUDE_MEM_DATA_DIR="$HOME/.claude-mem-work"
export CLAUDE_MEM_WORKER_PORT=37800   # only if two profiles share the same UID
```

All paths and ports derive from these two vars. Default port is `37700 + (uid % 100)`. The `install`/`uninstall`/`start`/`search` npx commands, OpenCode plugin, OpenClaw installer, and timeline-report skill all honor them.

See `src/shared/SettingsDefaultsManager.ts` for canonical defaults and `plugin/skills/timeline-report/SKILL.md` for the shell snippet that resolves the port in arbitrary skill contexts.

## File Locations

| Purpose | Path |
|---|---|
| Source | `<project-root>/src/` |
| Built Plugin | `<project-root>/plugin/` |
| Installed Plugin | `~/.claude/plugins/marketplaces/thedotmack/` |
| Database | `~/.claude-mem/claude-mem.db` |
| Chroma | `~/.claude-mem/chroma/` |
| Worker Logs | `~/.claude-mem/logs/worker-YYYY-MM-DD.log` |
| Settings | `~/.claude-mem/settings.json` |
| PID File | `~/.claude-mem/worker.pid` |

## Exit Code Strategy

- **Exit 0**: Success or graceful shutdown (prevents Windows Terminal tab accumulation)
- **Exit 1**: Non-blocking error (stderr shown to user, execution continues)
- **Exit 2**: Blocking error (stderr fed to Claude for processing)

Worker and hook errors use exit 0 to avoid tab accumulation on Windows. ERROR-level log entries are maintained for diagnostics.

## IDE Integrations

Claude-mem supports multiple IDE/AI clients via adapters in `src/cli/adapters/`:

- **Claude Code** — primary integration via `plugin/hooks/hooks.json`
- **Cursor** — hooks via `cursor-hooks/`; manage with `npm run cursor:install/uninstall`
- **Windsurf** — adapter in `src/cli/adapters/windsurf.ts`
- **Gemini CLI** — adapter in `src/cli/adapters/gemini-cli.ts`
- **Codex** — hooks via `plugin/hooks/codex-hooks.json`, plugin manifest in `plugin/.codex-plugin/`
- **OpenCode** — plugin in `src/integrations/opencode-plugin/`
- **OpenClaw** — integration in `openclaw/`

## Requirements

- **Node.js** ≥ 20.0.0
- **Bun** ≥ 1.0.0 (auto-installed if missing)
- **uv** (auto-installed if missing; provides Python for Chroma)

## Documentation

**Public Docs**: https://docs.claude-mem.ai (Mintlify)
**Source**: `docs/public/` — MDX files; edit `docs.json` for navigation
**Deploy**: Auto-deploys from GitHub on push to main

## Pro Features Architecture

Claude-mem has a clean separation between open-source core and optional Pro features.

**Open-Source Core** (this repository):
- All local worker HTTP API endpoints remain fully open
- Pro features are headless — no proprietary UI in this codebase
- Pro integration points: settings keys for license keys, tunnel provisioning logic

**Pro Features** (coming soon, external):
- Enhanced UI (Memory Stream) connects to the same local worker endpoints
- Access gated by license validation, not by modifying core endpoints
- Users without Pro licenses use the full open-source viewer without limitation

## Important Conventions

- **No changelog edits** — changelog is auto-generated (`npm run changelog:generate`)
- **No comments** in source unless the WHY is non-obvious
- **mcp-server.cjs must stay thin** — must not import worker-service or SQLite code; enforced by a 600KB bundle size guard in `scripts/build-hooks.js`
- **worker-spawner.ts must stay lightweight** — intentionally does not import DatabaseManager, ChromaSync, or other heavy modules
- **`plugin/package.json` is generated** — do not edit manually; it is regenerated by `build-hooks.js` on every build
- **Distribution file validation** — `build-hooks.js` checks for required files at the end of every build; add new required files to the `requiredDistributionFiles` array
- **`.mcp.json` and `plugin/.mcp.json` must stay in sync** — enforced by `build-hooks.js`

## Daily Maintenance

Run a daily version check across all package manifests and upgrade every dependency to its latest version — including major version bumps. Staying on the latest is the goal; do not skip majors.

- Check `package.json` (root) and all nested `package.json` files (e.g. `openclaw/`) for outdated dependencies via `npm outdated`
- Upgrade every package to `latest` (`npx npm-check-updates -u && npm install`); bump majors too
- Run `npm audit fix` to resolve advisories
- After upgrades, run `npm run build-and-sync` and verify the worker starts and tests pass; fix any breakage from major bumps in the same change
- Commit the updated `package.json` and `package-lock.json` files
