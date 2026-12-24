# Awesome Agent Frameworks

**English** | [中文](README_CN.md) | [日本語](README_JA.md) | [한국어](README_KO.md)

An architecture-focused guide to the open-source personal AI agent ecosystem (the "Claw" family).

Not a link dump. Each entry explains **what problem it solves, how it solves it, and why that approach matters**.

---

## Table of Contents

- [How to Read This Guide](#how-to-read-this-guide)
- [The Origin Story](#the-origin-story)
- [Architecture Map](#architecture-map)
- [By Category](#by-category)
  - [Full Platform](#full-platform)
  - [Lightweight](#lightweight)
  - [Rust Native](#rust-native)
  - [Embedded / Edge](#embedded--edge)
  - [Unique Paradigm](#unique-paradigm)
  - [Python Ecosystem](#python-ecosystem)
  - [Desktop](#desktop)
  - [Mobile](#mobile)
  - [Other Languages](#other-languages)
  - [Runtime & Hosting](#runtime--hosting)
- [Cross-Cutting Comparisons](#cross-cutting-comparisons)
  - [Security Models](#security-models)
  - [Channel Coverage](#channel-coverage)
  - [LLM Provider Strategy](#llm-provider-strategy)
  - [Memory & Learning](#memory--learning)
  - [Deployment Targets](#deployment-targets)
- [By Popularity](#by-popularity)
- [Decision Framework](#decision-framework)
- [Contributing](#contributing)

---

## Disclaimer

This guide describes **architecture and design intent**, not guaranteed working software.

**Verification scope**: We cloned all repos and read source code to verify repo existence, license files, primary language, and structural claims (file counts, module organization, trait definitions). We did **not** build binaries, run tests, or verify runtime behavior. Performance numbers (binary size, RAM, boot time) are taken from project READMEs — not independently measured. Channel and tool counts are based on code definitions, not confirmed integrations.

**LOC and numeric claims**: Many projects market themselves with selective metrics. "~4K LOC" may refer to a core subset while the full codebase is 10-50x larger. "Zero unsafe code" may mean workspace-level deny with per-crate exceptions. We note these nuances where we found them, but we may have missed some.

**Opinions and superlatives**: Phrases like "the most auditable" or "designed for maximum security" reflect design intent and relative positioning within this ecosystem, not absolute benchmarks. We have not conducted formal security audits or performance comparisons.

**License warnings**: Two projects (HermitClaw, DroidClaw) had no LICENSE file at the time of our audit. Without a license file, code is legally "all rights reserved" regardless of verbal claims. Check the repo before depending on it. FastClaw uses its own Community License, which restricts hosting it for others, so it is source-available rather than open source.

**Freshness**: Star counts and version numbers are snapshots. The shields.io badges above each entry are live. The "By Popularity" table is a point-in-time reference. All 40 entries were checked against each repo's default branch and latest release as of December 24, 2026. Binary sizes in the architecture map come from those release files.

**Not affiliated**: This guide is not endorsed by or affiliated with any listed project. If you are a maintainer and believe something is inaccurate, please open an issue.

---

## How to Read This Guide

Each framework entry follows this structure:

> **Concept** — The core idea in one sentence.
>
> **Architecture** — How the agent loop, tools, and state management work.
>
> **Key Trade-off** — What this framework optimizes for, and what it sacrifices.
>
> **When to Choose** — The scenario where this is the best option.

---

## The Origin Story

In November 2025, Peter Steinberger released **Clawdbot** — a personal AI assistant that operated across messaging channels. Renamed **OpenClaw** in January 2026, it became one of the fastest-growing open-source projects on GitHub.

The community reaction was split. Some loved it. Others thought hundreds of thousands of lines of TypeScript was too much for a personal assistant. Within 3 months, dozens of alternatives emerged — each making a different trade-off:

- "What if we stripped it down to a small, auditable core?" → NanoClaw
- "What if it ran on a $5 microcontroller?" → MimiClaw
- "What if the agent improved itself?" → Hermes Agent
- "What if the database WAS the agent?" → SupaClaw
- "What if it were a creature, not a tool?" → HermitClaw

Large vendors followed during 2026. Alibaba (QwenPaw), Tencent Cloud (Octop), NetEase Youdao (LobsterAI), and Huawei (JiuwenSwarm) shipped their own assistants, while NVIDIA (OpenShell, NemoClaw) and Cloudflare (moltworker, Cloudflare OS) focused on where agents run and what they are allowed to touch.

This guide maps that design space.

---

## Architecture Map

```
  Footprint          Small ◄──────────────────────► Large
                     │                                │
  ┌──────────────────┼────────────────────────────────┤
  │                  │                                │
  │  Embedded/Edge   │          Server/Cloud          │
  │                  │                                │
  │  MimiClaw  ~1MB  │  nanobot ··· NanoClaw          │
  │  NullClaw  4-6MB │  BabyClaw · TinyClaw           │
  │  Autobot  3-10MB │  Hermes ··· AstrBot            │
  │  ZeptoClaw 7-11MB│  TrinityClaw · SupaClaw        │
  │  PicoClaw  ~35MB │  HermitClaw                    │
  │                  │                                │
  │  ZeroClaw 46-82MB│  MicroClaw · OpenCrabs         │
  │  FastClaw  (Go)  │  Moltis ··· IronClaw           │
  │                  │  OpenFang ·· OpenClaw          │
  │                  │  DeerFlow · JiuwenSwarm        │
  │                  │  QwenPaw · Octop · CowAgent    │
  │                  │  Agent Zero · Cloudflare OS    │
  │                  │                                │
  │  ◄─ compiled ─►  │  ◄─ larger Rust, TS, Python ─► │
  │  single binary   │  often needs a runtime         │
  ├──────────────────┼────────────────────────────────┤
  │  Desktop app     │  goose · OpenHuman · Osaurus   │
  │                  │  LobsterAI · MagenticLite · nod│
  ├──────────────────┼────────────────────────────────┤
  │  Hosts other     │  OpenShell · moltworker        │
  │  agents          │  NemoClaw (uses OpenShell)     │
  └──────────────────┴────────────────────────────────┘
                     │
  Learning    Static │ ──────────────────► Self-improving
                     │
              Most   │  Hermes (skill auto-creation)
              agents │  OpenCrabs (self-modification)
                     │  HermitClaw (belief evolution)
                     │  TrinityClaw (dynamic skills)
                     │  BabyClaw (personality cron)
```

**How to read**: Left side = small compiled agents, sorted by size. Right side = server-class agents, both runtime-dependent and larger Rust ones. Sizes are unpacked binaries from each project's latest release; a range covers different platforms. The bottom axis highlights agents that learn or improve themselves. The lower bands list desktop apps and the layers that host other agents.

---

## By Category

### Full Platform

#### OpenClaw

> **Concept**: The original. One Gateway process connects an assistant to 25+ messaging channels and to native apps on desktop and mobile.

**Architecture**: A very large TypeScript monorepo: we counted about 4.1M lines of non-test TypeScript in `src/` and `extensions/`. The Gateway listens on port 18789 and is the control plane for sessions, tools, events, and channels. Channels, model providers, and even the agent harness (Claude, Codex, local models) are plugins. When two skills share a name, the workspace copy wins over personal, managed, and bundled ones. Memory is plain Markdown in the workspace. The "Dreaming" consolidation job was removed in December 2026.

**Key Trade-off**: Maximum feature completeness at the cost of complexity. No single person can review the codebase. Sandboxing is off by default, so tools run on the host for the main session until you enable a backend (Docker, Podman, SSH, or OpenShell).

**When to Choose**: You want the broadest assistant, with native apps for macOS, iOS, Android, Windows, and Linux, and the largest community. Development is run by the OpenClaw Foundation, an independent nonprofit.

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **Concept**: Not an agent but a deployment tool. Describe agents in one YAML file, and NemoClaw runs each of them in an NVIDIA OpenShell sandbox.

**Architecture**: Rewritten in Rust for v0.1; the earlier OpenClaw-only TypeScript version lives on in the `v0` branch. `nemoclaw plan` previews changes and `nemoclaw apply` makes them, with OpenTofu providers underneath. OpenClaw and Hermes are the documented starting points, and other harnesses include LangChain Deep Agents, Claude, Codex, OpenCode, and Pi. OpenShell enforces Landlock and process limits plus network rules per destination and per binary. Models come from hosted endpoints or from vLLM, Ollama, or llama.cpp services that NemoClaw manages.

**Key Trade-off**: Repeatable, reviewable deployments at the cost of moving parts: you depend on OpenShell and a container runtime or Kubernetes. The isolated preset uses Landlock in `best_effort` mode, so it still starts on hosts that cannot enforce it.

**When to Choose**: You run OpenClaw, Hermes, or several agents side by side and want sandboxing, egress rules, and model routing kept in version control. It is still alpha: the schema can change between releases, with no state migration.

`Rust` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

---

#### DeerFlow

> **Concept**: ByteDance's "super agent harness". A lead agent plans long-running work, hands parts of it to sub-agents, and executes against a pluggable sandbox.

**Architecture**: Version 2.0 is a ground-up rewrite on LangChain/LangGraph that shares no code with v1. A `create_agent()` graph is wrapped in a long stack of middleware: loop detection, token budgets, summarization, sub-agent limits, tool-result sanitization. Eight built-in sandbox providers (`local`, `aio`, `vefaas`, `opensandbox`, `e2b`, `boxlite`, `boxd`, `tenki`). The local provider is meant for file tools; workflows that need Bash should use an isolated one. Nine chat channels, plus agents triggered by GitHub webhooks.

**Key Trade-off**: Depth on long tasks at the cost of operational weight (gateway, frontend, nginx, sandbox images). Runtime tool approval is off by default, and the project's docs treat a Gateway admin account as equivalent to code execution on the host.

**When to Choose**: You want research, coding, and content jobs that run for a long time and split across sub-agents, and you can operate a multi-service deployment in a trusted network.

`Python` · `MIT` · [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · ![Stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square)

---

#### JiuwenSwarm

> **Concept**: The openJiuwen community's swarm agent, with Huawei behind the platform. A Leader breaks a task down and assembles Teammates that can run in other processes or on other machines.

**Architecture**: Python, successor to JiuwenClaw. Team transport is either in-process or ZeroMQ (`pyzmq`), so leader and teammates can live on separate hosts. Swarmflow describes deterministic multi-stage workflows as Python scripts. Skills evolve from evidence collected in real tasks, and Auto Harness benchmarks and patches the harness itself. The bundled `jiuwenbox` sandbox layers bubblewrap, Landlock, and seccomp.

**Key Trade-off**: Real multi-machine collaboration at the cost of configuration care. The README says tools ask for approval by default, but the packaged `config.yaml` we read sets both `permissions.enabled` and `sandbox.enabled` to `false`. Check your effective config. Distributed mode also allows only one active session per channel.

**When to Choose**: You need agents that cooperate across machines, or you work in the Huawei ecosystem (Xiaoyi channel, HarmonyOS PC build, Huawei Cloud MaaS).

`Python` · `Apache-2.0` · [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) · ![Stars](https://img.shields.io/github/stars/openJiuwen-ai/jiuwenswarm?style=flat-square)

---

#### Cloudflare OS

> **Concept**: Cloudflare's internal AI workspace, open-sourced. Agents, and the small apps they write ("gadgets"), reach outside services only through capability-based Gatekeepers.

**Architecture**: Built on Workers, Durable Objects, and Dynamic Workers; it can also run on your own servers with the open-source `workerd`. The agent uses Code Mode: it acts by writing and executing short programs. The repo ships 22 `gatekeeper-*` packages (GitHub, Google, Slack, Notion, Home Assistant, MCP, and others). A Gatekeeper limits access to the specific resource you chose, logs every action, and *simulates* side effects so the agent can keep working while approvals queue up for you.

**Key Trade-off**: Asynchronous approval and per-user app isolation at the cost of adopting the Workers programming model. It is designed for a company rather than one person, and is labelled early access.

**When to Choose**: You want non-technical colleagues to build and share small AI-written apps without giving agents broad credentials.

`TypeScript` · `Apache-2.0` · [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os) · ![Stars](https://img.shields.io/github/stars/cloudflare/cloudflare-os?style=flat-square)

---

### Lightweight

#### NanoClaw

> **Concept**: Every agent session runs in its own container. There is little configuration: you fork the source and have a coding agent change it for you.

**Architecture**: One Node.js host process, with about 245 TypeScript files (~40K lines) in `src/`, not counting tests. Host and container talk only through a pair of SQLite files per session, each with a single writer. Channels and alternative runtimes are not in the core; skills such as `/add-slack` or `/add-codex` copy them into your fork. Claude Agent SDK is the default runtime, with Codex, Cursor, and OpenCode as options, and Ollama works through its Anthropic-compatible endpoint. A credential gateway (OneCLI Agent Vault by default) injects API keys outside the container.

**Key Trade-off**: Strong isolation and a codebase shaped to you, at the cost of upgrades: each fork diverges on purpose. The core has also grown well past its early "~20 files" size. Blocking all other outbound traffic is opt-in.

**When to Choose**: You want container isolation by default and prefer changing code, with a coding agent's help, over writing config files.

`TypeScript` · `MIT` · [nanocoai/nanoclaw](https://github.com/nanocoai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/nanocoai/nanoclaw?style=flat-square)

---

#### nanobot

> **Concept**: A self-hosted Python agent workspace from HKU's Data Intelligence Lab. It began as a ~4,000-line agent and is now a full product with web, terminal, and chat interfaces.

**Architecture**: One Python gateway serves the WebUI, the terminal UI, and 18 channel packages. The `nanobot/` package holds about 520 Python files (~141K lines) without tests, and the old "4K core lines" script is gone. "Dream" is a periodic job that reviews summarized conversations and updates long-term memory. The exec tool can be sandboxed with bubblewrap on Linux or Seatbelt on macOS.

**Key Trade-off**: A polished interface and wide channel support at the cost of the small, readable core that made it famous. The exec sandbox is opt-in.

**When to Choose**: You want a Python agent with a good browser UI and both Western and Chinese channels (DingTalk, Feishu, QQ, WeChat, WeCom), and no longer need to read all of it.

`Python` · `MIT` · [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · ![Stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square)

---

#### BabyClaw

> **Concept**: A single JavaScript file on Claude Agent SDK. The agent's personality evolves — a cron job analyzes communication patterns every 3 days and rewrites the agent's identity.

**Architecture**: Everything in `index.js`. Three-layer persistence: `state.json` (current state), dated markdown files (history), rolling 50-entry `recent.md`. Four built-in crons handle personality evolution, pattern detection, skill suggestion, and daily digests.

**Key Trade-off**: Maximum simplicity at the cost of everything else. Single channel (Telegram), single provider (Claude), no database.

**When to Choose**: You want the absolute simplest possible agent with an interesting personality evolution mechanic.

`JavaScript` · `MIT` · [yogesharc/babyclaw](https://github.com/yogesharc/babyclaw) · ![Stars](https://img.shields.io/github/stars/yogesharc/babyclaw?style=flat-square)

---

### Rust Native

#### ZeroClaw

> **Concept**: A single Rust binary where providers, channels, tools, memory, and hardware are all traits. Cargo features decide what is compiled in, and TOML decides what is used.

**Architecture**: About 30 crates around a small kernel, with the shared traits in `zeroclaw-api`. The README lists 30+ channels and about 20 model providers with fallback and routing. An SOP engine runs event-triggered procedures with approval gates. Boards such as ESP32, STM32, and Arduino act as peripherals: they run small firmware that the host controls over serial, while the agent itself runs on the host. Default autonomy is `supervised`, so medium-risk actions need approval and high-risk ones are blocked.

**Key Trade-off**: Breadth and safe defaults at the cost of size. The v0.9.1 binary is 46MB on Apple silicon and 82MB on x86-64 Linux, far from the 8.8MB of early releases. If no OS sandbox is available, `auto` mode falls back to none.

**When to Choose**: You want one Rust service with many channels, hardware control, and approval rules, and can build a trimmed version if size matters.

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **Concept**: Privacy-first. Untrusted tools run in WebAssembly and never see credentials. Requests and responses are scanned for leaks.

**Architecture**: A Rust reimplementation inspired by OpenClaw. The original engine has been deleted and replaced by "Reborn", ten families of crates in which every side effect must pass through a kernel boundary that holds authority and recovery. WASM tool calls go through an allowlist, a leak scan, credential injection, execution, and a second leak scan. Secrets are encrypted with AES-256-GCM. Longer jobs can run in Docker workers with per-job tokens.

**Key Trade-off**: Strict isolation at the cost of overhead and reach: Telegram and Slack are the packaged chat channels, next to the web UI, terminal, and webhooks.

**When to Choose**: You handle sensitive data and want credentials kept away from tools by design. Backed by NEAR AI.

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **Concept**: **Archived upstream.** An "Agent OS" whose bundled "Hands" are autonomous agents that run on schedules without prompting.

**Architecture**: 14 Rust crates. Nine Hands are bundled in the source (the README still says seven): Clip, Lead, Collector, Predictor, Researcher, Twitter, Browser, Trading, and Infisical Sync. The project also documents a P2P protocol with mutual authentication, a metered WASM sandbox, a hash-chained audit log, and taint tracking.

**Key Trade-off**: Large scope (the project claims 137K lines, 40 channel adapters, and 27 providers) with no maintenance behind it. The last release is v0.6.9 from May 2026, and the repository is read-only, so security fixes have stopped.

**When to Choose**: You want to study a proactive, schedule-driven design or plan to maintain your own fork. Do not pick it for a new deployment.

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **Concept**: A persistent personal agent server in one Rust binary, split into many crates so that each part can be audited on its own.

**Architecture**: The repository now holds 76 crates (the README says 59). The agent runner and model interface fit in about 7,500 lines, per the README. Commands run in Docker, Podman, or Apple Container sandboxes with per-session isolation. Memory combines SQLite full-text search with vectors, and the vault uses XChaCha20-Poly1305 with Argon2id. It includes voice (8 text-to-speech and 7 speech-to-text providers), desktop, iOS, and Android clients, and can drive external agents over ACP. `unsafe` code is denied workspace-wide, with exceptions in crates such as the Swift bridge, tools, and local model wrappers.

**Key Trade-off**: Security and auditability at the cost of size: the Linux x86-64 binary in the October 2026 release is 186MB unpacked.

**When to Choose**: You want Rust's safety guarantees with voice, native clients, and a reviewable agent loop.

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **Concept**: Nine security layers, all on by default with no configuration. The README cites a ~6MB binary and ~6MB of RAM per tenant.

**Architecture**: MessageBus routes from Channels → Agent Loop → Provider Stack. 9 security layers all active by default: (1) Sandbox (6 runtime options), (2) Prompt Injection Detection, (3) Secret Leak Scanner, (4) Policy Engine, (5) Input Validator, (6) Shell Blocklist, (7) SSRF Prevention, (8) Chain Alerting (detects dangerous sequences like write→execute), (9) Tool Approval Gate.

**Key Trade-off**: Security by default at the cost of flexibility. It is built for hundreds of tenants on one VPS but is opinionated about what is allowed. The v0.9.2 release binaries are 7-11MB depending on platform. It supports 18 providers and 10 built-in channels.

**When to Choose**: You're hosting agents for multiple users and need strong default security without per-tenant configuration.

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **Concept**: A self-modifying agent. It can edit its own source, build, test, and hot-restart via `exec()`.

**Architecture**: One Rust codebase produces a terminal app and, since v0.6, a desktop app. Brain files (SOUL, IDENTITY, USER, AGENTS, TOOLS, MEMORY) can be edited while it runs. An experimental self-improvement loop records tool results and corrections, then edits brain files without asking. `/evolve` installs verified release binaries, and auto-update is on by default. Search combines FTS5 with local embeddinggemma-300M vectors. `zeroize` clears API keys from RAM, and agents can talk to each other over the A2A protocol.

**Key Trade-off**: True self-modification at the cost of stability and oversight. Tools run without confirmation by default (`approval_policy = "auto-always"`), so channel allowlists are the main access boundary. Release binaries are over 100MB.

**When to Choose**: You want an agent that learns by modifying its own code and tools, with a tmux-style TUI for parallel sessions.

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **Concept**: One Rust agent engine offered in two forms: an always-on server and an embeddable SDK crate.

**Architecture**: Sessions, tool steps, and outgoing messages are stored in SQLite, so work resumes after a restart. If a write was interrupted, recovery stops and asks you to verify instead of repeating it. Shell commands are sandboxed by default (Seatbelt, bubblewrap/Landlock, or Docker). Memory can use SQLite or Postgres with pgvector. It also supports skills, plugins, hooks, MCP, A2A, and ACP.

**Key Trade-off**: Durability and embedding at the cost of channel breadth. Early versions had 16 adapters. Since v1.0 the project has cut native channels to Telegram, Discord, and Slack, plus the web UI and a generic webhook. Feishu, WeChat, IRC, and others now need your own bridge.

**When to Choose**: You want to embed an agent in a Rust application, or need long-running work that survives restarts. Use the `stable` branch in production.

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### Embedded / Edge

#### NullClaw

> **Concept**: A very small agent written in Zig: 50+ providers, 19 channels, and 35+ tools in one static binary.

**Architecture**: Zig with manual vtable interfaces (function pointer tables — no compiler-generated trait object overhead). `comptime` metaprogramming avoids proc macro / codegen bloat. SQLite hybrid: vector BLOBs + FTS5 + BM25. Cross-compiles to ARM, x86, RISC-V from a single `build.zig`. Tiered sandbox auto-detection: Landlock → Firejail → Bubblewrap → Docker.

**Key Trade-off**: Extreme minimalism at the cost of ecosystem maturity. The README's 678KB, ~1MB RAM figures come from a February 2026 benchmark of a size-optimized build. The v2026.5.29 release binaries are 4-6MB.

**When to Choose**: You want an extremely small agent binary that can run from Raspberry Pi GPIO control to VPS deployment.

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **Concept**: A Go single binary from hardware maker Sipeed, aimed at $10 boards. Cross-compiles to RISC-V, ARM, MIPS, and x86.

**Architecture**: Providers (30+) and channels (19) sit behind Go interfaces, with native MCP support and rule-based routing that sends simple queries to cheaper models. Two newer features are opt-in: child-process isolation (bubblewrap on Linux, restricted tokens on Windows) and self-evolution, which drafts skills from past turns. The reference board is the LicheeRV-Nano. The project says 95% of the core code was written by an agent.

**Key Trade-off**: Hardware reach at the cost of maturity. The README admits recent builds may use 10-20MB of RAM instead of under 10MB, and the v0.3.1 binary is about 35MB. It also advises against production use before v1.0.

**When to Choose**: You want an agent on cheap hardware (old Android phones via Termux, RISC-V boards, RPi) and Go is your language.

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **Concept**: C on ESP32-S3 with FreeRTOS. No Linux, no Node.js, no shell. Runs on USB power.

**Architecture**: Core 0 handles I/O (Wi-Fi, Telegram, Feishu, serial) and core 1 runs the agent loop, pinned via `xTaskCreatePinnedToCore`. The target is an ESP32-S3 with 16MB flash and 8MB PSRAM. The loop allows up to 24 tool iterations per turn and 4 tool calls per response. Skills can include Lua scripts that run on the chip. Memory is ranked against each query to fit a small byte budget. Models are remote: Anthropic, OpenAI, or Gemini.

**Key Trade-off**: Lowest possible power and cost ($5-10 board, ~0.5W) at the cost of limited compute and channels.

**When to Choose**: You want a physical, always-on AI device that sits on your desk and runs on USB power — not a software agent on a computer.

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### Unique Paradigm

#### Hermes Agent

> **Concept**: Built around a closed learning loop. Complex tasks become reusable skills that improve as they are used.

**Architecture**: The `AIAgent` loop builds a prompt, calls the model, dispatches tools, and repeats, with no iteration limit by default. After complex tasks it writes skills in the agentskills.io format and revises them on later use. Past sessions are searchable with FTS5, and user modeling is available through a Honcho plugin. There are 21 messaging platform plugins and more than 30 model providers. Six terminal backends are built in: local, Docker, SSH, Modal, Daytona, and Vercel Sandbox. Singularity is available as a plugin.

**Key Trade-off**: Learning and flexibility at the cost of containment. Commands run on the host by default, and the project's own security policy says only OS-level isolation counts as a boundary, not the approval prompts.

**When to Choose**: You want an agent that improves with use and follows you from laptop to server to phone. Hermes now has desktop and mobile apps, and it can export trajectories for training your own models.

`Python` · `MIT` · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · ![Stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square)

---

#### HermitClaw

> **Concept**: Not a tool — an autonomous digital creature. It picks its own research topics, writes reports, and develops emergent beliefs over days and weeks.

**Architecture**: Continuous 5-second loop: context → LLM → tool → store → reflect. SHA-512 personality genome from keyboard entropy deterministically selects 3 curiosity domains (50 options), 2 thinking styles (16 options), 1 temperament (8 options). Memory inspired by Park et al. 2023 Generative Agents paper: recency (exponential decay) + importance (LLM-rated 1-10) + relevance (cosine similarity). Hierarchical reflection: depth-0 (thoughts) → depth-1 (patterns) → depth-2+ (beliefs).

**Key Trade-off**: Philosophical novelty at the cost of practical utility. This is closer to art than engineering.

**When to Choose**: You want to explore what an autonomous AI creature looks like, not build a productivity tool. "A tamagotchi that does research."

`Python` · `No LICENSE file` · [brendanhogan/hermitclaw](https://github.com/brendanhogan/hermitclaw) · ![Stars](https://img.shields.io/github/stars/brendanhogan/hermitclaw?style=flat-square)

---

#### SupaClaw

> **Concept**: Zero daemon. PostgreSQL IS the application — message broker, state store, scheduler, audit log. Edge Functions for compute.

**Architecture**: Supabase Edge Functions (Deno) for stateless compute. pg_cron for durable scheduling (not a custom scheduler — SQL guarantees). Row Level Security prevents credential exposure to agents. Vercel AI SDK for multi-provider support. Database backup equals complete system snapshot. All execution state is queryable SQL.

**Key Trade-off**: Zero infrastructure management at the cost of Supabase lock-in and limited compute (Edge Function constraints).

**When to Choose**: You already use Supabase and want an agent with zero server management. `SELECT * FROM jobs WHERE status = 'failed'` is your debugging tool.

`TypeScript` · `MIT` · [vincenzodomina/supaclaw](https://github.com/vincenzodomina/supaclaw) · ![Stars](https://img.shields.io/github/stars/vincenzodomina/supaclaw?style=flat-square)

---

#### TinyClaw (TinyAGI)

> **Concept**: Process-per-channel isolation. Each messaging channel (Discord, Telegram, WhatsApp) runs as a forked child process. SQLite WAL is the message broker — no Redis, no RabbitMQ.

**Architecture**: Dual-runtime: TypeScript (queue management), Node.js `fork()` (channel processes). Agents communicate via shared SQLite queue with WAL mode for atomic transactions. Chain execution (Agent A output → Agent B input) and fan-out parallelism. Dead-letter queue with 5 retries.

**Key Trade-off**: Strong channel isolation at the cost of overhead (spawning a forked process per channel).

**When to Choose**: You want a multi-agent team orchestrator for a "one person company" with SQLite-based durable queuing.

`TypeScript` · `MIT` · [TinyAGI/tinyagi](https://github.com/TinyAGI/tinyagi) · ![Stars](https://img.shields.io/github/stars/TinyAGI/tinyagi?style=flat-square)

---

### Python Ecosystem

#### AstrBot

> **Concept**: A chatbot platform for IM apps with 18 platform adapters and a large plugin marketplace. It predates the Claw ecosystem (it started as QQChannelChatGPT in December 2022).

**Architecture**: An event bus feeds a message pipeline. The project claims 3,000+ plugins. The agent can run shell and Python code either locally, where AstrBot tries to apply OS isolation such as Seatbelt, or in a third-party sandbox. That isolation does not cover plugins or MCP servers. Desktop and launcher editions live in separate repositories.

**Key Trade-off**: Wide platform coverage and a deep plugin ecosystem at the cost of AGPL-3.0 licensing: if you offer a modified version over a network, you must share its source.

**When to Choose**: You need broad IM coverage, especially Chinese platforms (QQ, WeChat, WeCom, Feishu, DingTalk). WhatsApp is still marked "Coming Soon".

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **Concept**: "Nervous system" architecture with dynamic skill generation — the agent writes its own new tools, validated by AST parsing.

**Architecture**: A central `app.py` (about 6,900 lines) coordinates 37 read-only core skills and a writable folder where the agent adds its own, checked by AST parsing and a module ban list. It can attach to your logged-in Chrome over CDP, so it can act in your accounts without API keys. It integrates with Google Calendar, Gmail, Drive, and Maps, connects to MCP servers, and can check in on its own through a 15-minute heartbeat. Models are routed through LiteLLM. Memory uses ChromaDB plus JSONL logs.

**Key Trade-off**: Maximum capability (the agent creates its own tools + uses your browser sessions) at the cost of significant security surface. The README warns: local use only.

**When to Choose**: You want a local-only agent that deeply integrates with Google services and can automate your existing browser sessions.

`Python` · `MIT` · [TrinityClaw/trinity-claw](https://github.com/TrinityClaw/trinity-claw) · ![Stars](https://img.shields.io/github/stars/TrinityClaw/trinity-claw?style=flat-square)

---

#### QwenPaw

> **Concept**: The personal assistant from Alibaba's AgentScope team, formerly CoPaw. Runs locally or in the cloud, with small models trained for its own agent tasks.

**Architecture**: Python on AgentScope 2.x. Memory goes through ReMe, which keeps verbatim history alongside a linked Markdown knowledge base. Channels are plugins, with 18 in the repo, including DingTalk, Feishu, WeChat, QQ, Telegram, iMessage, Matrix, and SIP. Shell commands run in a platform sandbox: Seatbelt on macOS, Bubblewrap or Landlock on Linux, AppContainer on Windows. Tool Guard, File Guard, Skill Scanner, and Access Policy sit on top.

**Key Trade-off**: Breadth at the cost of size. With over 3,300 Python files plus a web console, this is a platform to configure, not a codebase to read.

**When to Choose**: You need Chinese and Western channels in one assistant under a permissive license (AstrBot is AGPL), or you want to run fully offline on small local models.

`Python` · `Apache-2.0` · [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) · ![Stars](https://img.shields.io/github/stars/agentscope-ai/QwenPaw?style=flat-square)

---

#### Octop

> **Concept**: Tencent Cloud's self-hosted assistant for a household or small team. Many users on one server, each with their own set of specialist agents ("experts").

**Architecture**: A single FastAPI process serves the dashboard, CLI, chat channels, and cron, and routes all of them through one in-process message processor with no external broker. State is rebuilt at boot from SQLite (WAL) or PostgreSQL. The agent loop, chat gateway, memory, and browser are separate packages (`octop-harness`, `octop-gateway`, `octop-memory`, `octop-browser`). The channel catalog defines 12 types. Agent files can live on local disk, in Docker, in PostgreSQL, or in object storage.

**Key Trade-off**: Multi-user isolation with simple operations, at the cost of indirection: the agent loop is not in this repo, so auditing it means reading `octop-harness` too. The Docker sandbox is opt-in.

**When to Choose**: Several people need to share one deployment with separate agents, credentials, and workspaces.

`Python` · `MIT` · [TencentCloud/Octop](https://github.com/TencentCloud/Octop) · ![Stars](https://img.shields.io/github/stars/TencentCloud/Octop?style=flat-square)

---

#### CowAgent

> **Concept**: A 2022 WeChat chatbot (chatgpt-on-wechat) that grew into a full personal agent. It reviews its own idle conversations and improves its memory and skills.

**Architecture**: Python, with decoupled channels, agent core, and models. A run is capped at 100 decision steps by default. A background thread looks for idle sessions with enough new material, then starts an isolated review agent with a restricted toolset. That agent snapshots memory and skills before editing, so a pass can be undone, and most passes are designed to change nothing. Memory has three tiers (context, daily, core) with keyword and vector retrieval.

**Key Trade-off**: A mature channel layer and cautious self-improvement at the cost of soft default boundaries. Its own SECURITY.md says the permission modes are argument-level checks, not an OS sandbox. The Seatbelt/bubblewrap sandbox must be turned on and covers shell commands only.

**When to Choose**: You live in WeChat, Feishu, DingTalk, or WeCom and want an MIT-licensed agent that improves with use but lets you roll changes back.

`Python` · `MIT` · [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) · ![Stars](https://img.shields.io/github/stars/zhayujie/CowAgent?style=flat-square)

---

#### Agent Zero

> **Concept**: Gives the agent a whole Linux computer. Terminal, browser, and desktop run in a Docker container that you can watch and take over.

**Architecture**: Python. `Agent.monologue()` loops until the model calls the `response` tool. Almost every step fires an extension hook (`message_loop_start`, `tool_execute_before`, `response_stream_chunk`, and so on), so most behavior lives in `extensions/`, `plugins/`, and `prompts/` instead of the core. `call_subordinate` starts child agents with their own profiles. Models go through LiteLLM.

**Key Trade-off**: Openness at the cost of guardrails. The container is the main boundary, and the optional A0 CLI connector deliberately extends the agent past it to your host.

**When to Choose**: You want to customize prompts and loop behavior deeply, or need an agent that uses real desktop software such as LibreOffice or Blender.

`Python` · `MIT` · [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero) · ![Stars](https://img.shields.io/github/stars/agent0ai/agent-zero?style=flat-square)

---

### Desktop

#### goose

> **Concept**: A general-purpose agent founded at Block and now stewarded by the Agentic AI Foundation (Linux Foundation). The repo also ships oi-kit, the Rust components it is built from.

**Architecture**: The loop is an ordered, re-entrant state machine over the saved conversation. LLM calls, tool calls, approvals, compaction, and sub-agents are each an operation, so a session can resume from stored state. Tools connect over MCP. The desktop app talks to its backend over ACP, and any other client can do the same. Supported local models run in-process, without a separate inference server.

**Key Trade-off**: Embeddability and vendor-neutral governance at the cost of chat reach: Telegram is the only messaging gateway in the source. The default mode approves tool calls automatically (`GooseMode::Auto`); `approve` and `smart_approve` are opt-in.

**When to Choose**: You want a desktop or CLI agent under foundation governance, or an agent backend to embed in your own product.

`Rust` · `Apache-2.0` · [aaif-goose/goose](https://github.com/aaif-goose/goose) · ![Stars](https://img.shields.io/github/stars/aaif-goose/goose?style=flat-square)

---

#### LobsterAI

> **Concept**: NetEase Youdao's desktop agent. Your computer does the work while native iOS, Android, and HarmonyOS apps supervise it.

**Architecture**: Electron and React on top of a bundled DeepSeek Harness (DSH) runtime, which replaced an earlier OpenClaw engine; the first launch migrates old OpenClaw data. Two first-party bundles extend DSH: one for host tools and approval guards, one for chat channel drivers. Tasks run on a SQLite scheduler under one of three permission presets (`read-only`, `workspace-write`, `danger-full-access`). Word, Excel, and PowerPoint files can be edited live next to the agent.

**Key Trade-off**: A polished cross-device experience at the cost of depending on an external agent runtime. The desktop app targets macOS and Windows; no Linux build is listed.

**When to Choose**: Your work is mostly Office documents and local files, and you want to dispatch and approve tasks from your phone.

`TypeScript` · `MIT` · [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) · ![Stars](https://img.shields.io/github/stars/netease-youdao/LobsterAI?style=flat-square)

---

#### MagenticLite (Magentic-UI)

> **Concept**: Microsoft AI Frontiers' agent for small models. One model plans, and a separate browser-use model does the clicking.

**Architecture**: Python. The orchestrator (MagenticBrain) handles files and shell commands and hands browser work to Fara. Both roles accept any OpenAI-compatible endpoint. Code and browser sessions run in Quicksand, a lightweight QEMU virtual machine. The default approval policy prompts before any tool call it considers untrusted.

**Key Trade-off**: Low compute needs and VM isolation at the cost of capability. The project's own limitations page lists weak summarization, quality loss in long conversations, and no image inputs. It is a research prototype with a web UI and no chat channels.

**When to Choose**: You want to automate browser and file tasks on models you host yourself, with a human approving the risky steps.

`Python` · `MIT` · [microsoft/magentic-ui](https://github.com/microsoft/magentic-ui) · ![Stars](https://img.shields.io/github/stars/microsoft/magentic-ui?style=flat-square)

---

#### nod

> **Concept**: n8n's personal agent for errands on real websites. The server decides what the agent may do, not the prompt.

**Architecture**: One Node process plus Docker containers for a Linux workspace and Chromium, with PostgreSQL for state, built on the Pi agent runtime. Each errand is its own saved session. To allow an action, a checker model must quote the words of yours that permit it, and the server confirms that the quote is real. Vault types passwords and card numbers straight into the page, so the model never sees them.

**Key Trade-off**: Strong authorization at the cost of footprint and maturity. It needs containers and PostgreSQL, and is a v0.1.0 research preview. App connections go through a service that n8n hosts by default, and usage-data sharing is on by default.

**When to Choose**: You want an agent that logs in, fills in forms, and pays on your behalf, and the approval trail matters more to you than channel count.

`TypeScript` · `Apache-2.0` · [n8n-io/nod](https://github.com/n8n-io/nod) · ![Stars](https://img.shields.io/github/stars/n8n-io/nod?style=flat-square)

---

#### OpenHuman

> **Concept**: A Rust harness that is both a desktop app and an embeddable library, built to run many agents in one process.

**Architecture**: Strictly layered crates: `openhuman-core` → `embed` → `tinyhumans` → `rpc` → app, CLI, or TUI. Features are modules on an internal bus and load on demand. One `Runtime` hosts any number of agents, each with its own model, tools, and sandbox mode. Large tool results are compressed or replaced by a searchable handle. Commands can run in a Landlock/bubblewrap jail or in Docker.

**Key Trade-off**: Density at the cost of cautious defaults. The project claims 500+ agents on a $10 VPS (its own benchmark). The autonomy policy, which includes most of the approval gate, is off by default because the docs assume the agent already runs in a container. GPL-3.0 also restricts embedding in closed-source products.

**When to Choose**: You are building a product with one agent per customer, or want a fast desktop agent and are comfortable turning on the approval policy yourself.

`Rust` · `GPL-3.0` · [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) · ![Stars](https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat-square)

---

#### Osaurus

> **Concept**: A native Swift agent for Apple Silicon Macs. Memory, tools, and identity stay on the Mac, and models are interchangeable.

**Architecture**: Local inference runs on MLX, and cloud providers are optional. An Orchestrator routes requests but never holds file, browser, or sandbox tools itself. Custom agents run a loop with explicit `todo`, `clarify`, and `complete` tools. Code runs in a Linux VM built on Apple's Containerization framework, with one container per agent. Before a cloud request, an on-device filter replaces names, keys, and other secrets with placeholders, and blocks the request if something leaks.

**Key Trade-off**: Deep macOS integration at the cost of portability. It needs macOS 15.5+ on Apple Silicon, and the sandbox needs macOS 26+.

**When to Choose**: You use a Mac, want to work offline with local models, and want Calendar, Mail, and Notes as native tools.

`Swift` · `MIT` · [osaurus-ai/osaurus](https://github.com/osaurus-ai/osaurus) · ![Stars](https://img.shields.io/github/stars/osaurus-ai/osaurus?style=flat-square)

---

### Mobile

#### ClawDroid

> **Concept**: A native Android APK with an embedded Go backend, forked from PicoClaw. The entire agent runs on-device, with no server needed.

**Architecture**: Kotlin/Jetpack Compose frontend + Go backend compiled as a native library inside the APK. Local WebSocket at `ws://127.0.0.1:18793`. 40+ tools organized by category (alarm, calendar, contacts, communication, media, navigation, device control, settings, web). Accessibility service for device automation.

**Key Trade-off**: True on-device execution at the cost of limited compute. Your phone's CPU is running the agent loop.

**When to Choose**: You want an AI assistant as a native Android app that works without any server, and can be set as your default digital assistant.

`Go/Kotlin` · `MIT` · [KarakuriAgent/clawdroid](https://github.com/KarakuriAgent/clawdroid) · ![Stars](https://img.shields.io/github/stars/KarakuriAgent/clawdroid?style=flat-square)

---

#### DroidClaw

> **Concept**: Turn old phones into AI agents. Give it a goal; it reads the screen via ADB accessibility tree, thinks, taps.

**Architecture**: Perception-reasoning-action loop. Parses ADB accessibility tree (falls back to screenshot vision for WebViews/Flutter/games). Three execution modes: Interactive (LLM reasoning per step), Workflows (JSON templates, AI-powered), Flows (YAML, deterministic, no LLM). Stuck loop detection + drift detection for resilience.

**Key Trade-off**: Works with any app without API integration at the cost of speed and reliability. Screen-reading is inherently fragile.

**When to Choose**: You want to automate Android apps that have no API (messaging, social media, legacy apps) using a $30 old phone.

`TypeScript` · `No LICENSE file` · [unitedbyai/droidclaw](https://github.com/unitedbyai/droidclaw) · ![Stars](https://img.shields.io/github/stars/unitedbyai/droidclaw?style=flat-square)

---

### Other Languages

#### Autobot

> **Concept**: Written in Crystal, which pairs Ruby-like syntax with compiled speed. The README cites a 3MB binary, ~5MB of RAM, and startup under 20ms. Commands run in a kernel-enforced sandbox.

**Architecture**: Commands run inside Docker or bubblewrap mount namespaces, so files outside the workspace do not exist for the agent. A cron job publishes an `InboundMessage` to the event bus with `channel: "system"`, which triggers a full agent turn. Sessions are JSONL, with memory consolidation at a 50-message window. Channels are Telegram, Slack, WhatsApp, and Zulip.

**Key Trade-off**: Low resource use at the cost of Crystal's small community, which makes contributors hard to find. The v0.9.1 binary is about 3MB on macOS but 9-10MB on Linux.

**When to Choose**: You want to run dozens of isolated bot instances on a single machine, and you appreciate Ruby-like syntax with C-like performance.

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **Concept**: An "agent factory" in one Go binary. It hosts many agents for many users, each with its own personality, memory, skills, and channels.

**Architecture**: The agent loop in `internal/agent/loop.go` has grown to about 4,500 lines. Everything except skill folders lives in a database: SQLite by default, or Postgres with Redis for several replicas. Bots connect to nine chat services, including Telegram, Slack, WhatsApp, WeChat, and Feishu. Code can run in Docker, E2B, or BoxLite sandboxes. A learner turns tasks with several tool calls into skills, and plugins run as JSON-RPC subprocesses. It exposes an OpenAI-compatible API for use as a backend.

**Key Trade-off**: Easy multi-user hosting at the cost of an open license. FastClaw uses its own Community License: Apache-2.0 plus terms that require a commercial license to host it for other organizations or to remove its branding. On self-hosted installs, commands run on the host unless you enforce the sandbox.

**When to Choose**: You want to give agents to your own team or product users from a single binary, and the license terms fit your use.

`Go` · `FastClaw Community License` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

---

### Runtime & Hosting

#### OpenShell

> **Concept**: Not an agent but the layer underneath one. Started at NVIDIA, now a CNCF project, and the sandbox NemoClaw is built on.

**Architecture**: Rust. A gateway manages policies and sandbox lifecycles. Each agent runs under Landlock and seccomp, and its only way out is a connection to a trusted supervisor. The supervisor checks every request against policy and adds real credentials only for approved endpoints; the agent sees placeholders. Before a policy change is approved, a Z3-based prover checks whether it widens access and blocks auto-approval if it does. Runs on Docker, Podman, Kubernetes, or MicroVMs.

**Key Trade-off**: Enforcement that works for any agent, at the cost of another control plane to operate. It has no agent loop, memory, or channels of its own, and Windows support is experimental.

**When to Choose**: You already have an agent and need auditable control over which files, hosts, and credentials it can reach.

`Rust` · `Apache-2.0` · [ai-openshell/openshell](https://github.com/ai-openshell/openshell) · ![Stars](https://img.shields.io/github/stars/ai-openshell/openshell?style=flat-square)

---

#### moltworker

> **Concept**: Cloudflare's proof of concept for running OpenClaw without a machine of your own. The gateway runs in a Cloudflare Sandbox container behind a Worker.

**Architecture**: The Worker proxies traffic to one container (½ vCPU, 4 GiB). State is saved to R2 as snapshots and restored on start. A cron trigger fires every minute, reads OpenClaw's job list, and wakes the container for upcoming jobs. Cloudflare Access protects the admin UI, and Browser Rendering supplies the browser.

**Key Trade-off**: Hosting without a server at the cost of support and freshness. The README calls it experimental and unsupported, the last push was in May 2026, and it pins OpenClaw 2026.3.23-2. The README estimates about $34.50 a month for a container that runs 24/7.

**When to Choose**: You want to try an always-on OpenClaw on Cloudflare, or need a reference for hosting an agent on Workers and Containers.

`TypeScript` · `Apache-2.0` · [cloudflare/moltworker](https://github.com/cloudflare/moltworker) · ![Stars](https://img.shields.io/github/stars/cloudflare/moltworker?style=flat-square)

---

## Cross-Cutting Comparisons

### Security Models

| Approach | Frameworks | How It Works |
|---|---|---|
| **WASM Sandbox** | IronClaw, OpenFang | Tools run in sandboxed WASM — credentials injected at host/guest boundary |
| **Kernel Sandbox (Landlock+seccomp)** | NemoClaw (OpenClaw, Hermes, and others), OpenShell (any agent) | Landlock LSM + seccomp + network namespaces via NVIDIA OpenShell. Per-binary network policies |
| **Container Isolation** | NanoClaw, Moltis, Agent Zero, nod, moltworker | Per-session containers on NanoClaw (Docker) and Moltis (Docker, Podman, or Apple Container). NanoClaw's credential gateway keeps keys outside containers. Agent Zero, nod, and moltworker isolate one shared workspace rather than each session |
| **Multi-layer (default-on)** | ZeptoClaw, NullClaw | ZeptoClaw: 6 sandbox options + 9 security layers. NullClaw: tiered auto-detection (Landlock → Firejail → Bubblewrap → Docker) |
| **Kernel Enforcement** | Autobot | Mount namespaces via bubblewrap (OS-level, not application-level) |
| **Command Approval** | OpenClaw, Hermes, ZeroClaw, OpenCrabs, goose, LobsterAI | Allowlists and user approval gates. ZeroClaw asks for medium-risk actions and blocks high-risk ones. Hermes adds SSRF protection + OSV malware scanning. goose and OpenCrabs approve automatically by default |
| **Process Isolation** | TinyClaw | Each messaging channel runs as a forked child process |
| **Hardware Isolation** | MimiClaw | FreeRTOS on dedicated microcontroller — no shared OS |
| **Platform sandbox (Seatbelt / bubblewrap / Landlock)** | MicroClaw, ZeroClaw, QwenPaw, OpenHuman, AstrBot, nanobot, PicoClaw, CowAgent, JiuwenSwarm | OS-level limits on shell commands. On by default in MicroClaw. ZeroClaw and AstrBot use whatever the host offers, possibly nothing. Opt-in on nanobot, PicoClaw, and CowAgent; off in the JiuwenSwarm config template we read |
| **Virtual Machine** | MagenticLite, Osaurus | Code runs in a separate Linux VM: QEMU (Quicksand) or Apple Containerization |
| **Server-side authorization** | Cloudflare OS, nod | Every external action passes a policy layer outside the model. Cloudflare OS simulates and queues approvals; nod must match the action to the user's own words |

### Channel Coverage

| Channels | Frameworks |
|---|---|
| **40+** | OpenFang (archived) |
| **25+** | OpenClaw, ZeroClaw (30+ per its README) |
| **14-29** | Hermes Agent (21), PicoClaw (19), NanoClaw (19), NullClaw (19), AstrBot (18), nanobot (18), QwenPaw (18), OpenHuman (14) |
| **5-13** | Octop (12), ZeptoClaw (10), FastClaw (9), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Moltis (8), Osaurus (7), ClawDroid (6), OpenCrabs (5), MicroClaw (5), CowAgent |
| **1-4** | Autobot (4), SupaClaw (4), TinyClaw (3), MimiClaw (Telegram, Feishu, WebSocket), IronClaw (Telegram, Slack), nod (Telegram, WhatsApp), BabyClaw, TrinityClaw, goose (Telegram) |

### LLM Provider Strategy

| Strategy | Frameworks | How |
|---|---|---|
| **Provider-agnostic (30+)** | Hermes Agent | More than 30 provider plugins, live `/model` swap, no restart |
| **Native multi-provider** | ZeroClaw (about 20), NullClaw (50+), PicoClaw (30+) | Direct provider integrations with config-driven selection |
| **Mixed native + compatible** | ZeptoClaw (18), OpenFang (27), AstrBot (10+), MicroClaw | Core providers native, rest via OpenAI-compatible API |
| **Multi-provider with fallback** | OpenCrabs | A fallback chain you define in config; any configured provider can be in it |
| **Claude-primary + compatible** | NanoClaw | Claude Agent SDK by default. Codex, Cursor, and OpenCode are optional runtimes, and Ollama works through its Anthropic-compatible endpoint |
| **LiteLLM abstraction** | TrinityClaw, Agent Zero | Python LiteLLM for multi-provider routing |
| **Vercel AI SDK** | SupaClaw | TypeScript multi-provider via Vercel |
| **Built-in local models** | Osaurus (MLX), goose (in-process), QwenPaw (own QwenPaw-Flash models) | Inference runs inside or alongside the app; cloud providers are optional |
| **OpenAI-compatible endpoints** | MagenticLite | Separate endpoints for the planner and the browser model |

### Memory & Learning

| Approach | Frameworks | Description |
|---|---|---|
| **Closed learning loop** | Hermes Agent | Auto skill creation → skill self-improvement → user modeling |
| **Self-modification** | OpenCrabs | Agent edits own source, rebuilds, hot-restarts |
| **Dynamic skill generation** | TrinityClaw | Agent writes new tools, validated by AST |
| **Personality evolution** | BabyClaw, HermitClaw | Cron rewrites identity; hierarchical reflection |
| **Dream/consolidation** | nanobot | A periodic job reviews summarized conversations and updates long-term memory. OpenClaw removed its similar feature in December 2026 |
| **Vector + FTS hybrid** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + vector embeddings |
| **Evidence-based skill updates** | CowAgent, JiuwenSwarm, nod, PicoClaw (opt-in) | Skills or saved steps are revised from real task results. CowAgent snapshots first, so changes can be undone |
| **Markdown knowledge base** | QwenPaw, CowAgent | Conversations are distilled into linked, human-editable Markdown |
| **Static skills** | All others | Skills created by humans, executed by agent |

### Deployment Targets

| Target | Frameworks |
|---|---|
| **Bare metal ($5-10)** | MimiClaw (ESP32-S3 ~$5), PicoClaw ($10), NullClaw |
| **$10 hardware** | PicoClaw (LicheeRV-Nano) |
| **Android device** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **$5 VPS** | Hermes (Modal hibernation), NullClaw, Autobot |
| **Docker** | Most (OpenClaw, NanoClaw, Moltis, ZeptoClaw...) |
| **Serverless / Cloud workspace** | Hermes (Modal serverless, Daytona workspace), SupaClaw (Supabase Edge) |
| **Enterprise sandbox** | NemoClaw (deploys several agents into NVIDIA OpenShell), OpenShell (wraps any agent) |
| **HPC cluster** | Hermes (Singularity plugin) |
| **Desktop native** | OpenClaw (macOS, Windows, Linux, iOS, Android), Hermes (desktop and mobile), Moltis (desktop and mobile), OpenCrabs, OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (macOS only) |
| **Serverless (Supabase)** | SupaClaw (Edge Functions + pg_cron, dashboard for management) |
| **Cloudflare Workers** | moltworker (OpenClaw in a Sandbox container), Cloudflare OS |
| **Kubernetes** | DeerFlow (sandbox pods), OpenShell (Helm), NemoClaw, Octop (Helm), FastClaw (Helm) |
| **Phone as remote control** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (same platforms, public beta) |

---

## By Popularity

Sorted by GitHub stars (live badges above, snapshot below for reference).

| # | Project | Lang | Category | Latest release | Stars (Dec 2026) |
|---|---------|------|----------|----------------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | Full Platform | v2026.12.20 (2026-12) | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | Self-improving | v1.1.0 (2026-12) | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | Super agent harness | v2.2.0 (2026-11) | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | Desktop / embeddable | v1.64.0 (2026-12) | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | Lightweight | v0.5.1 (2026-12) | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM Chatbot | v4.30.5 (2026-12) | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | Self-improving | 2.3.1 (2026-12) | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | Embeddable harness | v0.64.15 (2026-10) | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | Multi-channel assistant | v2.3.1 (2026-12) | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust Native | v0.9.1 (2026-12) | ~34K |
| 11 | [NanoClaw](https://github.com/nanocoai/nanoclaw) | TypeScript | Lightweight | v2026.11.0 (2026-11) | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | Embedded | v0.3.1 (2026-07) | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | Rust | Security harness | v0.1.2 (2026-12) | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | Agent sandbox runtime | v0.1.14 (2026-12) | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | Full Linux computer | v2.16 (2026-11) | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (archived) | Rust | Agent OS | v0.6.9 (2026-05) | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | Multi-user | v1.0.3b14 (2026-12) | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | Privacy-first | v1.4.1 (2026-09) | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | Capability security | — (2026-12) | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | Small models | v0.2.1 (2026-05) | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClaw hosting | — (2026-03) | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOS native | 1.0.25 (2026-12) | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | Embedded | v2026.5.29 (2026-05) | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | Errand agent | v0.11.3 (2026-12) | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | Desktop + mobile | 2026.12.22 (2026-12) | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | Distributed swarm | v0.2.10 (2026-12) | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | Bare-metal | v0.1.1 (2026-03) | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | Multi-agent | v0.0.20 (2026-03) | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | Auditable | 20261023.01 (2026-10) | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | Mobile | v0.5.3 (2026-02) | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | Zero-dependency | v1.7.8 (2026-12) | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | Self-modifying | v0.6.2 (2026-12) | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | Durable server + SDK | v1.8.7 (2026-12) | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | Security-first | v0.9.2 (2026-04) | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | Autonomous creature | — (2026-02) | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | Serverless | — (2026-03) | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | Efficient | v0.9.1 (2026-10) | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | 0.4.1 (2026-03) | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | Minimal | — (2026-02) | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | Dynamic skills | — (2026-11) | ~12 |

"—" means the project has published no releases; the month is then that of its last commit.

---

## Decision Framework

### "I want the most popular, most complete agent"
→ **OpenClaw** — native apps, largest community and plugin ecosystem

### "I want it to learn and improve itself"
→ **Hermes Agent** — closed learning loop, 30+ providers, serverless deployment

### "I want maximum security"
→ **IronClaw** (WASM sandbox) or **ZeptoClaw** (9-layer default security)

### "I want the smallest possible binary"
→ **NullClaw** (4-6MB, Zig) or **Autobot** (3MB on macOS, 9-10MB on Linux, Crystal)

### "I want to run it on cheap hardware ($5-10)"
→ **MimiClaw** (ESP32-S3, ~$5) or **PicoClaw** ($10 Go binary)

### "I want to understand every line of code"
→ **BabyClaw** (one 628-line file) or **NanoClaw** (one host process, ~40K lines)

### "I want autonomous agents that work 24/7"
→ **MicroClaw** (scheduled work that survives restarts) or **HermitClaw** (autonomous creature)

### "I want zero infrastructure"
→ **SupaClaw** (Supabase-native) or **BabyClaw** (single file)

### "I want it on my Android phone"
→ **ClawDroid** (native APK) or **DroidClaw** (ADB automation)

### "I need Chinese platform support"
→ **AstrBot** (QQ, WeChat, WeCom, DingTalk, Feishu), **QwenPaw** (18 channel plugins, Apache-2.0), or **nanobot** (18 channels, MIT)

### "I want a major company or foundation behind it"
→ **goose** (Linux Foundation), **OpenShell** (CNCF), **DeerFlow** (ByteDance), or **QwenPaw** (Alibaba)

### "I want a desktop app, not a chat bot"
→ **goose** (cross-platform), **LobsterAI** (Office work plus phone control), or **Osaurus** (Mac, offline)

### "I already have an agent and need somewhere safe to run it"
→ **OpenShell** (sandbox and egress policy), **NemoClaw** (the same sandbox, deployed from YAML), or **moltworker** (OpenClaw on Cloudflare, experimental)

### "Several people will share it"
→ **Octop** (household or small team) or **Cloudflare OS** (whole company)

---

## Contributing

This is an opinionated architecture guide, not an exhaustive list. To suggest an addition:

1. The framework must be open-source
2. It must have a meaningfully different architecture from existing entries
3. Open an issue with: concept (1 sentence), architecture (how the agent loop works), key trade-off

PRs that add "yet another link" without architectural analysis will be closed.

---

*Last updated: December 24, 2026*
