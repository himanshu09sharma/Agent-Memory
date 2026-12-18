# AGENTS.md

Guidance for Codex (Codex.ai/code) when working in this repository.

## What this is

**TencentDB Agent Memory** — a team-scoped memory and knowledge platform for AI agents. It is
**not** an agent runtime: it stores, governs, and serves memory *assets* (Chat Memory, Skills,
Wiki, CodeGraph) that agent frameworks consume. Agents integrate either by pointing their LLM
base URL at MemoryProxy (zero-code) or via a plugin/SDK against the MemoryCore gateway.

Public repo: `Tencent/TencentDB-Agent-Memory`. Current branch here is `feat/server_team`.

## Repo layout — four independent Node projects, NOT a monorepo

There is no root `package.json` and no npm/pnpm workspace. Always `cd` into a module first.

| Path | What | Port |
|---|---|---|
| `MemoryCore/` | Memory + metadata kernel. Gateway HTTP API, L0→L3 pipeline, Skill store, `/v3/meta/*` management plane | 8420 |
| `MemoryKnowledge/` | Knowledge service: LLM-Wiki + CodeGraph engines. HTTP + an MCP stdio server | 8421 standalone / **8424** inside memory-hub |
| `MemoryPanel/` | Team memory control panel. Stateless Hono backend + React/Vite UI in `web/` | 8123 standalone / **8125** inside memory-hub |
| `MemoryProxy/` | Transparent LLM forwarding proxy. Injects memory, extracts L0, runs `mem:` commands | 8096 |
| `sdk/memory-core/` | Published TypeScript + Python SDKs (`typescript/`, `python/`) | — |
| `deploy/` | Docker image builds and the one-command local stack | — |

Runtime topology: **MemoryProxy :8096 → MemoryCore :8420**; **MemoryPanel :8125 → MemoryCore
:8420 + MemoryKnowledge :8424**. MemoryCore is the only thing that owns memory data.

## Commands

Node **>= 22** everywhere (MemoryCore wants >= 22.16; MemoryProxy hard-exits unless `v22.x`).
`node_modules` is not checked in — `npm install` in the module before anything else.

```bash
# MemoryCore
cd MemoryCore && npm install
npm run build              # tsdown bundle + 4 separate tsc script builds
npm run lint:skill-isolation   # the CI red-line guard (see below) — run before pushing

# MemoryKnowledge
cd MemoryKnowledge && pnpm install --ignore-workspace   # --ignore-workspace is MANDATORY (.npmrc)
pnpm dev                   # HTTP server on :8421
pnpm dev:mcp               # MCP stdio server — requires the HTTP server already running
pnpm typecheck && pnpm build

# MemoryPanel  (pnpm for backend, npm for web/)
cd MemoryPanel && pnpm install && pnpm dev     # :8123
cd MemoryPanel/web && npm install && npm run dev   # Vite :5173, proxies to :8123 and :8420
pnpm typecheck
pnpm mock-kernel           # fake MemoryCore, the only offline test harness that exists
pnpm generate:meta-openapi # MUST re-run after editing src/panel/api/meta-actions.ts
bash scripts/secret-scan.sh --strict   # required before committing

# MemoryProxy — no build step, runs TS via tsx
cd MemoryProxy && npm install
npm run dev:config         # watch mode with config.yaml
npm run typecheck

# Full local stack (three containers, public images, no login)
cd deploy/global-images && cp .env.example .env && $EDITOR .env
./verify.sh                # dry-run; live-checks both LLM credential sets
./start-all.sh             # PULL=1 to refresh images — otherwise a stale local :latest is reused

# If `docker pull` can't reach the public images (blocked registry, offline mirror, or any
# sandboxed/CI environment with restricted egress — confirmed to include this repo's own dev
# container), build all three from THIS source tree instead and point global-images at them:
bash deploy/build-local.sh              # needs a real Docker daemon with build + network access
cd deploy/global-images && ./start-all.sh   # .env already rewritten to the :local tags
```

### There are no tests in this repository

Every module declares `"test": "vitest run"` and several declare e2e scripts, but
`git ls-files | grep -c '\.test\.'` is **0** and no `__tests__/` or `tests/` directory exists.
The public mirror strips them (`MemoryCore/package.json` `files` excludes `!src/**/*.test.ts`).
`npm test` fails with "no test files found" in all four modules. Do not promise to run tests
and do not assume a regression net. If you add tests, follow the documented convention:
colocated `src/**/*.test.ts` for units, a module-level `__tests__/` for e2e.

