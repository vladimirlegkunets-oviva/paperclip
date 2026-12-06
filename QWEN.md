# QWEN.md — Paperclip

Instructional context for AI agents and contributors working in this repository.

## Project Overview

**Paperclip** is an open-source control plane for "AI-agent companies": a Node.js server and React UI that orchestrates teams of AI agents (Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, and more) toward business goals. It provides org charts, atomic task management, heartbeats/wakeups, budgets and cost control, governance/approvals, skills, routines, plugins, and company-scoped multi-organization support.

- **License:** MIT — https://paperclip.ing
- **Stack:** TypeScript (ESM, NodeNext), pnpm workspaces + Turborepo, Express REST API, React 19 + Vite UI, Drizzle ORM over PostgreSQL (embedded PostgreSQL by default), Vitest unit tests, Playwright browser/E2E suites, Storybook for UI components.
- **Runtime requirement:** Node.js 24.11+ (`.nvmrc` pins 24), pnpm 9.15+.

## Repository Map

| Path | Purpose |
| --- | --- |
| `server/` | Express REST API and orchestration services (`src/routes/`, `src/services/`) |
| `ui/` | React + Vite board UI (pages, components, API clients); Storybook lives in `ui/storybook/` |
| `packages/db/` | Drizzle schema, migrations, and DB clients (`src/schema/`, `src/migrations/`) |
| `packages/shared/` | Shared types, constants, validators, API path constants, telemetry contract |
| `packages/adapters/` | Agent adapter implementations (claude-local, codex-local, cursor-local/cloud, gemini-local, grok-local, hermes, hermes-gateway, kimi-local, openclaw-gateway, opencode-local, pi-local) |
| `packages/adapter-utils/` | Shared adapter utilities |
| `packages/paperclip-runner/` | Native Paperclip Runner (harness/provider execution) |
| `packages/plugins/` | Plugin system packages (SDK, sandbox providers, examples) |
| `packages/skills-catalog/`, `packages/teams-catalog/` | App-shipped skills and teams catalogs |
| `cli/` | `paperclipai` CLI package (published bin, agent-facing commands) |
| `skills/` | Paperclip runtime/operational skills (not the app catalog) |
| `doc/` | Operational and product docs; dated plans in `doc/plans/YYYY-MM-DD-slug.md` |
| `docs/` | Mintlify public docs site (https://docs.paperclip.ing) |
| `rules/` | Scoped repository rules (`rules/*.mdc`) that reviewers apply to PRs |
| `maps/` | Optional feature-map / agent-access-map references |
| `scripts/` | Dev, CI, release, and verification scripts |
| `tests/` | Playwright E2E, runner acceptance, release smoke, storybook visual suites |
| `releases/`, `announcements/` | Release changelogs and announcement documents |

## Building and Running

```sh
node scripts/agent-preflight.mjs   # prepare a new/updated worktree
pnpm install
pnpm dev                           # API + UI at http://localhost:3100 (watch mode)
```

Useful commands (from root `package.json`):

```sh
pnpm dev:once         # dev without file watching (auto-applies pending migrations)
pnpm dev:server       # server only
pnpm dev:ui           # UI dev server only
pnpm dev:mobile       # prebuilt UI on :3101 proxying /api → :3100 (phone-friendly)
pnpm dev:list         # list managed dev runners for this repo
pnpm dev:stop         # stop the managed dev runner
pnpm build            # build all workspace packages (turbo)
pnpm typecheck        # repo-wide typecheck
pnpm verify           # incremental verification: selects affected Vitest files vs merge base
pnpm test             # full Vitest suite (= test:run)
pnpm test:run         # Vitest via stable runner script
pnpm test:e2e         # Playwright browser suite (opt-in; not part of pnpm test)
pnpm db:generate      # generate Drizzle migration after schema edits
pnpm db:migrate       # apply migrations (embedded DB when DATABASE_URL unset)
pnpm storybook        # Storybook dev server for UI components
pnpm paperclipai      # run the CLI from source
```

Database: with `DATABASE_URL` unset, the server auto-starts an **embedded PostgreSQL** instance (`~/.paperclip/instances/default/db/`). Delete that directory to reset local dev data. For external Postgres, follow `doc/DATABASE.md`.

Health checks:

```sh
curl http://localhost:3100/api/health      # {"status":"ok"}
curl http://localhost:3100/api/companies   # JSON array
```

## Verification Rules (important)

- **Never run the full test suite locally unless explicitly asked** — it is huge and takes ~1 hour. Only run the dedicated tests that cover your change.
- **Always run `pnpm verify` in background mode** (long-running; don't block on it in the foreground).
- Default local check is `pnpm verify` (smallest check that proves the change; conservative dependency selection against `origin/master`).
- **Exit code 2** means the change needs broader verification — run focused checks or `pnpm verify --full`; do not automatically escalate to a full run.
- Do **not** default to repo-wide `pnpm -r typecheck`, `pnpm build`, or `pnpm test` when a narrower check suffices.
- Browser suites (`pnpm test:e2e`, `pnpm test:release-smoke`) stay opt-in.
- After any edit, previously passing checks are stale — rerun affected checks before claiming success.
- If memory is limited, use `node scripts/typecheck-low-memory.mjs` instead of repo-wide typecheck.

## Development Conventions

- **Company scoping:** every domain entity is scoped to a company; enforce company boundaries in routes/services. Instance-wide exceptions must be added to `rules/company-scope-exceptions.mdc`.
- **Contract synchronization:** schema/API changes must touch all layers — `packages/db` schema → `packages/shared` types/constants/validators → `server` routes/services → `ui` API clients/pages.
- **Control-plane invariants:** single-assignee task model, atomic issue checkout, approval gates for governed actions, budget hard-stop auto-pause, activity logging for mutating actions.
- **Module boundaries:** provider protocols, payload parsing, and feature-specific sequencing live in the owning module; shared code uses narrow normalized contracts.
- **Deployment policy out of Core:** no hardcoded Cloud allowlists or deployment-specific defaults in Core.
- **API routes:** every route under `server/src/routes/` checking company data must check company access + actor permissions, log mutations to the activity log, and return consistent HTTP errors.
- **UI:** follow `DESIGN.md` for every design decision (token-only rule, form footers); keep routes/nav aligned with the API surface; use company selection context; surface API errors clearly.
- **Scoped rules:** `rules/*.mdc` holds reviewer-applied architecture rules. List headers with:
  ```sh
  grep -E '^(description|globs|alwaysApply):' rules/*.mdc
  ```
  Key rules include: api-route-expectations, module-boundaries (alwaysApply), company-scope-exceptions, heartbeat-execution-boundaries, database-migration-snapshots (keep the 5 newest Drizzle snapshots), ui-render-cost, sleep-aware-background-work (no new idle polling), upgrade-safe-run-state, pull-request-review.
- **Bug fixes:** use TDD — reproduce, write a failing test, fix, confirm green, re-verify the reproduction (see AGENTS.md §10).
- **Database changes:** edit `packages/db/src/schema/`, run `pnpm db:generate`, then typecheck (see `doc/DATABASE.md`).
- **PRs:** fill in every section of `.github/PULL_REQUEST_TEMPLATE.md`; code and tests are the source of truth over docs when they disagree.

## Documentation

- `AGENTS.md` — the authoritative contributor guide (read first; it supersedes this file where they overlap).
- `doc/DEVELOPING.md` — setup, commands, and everyday workflow.
- `doc/DATABASE.md` — database setup and schema-change rules.
- `doc/GOAL.md`, `doc/PRODUCT.md` — product scope.
- `doc/plans/` — dated plan documents (`YYYY-MM-DD-slug.md`).
- `DESIGN.md` — UI design system and decisions.
- `CONTRIBUTING.md` — contribution guide and PR requirements.
- `doc/connections/CONNECTOR-PLAYBOOK.md` — canonical runbook for adding an Apps catalog connection.
