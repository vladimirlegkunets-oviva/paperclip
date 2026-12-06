# Running a Hermes agent on a local model (Ollama)

How to add a new `hermes_local` agent to an existing company on a local
Paperclip instance, with the model served by local Ollama. Verified
end-to-end on 2026-12-06 with Hermes v0.10.0 and `qwen4:latest`.

## Prerequisites

- A local Paperclip instance running (`paperclipai run`; health at
  `http://localhost:3100/api/health`). See `doc/DEVELOPING.md` for dev setup.
- The `hermes` CLI installed and on `PATH` (`hermes --version`).
- Ollama serving the model (`ollama list`; API at `http://127.0.0.1:11434/v1`).
- Board CLI auth (`paperclipai whoami` shows `local-board`).

## 1. Point the Hermes config at the local model

Edit `~/.hermes/config.yaml`. Two places must name the model, because Hermes
overrides the `-m` model with the named custom provider's `default_model`:

```yaml
model:
    api_key: ollama
    base_url: http://127.0.0.1:11434/v1
    default: <model-id>          # e.g. qwen4:latest
    provider: ollama-launch      # name of the custom provider below
providers:
    ollama-launch:
        api: http://127.0.0.1:11434/v1
        default_model: <model-id>   # must match ollama list exactly
        models:
            - <model-id>
        name: Ollama
```

Do **not** set `model.provider` to a name that is also a built-in CLI provider
(e.g. `ollama-cloud`); the bare name is resolved as a user-defined provider.

## 2. Verify routing before creating the agent

From any scratch directory:

```sh
hermes chat -q "Reply with exactly: PONG" -m "<model-id>" -Q --source tool --yolo
```

Expect `PONG` plus a `session_id:` line, exit code 0.

Gotchas this catches:

- Passing `--provider auto` routes the model to OpenRouter (401 without a
  key). Omit `--provider`: Hermes then uses its own config and routes to the
  custom provider. The Paperclip adapter also omits the flag when provider
  resolution yields `auto`, so this matches how real runs behave.
- If you get `model '<x>' not found`, the provider's `default_model` still
  names a model Ollama does not serve.

## 3. Find the target company

```sh
paperclipai company list --json
```

Note the company `id`. If the company has `requireBoardApprovalForNewAgents:
true`, direct creation is rejected (409); use the hire command below — it is
accepted either way.

## 4. Hire the agent

`hermes_local` is not supported by the Paperclip Runner, so pass
`--runner legacy`:

```sh
paperclipai agent hire -C <companyId> --runner legacy --payload-json '{
  "name": "Hermes Qwen Engineer",
  "role": "engineer",
  "title": "Local Inference Engineer",
  "capabilities": "Runs on the local Hermes Agent adapter with <model-id> served by local Ollama.",
  "adapterType": "hermes_local",
  "adapterConfig": {
    "model": "<model-id>",
    "timeoutSec": 1800,
    "persistSession": true
  },
  "runtimeConfig": {}
}' --json
```

Optional `adapterConfig` fields: `maxTurnsPerRun`, `toolsets`, `cwd`,
`hermesCommand`, `extraArgs`, `worktreeMode`, `checkpoints`, `quiet`,
`promptTemplate` (see `packages/adapters/hermes/src/server/config-schema.ts`).
Leave `provider` unset — runtime resolution detects the Hermes config.

## 5. Confirm the agent is ready and enable heartbeats

Hire completes verification on its own; check and enable:

```sh
paperclipai agent get <agentId> --json   # expect status: idle, lifecycleState: ready

paperclipai agent update <agentId> --payload-json '{
  "runtimeConfig": { "heartbeat": { "enabled": true, "maxConcurrentRuns": 20 } }
}'
```

## 6. Smoke test with a real issue

```sh
paperclipai issue create -C <companyId> \
  --title "Smoke test: local model" \
  --description "Reply with one line confirming which model you run on, then mark this issue done." \
  --status todo --assignee-agent-id <agentId> --standalone --json

paperclipai run list -C <companyId> --json    # the assignment triggers a run
paperclipai run log <runId> | grep "Starting Hermes Agent"
# expect: [hermes] Starting Hermes Agent (model=<model-id>, provider=auto [modelInference], ...)
```

Success criteria: run status `succeeded`, issue status `done`, and a run log
line showing `model=<model-id>` with `provider=auto`.

Notes:

- Local 30B+ models are slow; a smoke run took ~6 minutes. The default
  `timeoutSec` of 1800 leaves ample headroom.
- Assigning an issue auto-triggers an `assignment` run;
  `paperclipai agent heartbeat:invoke <agentId>` forces an on-demand run if
  you want one explicitly.