The only quality gate that works at all is `tsc --noEmit` (MemoryKnowledge, MemoryPanel,
MemoryProxy — MemoryCore has **no** `typecheck` script and no root `tsconfig.json`), and two of
those three currently fail: MemoryKnowledge has 1 error and MemoryProxy has 6. Only MemoryPanel
typechecks clean. Note that `npm run build` uses tsdown/rolldown, which strips types without
checking — so a module can build and ship green while `typecheck` is red.

### `MemoryCore`'s build is broken at HEAD — and it takes CI with it

`npm run build` fails on its last step: `build:seed-v2` runs
`tsc --project scripts/seed-v2/tsconfig.json`, and `scripts/seed-v2/` does not exist (only the
built `bin/seed-v2.mjs` is checked in). Because `package.json` declares `"prepack": "npm run
build"`, **`npm pack` fails too** — which is the primary CI job, and the Size Guard job that
consumes its artifact fails with it. Verified on a clean install. Dropping the `build:seed-v2`
link from `build:scripts` (or restoring the tsconfig) fixes both. Every other module builds clean.

### CI covers MemoryCore only

`.github/workflows/pr-ci.yml` sets `working-directory: MemoryCore` globally and runs
install → `npm pack` → validate `openclaw.plugin.json` → **2048 KB package size guard** →
skill-queue isolation. It never builds, typechecks, or tests the other three modules.

## Docker deployment

`deploy/global-images/start-all.sh` pulls three published images (`memory-core`,
the combined `memory-hub` panel+knowledge image, `memory-proxy`) and expects a normal Docker
Desktop with unrestricted registry access. That fails in any sandboxed environment: verified
here that neither this repo's own dev container nor a from-scratch Ubuntu build box can reach
`docker.io`, `gcr.io`, `mcr.microsoft.com`, `public.ecr.aws`, `ghcr.io`, or `quay.io` — every
`docker pull` 403s, and `docker info`'s own "No Proxy" allowlist confirms no container registry
is reachable, only package registries (npm, PyPI, crates.io, Go proxy). The Docker daemon itself
runs fine in such environments; only the pull is blocked. If you hit this, don't chase it as a
repo bug — it's the sandbox's network boundary, not a build error.

`deploy/build-local.sh` (new) works around it by building all three images from source instead
of pulling, then rewriting `deploy/global-images/.env` to point `MEMORY_CORE_IMAGE` /
`MEMORY_HUB_IMAGE` / `PROXY_IMAGE` at the local `:local` tags (previous `.env` saved as
`.env.bak`). It needs a real Docker daemon that can both build (native modules: better-sqlite3,
node-pty, @node-rs/jieba need python3/make/g++ in the build stage) and, unlike the pull path,
only needs *package* registry access, which sandboxes generally allow. Run it from a real
terminal with Docker Desktop — not through an agent's device-bridge shell, which has no Docker
at all. It also re-generates `MemoryPanel/{,web/}package-lock.json` on the fly if either still
points at `mirrors.tencent.com` (see Conventions below) since the combined image's build script
copies them in unmodified.

Note `MemoryCore`'s Dockerfile never runs `npm run build` — the image runs the module via `tsx`
directly — so the `build:seed-v2` breakage documented above does not block its image build,
only `npm pack`/CI.

A native (non-Docker) run of all four services together — in-process, no containers — was
smoke-tested successfully in a throwaway sandbox: MemoryCore, MemoryKnowledge, MemoryPanel, and
MemoryProxy all started, wired to each other correctly (Panel → Core and Panel → Knowledge over
HTTP, Proxy → Core), and reproduced the storage-degradation warning above by design (MemoryProxy
installed with `--ignore-scripts` to skip the native module rebuild, which falls back to the
`fs` storage backend — an accepted tradeoff for a structural smoke test, not a bug). Nothing
from that run is committed; it's a config recipe, not a script, if you need to reconstruct it.

## Architecture

### Two independent L0–L3 ladders — do not conflate them

**Memory pipeline** (`MemoryCore/src/core/`): L0 raw conversation → L1 atomic facts → L2
scenario blocks → L3 persona/profile.

