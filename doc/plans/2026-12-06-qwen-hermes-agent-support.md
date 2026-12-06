# Qwen Code / Hermes as Paperclip agent runtimes — investigation & changes (2026-12-06)

## Request

Configure the Paperclip orchestrator to run **Qwen Code** (or **Hermes**) as the
agent runtime, and apply the necessary changes.

## Findings

### 1. Hermes is already a built-in adapter — no new code required

The repo ships two Hermes adapter types, fully registered across all three
registries (server `server/src/adapters/registry.ts`, UI
`ui/src/adapters/registry.ts`, CLI `cli/src/adapters/registry.ts`):

- `hermes_local` — spawns the local `hermes chat -q ...` CLI per heartbeat
  (`packages/adapters/hermes/`).
- `hermes_gateway` — calls an already-running Hermes API server over HTTP/SSE
  (`hermes gateway run --replace --accept-hooks`, default port 8642).

Qwen is already recognized by the Hermes adapter:

- `MODEL_PREFIX_PROVIDER_HINTS` in `packages/adapters/hermes/src/shared/constants.ts`
  maps the `qwen` prefix → provider `auto`, so a model like `qwen3-coder-plus`
  resolves without an explicit provider.
- A custom OpenAI-compatible endpoint (e.g. Alibaba DashScope) is supported via
  `~/.hermes/config.yaml` (`model.base_url`, `model.api_mode: chat_completions`,
  `model.api_key`), which `server/detect-model.ts` reads at runtime and defers
  to Hermes' own resolution when the config matches the requested model.

### 2. Qwen Code has no dedicated adapter, but OpenCode covers it

There is no `qwen_local` adapter. The built-in **OpenCode** adapter
(`opencode_local`, `packages/adapters/opencode-local/`) can run any
OpenCode-registered provider, including Qwen through a custom provider:

- `PAPERCLIP_OPENCODE_PROVIDERS` (run/process env) accepts a JSON object in
  OpenCode's `provider` shape (e.g. `npm: "@ai-sdk/openai-compatible"` pointed
  at `https://dashscope.aliyuncs.com/compatible-mode/v1`).
  `server/runtime-config.ts` merges it into an isolated runtime
  `opencode.json`, so nothing is written into the user's project directory.
- `{env:VAR}` placeholders inside the provider definition are expanded
  **server-side**, so the API key never depends on the child process env and is
  redacted from logs.
- The configured `model` (`provider/model`) is automatically registered on the
  provider's `models` map, so gateway-served Qwen models that are missing from
  OpenCode's catalog still resolve.
- The `opencode models` availability probe is best-effort (never fatal);
  `OPENCODE_ALLOW_ALL_MODELS=true` skips the catalog check entirely.
- `OPENCODE_CONFIG_CONTENT` and `PAPERCLIP_OPENCODE_SMALL_MODEL` allow inline
  provider overrides and pinning the auxiliary "small" model to a gateway-served
  model.

A dedicated `qwen_local` adapter was considered and **rejected as unnecessary**:
it would duplicate the OpenCode adapter's execution-target, session, sandbox,
and runtime-config machinery for zero behavioral gain, violating the repo rule
of keeping contracts synchronized across db/shared/server/ui without a benefit.

## Changes applied

1. **`packages/adapters/opencode-local/src/index.ts`** — added a
   "Custom providers (Qwen Code / DashScope recipe)" section to
   `agentConfigurationDoc` (the routing doc consumed by humans and by LLM agents
   configuring other agents): a complete `PAPERCLIP_OPENCODE_PROVIDERS` JSON
   example, `model: "dashscope/qwen3-coder-plus"` usage, and notes on the
   best-effort probe / `OPENCODE_ALLOW_ALL_MODELS`.

2. **`packages/adapters/opencode-local/src/server/runtime-config.test.ts`** —
   new regression test proving the Qwen wiring end-to-end through
   `prepareOpenCodeRuntimeConfig`: custom provider survives attribution,
   `{env:DASHSCOPE_API_KEY}` is expanded to the literal key, and the configured
   `dashscope/qwen3-coder-plus` model is kept on its provider.

3. **`packages/adapters/hermes/src/server/detect-model.test.ts`** — two new
   tests covering the previously untested Qwen paths in `resolveProvider`:
   - `qwen3-coder-plus` → `{ provider: "auto", resolvedFrom: "modelInference" }`
   - an explicit provider (`openrouter`) wins over inference for `qwen3-max`.

## Verification

- `npx vitest run` on the two changed test files: **30/30 tests passed**
  (`opencode-local` runtime-config: 21, `hermes` detect-model: 9).
- `pnpm verify` (incremental) was started but **timed out at the 10-minute tool
  limit** with no output; it has not completed. It should be rerun before
  hand-off (the changes are doc + tests only, so scope is expected to be small).

## How to actually configure it (operational steps)

### Qwen via OpenCode (recommended)

1. Export the provider definition for the server process (or the run env), e.g.:

   ```json
   PAPERCLIP_OPENCODE_PROVIDERS='{"dashscope":{"npm":"@ai-sdk/openai-compatible","name":"DashScope (Qwen)","options":{"baseURL":"https://dashscope.aliyuncs.com/compatible-mode/v1","apiKey":"{env:DASHSCOPE_API_KEY}"},"models":{"qwen3-coder-plus":{"name":"Qwen3 Coder Plus"}}}}'
   DASHSCOPE_API_KEY=<your-key>
   ```

2. Create a Paperclip agent with `adapterType: "opencode_local"` and
   `adapterConfig: { "model": "dashscope/qwen3-coder-plus" }`
   (optionally `OPENCODE_ALLOW_ALL_MODELS=true` to skip the catalog probe, and
   `PAPERCLIP_OPENCODE_SMALL_MODEL=dashscope/qwen3-coder-plus` so auxiliary
   calls stay on the same endpoint).

3. Assign an issue to the agent; runs execute
   `opencode run --format json --model dashscope/qwen3-coder-plus ...`.

### Qwen via Hermes

1. Configure `~/.hermes/config.yaml`:

   ```yaml
   model:
     default: qwen3-coder-plus
     base_url: https://dashscope.aliyuncs.com/compatible-mode/v1
     api_key: <your-key>
     api_mode: chat_completions
   ```

2. Create an agent with `adapterType: "hermes_local"` (or `hermes_gateway`
   against a running `hermes gateway` API server) and `adapterConfig.model`
   set to the Qwen model id. The adapter resolves the provider to `auto` and
   Hermes routes it from its own config.

## Remaining / planned actions

- [ ] Rerun `pnpm verify` to completion before hand-off (it exceeded the local
      tool timeout; changes are doc + tests, so this is expected to be fast on a
      warm cache).
- [ ] Optional (only if a Qwen-native integration is later wanted): a dedicated
      `qwen_local` adapter wrapping the `qwen` CLI would need the full checklist
      in `.agents/skills/create-agent-adapter` — new package, three registries,
      session codec, environment test, UI config fields. Not needed today.
- [ ] No schema/shared/server contract changes were required; db/shared/ui are
      intentionally untouched.
