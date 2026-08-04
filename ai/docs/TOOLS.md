---
tags: [ai, index, reference]
---

# AI Tools Reference

Comprehensive reference for all AI tools in this setup. Install scripts live in category subdirectories under `ai/` (e.g., `runtimes/`, `agents/`, `editors/`) and are orchestrated by `setup_ai.sh` one level up. Machine-specific configs live in `ai/profiles/<machine>/<tool>/` in this repo, or in `~/code/isaackehle/homelab/profiles/<machine>/<tool>/` for tools managed by the newer homelab repo (see note below).

> **Rewritten 2026-07-29** to replace a stale pre-LiteLLM version of this doc that
> described an "Ollama Direct, no proxy" architecture. That's no longer accurate —
> see [Current Architecture](#current-architecture) below. This rewrite was
> triggered by an hour of live debugging where OpenCode and Crush were both
> silently pointed at a dead LM Studio backend; see
> [Known Gotchas & Debugging](#known-gotchas--debugging) for what that looked
> like and how to avoid it next time.
>
> **Two repos, one machine.** `~/code/isaackehle/settings/ai/` (this repo) is the
> older tool-install/reference layer. `~/code/isaackehle/homelab/` is the newer,
> actively-maintained repo with per-machine profiles, `docs/DECISIONS.md` (the
> real decision log), and its own `profiles/<machine>/<tool>/` configs that are
> what's actually deployed on `discovery` today. Where the two disagree, homelab
> wins — this doc has been reconciled against homelab's `DECISIONS.md` as of
> DEC-131.

## Contents

- [AI Tools Reference](#ai-tools-reference)
  - [Current Architecture](#current-architecture)
  - [Contents](#contents)
  - [Infrastructure](#infrastructure)
    - [LiteLLM](#litellm)
    - [Ollama](#ollama)
    - [LM Studio (disabled)](#lm-studio-disabled)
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

## Current Architecture

**LiteLLM is the gateway.** Every tool should point at `http://127.0.0.1:4000/v1`
(the LiteLLM proxy), not directly at Ollama or LM Studio. LiteLLM fronts:

```mermaid
flowchart TD
    agents["Agents (OpenCode, Crush, Hermes, Aider, GitLens, etc.)"]
    litellm["LiteLLM Proxy :4000<br/>profiles/discovery/litellm/config.yaml"]
    ollama["Ollama :11434<br/>(this Mac's models)"]
    ds9["ds9's LiteLLM :4000<br/>(gemma-4-12b-qat)"]
    ent["enterprise's LiteLLM :4000<br/>(enterprise-primary)"]
    openrouter["OpenRouter (cloud fallback)"]

    agents -->|http://127.0.0.1:4000/v1, key sk-homelab-local| litellm
    litellm --> ollama
    litellm --> ds9
    litellm --> ent
    agents -->|direct, tool-native provider block| openrouter
```

- **Ollama** is the only local inference engine on `discovery` — LM Studio was
  intentionally shut down (see [LM Studio (disabled)](#lm-studio-disabled)).
- **LiteLLM** doesn't run models itself; it's a thin router in front of engines
  that are already running. Model names it exposes are declared in
  `homelab/profiles/discovery/litellm/config.yaml`'s `model_list` — a tool must
  request exactly one of those names, or LiteLLM returns "Invalid model name."
- **Default local engine is `litellm`**, per
  `homelab/profiles/discovery/engines.sh`'s `DEFAULT_INFERENCE_ENGINE`.
- **Cloud fallback** (OpenRouter) is unaffected by any of this — every tool
  keeps its own native OpenRouter provider block regardless of local engine.

This is a reversal from this doc's previous "Ollama Direct, no LiteLLM" guidance
— that architecture was accurate for a while (see homelab's `MODEL_STRATEGY.md`
for that era) but LiteLLM was reinstated as the unified gateway after a
resource-exhaustion kernel panic traced to running LM Studio and Ollama
concurrently (homelab `DECISIONS.md` DEC-123, DEC-125).

---

## Infrastructure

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
- [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) · [docs](https://docs.litellm.ai) · `homelab/runtimes/litellm.sh`

---

### Ollama

Local LLM manager for Apple Silicon; serves an OpenAI-compatible API on
`:11434`. The only local inference engine LiteLLM fronts on `discovery` today.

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

### LM Studio (disabled)

**Not running. Do not point new configs at it.** LM Studio (`:1234`) was the
primary local engine until it was traced to a real resource-exhaustion kernel
panic (holding a model loaded concurrently with Ollama). It was `pkill`'d and
removed from login items on `discovery` and ds9 (homelab DEC-125). Configs that
still reference `http://127.0.0.1:1234/v1` are stale and will fail with
connection errors — this was the root cause of both OpenCode and Crush
breaking (see [Known Gotchas](#known-gotchas--debugging)).

If you deliberately want LM Studio back for GUI-based model browsing, that's
fine, but re-enable it consciously (and be aware of the concurrency risk with
Ollama) rather than leaving stale tool configs pointed at it by accident.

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

LM Studio's request/token panel went away with LM Studio (DEC-125 — a
kernel panic from two engines holding models concurrently). Before reaching
for anything bigger, it's worth knowing what LiteLLM already gives you for
one small config change, because everything in the Langfuse section below
is a deliberate step *past* this, not a step required to get basic
visibility.

LiteLLM's built-in `/ui` gives request/token/spend logs with a 15-second
live-tail refresh, plus the `/metrics` Prometheus endpoint this proxy
already exposes (`callbacks: ["prometheus"]`, on since DEC-123) for
in-flight visibility — model, tokens, and spend per request, across every
machine hitting the proxy (discovery, ds9, enterprise). Per LiteLLM's own
docs, `/ui` "requires db connected" — without a database it doesn't load at
all, not just "loses history." `master_key` was already set
(`sk-homelab-local`); the database was the one missing piece, tracked as a
deferred TODO since DEC-123. That gap is now closed via a `litellm`
database + user added to the NAS's existing shared `postgresql` stack
(`isaackehle/iac/postgresql/` — see that stack's `DEBUG.md`), not a
dedicated Postgres container — no separate stack needed at all, just one
more database on an instance that was already running. `general_settings.database_url: os.environ/LITELLM_DATABASE_URL`
is set in `profiles/discovery/litellm/config.yaml`. Full reasoning in
DEC-133/DEC-148 (`homelab/docs/DECISIONS.md`).

**Confirmed no built-in alternative:** Ollama itself has no request/token
panel. Its own logs are metadata-only by default (model, endpoint, timing,
source IP); `OLLAMA_DEBUG=1` plus `OLLAMA_DEBUG_LOG_REQUESTS=1` add prompt/
response text to the log file, but it's still plain log lines, not a panel.

This path is **not currently the one being deployed** — DEC-133 recommended
it as the simplest sufficient option, then DEC-134 (below) chose Langfuse
instead once an explicit goal to learn Langfuse/LangChain entered the
picture. The `litellm` database and the `database_url` config line stay in
place as the lighter fallback: if the Langfuse stack ever feels like more
than you want to keep running, dropping `langfuse_otel` from `callbacks`
and pointing `~/Library/LaunchAgents/com.kehle.litellm.plist` at a real
`LITELLM_DATABASE_URL` (`postgresql://litellm:<password>@nas.tail303fda.ts.net:2665/litellm`)
gets you back to "just make it work" with a database that's already there,
instead of five extra containers.

- [docs.litellm.ai/docs/proxy/ui](https://docs.litellm.ai/docs/proxy/ui)
- [docs.litellm.ai/docs/proxy/ui_logs](https://docs.litellm.ai/docs/proxy/ui_logs)

### Langfuse (self-hosted) — what's actually running

**This is the one being set up, per DEC-134** (`homelab/docs/DECISIONS.md`)
— chosen over the LiteLLM-UI baseline above once the goal became explicitly
*learning* Langfuse and LangChain concepts, not just getting a working
panel with the least effort. If "just make the panel work" is ever the only
goal again, see the fallback note at the end of the section above.

**Why Langfuse, what it teaches:** Langfuse is built around a small
vocabulary that shows up across most production LLM tooling, LangChain and
LangGraph included:

- **Trace** — one full request or conversation, top to bottom.
- **Span** — a step inside a trace: a tool call, a retrieval, a sub-chain.
  Nested spans are how a multi-step agent run becomes readable instead of a
  wall of text.
- **Generation** — a span specifically wrapping an LLM call, carrying model,
  token counts, cost, and latency as structured attributes rather than
  something you'd have to grep out of a log line.
- **Session** — groups multiple traces that belong to the same ongoing
  interaction (a multi-turn conversation, a long agent run).
- **Score** — an evaluation or quality judgment attached to a trace or
  generation — human-graded or automated. This is the seed of doing real
  evals later, not just observability.

Watching this fleet's own real traffic land as traces/spans/generations —
discovery's research-tier calls, ds9/enterprise's leaf-tier calls, whatever
opencode/crush/Hermes send through the proxy — is a working example of that
model with zero synthetic data, and the same mental model carries directly
into LangChain (`Runnable`/chain composition maps closely onto
trace/span nesting) or any hand-rolled LLM app later. That transfer value is
the actual justification for the extra infrastructure below, not the live
panel itself — the panel alone would've been cheaper via the baseline
above.

**What "real" self-hosted Langfuse actually requires — confirmed against
current docs, not assumed:** there is no officially-supported lighter
tier for the app itself. Five containers, running on the NAS (`voyager`, a
Synology DS920+, 20GB RAM — confirmed comfortable headroom for this at
single-user request volume):

| Service | What it's for |
|---|---|
| `langfuse` | The UI + API |
| `langfuse-worker` | Async ingestion — processes incoming trace events |
| ClickHouse | Trace/observation storage — the actual analytical database |
| Redis | Queues/caching for the worker |
| MinIO | S3-compatible blob storage for large event/media payloads |

(Upstream's own compose file ships a 6th container, a dedicated Postgres,
for project/user/auth metadata — this deployment reuses the NAS's existing
shared `postgresql` stack instead, one more database on an instance that
was already running rather than a second Postgres just for this.)

That's still real weight for a single-user homelab — the kind of
multi-service sprawl DEC-125 already burned this setup on once. It's taken
on here specifically *because* the goal is learning, which the lighter
LiteLLM-UI path can't teach; if that stops being the goal, the fallback
above is one config change away. `docker-compose.yml` is adapted from
Langfuse's own upstream compose file (kept structurally close to it for
easy `docker compose pull` upgrades) rather than a stripped-down variant —
a trimmed-down setup wouldn't actually be "real Langfuse" to learn on.

**Lives in the NAS's real IaC repo, not this one.** First pass at this
(DEC-134/136) built the stack inside `homelab/iac/`, which turned out to be
the wrong repo — this NAS's actual, established Docker/Portainer
conventions (Tailscale sidecar pattern, `scripts/deploy.sh`, a central
secrets file) live in the separate `isaackehle/iac` repo. Corrected in
DEC-148 (`homelab/docs/DECISIONS.md`); `homelab/iac/langfuse/` is now just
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
   anywhere. Add to the *installed* copy of the plist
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
model — LM Studio isn't running (see above).

| Agent    | Model                        | Purpose                         |
| -------- | ----------------------------- | -------------------------------- |
| code     | `litellm/qwen3-coder-30b-a3b` | Implementation, refactoring      |
| build    | `litellm/qwen3-coder-30b-a3b` | Build/test/CI                    |
| local    | `litellm/codestral:22b`       | Offline/sensitive work           |
| think    | `litellm/hermes-qwen3.5-35b-a3b` | Reasoning, tradeoffs           |
| research | `litellm/hermes-qwen3.5-35b-a3b` | Evidence gathering             |
| write    | `litellm/qwen3.5-27b:q4`      | Docs, summaries, prose           |
| plan     | `litellm/qwen2.5-coder:1.5b`  | Fast planning, routing            |
| summary/title | `litellm/qwen2.5-coder:1.5b` | Commit messages, PR titles   |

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
(repo default template — note the *default* template still points at Ollama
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

- [pi.dev/docs/latest](https://pi.dev/docs/latest) · [github.com/earendil-works/pi](https://github.com/earendil-works/pi) · `homelab/agents/pi.sh`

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

**Currently stale:** `homelab/profiles/discovery/gitlens/settings.jsonc` has
`"gitlens.ai.model": "openaicompatible:qwen/qwen3.6-35b-a3b"` with
`"gitlens.ai.openaicompatible.url": "http://127.0.0.1:1234/v1"` — that's LM
Studio's dead port, the same bug class that broke OpenCode and Crush. This
hasn't been fixed yet as of this doc's rewrite; repoint
`gitlens.ai.openaicompatible.url` to `http://127.0.0.1:4000/v1` and
`gitlens.ai.model` to a real LiteLLM model name before relying on it.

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

- [help.gitkraken.com/gitlens](https://help.gitkraken.com/gitlens/gl-gk-ai/) · `homelab/profiles/discovery/gitlens/settings.jsonc`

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