| Layer | Code |
|---|---|
| L0 capture | `core/hooks/auto-capture.ts` → `core/conversation/l0-recorder.ts` (buffered, no remote call) |
| L1 atoms | `core/record/l1-{extractor,dedup,writer,reader}.ts` |
| L2 scenes | `core/scene/scene-*.ts` |
| L3 persona | `core/persona/`, `core/profile/profile-sync.ts` |
| Recall | `core/hooks/auto-recall.ts`, `core/tools/` |

Orchestration: `src/utils/pipeline-factory.ts` wires it; `pipeline-manager.ts` (in-process
timers, standalone) and `stateful-pipeline-manager.ts` (state via `IStateBackend`, so Core is
stateless and multi-replica) are the two schedulers. Read the header comment of
`pipeline-manager.ts` before touching trigger logic — L1 is a resettable idle debounce, L2 is a
downward-only timer, L3 is a global concurrency-1 mutex.

**Context offload** (`MemoryCore/src/offload/`, `src/offload_server/`, `src/offload-client/`)
has its own unrelated L1/L2/L3: tool-result summarization → Mermaid task graph → context
compaction. Different feature, same vocabulary. Never mix them up.

### MemoryCore internals

- Host-neutral facade `src/core/tdai-core.ts` depends only on `HostAdapter` / `LLMRunner`.
  Host specifics live in `src/adapters/openclaw/` (in-process plugin) and
  `src/adapters/standalone/` (gateway / Hermes sidecar).
- Three orthogonal mode axes that are easy to confuse: plugin `mode: local | client`
  (client delegates everything to a remote gateway via `openclaw-plugin/`); gateway
  `deployMode: standalone | service`; `stateBackend: local | redis`.
- **`src/gateway/v2-router.ts` serves most `/v3/*` routes too** (skill, knowledge,
  chat-memory, memory-prompt). Only `/v3/meta/*` lives elsewhere, in
  `src/metadata/router/v3-meta-router.ts`.
- **`src/core/store/` (vector search: sqlite-vec / Tencent VectorDB) vs `src/core/storage/`
  (blob files: local / COS)** — near-identical names, unrelated jobs.
- `src/gateway/generated/{types,schemas}.ts` are Kubb output marked "Do not edit manually".
  Add hand-written schema logic to `src/gateway/v2-schemas.ts` instead. Regeneration is
  impossible here — `kubb.config.ts` points at `./docs/team-api-仅memory.yaml` and
  `MemoryCore/docs/` was stripped from this branch. `output.clean: true` would wipe the dir.
- MongoDB is **metadata only**, never a memory backend. `TDAI_METADATA_MONGO_URI` and
  `TDAI_METADATA_SQLITE_BASE_DIR` are mutually exclusive and asserted at startup.
- `src/integrations/` **does not exist** here. COS, Redis state, ClickHouse, and Langfuse are
  all dynamic-imported from it and throw "not available in this build" at runtime.
- `hermes-plugin/` (Python Hermes provider) and `openclaw-plugin/` (client-mode OpenClaw
  plugin, no pipeline/VDB/embedding) are shipped host adapters, distinct from `src/adapters/`.
- The `SKILL*.md` files at the module root are agent skill definitions (install / migration /
  diagnostic-export runbooks), not module documentation.

### MemoryProxy internals

Hono app; routes are registered in `src/server.ts`, **not** `src/routes/` (that holds only
admin handlers). Per-turn stages: `auth → systemUser → sessionInit → injection → rateLimit →
forward → extract → report`. The proxy persists no memory itself; everything goes to MemoryCore.

**Three separate "agent" abstractions with three separate registries** — this is the module's
main trap:

1. `src/agent-adapters/` — `AgentAdapter` interface (`classifyRequest`, `extractUserText`).
   Registry: the `switch` in `agent-adapters/index.ts`.
2. `src/session/<agent>/` — session-init state machine. No shared interface, just a file
   convention (`init.ts` / `form.ts` / `extractor.ts` / `cleaner.ts`) and an `if/else` chain in
   `src/session/index.ts`. Codex has its own machine; **everything else reuses the
   CodeBuddy machine and supplies only a `form.ts`** — that is the cheap path for a new client
   (`src/session/dsh/` is `form.ts` alone). Note `src/session/workbuddy/init.ts` has zero call
   sites; `workbuddyHandler.ts` deliberately passes `agentSource: "codex"`.
