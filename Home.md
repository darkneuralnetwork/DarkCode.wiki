<div align="center">

# 📖 The DarkCode Wiki

**Everything you need to install, run, understand, and extend DarkCode.**

*A local-first, autonomous AI agent platform for software engineering.*

</div>

---

## 🗂️ Table of Contents

1. [What's New in v2.0](#-whats-new-in-v20)
2. [Introduction & Philosophy](#-introduction--philosophy)
3. [Installation](#-installation)
4. [First Run & Setup](#-first-run--setup)
5. [Core Concepts](#-core-concepts)
   - [The Orchestration Kernel](#the-orchestration-kernel)
   - [The Cognition Cascade](#the-cognition-cascade)
   - [Model Router & Routing Modes](#model-router--routing-modes)
   - [Memory & the Knowledge Graph](#memory--the-knowledge-graph)
   - [Agents & the ReAct Loop](#agents--the-react-loop)
   - [The Tool Runtime](#the-tool-runtime)
6. [Usage Guide](#-usage-guide)
   - [Chat, Build & Loop modes](#chat-build--loop-modes)
   - [Working with Projects](#working-with-projects)
   - [Teaching DarkCode (Ingestion)](#teaching-darkcode-ingestion)
   - [Running fully offline (Local LLM)](#running-fully-offline-local-llm)
7. [🧩 CLI Command Reference](#-cli-command-reference)
8. [⚙️ Configuration Reference](#%EF%B8%8F-configuration-reference)
9. [✅ Verification & Policy](#-verification--policy)
   - [Proof-gated editing](#proof-gated-editing)
   - [Self-healing](#self-healing)
   - [The health daemon](#the-health-daemon)
   - [Policy as code](#policy-as-code)
10. [🔒 Security Model](#-security-model)
11. [Editors & Integrations](#-editors--integrations)
12. [Cost Minimization](#-cost-minimization)
13. [HTTP API Reference](#-http-api-reference)
14. [Building & Releasing](#-building--releasing)
15. [Troubleshooting & FAQ](#-troubleshooting--faq)
16. [Project Layout & Contributing](#-project-layout--contributing)

---

## 🌟 Introduction & Philosophy

Most AI coding tools are a thin wrapper: your prompt goes straight to a cloud model, you pay for every token, and the tool forgets everything the moment the session ends.

DarkCode inverts that. It is a **single Go binary** that runs on your machine and is built around three convictions:

- **Local-first.** An embedded `llama.cpp` engine can run the whole thing offline. The cloud is an option, not a requirement.
- **Answer locally before paying.** A *cognition cascade* tries deterministic tools, a cache, a knowledge graph, and memory — in that order — before any model is invoked.
- **Get smarter over time.** Every interaction feeds a durable, system-wide memory and knowledge graph, so recurring questions get cheaper and more accurate.

The pay-off compounds:

```mermaid
flowchart LR
    A[More usage] --> B[Deeper knowledge]
    B --> C[Better retrieval]
    C --> D[Fewer API calls]
    D --> E[Lower cost]
    E --> A
```

---

## 🚀 What's New in v2.0

v2.0.0 is the biggest release in the project's history — a full history reconnection with the public repo, a real CI/security gauntlet run against every line of code, and three concrete capability upgrades:

- **Live token streaming, everywhere.** Both the CLI and the GUI now render model output as it's generated, token by token, instead of waiting on the full response — the same feel as the other major coding agents, not a spinner followed by a wall of text.
- **A restructured 6-surface GUI.** Studio (chat), Blueprint (run graph + project plan), Telemetry (live activity, metrics, history, audit), Knowledge (memory + tools), Projects, and Config — each surface now owns exactly one concern instead of the same fact (which model, what it cost) being independently re-rendered in six different places.
- **Per-model context budgeting done right.** The token budget that decides what actually reaches the model is now computed per call against the *real* routed model's context window, not a stale constant sized for whatever model happened to be default at startup — so a 32K local model and a 200K cloud model each get history, recall, and project-plan content fitted to their own real budget.
- **Auto-rollback on failed verification.** When an agent's own change fails its acceptance check after the repair budget is exhausted, DarkCode now reverts the working tree to the last known-good checkpoint automatically — the same thing you'd do by hand with `git checkout`, done for you, and announced as an event rather than left as a silent dirty tree.
- **A real history reconnection.** This repository's git history was disjoint from what's actually published — v2.0.0 merges the two histories properly (`git merge --allow-unrelated-histories`, content-verified, not just concatenated), restores the CI/CD pipeline, security scanning (CodeQL, gitleaks), and issue/PR templates that had gone missing, and ships with a build-provenance attestation you can verify yourself:

  ```bash
  gh attestation verify darkcode-v2.0.0-linux-amd64.deb --repo darkneuralnetwork/darkcode
  ```

Every release build now proves its own reproducibility as part of CI — it builds twice and diffs the checksums — rather than relying on a separate nightly spot-check.

If you used an earlier version: the binary name, config format, and CLI commands are unchanged. The only thing worth re-reading is the [Project Layout](#-project-layout--contributing) section below — the package layout moved from a flat structure to `kernel/infra/memory/model/surfaces/tools`, so old file-path references in bookmarks or notes will be stale.

---

## 📦 Installation

### Prebuilt release (recommended)

Download from the [Releases page](https://github.com/darkneuralnetwork/DarkCode/releases).

| Platform | Asset | Install |
| :-- | :-- | :-- |
| Debian/Ubuntu (64-bit) | `darkcode-vX.Y.Z-linux-amd64.deb` | `sudo apt install ./darkcode-*-linux-amd64.deb` |
| Debian/Ubuntu (32-bit) | `darkcode-vX.Y.Z-linux-i386.deb` | `sudo apt install ./darkcode-*-linux-i386.deb` |
| Windows (64-bit) | `darkcode-vX.Y.Z-windows-amd64.exe` | run directly |

Always verify against the release's `SHA256SUMS`:

```bash
sha256sum -c SHA256SUMS
```

### From source

Requires **Go 1.25+** and Git.

```bash
git clone https://github.com/darkneuralnetwork/DarkCode.git
cd DarkCode
make build         # or: go build -o darkcode ./cmd/darkcode
./darkcode --gui
```

### Docker

The image ships with the tools the agent shells out to (bash, git, ripgrep, curl). Mount a volume so memory and config persist:

```bash
docker build -t darkcode .
docker run --rm -it -p 12345:12345 -v ~/.darkcode:/root/.darkcode darkcode --gui
```

### Optional: local sandbox backend

For the filesystem sandbox (see [Security](#-security-model)), install one of:

```bash
sudo apt install bubblewrap   # preferred
# or
sudo apt install firejail
```

---

## 🚦 First Run & Setup

On first launch DarkCode initializes its runtime:

```
✓ Agent Runtime      ✓ Memory System     ✓ Knowledge Graph
✓ Tool Runtime       ✓ Model Router
```

State lives under **`~/.darkcode/`** — one install serves every directory you work in:

```
~/.darkcode/
├── config.json      # your settings and models
├── memory/          # episodic, semantic, procedural + knowledge graph
├── projects/        # per-project context and blueprints
├── bin/             # auto-downloaded llama-server
└── models/          # downloaded GGUF model files
```

**Add a model** — via the Web UI settings, the CLI, or a flag:

```bash
darkcode --add-model gpt-4o --provider openai --api-key sk-...
# or set OPENAI_API_KEY / ANTHROPIC_API_KEY / ... in your environment
```

Or skip cloud entirely and let DarkCode download a resource-appropriate local model on first `/local on`.

---

## 🧠 Core Concepts

### The Orchestration Kernel

The kernel is the brain. For each request it interprets intent, decides whether the task is trivial or needs decomposition, routes to the right model tier, enforces safety, and records the outcome to memory.

```mermaid
sequenceDiagram
    participant U as You
    participant K as Kernel
    participant C as Cascade
    participant R as Router
    participant T as Tools
    participant M as Memory
    U->>K: goal
    K->>C: try to answer locally
    alt confident local hit
        C-->>U: answer ($0, no LLM)
    else needs a model
        K->>R: route (local ↔ cloud)
        R->>K: model
        K->>T: execute tools (gated)
        T-->>K: results
        K->>M: record episode + graph facts
        K-->>U: final answer
    end
```

### The Cognition Cascade

The single biggest cost lever. Before any paid model runs, the query descends a ladder of local answerers; each answers only when its confidence clears a self-calibrating threshold.

| Rung | Source | Example it answers |
| :-- | :-- | :-- |
| 0 | Deterministic tools (AST + ripgrep) | "where is `Router.Route` defined?" |
| 1 | Answer cache | an exact / near-duplicate repeat question |
| 2 | Knowledge graph | "what imports `orchestrator`?" |
| 3 | Episodic recall | a previously answered question |
| 4/5 | LLM (local first, then cloud) | everything else |

If you immediately re-ask a question a rung just answered, DarkCode treats that as a signal the local answer was unsatisfying, raises that rung's bar, and escalates to a model. Inspect it live with `/cascade` or `GET /api/cascade`.

### Model Router & Routing Modes

The router picks the cheapest capable model. Three modes:

```mermaid
flowchart TD
    subgraph single
      s1[Primary model]
    end
    subgraph escalation
      e1["Small / local"] -->|not confident| e2["Stronger model"]
    end
    subgraph consensus
      c1[Model A] --> cS[Primary synthesizes]
      c2[Model B] --> cS
    end
```

- **`single`** — one primary handles everything.
- **`escalation`** — start cheap; escalate only when needed.
- **`consensus`** — several models answer; the primary merges them.

Per request you can also pick a **brain**: `local` (offline), `cloud`, or `auto` (local-first).

### Memory & the Knowledge Graph

Memory is **system-wide** (shared across every project) and crash-safe (atomic writes).

```mermaid
flowchart LR
    STM["Short-term<br/>(this session)"] --> EP["Episodic<br/>past tasks"]
    EP --> SEM["Semantic<br/>facts / docs"]
    EP --> KG[("Knowledge Graph")]
    SEM --> KG
    KG --> REC["Hybrid RAG recall"]
    REC -->|injected as context| STM
```

Seven tiers, one canonical list (`memory.TierNames()` — the banner, the CLI's
`/memory`, and the GUI's Knowledge tab all read from it, so the count can't
drift between surfaces the way it once did):

- **STM** — this conversation's working context.
- **Episodic** — records of past tasks and their outcomes.
- **Semantic** — extracted facts, docs, and code knowledge.
- **Procedural** — reusable "skills" the agent has learned from what worked.
- **Knowledge Graph** — typed symbol/import/dependency facts with provenance, synced from your codebase.
- **Learned Strategies** — per-task-type approaches (preferred tools, approach) inferred from real outcomes, fed back into planning.
- **Audit Log** — the permission gate's record of what was asked, approved, and denied.

An optional local embedder makes recall genuinely semantic; without it, recall falls back to keyword overlap. Retrieval fuses keyword, vector, and knowledge-graph signals by reciprocal rank — the Knowledge tab's Memory search shows which signal found each result, so the graph's contribution is something you watch happen rather than a claim.

### Agents & the ReAct Loop

For complex work, DarkCode can run a **Sense → Think → Act** loop (opt-in "Loop" mode) or decompose the task into a DAG of sub-agents that execute with dependency ordering and bounded parallelism.

```mermaid
flowchart LR
    S[Sense: read state] --> T[Think: plan next step]
    T --> A[Act: call a tool]
    A --> V{Goal met?}
    V -- no --> S
    V -- yes --> D[Done]
```

### The Tool Runtime

Every capability is a tool. The file and shell primitives — `read_file`, `write_file`, `patch`, `list_dir`, `search`, `terminal`, `git`, `todo`, `pdf` — plus memory and project tools, any **MCP** servers you connect, and the analysis tools:

| Tool | What it does |
| :-- | :-- |
| `graph_query` | The knowledge graph: blast radius, health, cycles, dead code, structural compression, simulation, patterns, policy, trends, alerts |
| `lsp` | Real type resolution, references and compiler diagnostics from gopls, typescript-language-server, pyright, rust-analyzer or jdtls |
| `debug` | Stops a running program at a line and reports every local plus any expression asked for — Go via delve, Python and JavaScript via DAP |
| `rank_patches` | Applies competing fixes one at a time, runs the verifier, restores the tree, and reports which actually works |
| `self_heal` | Turns structural findings into a branch — but only after the verifier passes with the change applied |
| `research` | Answers a question from several web sources in one call, with each passage tagged to its URL |
| `github` | Pull requests, issues, reviews and check runs |
| `web_fetch` · `web_search` | The lower-level primitives behind `research` |

Multiple tool calls in one turn run concurrently; a per-tool circuit breaker quarantines a repeatedly failing tool.

---

## 📘 Usage Guide

### Strategy verbs: /ask, /loop, /graph

How much autonomy DarkCode takes is a per-message choice, not a persistent config flag — a strategy verb prefixes the one message it applies to:

| Verb | Tools | Plan | Use it for |
| :-- | :-- | :-- | :-- |
| `/ask <question>` | read-only | — | questions, explanations — never writes files |
| `/loop <task>` | full + ReAct | never | iterate directly on a task until the checks pass |
| `/graph <task>` | full + ReAct | always | large multi-step work — decomposes into a task graph first, proves each node |

Leave the verb off and DarkCode classifies the message for you (a plain question stays a single cheap call; a task gets tools). `/always <verb>` makes a verb sticky for the rest of the session instead of typing it every time — `/always off` goes back to per-message classification. `/loop until go test ./... passes: <task>` pins the stop condition to a real command instead of the model's own opinion that it's done.

### Working with Projects

A **project** gives DarkCode long-lived context, a persistent plan, and a task workflow. Create one from the GUI's Projects tab or `/project`. DarkCode maintains a live **Blueprint** — an implementation plan plus a Mermaid architecture graph whose nodes turn green as tasks complete.

### Teaching DarkCode (Ingestion)

Feed it knowledge that lands in memory + the graph:

```bash
# in the CLI
/ingest ./docs/architecture.md
/ingest https://example.com/api-reference
```

### Running fully offline (Local LLM)

```bash
/local on        # download + load a resource-appropriate local model
/local force     # pin everything local — routing never touches the cloud
/brain local     # per-request: use the local brain
```

A **resource governor** refuses to load a model that wouldn't fit free memory (weights + KV cache + overhead), so it never swap-thrashes your machine. Tune the window with `/memory-profile lean|balanced|max`.

---

## 🧩 CLI Command Reference

Type `/help` for a searchable palette. Full list:

| Command | Group | Description |
| :-- | :-- | :-- |
| `/help` | Session | Searchable command palette |
| `/new` | Session | Fresh chat — clears context, keeps durable memory |
| `/status` | Session | Kernel/router status |
| `/config` | Session | Show current configuration |
| `/quit` | Session | Exit |
| `/ask` | Strategy verbs | Prefix one message: read-only, answer from the project |
| `/loop` | Strategy verbs | Prefix one message: iterate directly until checks pass |
| `/graph` | Strategy verbs | Prefix one message: plan first, run as a task graph, prove each task |
| `/always` | Strategy verbs | Make a verb sticky across messages (or `off` to go back to per-message) |
| `/brain` | Chat & Modes | Routing brain: auto / local / cloud |
| `/mode` | Chat & Modes | Routing mode: single / escalation / consensus |
| `/safety` | Chat & Modes | Approval level: strict / normal / relaxed |
| `/sandbox` | Chat & Modes | Shell sandbox: off / auto / on / strict |
| `/profile` | Chat & Modes | Execution profile: auto / sequential / parallel |
| `/background` | Chat & Modes | Background work: off / light / full |
| `/rollback` | Session | Roll back the workspace + conversation to a checkpoint |
| `/health` | Observability | Repo-health daemon status |
| `/evolution` | Observability | Learning-engine self-improvement log |
| `/model` | Models & Local | Switch the active model |
| `/models` | Models & Local | List registered models |
| `/providers` | Models & Local | List configured providers |
| `/local` | Models & Local | Local LLM: off / on / force |
| `/memory-profile` | Models & Local | Local context/RAM: lean / balanced / max |
| `/compressor` | Models & Local | Set the context-compression model |
| `/ingest` | Knowledge & Memory | Teach a file, directory, URL, or text |
| `/memory` | Knowledge & Memory | Memory summary |
| `/skills` | Knowledge & Memory | Learned procedural skills |
| `/episodes` | Knowledge & Memory | Episodic memory (past tasks) |
| `/know` | Knowledge & Memory | Browse the knowledge graph |
| `/learning` | Knowledge & Memory | Learning-engine feedback |
| `/audit` | Knowledge & Memory | Action audit trail |
| `/project` | Project | List / manage projects |
| `/plan` | Project | Active project's implementation plan |
| `/workflow` | Project | Active project's task workflow |
| `/tools` | Tools & System | List / inspect tools |
| `/plugins` | Tools & System | List loaded plugins |
| `/pipeline` | Tools & System | Verification pipeline |
| `/permissions` | Tools & System | Permission-gate settings |
| `/monitor` | Observability | Live monitoring dashboard |
| `/usage` | Observability | Token / cost usage report |
| `/history` | Observability | Full request history |
| `/stats` | Observability | Hardware stats |
| `/events` | Observability | Event stream |
| `/log` | Observability | Replay the activity/trace log |

### Command-line flags

| Flag | Purpose |
| :-- | :-- |
| `-q, --query <text>` | Single non-interactive query |
| `--gui` | Web UI + API on `http://localhost:12345` |
| `--port <n>` | Override the HTTP port |
| `-m, --model <id>` | Override the active model |
| `--mode`, `--safety` | Set routing mode / safety level |
| `--add-model … --provider … --api-key …` | Register a model and exit |
| `--remove-model <id>` | Remove a model and exit |
| `--status`, `--tools` | Print status / tools and exit |
| `--debug` | Enable `/debug/pprof/*` on the GUI (off by default) |

---

## ⚙️ Configuration Reference

Config file: **`~/.darkcode/config.json`**. Edit it directly, use the Web UI, or the CLI. Key fields:

| Key | Values / type | Purpose |
| :-- | :-- | :-- |
| `model`, `provider`, `base_url`, `api_key` | strings | Primary cloud model. |
| `models` | map | Additional registered models (per-tier roles). |
| `routing_mode` | `single` · `escalation` · `consensus` | Model selection strategy. |
| `safety_level` | `strict` · `normal` · `relaxed` | Approval strictness. |
| `sandbox` | `off` · `auto` · `on` · `strict` | Shell-command filesystem confinement. |
| `sandbox_writable` | `[path,…]` | Extra dirs kept writable under the sandbox. |
| `enable_local_llm` / `local_mode` | bool / `off·auto·on·force` | Local engine preference. |
| `memory_profile` | `lean` · `balanced` · `max` | Local context window / RAM. |
| `embedded_context_size` | int | Force a specific local context (`-c`). |
| `embedded_idle_timeout_minutes` | int | Unload idle local model to free RAM. |
| `embedding_model` | `""` · `off` · `<name>` | Model for semantic memory/RAG vectors. |
| `compressor_model` | `<name>` | Cheaper model for context compression. |
| `execution_profile` | `parallel` · `sequential` · `auto` | Sub-agent / consensus parallelism. |
| `plan_approval` / `plan_depth` | `always·auto·never` / `auto·light·deep` | Interactive plan gate + planning depth. |
| `use_local_for_aux` | bool | Route background calls to the local model (cost saver). |
| `skip_aux_for_read_only` | bool | Skip plan amends on read-only turns. |
| `cost_limit_per_session_usd` / `cost_limit_per_day_usd` | number | Optional spend caps. |
| `memory_dir` / `projects_dir` | path | Override state locations. |
| `health_daemon` | bool | Watch repository structure in the background. Off by default — background work on your own machine should be opted into. |
| `health_cpu_percent` | int (1–50) | Share of one core the daemon may use. Default 5. |
| `deny_rules` | list | Refuse matching tool calls ahead of every permissive path. |
| `approval_timeout_seconds` | int | Bound on how long an approval may block before denying. |
| `blast_radius_threshold` | 0–1 | Escalate edits to files this much of the repo depends on. |
| `air_gap` | bool | Refuse every connection leaving the machine, enforced at dial time. |

**Environment overrides:** `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `DARKCODE_MODEL`, `DARKCODE_BASE_URL`, `DARKCODE_API_KEY`, `DARKCODE_SANDBOX` (`1`/`0`).

**Providers:** OpenAI, Anthropic, OpenRouter, Google, Groq, DeepSeek, Mistral, xAI, Together, Ollama, LM Studio, and the built-in `embedded` engine.

---

## ✅ Verification & Policy

### Proof-gated editing

Asking a model for a fix produces one attempt. Asking repeatedly produces
several, and the useful question is which to keep — so `rank_patches` applies
each candidate on its own, runs the project's verifier, and restores the tree
before trying the next.

Ranking is **lexicographic, not a weighted score**:

1. Does it apply at all
2. Does the verifier pass
3. How much of the repository it disturbs — blast radius, conventions broken, size

A candidate that passes beats every candidate that does not, however tidy they
look. Averaging those into a single number is precisely how a neat but broken
patch wins. Structure only separates candidates already equal on evidence.

When nothing passes, the answer is **keep none** — not the least bad of several
failures. The verifier is the project's own test command and its *exit status
alone* decides; nothing reads its output for reassurance.

Trials restore the tree from a `defer`, including after a partial apply, because
a candidate that leaks into the next makes every later comparison meaningless.
Patch paths are model-authored, so a traversal like `../secrets` is rejected
rather than clamped — a write landing in the wrong file is harder to notice than
one that fails outright.

### Self-healing

`self_heal` lists what the graph says is mechanically repairable — an untested
hotspot, a file breaking a testing convention the rest of its package keeps —
and stages a fix on its own branch **only after the verifier exits zero with the
change applied**. A finding whose candidates all fail produces nothing rather
than a hopeful suggestion.

It never publishes. The branch is left for a person; the checkout returns to
where it started, and a dirty tree is refused outright, since staging on top of
uncommitted work would mix the two. Import cycles are deliberately out of scope
— fixing one is a design decision, not a mechanical edit.

### The health daemon

`health_daemon: true` runs a background structural watch. It re-scans on a
schedule and raises an alert when something *changes*: a cycle that appeared, a
coupling trend, a hotspot that lost its last test.

The loop is built around a CPU budget rather than a fixed interval. It measures
each scan and rests proportionally, so it holds to its configured share of one
core (`health_cpu_percent`, default 5) no matter how large the repository grows
— one ten times bigger simply scans ten times less often. A daemon that makes
the editor stutter gets switched off, and then it protects nothing.

Alerts fire on transitions, not states, so a cycle that has been present for a
year stays quiet. The first scan raises nothing, since everything is new then.

Read the accumulated series with `graph_query trends`: each metric is fitted
against time and reported with R² beside the slope. Anything below a weak fit is
called *"no discernible trend"* rather than given a date, because a projection
nobody can audit is worse than none.

### Policy as code

A policy file — `.darkcode/policy.json`, falling back to
`~/.darkcode/policy.json` — declares what an install may do.

```json
{
  "tools": {
    "deny": ["terminal:*curl*|sh*"],
    "allow_only": ["read_file", "write_file", "graph_*", "lsp"]
  },
  "permissions": {
    "min_safety_level": "strict",
    "max_approval_timeout_seconds": 120,
    "max_blast_radius": 0.1
  },
  "models": {
    "require_local": true,
    "max_input_price": 0.5
  }
}
```

**A policy can only restrict.** It can forbid a tool the config allows, shorten a
timeout, or take a model away — it can never grant something the config
withholds. That property is what makes the file safe to place somewhere the
person using the tool cannot edit; without it, dropping a policy next to the
binary would be a way to *gain* permissions.

| Section | Effect |
| :-- | :-- |
| `tools.deny` | Added to the config's own deny rules, same `tool` / `tool:pattern` form |
| `tools.allow_only` | A whitelist — anything unlisted is refused, checked ahead of every permissive path |
| `permissions.*` | Ceilings on approval timeout and blast-radius escalation; a floor on safety level |
| `models.require_local` | Only self-hosted providers, checked on the provider's own local flag |
| `models.allow` / `deny` | Matched against the model name and `provider/model`; deny wins |
| `models.max_*_price` | Dollars per million tokens |

A forbidden model is never registered with the router, so no path can reach it —
not the tier lookup, not consensus fan-out, not a role selector. The refusal is
logged, because *"no model available for tier reasoning"* is a confusing thing to
read when the cause is a file two directories away.

Two deliberate asymmetries. A model with no catalogue entry passes a price
ceiling, since refusing what cannot be priced would block every custom endpoint.
`require_local` does the opposite and refuses providers it cannot identify —
*unknown* is not an acceptable answer to "does this leave the machine".

Provider prefixes are validated when the file loads. Google's models are keyed
under `google`, so the obvious `"gemini/*"` names a provider that does not exist;
on an allow-list that would match nothing and silently permit everything, so it
is rejected outright. A malformed policy is fatal for the same reason: no policy
and a policy nobody could parse are different situations and must not look alike.

Full reference: [docs/POLICY.md](https://github.com/darkneuralnetwork/DarkCode/blob/main/docs/POLICY.md).

---

## 🔒 Security Model

DarkCode runs real commands and edits files, so it defends in layers.

```mermaid
flowchart TD
    C["Tool call"] --> RO{"Read-only chat?"}
    RO -->|"yes, mutating tool"| DENY["Blocked"]
    RO -->|no| SEC{"Secret in args?"}
    SEC -->|yes| ASK["Prompt for approval"]
    SEC -->|no| CLS{"Dangerous?"}
    CLS -->|yes| ASK
    CLS -->|no| RUN["Execute in sandbox"]
    ASK -->|approved| RUN
    ASK -->|denied| DENY
```

- **Permission gate** — classifies each call. Destructive commands, file writes, `git push`, package installs, output redirection, **interpreter one-liners** (`python -c`, `bash -c`), `find -exec/-delete`, `xargs`, and pipe-to-shell all require approval. Levels: `strict` (approve everything), `normal` (approve dangerous/mutating), `relaxed` (auto-approve).
- **Secret scanning** — a tool call carrying something that looks like a credential forces a prompt, even at `normal`.
- **Workspace confinement** — writes must land inside the active project; path traversal and symlink escapes are blocked.
- **Filesystem sandbox** — with `bubblewrap`/`firejail`, shell commands run with the filesystem read-only except the workspace (plus cache dirs). Modes: `off`, `auto` (confine when a backend exists), `on` (warn if none), `strict` (**refuse** to run without confinement).
- **SSRF guard** — outbound fetches are validated at dial time and can't reach loopback, private ranges, or cloud-metadata endpoints.
- **Loopback-only server** — the Web UI/API binds to `127.0.0.1` with an Origin-based CSRF check and per-IP rate limiting.

> DarkCode is a **local, single-user** tool by design: there is no login/registration, and the HTTP server is not intended to be exposed to a network.

---

## 🔌 Editors & Integrations

**ACP.** `darkcode --acp` serves the [Agent Client Protocol](https://agentclientprotocol.com)
on stdio, so Zed and the VS Code / JetBrains bridges drive it with no
editor-specific code. Verified against Zed's official client SDK.

Approvals go to the editor's own dialog through `session/request_permission`.
Every path that is not an explicit approval — a timeout, a cancellation, a
malformed answer, an editor that does not implement the method at all — **denies**,
so running inside an editor is never the loosest way to run the agent.

**OpenAI-compatible API.** Point any OpenAI client at `http://localhost:12345/v1`
and use DarkCode as the model: Open WebUI, LibreChat, or the `openai` SDK with a
custom `base_url`.

**MCP.** DarkCode is both an MCP *client* — connect external tool servers — and an
MCP *server*, exposing its own tools, including the knowledge graph, to other
agents.

**Language servers and debuggers.** The `lsp` tool starts gopls,
typescript-language-server, pyright, rust-analyzer or jdtls on demand; a missing
one falls back to the graph rather than failing. The `debug` tool drives delve
for Go and the Debug Adapter Protocol for Python and JavaScript. For JavaScript
it needs Microsoft's js-debug, which speaks DAP over a socket rather than stdio —
install the `js-debug-dap` tarball from the
[vscode-js-debug releases](https://github.com/microsoft/vscode-js-debug/releases)
into `~/.local/share/darkcode/js-debug`, or point `DARKCODE_JS_DEBUG` at its
`src/dapDebugServer.js`.

---

## 💸 Cost Minimization

Cost control is designed in, not bolted on:

1. **The cascade** answers structural, repeated, and previously-seen questions with **zero** LLM calls.
2. **Local-first routing** (`use_local_for_aux`, `brain: local`, `local_mode: force`) keeps background and simple work off the cloud.
3. **Context compression** summarizes long histories with a cheaper model instead of resending everything.
4. **General-question fast path** answers plain questions in one call instead of the full tool pipeline.
5. **Spend caps** (`cost_limit_per_day_usd`) can warn or hard-block when a budget is reached.

Watch the savings in `/usage`, or via the GUI/API (`GET /api/cascade`) for the cascade's own decision-by-decision breakdown.

---

## 🌐 HTTP API Reference

The GUI is a client of a local JSON API on `127.0.0.1:12345`. Selected endpoints:

| Endpoint | Method | Purpose |
| :-- | :-- | :-- |
| `/api/chat` | POST | Run a turn (supports an `Idempotency-Key` header). |
| `/api/chat/cancel` | POST | Cancel the in-flight turn. |
| `/api/status`, `/api/health` | GET | System status / liveness. |
| `/api/config` | GET/POST | Read or update settings & models. |
| `/api/providers`, `/api/models/*` | GET/POST | Manage providers and models. |
| `/api/memory`, `/api/memory/*`, `/api/knowledge` | GET | Inspect memory / graph (paginated: `?limit=&offset=`). Tiers: `short-term`, `episodic`, `semantic`, `procedural`. |
| `/api/cascade` | GET | Cascade decisions & savings. |
| `/api/ingest` | POST | Teach a file/dir/URL/text. |
| `/api/projects`, `/api/projects/{id}` | GET/POST | Project management. |
| `/api/approvals`, `/api/approvals/decide` | GET/POST | Permission prompts. |
| `/api/events` | GET (SSE) | Live event stream. |
| `/api/metrics/*` | GET | Token / cost / request telemetry. |

---

## 🔧 Building & Releasing

```bash
make build        # compile ./darkcode
make test         # unit tests
make ci           # fmt-check + vet + arch-check + leak-check + build + race tests (the CI gate)
./build.sh 2.0.0  # cross-compile release artifacts into dist/
```

`build.sh` produces linux `.deb` (amd64, i386), windows `.exe` (amd64, 386), an SBOM, and `SHA256SUMS`. CI (GitHub Actions) runs `make ci` plus a cross-compile matrix on every push; `security.yml` separately runs the full-history secret scan, `govulncheck`, and CodeQL.

Builds are reproducible — `CGO_ENABLED=0`, `-trimpath`, `-buildvcs=false` — and `release.yml` builds the same tree twice and diffs the checksums as part of every release, so the claim is tested on the artifact being shipped, not just on a nightly sample. Alongside the checksums each release carries an SBOM read back out of the linked binary, an optional detached GPG signature (`DARKCODE_SIGNING_KEY`), and a build-provenance attestation recording *where* an artifact was built and from which commit — not only what it hashes to (`gh attestation verify <asset> --repo darkneuralnetwork/DarkCode`).

Cutting a release is a tag push — `release.yml` triggers on `v*`, builds, verifies reproducibility, attests, and publishes:

```bash
git tag -a v2.0.0 -m "2.0.0

<release notes>"
git push origin v2.0.0
```

`workflow_dispatch` with a `version` input is the fallback if a release needs rebuilding without a new tag (the artifacts upload onto the existing release rather than failing).

---

## 🩺 Troubleshooting & FAQ

**"No LLM is available."** No model is registered. Add a cloud model (`--add-model` or Web UI) or enable the local engine (`/local on`) and restart.

**Local model won't load.** The resource governor refused it (not enough free RAM). Try `/memory-profile lean`, close other apps, or check the logs in `~/.darkcode` (and `darkcode.log`).

**Sandbox says "strict but no backend."** Install `bubblewrap`/`firejail`, or set `sandbox` to `auto`/`off`.

**A build command fails only under the sandbox.** Your toolchain writes outside the workspace/cache. Add its path to `sandbox_writable`, or set `sandbox off`.

**Everything 429s at once.** A cloud provider's rate/quota limit was hit — check `/usage`; free-tier daily quotas exhaust all calls simultaneously.

**GUI won't resume in the terminal.** Closing the browser arms a grace timer that returns you to the CLI; press Enter or reopen the tab.

---

## 🧱 Project Layout & Contributing

The tree is organized by architectural layer, not by feature — each top-level
directory is one layer, and everything under it is that layer's own concern
end to end.

```
cmd/darkcode/     main package — flag parsing, wiring, GUI/CLI/ACP entry points

kernel/           the orchestration layer
  orchestrator/     the kernel proper: cascade, execution paths, escalation
  loop/             the ReAct (Sense→Think→Act) agentic loop
  router/           model routing, classification, confidence scoring
  modelport/        purpose-tagged model dispatch (one policy table, one ceiling)
  dag/, plan/       task decomposition and the execution graph
  planwork/         project plan/workflow sync
  agents/           sub-agent execution (DAG worker nodes)
  adjudicate/       consensus verdicts, debate between disagreeing models
  candidate/        rank competing patches by verifier evidence, not looks
  selfheal/         structural findings → a verifier-proven branch
  eval/             offline retrieval scorecard + live agent-trajectory harness
  concurrency/, hooks/, verb/

infra/            cross-cutting plumbing every layer depends on
  core/             shared types, interfaces, event definitions
  config/           settings, policy-as-code, the settings-surface schema
  permission/       the approval gate
  security/         sandbox, secret scanner, prompt-injection scanning
  safeurl/          the SSRF guard (dial-time IP validation, air-gap mode)
  ctxfit/           token-budget fitting against a model's real window
  metrics/, observability/, scheduler/

memory/           the memory system
  memory/           episodic/semantic/procedural stores + the knowledge graph
  ctxengine/        context assembly, ranking, and compression
  checkpoint/       content-addressed snapshots (undo/rollback)
  recall/           hybrid RAG retrieval (keyword + vector + graph, RRF-fused)
  ingest/           teaching DarkCode from a file/dir/URL/text
  project/, datasource/

model/            LLM connectivity
  llm/              OpenAI-compatible client, retry, rate-limit, key rotation
  provider/         provider catalogue + the embedded llama.cpp engine
  capability/       hardware detection & execution tiering

surfaces/         where a human (or another program) meets the agent
  cli/              the interactive console + the live monitoring dashboard
  server/           HTTP + SSE + the Web UI
  acp/              the Agent Client Protocol server (Zed, VS Code, JetBrains)
  ui/, uiport/      the shared event/request contract both surfaces speak

tools/            everything the agent can act with
  tools/            file, terminal, git, deterministic (AST-based) tools
  attach/           @-attachment resolution (file/dir/text/URL)
  debugger/         delve (Go) + Debug Adapter Protocol (Python, JS)
  intelligence/     the code-intelligence index feeding graph_query
  plugin/           the MCP/plugin host

internal/         small standalone utilities with no business logic
bench/            the reproducible task/verify.sh benchmark harness
```

**Contributing:** run `make ci` before opening a PR (it must be green — `fmt-check`, `vet`, `arch-check`, `leak-check`, `build`, race tests). Keep the zero-heavy-dependency philosophy — prefer the standard library. Areas we'd love help with: autonomous agents, LLM cost/memory optimization, and knowledge-graph reasoning.

Released under **GPL-3.0**.

---

<div align="center">

*Back to the [README](https://github.com/darkneuralnetwork/DarkCode) · Engineered by [Dark Neural Network](https://darkneuralnetwork.com)*

</div>
