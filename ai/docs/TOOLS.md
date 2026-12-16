---
tags: [ai, index, reference]
---

# AI Tools Reference

Comprehensive reference for all AI tools in this setup. Install scripts live in category subdirectories under `ai/`
(e.g., `runtimes/`, `agents/`, `editors/`) and are orchestrated by `setup_ai.sh` one level up. Machine-specific configs
live in `ai/profiles/<machine>/<tool>/` in this repo, or in `~/code/isaackehle/homelab/profiles/<machine>/<tool>/` for
tools managed by the newer homelab repo (see note below).

> **This is an install/config-path reference only.** It tells you how to set
> up and where to find the config for each tool — not whether a tool is the
> right choice, or why a given decision was made. For current architecture,
> what's actually deployed, and the reasoning/decision history behind it, go
> to `~/code/isaackehle/homelab/ARCHITECTURE.md` and `docs/DECISIONS.md`. For
> fleet-wide operational rules and known sprawl, go to the `fleet-ops` skill
> in `skills-private/`.
>
> **Two repos, one machine.** `~/code/isaackehle/settings/ai/` (this repo) is
> the older tool-install/reference layer — install steps only. Rationale for
> tool choices that used to live here as standalone docs has been retired or
> moved to `skills-private/fleet-ops/references/` as historical/superseded
> snapshots (several are stale — check the decision log before trusting one).
> `~/code/isaackehle/homelab/` is the newer, actively-maintained repo with
> per-machine profiles, `docs/DECISIONS.md` (the real decision log), and its
> own `profiles/<machine>/<tool>/` configs that are what's actually deployed
> on `discovery` today. Where the two disagree, homelab wins.
>
> See [Known Gotchas & Debugging](#known-gotchas--debugging) below for
> tool-specific troubleshooting notes that are genuinely install/config-level
> (not "which tool should I use" content).

## Contents

- [AI Tools Reference](#ai-tools-reference)
  - [Contents](#contents)
  - [Infrastructure](#infrastructure)
    - [LiteLLM](#litellm)
    - [Ollama](#ollama)
    - [LM Studio (active via LiteLLM)](#lm-studio-active-via-litellm)
    - [oMLX](#omlx)
    - [Stats — Memory \& Swap Monitoring](#stats--memory--swap-monitoring)
    - [Periodic Script Monitoring (`ollama ps`, custom checks)](#periodic-script-monitoring-ollama-ps-custom-checks)
    - [LiteLLM Admin UI — the free baseline](#litellm-admin-ui--the-free-baseline)
    - [Langfuse (self-hosted) — what's actually running](#langfuse-self-hosted--whats-actually-running)
  - [Terminal Coding Agents](#terminal-coding-agents)
    - [Claude Code](#claude-code)
    - [OpenCode](#opencode)
    - [Crush](#crush)
    - [Hermes](#hermes)
    - [Pi](#pi)
    - [Aider](#aider)
    - [Gemini CLI](#gemini-cli)
    - [Grok CLI](#grok-cli)
    - [Open Interpreter](#open-interpreter)
    - [OpenHands](#openhands)
    - [OpenShell](#openshell)
    - [Codex](#codex)
  - [VS Code Extensions](#vs-code-extensions)
    - [VS Code](#vs-code)
    - [GitLens](#gitlens)
    - [Kilo Code](#kilo-code)
    - [Zoo Code](#zoo-code)
    - [Cline](#cline)
    - [Continue](#continue)
    - [GitHub Copilot](#github-copilot)
    - [Cursor](#cursor)
    - [Devin Desktop](#devin-desktop)
  - [Self-Hosted Assistants](#self-hosted-assistants)
    - [AnythingLLM](#anythingllm)
    - [Tabby](#tabby)
    - [GitHub MCP Server](#github-mcp-server)
  - [APIs \& Services](#apis--services)
    - [OpenRouter](#openrouter)
    - [Groq](#groq)
    - [Perplexity](#perplexity)
    - [Hugging Face](#hugging-face)
  - [Image Generation](#image-generation)
    - [Automatic1111](#automatic1111)
    - [Draw Things](#draw-things)
  - [Frameworks \& Libraries](#frameworks--libraries)
    - [LangChain](#langchain)
    - [LlamaIndex](#llamaindex)
    - [PyTorch](#pytorch)
  - [Known Gotchas \& Debugging](#known-gotchas--debugging)

---

## Infrastructure

> Current architecture (what's actually running, and why) lives in
> `homelab/ARCHITECTURE.md` and `homelab/docs/DECISIONS.md` — not here. The
> per-tool sections below are install/config-path reference only.

### LiteLLM

Thin FastAPI proxy giving every tool one consistent OpenAI-compatible endpoint
in front of Ollama (local) plus ds9's and enterprise's own LiteLLM instances
(remote, over Tailscale).

```shell
# Already installed + running as a launchd service — see runtimes/litellm.sh
launchctl list | grep com.kehle.litellm
curl -s http://127.0.0.1:4000/v1/models -H "Authorization: Bearer sk-homelab-local"
```

- **Config:** `homelab/profiles/discovery/litellm/config.yaml` — `model_list`
  entries use the `ollama_chat/<model>` prefix (not `ollama/`, see
  [Known Gotchas](#known-gotchas--debugging)), each with its own `api_base`.
- **Service:** `~/Library/LaunchAgents/com.kehle.litellm.plist`, label
  `com.kehle.litellm`, port 4000.
- **Master key:** `sk-homelab-local` (in `general_settings.master_key`).
- **Health check:** `curl http://127.0.0.1:4000/health/liveliness` → `"I'm alive!"`.
- [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) · [docs](https://docs.litellm.ai) ·
  `homelab/runtimes/litellm.sh`

---

### Ollama

Local LLM manager for Apple Silicon; serves an OpenAI-compatible API on
`:11434`. One of the local inference engines LiteLLM fronts on `discovery`
(current role split is in `homelab/ARCHITECTURE.md`).

```shell
# Installed as a standalone tarball, not via Homebrew (Homebrew's bottle omits
# llama-server — see homelab DEC-001)
ollama list   # list installed models
```

**Model registration** — GGUFs are built with `ollama create` from HF sources
(`FROM hf.co/<repo>:<filename>`), never from a bare local GGUF path (that drops
the embedded chat template and tool-calling support). All chat model entries in
LiteLLM's config use the `ollama_chat/` prefix, which passes straight through
to Ollama's native `/api/chat` — not `ollama/`, which does its own prompt
templating and has caused real tool-calling failures (DEC-126).

- [ollama.com](https://ollama.com) · [docs](https://ollama.com/docs) · `homelab/runtimes/ollama.sh`

---

### LM Studio (active via LiteLLM)

LM Studio is an active local inference backend on discovery, but it is not a
tool-facing provider. Tools must use LiteLLM at `http://127.0.0.1:4000/v1`;
LiteLLM may route selected local tiers to LM Studio's backend at `:1234`.
Do not point OpenCode, Crush, GitLens, Hermes, or other tools directly at
`http://127.0.0.1:1234/v1`.

LM Studio and llama-swap remain mutually exclusive inference engines on
discovery; use the tested engine-switch script before intentionally changing
the active engine. Watch memory pressure when loading large-context models.
See the current coexistence plan at
`~/sync/plans/homelab-mesh/fleet-management/llama-swap-lmstudio-coexistence-plan.md`.

---

### oMLX

MLX-native LLM inference server with continuous batching and tiered KV
caching for Apple Silicon. Not currently wired into LiteLLM or any tool config
— installed but no model catalog populated (`LOCAL_MODEL_NAMES_OMLX` is
intentionally empty in `engines.sh` until real models are verified there).

```shell
brew tap jundot/omlx https://github.com/jundot/omlx
brew install omlx
brew services start omlx
# API at http://localhost:8000/v1 (OpenAI-compatible)
```

- [omlx.ai](https://omlx.ai) · [github.com/jundot/omlx](https://github.com/jundot/omlx) · `ai/runtimes/omlx.sh`

---

### Stats — Memory & Swap Monitoring

Free, open-source macOS menu-bar system monitor. Not an inference tool
itself, but essential for running multiple local models/engines
concurrently — this exact machine has already had a real resource-exhaustion
kernel panic from two engines holding models loaded at once with no
coordination (homelab `DECISIONS.md` DEC-123/125). Watch this live during any
model comparison work (see the consolidation plan's Model Comparison
Protocol) and during any `--engine` switch or concurrency test.

```shell
brew install --cask stats
```

**Widgets to enable** (right-click the menu-bar icon → the relevant module →
check the boxes):

- **Memory module → "Usage"** — RAM used/free at a glance, always-visible
  menu-bar readout.
- **Memory module → "Swap"** — swap used, in the same module (Stats groups
  swap under Memory, not a separate top-level sensor) — this is the number
  that matters most for catching a machine about to thrash before it does.
- **Memory module → pressure coloring** — Stats mirrors macOS's own
  green/yellow/red memory-pressure semantics; yellow is the early warning to
  act on, not red.

**Zero-install alternative:** Activity Monitor (built into macOS) → Memory
tab has the same "Memory Pressure" graph (green/yellow/red) and a live
"Swap Used" figure at the bottom, no extra app needed — use this for a quick
one-off check, use Stats for an always-visible menu-bar readout during a
longer comparison/concurrency session.

- [github.com/exelban/stats](https://github.com/exelban/stats)

### Periodic Script Monitoring (`ollama ps`, custom checks)

Stats has no custom-script widget support (checked its GitHub — not a
feature). For running `ollama ps` (or any other check) on an interval, pick
based on whether you want it visible in the menu bar or just logged in the
background.

**Menu bar, live-updating — SwiftBar** (successor to the abandoned BitBar/
xbar; also runs existing xbar plugins):

```shell
brew install swiftbar
```

Point it at a plugins folder, then drop in a script whose filename encodes
the refresh interval, e.g. `ollama-ps.10s.sh`:

```shell
#!/bin/bash
echo "🦙 $(ollama ps | tail -n +2 | wc -l | tr -d ' ')"
echo "---"
ollama ps
```

`chmod +x` it — SwiftBar re-runs it on the interval in the filename and
shows stdout in the menu bar, dropdown included. Works with any language/
script that produces stdout, not just `ollama ps`.

**Background logging, no UI — launchd** (same pattern as `com.kehle.litellm`
— see `homelab/ARCHITECTURE.md`, or `runtimes/litellm.sh` for the reference
plist — but with `StartInterval` instead of `RunAtLoad`):

```xml
<!-- ~/Library/LaunchAgents/com.kehle.ollama-ps-log.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.kehle.ollama-ps-log</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>-c</string>
    <string>echo "$(date '+%F %T') $(ollama ps)" &gt;&gt; ~/Library/Logs/ollama-ps.log</string>
  </array>
  <key>StartInterval</key><integer>60</integer>
</dict>
</plist>
```

Load with the usual pattern: `launchctl bootout gui/$(id -u)/com.kehle.ollama-ps-log`
(ignore error if not yet loaded), then
`launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.kehle.ollama-ps-log.plist`
and `launchctl enable gui/$(id -u)/com.kehle.ollama-ps-log`. No visible
widget, but useful for capturing resident-model memory history over a long
run — e.g. the consolidation plan's Model Comparison Protocol Phase 3, which
already flags watching memory during concurrency tests.

**Quick one-off, terminal only — no setup:**

```shell
watch -n 5 ollama ps
```

Only runs while that terminal window stays open — fine for a single spot-
check, not for unattended logging.

- [github.com/swiftbar/SwiftBar](https://github.com/swiftbar/SwiftBar)

### LiteLLM Admin UI — the free baseline

LiteLLM's built-in `/ui` gives request/token/spend logs with a 15-second
live-tail refresh, plus the `/metrics` Prometheus endpoint this proxy
already exposes (`callbacks: ["prometheus"]`) — model, tokens, and spend
per request, across every machine hitting the proxy (discovery, ds9,
enterprise).

**Setup:** `/ui` requires a database connected (per LiteLLM's own docs, it
won't load at all without one, not just "loses history"). `master_key` is
already set (`sk-homelab-local`). Database: a `litellm` database + user on
the NAS's existing shared `postgresql` stack (`isaackehle/iac/postgresql/`
— see that stack's `DEBUG.md`), not a dedicated Postgres container.
`general_settings.database_url: os.environ/LITELLM_DATABASE_URL` is set in
`profiles/discovery/litellm/config.yaml`.

Ollama itself has no request/token panel of its own — `OLLAMA_DEBUG=1`
plus `OLLAMA_DEBUG_LOG_REQUESTS=1` add prompt/response text to its log
file, but it's plain log lines, not a panel.

**Not currently the one deployed** — Langfuse (below) is running instead;
see `homelab/docs/DECISIONS.md` DEC-133/134/148 for why. Fallback path if
that ever changes: drop `langfuse_otel` from `callbacks` and point
`~/Library/LaunchAgents/com.kehle.litellm.plist` at a real
`LITELLM_DATABASE_URL` (`postgresql://litellm:<password>@nas.tail303fda.ts.net:2665/litellm`)
— this database and config line already exist for exactly that.

- [docs.litellm.ai/docs/proxy/ui](https://docs.litellm.ai/docs/proxy/ui)
- [docs.litellm.ai/docs/proxy/ui_logs](https://docs.litellm.ai/docs/proxy/ui_logs)

### Langfuse (self-hosted) — what's actually running

Self-hosted LLM observability, in front of LiteLLM via the OTel-v2 callback.
Decision to run this instead of the lighter LiteLLM-UI baseline above, and
why, is in `homelab/docs/DECISIONS.md` DEC-134/136/148 — not restated here.

**Vocabulary reference** (used throughout the UI and its docs):

- **Trace** — one full request or conversation, top to bottom.
- **Span** — a step inside a trace: a tool call, a retrieval, a sub-chain.
- **Generation** — a span specifically wrapping an LLM call, carrying model,
  token counts, cost, and latency as structured attributes.
- **Session** — groups multiple traces that belong to the same ongoing
  interaction (a multi-turn conversation, a long agent run).
- **Score** — an evaluation or quality judgment attached to a trace or
  generation — human-graded or automated.

**What self-hosting actually requires:** there is no officially-supported
lighter tier for the app itself. Five containers, running on the NAS (`nas`,
a Synology DS920+, 20GB RAM):

| Service           | What it's for                                              |
| ----------------- | ---------------------------------------------------------- |
| `langfuse`        | The UI + API                                               |
| `langfuse-worker` | Async ingestion — processes incoming trace events          |
| ClickHouse        | Trace/observation storage — the actual analytical database |
| Redis             | Queues/caching for the worker                              |
| MinIO             | S3-compatible blob storage for large event/media payloads  |

(Upstream's own compose file ships a 6th container, a dedicated Postgres,
for project/user/auth metadata — this deployment reuses the NAS's existing
shared `postgresql` stack instead, one more database on an instance that
was already running rather than a second Postgres just for this.)

`docker-compose.yml` is adapted from Langfuse's own upstream compose file
(kept structurally close to it for easy `docker compose pull` upgrades).

**Lives in `isaackehle/iac/langfuse/`, not this repo or `homelab/iac/`** —
that NAS's established Docker/Portainer conventions (Tailscale sidecar
pattern, `scripts/deploy.sh`, a central secrets file) live in the separate
`isaackehle/iac` repo (see DEC-148 for why). `homelab/iac/langfuse/` is just
a stub pointing here. Everything below refers to `isaackehle/iac/langfuse/`.

**Already done (repo changes):**

- `iac/langfuse/docker-compose.yml` — the 5-container stack above, built
  as a proper Tailscale-sidecar ("Pattern B") stack matching this repo's
  own convention: `langfuse` borrows the `langfuse-ts` sidecar's network
  namespace, the other four join a dedicated `langfuse-net` bridge network
  that the sidecar also joins (so `langfuse` can still reach them by
  name). No working defaults for any secret — it fails to start rather
  than silently running with a placeholder password.
- `iac/langfuse/.env.example`, `serve.json.tmpl`, `DEBUG.md` — every
  required variable with generation instructions, the HTTPS proxy config,
  and a troubleshooting reference, matching every other stack in that repo.
- `iac/postgresql/DEBUG.md` — documents the `litellm` and `langfuse`
  databases added to that shared instance, and the SQL to add more later.
- `iac/scripts/lib.sh`, `iac/iac-secrets.env.example`, `iac/README.md` —
  `langfuse` registered in the deploy tooling, the stack table, the
  Pattern B list, and the Non-HTTP-ports table (MinIO's `9090`).
- `homelab/profiles/discovery/litellm/config.yaml` —
  `litellm_settings.callbacks` now `["prometheus", "langfuse_otel"]`
  (LiteLLM's OTel-v2 preset for Langfuse — the currently-recommended
  integration path for Langfuse v3+, per LiteLLM's own docs, over the
  older non-OTel `"langfuse"` callback), pointed at the real
  `langfuse.tail303fda.ts.net` hostname.
- `homelab/docs/DECISIONS.md` — DEC-134 (why Langfuse), DEC-136 (why the
  NAS), DEC-148 (the repo/reuse correction), DEC-133 marked
  superseded/amended rather than deleted.

**Still manual (needs hands directly on the NAS over SSH, and on
discovery's `~/Library/LaunchAgents`, neither reachable from this session):**

1. **Create the `litellm` and `langfuse` databases** on the existing
   `postgresql` stack (one-time, see `iac/postgresql/DEBUG.md` for the
   exact SQL) — both new stacks below expect these to already exist.

2. **Deploy the stack.** From a machine with SSH access to the NAS:

   ```shell
   cd ~/code/isaackehle/iac
   scripts/deploy.sh all langfuse <ssh-host>
   ```

   (`<ssh-host>` is whatever `ssh`/`scp` accepts for the NAS — see that
   repo's `README.md`.) Manual Portainer paste still works too if you'd
   rather not use the script.

3. **Log into Langfuse** at `https://langfuse.tail303fda.ts.net` — the
   headless-init variables in `.env.example` (`LANGFUSE_INIT_*`) pre-create
   one org, project, and user, and fix the API key pair to known values
   instead of something you'd otherwise copy out of the UI after first
   signup.

4. **Give LiteLLM the Langfuse credentials**, without committing them
   anywhere. Add to the _installed_ copy of the plist
   (`~/Library/LaunchAgents/com.kehle.litellm.plist` — not the repo-tracked
   source, same pattern as this file's existing `/Users/isaac`-path
   caveat):

   ```xml
   <key>EnvironmentVariables</key>
   <dict>
       <key>LITELLM_OTEL_V2</key>
       <string>true</string>
       <key>LANGFUSE_PUBLIC_KEY</key>
       <string>pk-lf-... (from LANGFUSE_INIT_PROJECT_PUBLIC_KEY)</string>
       <key>LANGFUSE_SECRET_KEY</key>
       <string>sk-lf-... (from LANGFUSE_INIT_PROJECT_SECRET_KEY)</string>
       <key>LANGFUSE_HOST</key>
       <string>https://langfuse.tail303fda.ts.net</string>
       <key>LITELLM_DATABASE_URL</key>
       <string>postgresql://litellm:REAL_PASSWORD@nas.tail303fda.ts.net:2665/litellm</string>
   </dict>
   ```

5. **Restart the service** — LiteLLM doesn't hot-reload `config.yaml`, and
   launchd won't reread `EnvironmentVariables` without a restart either:

   ```shell
   launchctl bootout   gui/$(id -u)/com.kehle.litellm 2>/dev/null || true
   launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.kehle.litellm.plist
   launchctl enable    gui/$(id -u)/com.kehle.litellm
   ```

   Note: DEC-147 already fixed a real bug on discovery where the LiteLLM
   proxy's `uv tool` environment was missing `prisma`/`prometheus_client`/
   `langfuse` — without that fix this config would parse but silently not
   work. That fix is already in place; this step is what actually turns it
   on.

6. **Send a request through the proxy** (any tool — opencode, crush,
   Hermes, a raw `curl` to `:4000/chat/completions`) and watch it land in
   Langfuse's Traces view within a few seconds — that's the live "what's
   going through right now" panel, with the actual trace/span/generation
   structure to click into, not just a flat log line.

- [langfuse.com/self-hosting/deployment/docker-compose](https://langfuse.com/self-hosting/deployment/docker-compose)
- [docs.litellm.ai/docs/observability/opentelemetry_v2](https://docs.litellm.ai/docs/observability/opentelemetry_v2)
- [docs.litellm.ai/docs/observability/langfuse_integration](https://docs.litellm.ai/docs/observability/langfuse_integration)

---

## Terminal Coding Agents

### Claude Code

Anthropic's agentic coding CLI.

```shell
curl -fsSL https://claude.ai/install.sh | bash   # npm/brew installs deprecated
```

Config: `homelab/profiles/discovery/claude/settings.json` →
`~/.claude/settings.json`. Per homelab DEC-054, points at Ollama directly
(`ANTHROPIC_BASE_URL=http://localhost:11434`, no `/v1` suffix — Claude Code
appends `/v1/messages` itself, so adding `/v1` here double-prefixes and
breaks requests), not through LiteLLM.

- [docs.claude.com](https://docs.claude.com/en/docs/claude-code) · `homelab/agents/claude.sh`

---

### OpenCode

Terminal TUI coding agent, multi-provider, LSP + MCP support.

```shell
curl -fsSL https://opencode.ai/install | bash
```

Config: `homelab/profiles/discovery/opencode/opencode.jsonc` →
`~/.config/opencode/opencode.jsonc`. **Must use the `litellm` provider block**
(`baseURL: http://localhost:4000/v1`, `apiKey: sk-homelab-local`), with every
agent's `model` field prefixed `litellm/<model-name>` matching a real
`model_name` in `litellm/config.yaml`. The `lmstudio`/`lmstudio-ds9` provider
blocks are kept in the file for reference but should not be any agent's active
model. LM Studio is an inference backend behind LiteLLM, not a direct tool
provider (see above).

| Agent         | Model                            | Purpose                     |
| ------------- | -------------------------------- | --------------------------- |
| code          | `litellm/qwen3-coder-30b-a3b`    | Implementation, refactoring |
| build         | `litellm/qwen3-coder-30b-a3b`    | Build/test/CI               |
| local         | `litellm/codestral:22b`          | Offline/sensitive work      |
| think         | `litellm/hermes-qwen3.5-35b-a3b` | Reasoning, tradeoffs        |
| research      | `litellm/hermes-qwen3.5-35b-a3b` | Evidence gathering          |
| write         | `litellm/qwen3.5-27b:q4`         | Docs, summaries, prose      |
| plan          | `litellm/qwen2.5-coder:1.5b`     | Fast planning, routing      |
| summary/title | `litellm/qwen2.5-coder:1.5b`     | Commit messages, PR titles  |

Opencode can also load a **per-project override** at `.opencode/opencode.json`
in whatever directory you launch it from — this silently supersedes the global
`~/.config/opencode/opencode.jsonc` (homelab DEC-049). If a model error doesn't
match what's in the global config, check for one of these before assuming the
global file is wrong.

- [opencode.ai](https://opencode.ai) · `homelab/agents/opencode.sh`

---

### Crush

Terminal TUI coding assistant by Charm.

```shell
brew install charmbracelet/tap/crush
```

Config: `homelab/profiles/discovery/crush/crush.json` →
`~/.config/crush/crush.json`. Uses its own `providers` block (separate schema
from OpenCode's — not shared, easy for the two to drift independently). Must
have a `litellm` provider (`base_url: http://127.0.0.1:4000/v1`,
`api_key: sk-homelab-local`) with every role in `models` (`fast`, `large`,
`reasoning`, `testing`, `writing`) set to `"provider": "litellm"` and a real
LiteLLM model name. The `lmstudio` and `ollama` provider blocks are kept for
reference with `"disable": true` — not routing anything currently.

```shell
crush
```

- [github.com/charmbracelet/crush](https://github.com/charmbracelet/crush) · `homelab/agents/crush.sh`

---

### Hermes

Nous Research's self-improving agentic CLI — the one tool on this machine
that was correctly migrated to LiteLLM early and didn't break.

```shell
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
hermes setup
```

Config: `~/.hermes/config.yaml` (live) / `homelab/profiles/discovery/hermes/config.yaml`
(repo default template — note the _default_ template still points at Ollama
directly on `:11434`, not LiteLLM; the live discovery config was hand-migrated
to `provider: litellm`, `base_url: http://127.0.0.1:4000/v1`, and that
divergence from the template is intentional, not drift).

```shell
hermes                # interactive
hermes model           # choose provider/model
hermes gateway         # start messaging gateway
```

- [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/) · `homelab/agents/hermes.sh`

---

### Pi

Interactive coding agent CLI from earendil-works.

```shell
npm install -g @earendil-works/pi-coding-agent
```

**Cloud-only — cannot be pointed at LiteLLM/Ollama.** Confirmed via `pi --help`
and its env-var auth (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`,
`GROQ_API_KEY`, `OPENROUTER_API_KEY`, `XAI_API_KEY`, `MISTRAL_API_KEY`): no
custom base-URL / OpenAI-compatible-local-endpoint option exists anywhere in
Pi's config surface. Don't add a local-model config block for it without
re-verifying against Pi's own docs first — this was already checked once and
came up empty.

```shell
pi                          # interactive, defaults to OpenRouter/kimi-k2.6
pi --provider anthropic      # use Claude
pi --provider groq           # use Groq
```

- [pi.dev/docs/latest](https://pi.dev/docs/latest) ·
  [github.com/earendil-works/pi](https://github.com/earendil-works/pi) · `homelab/agents/pi.sh`

---

### Aider

AI pair programmer, git-native.

```shell
brew install aider
```

Config: `homelab/profiles/discovery/aider/aider.conf.yml` → `~/.aider.conf.yml`.
Uses LiteLLM's `openai/` provider prefix for local models (bare model ids fail
with "LLM Provider NOT provided" — homelab DEC-122), pointed at `:4000`.

- [aider.chat](https://aider.chat) · `homelab/agents/aider.sh`

---

### Gemini CLI

Google's open-source terminal agent.

```shell
npm install -g @google/gemini-cli
```

Config: `homelab/profiles/discovery/gemini/settings.json` → `~/.gemini/settings.json`.

- [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) · `homelab/agents/gemini.sh`

---

### Grok CLI

Terminal AI tool by Superagent AI, not to be confused with Groq.

```shell
npm install -g @vibe-kit/grok-cli
```

Config: `homelab/profiles/discovery/grok/grok.toml` (migrated off `grok.json`
— the real grok-cli reads a TOML `[model.*]` schema, not the JSON "provider"
shape this repo used to generate, homelab DEC-120). No `/v1` suffix on the
Ollama/LiteLLM base URL, unlike Gemini.

- [github.com/superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli) · `homelab/agents/grok.sh`

---

### Open Interpreter

```shell
uv tool install open-interpreter
interpreter --api_base http://127.0.0.1:4000/v1 --api_key sk-homelab-local --model qwen3-coder-30b-a3b
```

- [openinterpreter.com](https://openinterpreter.com) · `homelab/agents/open-interpreter.sh`

---

### OpenHands

Docker-based autonomous dev agent.

```shell
bash homelab/agents/open-hands.sh setup
bash homelab/agents/open-hands.sh start   # web UI on :3000
```

Local model config in web UI Settings: Provider `OpenAI`, Base URL
`http://host.docker.internal:4000/v1`, API Key `sk-homelab-local`.

- [docs.openhands.dev](https://docs.openhands.dev) · `homelab/agents/open-hands.sh`

---

### OpenShell

NVIDIA's sandboxed runtime wrapping Claude Code/OpenCode/Codex in an isolated
container.

```shell
uv tool install -U openshell
openshell sandbox create -- opencode
```

- [github.com/NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell) · `homelab/agents/openshell.sh`

---

### Codex

OpenAI's CLI coding agent (`codex-1`, o3 family). Requires `OPENAI_API_KEY` —
cloud-only, no local routing.

```shell
npm install -g @openai/codex
```

- [github.com/openai/codex](https://github.com/openai/codex) · `homelab/agents/codex.sh`

---

## VS Code Extensions

### VS Code

```shell
brew install --cask visual-studio-code
```

Shared settings file for every extension below:
`~/Library/Application Support/Code/User/settings.json`.

---

### GitLens

Git supercharged, with AI-assisted commit messages, PR descriptions, changelogs,
and code review — all runnable against a local model, no GitKraken account
required.

**Current routing:** GitLens should use LiteLLM, not a direct inference
backend. Merge the following into each active VS Code profile's live
`settings.json` and verify the result manually (the live merge is tracked in
`handoff-queue/11-manual-changes-needed.md`):

```jsonc
"gitlens.ai.enabled": true,
"gitlens.ai.model": "openaicompatible:local-code",
"gitlens.ai.openaicompatible.url": "http://127.0.0.1:4000/v1",
"gitlens.ai.vscode.model": "openaicompatible:local-code"
```

The maintained discovery snippet is
`homelab/profiles/discovery/gitlens/settings.jsonc`; do not point GitLens at
`:10000`, `:1234`, or `:11434` directly.

GitLens supports OpenAI-compatible, Azure, local Ollama, and OpenRouter
providers natively. No `apiKey` is needed for local providers in this file —
if you switch to a cloud provider later, GitLens prompts for and stores that
key itself via VS Code's secret storage, not this file. There's an open
upstream issue (gitkraken/vscode-gitlens#5206) about the openaicompatible
provider not always picking up the available model list correctly — worth
checking if a model swap doesn't take effect after editing the URL.

Custom instructions for commit/PR/changelog generation are set per-command
(`gitlens.ai.generateCommitMessage.customInstructions`, etc.) and all
reference reading `AGENTS.md`/`.AGENTS`/`.github/copilot-instructions.md` for
repo-specific context — carried forward from hand-set values (homelab DEC-109),
not something to overwrite blindly on a regenerate.

- [help.gitkraken.com/gitlens](https://help.gitkraken.com/gitlens/gl-gk-ai/) ·
  `homelab/profiles/discovery/gitlens/settings.jsonc`

---

### Kilo Code

**Extension ID:** `kilocode.kilo-code` (renamed from `kilohealth.kilo-code` —
verify you have the current one installed, not the old identity).

Config: `homelab/.kilo/kilo.jsonc` → `~/.kilo/kilo.jsonc`. Routes through
LiteLLM. Known issue (homelab DEC-130, not yet fixed): `small_model` points at
`LiteLLM/qwen2.5-3b-instruct`, but no `qwen2.5-3b-instruct` entry exists in
`litellm/config.yaml`'s `model_list` — will error if actually invoked.

```shell
code --install-extension kilocode.kilo-code
```

- [kilocode.ai/docs](https://kilocode.ai/docs) · `homelab/editors/kilocode.sh`

---

### Zoo Code

Community-maintained fork of Roo Code, continuing active development after
Roo Code's development team shut it down in spring 2026. Same architecture,
settings schema, and Apache 2.0 license as Roo Code — existing Roo Code
configs carry over with minimal changes. Published to the VS Code Marketplace
as `ZooCodeOrganization.zoo-code` (v3.54.0, May 16 2026).

```shell
code --install-extension ZooCodeOrganization.zoo-code
```

**Not yet integrated into `generate-configs.sh`** — unlike every other tool in
this doc, Zoo Code's config in the live `settings.json` is hand-edited and
unmanaged. As of the last check (see
`~/plans/zoocode-roocode-fork-integration-plan.md`), there are **two separate,
disagreeing config blocks** live at once:

- A namespaced block (`zoo-code.modeApiConfigs.*`)
- An un-namespaced, top-level block (bare `architect`/`ask`/`code`/`debug` keys
  at the settings.json root) — unusual; not yet confirmed whether this is
  dead clutter from an older config format or something Zoo Code (or another
  extension) still actually reads.

Same role (`ask`) has different quantizations set in each block
(`qwen3.5-27b:q4` vs `qwen3.5-27b:q5`) — one is stale. None of the model ids
in either block (`qwen3-coder-next-80b:q4`, `gemma4:31b`, `qwen3.5-27b:q4/q5`,
`deepseek-r1-tools:32b`) have been verified against live Ollama yet. Don't
treat this config as trustworthy until that plan is executed — see the plan
doc for the full remediation steps.

- [zoocode.dev](https://www.zoocode.dev/) · [github.com/Zoo-Code-Org/Zoo-Code](https://github.com/Zoo-Code-Org/Zoo-Code)

---

### Cline

Autonomous coding agent extension. **Extension ID:** `saoudrizwan.claude-dev`.

- API Provider: `OpenAI Compatible` · Base URL: `http://127.0.0.1:4000/v1` ·
  API Key: `sk-homelab-local`

- [cline.bot](https://cline.bot) · `homelab/editors/cline.sh`

---

### Continue

Open-source AI code assistant. **Extension ID:** `Continue.continue`.

Config: `homelab/profiles/discovery/continue/config.yaml` →
`~/.continue/config.yaml`.

- [continue.dev](https://www.continue.dev) · `homelab/editors/continue.sh`

---

### GitHub Copilot

Native Ollama integration in VS Code 1.113+ (Copilot Chat sidebar → gear icon
→ Add Models → Ollama). Not currently repointed at LiteLLM — Copilot's Ollama
integration talks to `:11434` directly, unaffected by the LiteLLM migration.

- [github.com/features/copilot](https://github.com/features/copilot) · `homelab/editors/github-copilot.sh`

---

### Cursor

AI-first editor. Settings (Cmd+Shift+J) → Models → OpenAI Base URL →
`http://127.0.0.1:4000/v1`, API Key `sk-homelab-local`.

- [cursor.com](https://cursor.com) · `homelab/editors/cursor.sh`

---

### Devin Desktop

Formerly Windsurf, rebranded June 2 2026. Settings → AI → Autocomplete →
OpenAI Compatible → `http://127.0.0.1:4000/v1`.

- [devin.ai](https://devin.ai) · `homelab/editors/devin.sh`

---

## Self-Hosted Assistants

### AnythingLLM

Local RAG/chat UI.

```shell
brew install --cask anythingllm
```

Settings → LLM Preference → Ollama → `http://127.0.0.1:11434` (direct to
Ollama, not through LiteLLM — AnythingLLM's Ollama integration doesn't need
the proxy layer).

- [anythingllm.com](https://anythingllm.com) · `homelab/other/anythingllm.sh`

### Tabby

Self-hosted code completion.

```shell
tabby serve --model TabbyML/StarCoder-1B --device metal
```

- [tabby.tabbyml.com](https://tabby.tabbyml.com) · `homelab/other/tabby.sh`

### GitHub MCP Server

Gives agents (Claude Code, Aider, Continue) tools to read repos/files, and
manage issues/PRs via GitHub's APIs. No Homebrew tap or prebuilt macOS
binary exists, so it's built from source with Go:

```shell
git clone https://github.com/github/github-mcp-server.git /tmp/github-mcp-server
cd /tmp/github-mcp-server
go build -o /opt/homebrew/bin/github-mcp-server ./cmd/github-mcp-server
rm -rf /tmp/github-mcp-server
```

Auth via `GITHUB_PERSONAL_ACCESS_TOKEN_AGENT`:

- Claude Code / Aider read it straight from the shell env (`~/.env`) — no extra step.
- Continue only reads secrets from its own `.env` files, never shell env, so it also needs
  `GITHUB_PERSONAL_ACCESS_TOKEN_AGENT` copied into `~/.continue/.env`:
  `echo "GITHUB_PERSONAL_ACCESS_TOKEN_AGENT=$(grep GITHUB_PERSONAL_ACCESS_TOKEN_AGENT ~/.env | cut -d= -f2-)" >> ~/.continue/.env && chmod 600 ~/.continue/.env`

Registered in `settings/ai/config/mcp.json` (fanned out to `~/.mcp.json` and
`~/.aider/mcp.json` by `deploy_mcp_servers`) and in `~/.continue/config.yaml`'s
global `mcpServers` block.

- [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server) ·
  `homelab/other/github-mcp-server.sh`

---

## APIs & Services

### OpenRouter

Cloud fallback used natively (not via LiteLLM) by every tool's own
`openrouter` provider block.

```shell
export OPENROUTER_API_KEY="sk-or-..."
```

- [openrouter.ai](https://openrouter.ai) · `homelab/cloud/openrouter.sh`

### Groq

Fast cloud inference (LPU hardware).

```shell
export GROQ_API_KEY="gsk_..."
```

- [console.groq.com](https://console.groq.com) · `homelab/cloud/groq.sh`

### Perplexity

Web-grounded search API.

```shell
export PERPLEXITY_API_KEY="pplx-..."
```

- [docs.perplexity.ai](https://docs.perplexity.ai) · `homelab/cloud/perplexity.sh`

### Hugging Face

GGUF source for Ollama model registration.

```shell
uv tool install "huggingface_hub[hf_xet,cli]"
hf auth login
```

- [huggingface.co](https://huggingface.co) · `homelab/cloud/huggingface.sh`

---

## Image Generation

### Automatic1111

```shell
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
./webui.sh --api
```

- [github.com/AUTOMATIC1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · `homelab/image/automatic1111.sh`

### Draw Things

Native macOS/iOS on-device image generation. Settings → API Server → Enable →
`http://localhost:7860`.

- [drawthings.ai](https://drawthings.ai) · `homelab/image/draw-things.sh`

---

## Frameworks & Libraries

### LangChain

```shell
pip install langchain
```

- [langchain.com](https://www.langchain.com) · `homelab/frameworks/langchain.sh`

### LlamaIndex

```shell
pip install llama-index
```

- [llamaindex.ai](https://www.llamaindex.ai) · `homelab/frameworks/llamaindex.sh`

### PyTorch

```shell
pip install torch torchvision torchaudio
```

- [pytorch.org](https://pytorch.org) · `homelab/frameworks/pytorch.sh`

---

## Known Gotchas & Debugging

Lessons from an actual hour-long debugging session (2026-07-29), kept here so
the next person (human or agent) doesn't repeat it:

1. **"It worked with hermes but not opencode/crush" almost always means one
   tool's config was migrated to LiteLLM and the others weren't.** Check every
   tool's config file individually — there's no single shared config; each
   tool (OpenCode, Crush, GitLens, Zoo Code, Hermes, etc.) has its own
   provider block that has to be updated independently, and it's easy for one
   to get missed during a migration.
2. **LiteLLM does not hot-reload `config.yaml`.** Editing the file has no
   effect on the running process until it's restarted:
   `launchctl kickstart -k gui/$(id -u)/com.kehle.litellm` (or bootout +
   bootstrap the plist). If a model that's clearly in `config.yaml` still
   comes back "Invalid model name" from `/v1/chat/completions`, check
   `curl http://127.0.0.1:4000/v1/models` first — if it's missing from that
   live list, the fix is a restart, not another config edit.
3. **OpenCode may load a per-project `.opencode/opencode.json`** that
   silently overrides the global `~/.config/opencode/opencode.jsonc`. A model
   error that doesn't match the global file's contents may mean this exists in
   whatever directory opencode was launched from.
4. **LiteLLM's `ollama/` vs `ollama_chat/` provider prefixes are not
   interchangeable.** `ollama/` does its own manual prompt/tool-call
   templating in LiteLLM and has caused real tool-calling failures; use
   `ollama_chat/` for every chat-completion model (embeddings like
   `nomic-embed-text` are the one exception — they stay on `ollama/`).
5. **A model string that "looks weird" (colon notation, e.g.
   `qwen3.6-27b:opus-sonnet-64k`) is not automatically wrong.** This repo's
   naming convention uses `model:variant-tag` deliberately (context-window
   variants, quant tags). Check it against `litellm/config.yaml`'s
   `model_list` before assuming it's a typo.
6. **"Removed"/"deprecated" entries in this doc's own history have been wrong
   before** — LiteLLM was marked removed at one point and later reinstated
   (homelab DEC-123); don't trust a deprecation note without checking whether
   a newer decision superseded it in `homelab/docs/DECISIONS.md`.
7. **Two files can describe the same tool differently: the homelab repo's
   `profiles/<machine>/<tool>/...` source and the live deployed file in the
   tool's real config location.** A fix applied to one and not the other will
   silently regress the next time configs are regenerated/redeployed. Always
   update both.