3. `src/injection/agents/<agent>/` — `AgentProfile`, describes the system-prompt *shape* so a
   `SemanticSlot` (persona/tools/skills/memory/…) resolves to that agent's tags or headings.
   Registry: the `agentProfiles` Map in `src/injection/index.ts`.

`agentSource` must match `^[a-z0-9-]+$` — it becomes a storage path segment
(`assertAgentSource` in `src/storage/key-utils.ts`).

L1 recall injection is intentionally **dead code** — it was taken offline to protect the
upstream KV cache. L0/L1 are exposed as curl tools instead of injected; only L2/L3 go into the
system prompt.

Adding a `mem:` command means touching four places: `src/mem-command/commands/<name>.ts`,
`KNOWN_COMMANDS` + the `switch` in `mem-command/index.ts`, `MEM_COMMANDS_ARGS` in
`mem-command/parser.ts`, and `getHelpText()` in `commands/help.ts`.

Config: `config.example.yaml` (43K, fully commented — the best doc in the module). Precedence
CLI > YAML > defaults. **A missing config file is not an error** — it warns and boots with
almost every feature disabled, which is the usual explanation for a proxy that does nothing.

### MemoryPanel internals

Ports-and-adapters. Dependency direction is strictly inward:
`http/ → panel-deps.ts → kernel/ports → domain/`. Concrete adapters are constructed **only** in
`src/panel/panel-deps.ts`; route registrars receive `PanelDeps` and never `new` an adapter.
`src/panel/api/` is not a service layer — it is action allow-list constants.

Stateless means no user DB, not no state: `KnowledgeTaskRegistry` and `IngestProgressStore` are
in-process and lose in-flight work on restart. Auth is header passthrough
(`x-tdai-service-id` + `x-tdai-user-key`), resolved against `config/metadata-instances.json`
— which holds **real gateway bearer tokens**, is gitignored, and must never be printed or
committed.

`docs/api/meta-api.openapi.yaml` is generated *and* committed. Edit
`scripts/generate-meta-openapi.ts` (the per-action prose lives there), never the YAML.

### MemoryKnowledge internals

`src/module.ts` is the composition root — start there. `src/server.ts` calls `initTelemetry()`
**above the other imports**; that ordering is load-bearing. The `/v3` prefix is applied once in
`server.ts` via `app.route(config.apiPrefix, api)`, so route modules define bare paths.

- Wiki ingest (`src/engines/wiki/ingest-v2/`) is deliberately two-phase: `extractSource()` is
  concurrency-safe (throttled by the process-global `globalLlmLimit`), `commitCandidates()` is
  serial.
- CodeGraph (`src/engines/code/`) is a ~255-line bridge over the `@colbymchenry/codegraph`
  package. The two-hop `createRequire` chain in `bridge.ts::resolveToolsPath()` and the
  `unwrapCjs()` helper are both load-bearing — they exist because the platform-specific binary
  is an optional dep of that package and because `tsx` and the built ESM disagree about CJS
  interop. Do not "simplify" them; failures are runtime-only.
- **Schema changes need edits in two files.** Drizzle is configured (`db:generate` /
  `db:migrate`) but unused: `src/db/migrations/` has never existed and nothing imports the
  migrator. The runtime schema comes from a hand-written `migrate()` in `src/db/client.ts`
  (`CREATE TABLE IF NOT EXISTS` + a PRAGMA-checked `addColumnIfMissing`). Editing
  `src/db/schema.ts` alone changes types but not the database. Do not hand-write migration
  files, and confirm with the user before running `db:generate` for the first time.
- `openapi.yaml` is **hand-maintained** (1255 lines) and served at `/openapi.json`. Nothing
  generates it and nothing validates it against the routes — update it by hand when you add or
  change an endpoint. It is *not* the file MemoryCore's kubb reads.
- `start.sh` is machine-specific (hardcoded `/codev/...` Node path, `sed`-patches
  better-sqlite3's `binding.gyp`). It will not run on a normal dev machine.
- URL suffix rules differ per variable: `KNOWLEDGE_PUBLIC_BASE_URL` **must** end in `/v3`;
  Panel's `KNOWLEDGE_SERVICE_URL` **must not**; `TMC_CALLBACK_URL` is the Panel root only.

## CI red lines (MemoryCore)

`scripts/ci/check-skill-queue-isolation.sh` fails the build on any of:

1. Modifying `src/core/state/types.ts`, `src/core/state/local-backend.ts`, or
   `src/services/pipeline-worker.ts` — at all, even a harmless refactor.
2. Touching `src/integrations/redis/**`. Note `src/integrations/redis-skill/**` is explicitly
   allowed — a one-word path difference decides pass/fail.
3. Any non-test file under `src/core/skill/**` importing `fs`, `node:fs`, or `fs/promises`.
   The Skill module must go through `StorageAdapter` (`src/core/storage/adapter.ts`) so it
   works on both local and COS backends.

`SKIP_SKILL_QUEUE_ISOLATION=1` exists but requires reviewer sign-off. Run
`npm run lint:skill-isolation` locally before pushing.

## Conventions

- **Commits**: Conventional Commits + **mandatory DCO sign-off** (`git commit -s`). Scopes:
  `memory-core` / `panel` / `knowledge` / `proxy` / `sdk-ts` / `sdk-py` / `deploy` / `docs`.
  Commits without `Signed-off-by:` will not be merged.
- **No linter or formatter** exists except in `MemoryPanel/web/` (eslint + prettier). Match the
  surrounding file: 2-space indent, double quotes, semicolons, and `.js` extensions on relative
  ESM imports where the module uses NodeNext.
- Comments explain *why*, not *what*. Import order: builtins → third-party → project internals.
- Source comments and design rationale are frequently **Chinese-only**, including load-bearing
  notes. Read them rather than skipping past them. `MemoryPanel/README.md` is Chinese-only.
- **Lockfiles: listed in `.gitignore` but five are tracked anyway** (the ignore rule is inert on
  already-committed files) — `MemoryPanel/{package-lock.json,pnpm-lock.yaml}`,
  `MemoryPanel/web/package-lock.json`, `MemoryProxy/{package-lock.json,pnpm-lock.yaml}`. The two
  Panel ones **used to** resolve every package through the internal `mirrors.tencent.com` mirror
  (`MemoryPanel/package-lock.json`: was 229 of 229 URLs), which 403s outside Tencent's network and
  broke `npm install` in `MemoryPanel/` for any external contributor — fixed 2026-09-01 by
  regenerating both against `registry.npmjs.org` (verified: zero `mirrors.tencent.com` references
  in either file now). If either regresses back to the internal mirror, the fix is the same:
  delete the lockfile and reinstall with `--registry=https://registry.npmjs.org`, or let
  `deploy/build-local.sh` do it automatically. Everything else is unpinned and every Dockerfile
  runs a bare `npm install`, so builds are not reproducible.
- Version drift is real and intentional-by-neglect: zod 3 (Panel) vs 4 (Core, Knowledge);
  vitest 2 / 3 / 4; TypeScript 5.7 (Panel) / 5.8 (Proxy) / 6.0 (Core, Knowledge). **Schemas and
  configs do not port across modules unchanged.** Panel's entire zod surface is one import
  (`src/panel/config/instance-registry.ts`).
- Package managers differ per module: npm for MemoryCore and CI, pnpm for MemoryKnowledge (with
  `--ignore-workspace`) and the Panel backend, npm again for `MemoryPanel/web/`.
- `MemoryProxy`'s package name is `context-proxy`, not `memory-proxy`.

## Known-absent paths — do not go hunting

These are referenced by code comments, READMEs, and npm scripts but were stripped from this
public branch. A 404 here is expected, not a bug you introduced:

`MemoryCore/docs/`, `MemoryCore/src/integrations/`, `MemoryCore/__tests__/`,
`MemoryCore/vitest.oss.config.ts`, `MemoryCore/scripts/{smoke-skill,seed-v2}/`,
`MemoryKnowledge/{docs,src/db/migrations}/`, `MemoryPanel/tests/`,
`MemoryPanel/docs/architecture/`, `MemoryProxy/{docs,gateway,packages}/`.
Consequently many `package.json` test/smoke/e2e scripts are pre-existing failures.

## Legacy naming — leave it alone

The `memory-tdai` data directory, the `TDAI_*` env prefix, the `[memory-tdai]` log tag, and
`sessions.cb_user_id` in MemoryProxy's SQLite schema are all deliberate back-compat. Renaming
them breaks existing installs.

`.serena/` is a cache for the Serena code-navigation tool. Treat it as read-only.

## Imported Claude Cowork project instructions

Agent Memory is a team-scoped memory and knowledge platform for AI agents—not an agent runtime.
