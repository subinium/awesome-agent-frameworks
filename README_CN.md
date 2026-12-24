[English](README.md) | **中文** | [日本語](README_JA.md) | [한국어](README_KO.md)

# Awesome Agent Frameworks

一份以架构为核心的开源个人 AI Agent 生态指南（"Claw"家族）。

这不是链接合集。每个条目都会说明**它解决什么问题、如何解决、以及为什么这种方式值得关注**。

---

## 目录

- [如何阅读本指南](#如何阅读本指南)
- [起源故事](#起源故事)
- [架构全景图](#架构全景图)
- [按类别浏览](#按类别浏览)
  - [全功能平台](#全功能平台)
  - [轻量级](#轻量级)
  - [Rust 原生](#rust-原生)
  - [嵌入式 / 边缘端](#嵌入式--边缘端)
  - [独特范式](#独特范式)
  - [Python 生态](#python-生态)
  - [桌面端](#桌面端)
  - [移动端](#移动端)
  - [其他语言](#其他语言)
  - [运行时与托管](#运行时与托管)
- [横向对比](#横向对比)
  - [安全模型](#安全模型)
  - [渠道覆盖](#渠道覆盖)
  - [LLM 供应商策略](#llm-供应商策略)
  - [记忆与学习](#记忆与学习)
  - [部署目标](#部署目标)
- [按热度排名](#按热度排名)
- [选型指南](#选型指南)
- [参与贡献](#参与贡献)

---

## 免责声明

本指南描述的是**架构与设计意图**，不保证所有功能都能正常运行。

**验证范围**：我们克隆了所有仓库并阅读了源码，验证了仓库是否存在、许可证文件、主要编程语言以及结构性声明（文件数量、模块组织、trait 定义）。我们**没有**编译二进制文件、运行测试或验证运行时行为。性能数据（二进制大小、内存占用、启动时间）均引用自项目 README，非独立测量。渠道和工具数量基于代码定义，非实际集成确认。

**代码行数与数字声明**：许多项目在宣传时会选择性使用指标。所谓"约 4K 行代码"可能仅指核心子集，而完整代码库可能是其 10-50 倍。"零 unsafe 代码"可能意味着 workspace 级别的 deny 配合个别 crate 的例外。我们在发现这类细微差别时会标注，但可能有所遗漏。

**主观评价与修饰语**："最具可审计性"或"为最大安全性而设计"等表述反映的是设计意图和在此生态中的相对定位，并非绝对基准。我们没有进行正式的安全审计或性能对比测试。

**许可证警告**：两个项目（HermitClaw、DroidClaw）在我们审计时没有 LICENSE 文件。缺少许可证文件意味着无论口头声明如何，代码在法律上都是"保留所有权利"。使用前请自行检查仓库。

**时效性**：Star 数量和版本号均为快照数据。每个条目上方的 shields.io 徽章是实时的。"按热度排名"表格为某一时间点的参考。2026 年 12 月新增的条目，均以 2026 年 12 月 24 日各仓库的默认分支为准进行核对。

**无隶属关系**：本指南不受任何所列项目的背书或隶属。如果你是维护者且认为某处描述不准确，请提交 issue。

---

## 如何阅读本指南

每个框架条目遵循以下结构：

> **概念** — 一句话描述核心思想。
>
> **架构** — Agent 循环、工具和状态管理的运作方式。
>
> **核心取舍** — 该框架优化了什么，又牺牲了什么。
>
> **适用场景** — 在什么情况下它是最佳选择。

---

## 起源故事

2025 年 11 月，Peter Steinberger 发布了 **Clawdbot** — 一个跨消息渠道运行的个人 AI 助手。2026 年 1 月更名为 **OpenClaw**，随后成为 GitHub 上增长最快的开源项目之一。

社区反应两极分化。有人非常喜欢，也有人认为数十万行 TypeScript 对于一个个人助手来说过于臃肿。三个月内，数十个替代方案涌现，每个都做出了不同的取舍：

- "如果把它精简到一个小巧、可审计的核心呢？" → NanoClaw
- "如果它能运行在 5 美元的微控制器上呢？" → MimiClaw
- "如果 Agent 能自我进化呢？" → Hermes Agent
- "如果数据库本身就是 Agent 呢？" → SupaClaw
- "如果它是一个生物，而不是一个工具呢？" → HermitClaw

2026 年，大型厂商也陆续跟进。阿里巴巴（QwenPaw）、腾讯云（Octop）、网易有道（LobsterAI）和华为（JiuwenSwarm）推出了各自的助手，NVIDIA（OpenShell、NemoClaw）和 Cloudflare（moltworker、Cloudflare OS）则专注于 Agent 在哪里运行、可以接触什么。

本指南就是对这一设计空间的系统梳理。

---

## 架构全景图

```
  Footprint          Small ◄──────────────────────► Large
                     │                                │
  ┌──────────────────┼────────────────────────────────┤
  │                  │                                │
  │  Embedded/Edge   │          Server/Cloud          │
  │                  │                                │
  │  NullClaw  678KB │  nanobot ··· NanoClaw          │
  │  MimiClaw  ~2MB  │  BabyClaw · TinyClaw           │
  │  Autobot   2MB   │  Hermes ··· AstrBot            │
  │  PicoClaw  ~8MB  │  TrinityClaw · SupaClaw        │
  │  ZeptoClaw ~6MB  │  HermitClaw                    │
  │                  │                                │
  │  ZeroClaw  ~9MB  │  MicroClaw · OpenCrabs         │
  │  FastClaw (Go)   │  NemoClaw (OpenClaw wrapper)   │
  │                  │  Moltis ···· IronClaw           │
  │                  │  OpenFang ·· OpenClaw           │
  │                  │  DeerFlow · JiuwenSwarm        │
  │                  │  QwenPaw · Octop · CowAgent    │
  │                  │  Agent Zero · Cloudflare OS    │
  │                  │                                │
  │  ◄── Rust/Zig/C/Go ──►  │  ◄── TS/Python ──►     │
  │  compile to binary       │  need runtime          │
  ├──────────────────┼────────────────────────────────┤
  │  Desktop app     │  goose · OpenHuman · Osaurus   │
  │                  │  LobsterAI · MagenticLite · nod│
  ├──────────────────┼────────────────────────────────┤
  │  Hosts other     │  OpenShell · moltworker        │
  │  agents          │  (NemoClaw builds on OpenShell)│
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

**阅读方式**：左侧 = 编译型单二进制 Agent，按体积排序。右侧 = 依赖运行时的 Agent。底部轴线标注了具有学习 / 自我进化能力的 Agent。下方区域列出了桌面应用，以及用来承载其他 Agent 的底层。

---

## 按类别浏览

### 全功能平台

#### OpenClaw

> **概念**：开山之作。采用 Hub-and-Spoke 网关架构，将 22+ 渠道的消息通过带有重试/回退逻辑的执行管线进行路由。

**架构**：大型 TypeScript Monorepo（我们的源码审计测量约 200K 行 .ts/.js 文件；社区引用约 500K 但未经证实）。消息通过 18789 端口的 Gateway WebSocket 进入。执行管线处理队列策略、重试/回退和技能解析（优先级系统：workspace → 内置 → 插件）。状态管理和记忆索引由内部处理。

**核心取舍**：以复杂度为代价换取最全面的功能覆盖。代码库庞大到无法由单人完整审查。`openclaw doctor --fix` 命令的存在就是因为系统有很多故障模式。

**适用场景**：你需要一个生产就绪的助手，具备原生 iOS/Android 应用、语音唤醒、实时画布、浏览器端引导流程，以及生态中最大的社区。

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **概念**：不是 Agent — 而是一个安全外壳。将 OpenClaw 运行在 NVIDIA OpenShell 中，提供内核级沙箱和托管的 NVIDIA 推理服务。

**架构**：NemoClaw 是一个 OpenClaw 插件 + CLI 编排器，不是独立的 Agent。它通过 NVIDIA OpenShell 创建 Landlock + seccomp + 网络命名空间沙箱，将推理路由到 NVIDIA Nemotron 模型（120B/253B/49B/30B），并强制执行逐二进制的网络策略（例如，Claude Code 只能向 `api.anthropic.com/v1/messages` 发送 POST 请求）。SSRF 防护验证完整的 IPv4/IPv6 CIDR 范围。沙箱镜像通过 SHA256 摘要固定。没有 Agent 循环 — 那部分在 OpenClaw 中。

**核心取舍**：以需要 OpenClaw + NVIDIA OpenShell 作为前置条件为代价换取企业级内核隔离。不是独立运行的。

**适用场景**：你在受监管或安全敏感的环境中运行 OpenClaw，需要 Landlock/seccomp 隔离、细粒度网络出口控制和托管 NVIDIA 推理。Alpha 状态 — 根据其自身文档尚未达到生产就绪。

`TypeScript` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

---

#### DeerFlow

> **概念**：字节跳动的“超级 Agent 外壳”。主 Agent 规划长时间任务，把部分工作交给子 Agent，并在可替换的沙箱中执行。

**架构**：2.0 版基于 LangChain/LangGraph 从零重写，与 v1 不共享代码。`create_agent()` 图外面包裹着多层中间件：循环检测、token 预算、摘要、子 Agent 限制、工具结果清洗等。内置 8 种沙箱供应方（`local`、`aio`、`vefaas`、`opensandbox`、`e2b`、`boxlite`、`boxd`、`tenki`）。本地供应方面向文件工具；需要 Bash 的工作流应使用隔离的供应方。支持 9 个聊天渠道，以及由 GitHub webhook 触发的 Agent。

**核心取舍**：以更重的运维负担（网关、前端、nginx、沙箱镜像）换取处理长任务的深度。运行时工具审批默认关闭，项目文档也把 Gateway 管理员账号视同拥有宿主机代码执行权限。

**适用场景**：你需要长时间运行、可拆分给子 Agent 的调研、编码和内容任务，并且能在可信网络中运维多服务部署。

`Python` · `MIT` · [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · ![Stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square)

---

#### JiuwenSwarm

> **概念**：openJiuwen 社区的群体 Agent，平台背后是华为。Leader 拆解任务并组建团队，Teammate 可以运行在其他进程或其他机器上。

**架构**：Python 编写，是 JiuwenClaw 的后续项目。团队通信可选进程内或 ZeroMQ（`pyzmq`），因此 Leader 和 Teammate 可以部署在不同主机上。Swarmflow 用 Python 脚本描述确定性的多阶段工作流。技能根据真实任务中收集的证据进化，Auto Harness 则对外壳本身进行基准测试并加以修改。自带的 `jiuwenbox` 沙箱叠加使用 bubblewrap、Landlock 和 seccomp。

**核心取舍**：以更谨慎的配置为代价换取真正的多机协作。README 称工具默认会请求批准，但我们读到的随包 `config.yaml` 中，`permissions.enabled` 和 `sandbox.enabled` 均为 `false`。请检查实际生效的配置。分布式模式下，每个渠道只允许一个活动会话。

**适用场景**：你需要跨机器协作的 Agent，或者身处华为生态（小艺渠道、鸿蒙 PC 版、华为云 MaaS）。

`Python` · `Apache-2.0` · [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) · ![Stars](https://img.shields.io/github/stars/openJiuwen-ai/jiuwenswarm?style=flat-square)

---

#### Cloudflare OS

> **概念**：Cloudflare 内部使用的 AI 工作环境，现已开源。Agent 以及它们编写的小应用（“gadget”）只能通过基于能力（capability）的 Gatekeeper 访问外部服务。

**架构**：构建于 Workers、Durable Objects 和 Dynamic Workers 之上，也可以借助开源的 `workerd` 运行在自己的服务器上。Agent 采用 Code Mode：通过编写并执行短程序来完成工作。仓库包含 22 个 `gatekeeper-*` 包（GitHub、Google、Slack、Notion、Home Assistant、MCP 等）。Gatekeeper 只开放你选定的资源，记录每一次操作，并对副作用进行*模拟*，这样在审批排队期间 Agent 仍能继续工作。

**核心取舍**：以接受 Workers 编程模型为代价换取异步审批和按用户隔离的应用。它面向公司而非个人设计，目前标注为早期访问阶段。

**适用场景**：你希望非技术同事也能创建和分享由 AI 编写的小应用，同时不给 Agent 宽泛的凭证。

`TypeScript` · `Apache-2.0` · [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os) · ![Stars](https://img.shields.io/github/stars/cloudflare/cloudflare-os?style=flat-square)

---

### 轻量级

#### NanoClaw

> **概念**：容器沙箱化的助手，核心精简。无配置文件 — 直接 fork 源码并通过 Claude Code 修改。

**架构**：`src/` 中约 20 个核心 TypeScript 源文件（含测试和技能共 70+ 文件）。每个聊天会话运行在独立的 Docker 容器中（macOS 上使用 Apple Container 实现近乎即时启动）。通过 OneCLI Agent Vault 处理凭证，API 密钥不进入容器。状态基于文件系统 IPC（`data/ipc/{group}/` 中的 JSON 文件）。主要通过 Agent SDK 使用 Claude，同时支持通过 Ollama 及 API 代理使用本地模型。

**核心取舍**：以可升级性为代价换取简洁和安全。每个 fork 有意地走向分化 — "定制化，而非膨胀化。"

**适用场景**：你想要一个小巧、可审计的代码库，具备强大的容器隔离能力，且你更习惯直接修改源码而非编写配置文件。

`TypeScript` · `MIT` · [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/qwibitai/nanoclaw?style=flat-square)

---

#### nanobot

> **概念**：用约 4,000 行 Python 实现 OpenClaw 99% 的功能。有学术背景（港大数据智能实验室）。

**架构**：`nanobot/` 是一个包含 18+ 子目录的 Python 包（agent、channels、providers、skills、security 等，共 97+ Python 文件）。项目声称"约 4K 行核心代码"，但这仅计算 Agent 循环子集（通过 `core_agent_lines.sh` 验证，该脚本明确排除了 commands、providers、security 和 templates）。支持端到端流式传输和 Anthropic prompt caching。"Dream"两阶段记忆将实时对话与整合后的长期知识分离。

**核心取舍**：Agent 循环核心精简，但外围代码库较大。所谓"4K 行代码"指的是可审计的核心部分，而非整个项目。

**适用场景**：你想要一个 Python 原生的 Agent，小到可以在一个下午读完，具备强大的多渠道支持（12+ 渠道，包括中文平台）和学术严谨性。

`Python` · `MIT` · [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · ![Stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square)

---

#### BabyClaw

> **概念**：基于 Claude Agent SDK 的单个 JavaScript 文件。Agent 的人格会进化 — 每 3 天一个 cron 任务分析通信模式并重写 Agent 的身份定义。

**架构**：所有代码都在 `index.js` 中。三层持久化：`state.json`（当前状态）、按日期命名的 Markdown 文件（历史记录）、滚动 50 条记录的 `recent.md`。四个内置 cron 任务分别处理人格进化、模式检测、技能建议和每日摘要。

**核心取舍**：以牺牲一切为代价换取极致简洁。单渠道（Telegram）、单供应商（Claude）、无数据库。

**适用场景**：你想要一个绝对最简的 Agent，并且对人格进化机制感兴趣。

`JavaScript` · `MIT` · [yogesharc/babyclaw](https://github.com/yogesharc/babyclaw) · ![Stars](https://img.shields.io/github/stars/yogesharc/babyclaw?style=flat-square)

---

### Rust 原生

#### ZeroClaw

> **概念**：七个 Rust trait 定义整个系统。通过配置文件切换任意组件。从 ESP32 固件到云端均可部署。

**架构**：核心系统以 Rust trait 定义（providers、channels、tools、memory、tunnels、peripherals）。全部使用编译期多态 — 零运行时开销。配置驱动的组件切换意味着你通过 TOML 而非代码修改来选择使用哪些实现。密钥静态加密。CI 中包含 129+ 安全测试。

**核心取舍**：以贡献者门槛为代价换取 Rust 的编译期保证和零开销。扩展它需要懂 Rust。

**适用场景**：你需要最广泛的部署范围（从 ESP32 到云端），最小的资源占用（<5MB 内存、<10ms 启动、8.8MB 二进制），且不介意使用 Rust。

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **概念**：隐私优先。凭证永远不会进入guest WASM 内存。每个请求和响应都会被扫描是否泄露。

**架构**：WASM 沙箱管线：WASM → 白名单 → 泄露扫描 → 凭证注入 → 执行 → 泄露扫描 → WASM。专用安全层负责提示词注入防御。Trait 系统在 ZeroClaw 模型基础上扩展了额外能力（数据库、嵌入、网络策略）。WASM capabilities 控制资源访问。

**核心取舍**：以 WASM 沙箱化和双重泄露扫描带来的性能开销为代价换取最大安全性。

**适用场景**：你处理敏感数据，需要 WASM 级别的隔离和凭证边界强制。由 NEAR AI 支持。

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **概念**：一个"Agent OS"，内置 7 个 24/7 自主运行的"Hands"，无需人类提示即可工作。

**架构**：14 个 Rust crate：kernel、runtime、api、channels、memory、types、skills、hands、extensions、wire、cli、desktop、migrate、xtask。7 个内置 Hands（Clip、Lead、Collector、Predictor、Researcher、Twitter、Browser）是始终在线的自主 Agent — 不等待用户消息。自定义 OFP P2P 协议，使用 HMAC-SHA256 双向认证。WASM 双重计量沙箱，带有 Merkle 哈希链审计和污染追踪。

**核心取舍**：在 Rust 生态中具有较大的范围（项目声称 137K 行代码、40 个渠道适配器、26-27 个供应商 — 上游来源有差异），复杂度接近 OpenClaw。

**适用场景**：你需要主动工作（而非仅被动响应）的自主 Agent，对安全性要求严格（16 个独立安全系统），并且想要 Tauri 桌面应用。

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **概念**：约 46 个模块化 crate（据项目 README）。为可审计性而设计 — Agent 循环仅约 5,000 行代码。

**架构**：网关模式：用户 → Moltis → 通过 Axum HTTP/WS 连接 LLM 供应商。混合记忆将 SQLite FTS 与向量嵌入结合，实现跨会话召回。XChaCha20-Poly1305 加密配合 Argon2id 密钥派生。语音支持（多个 TTS 和 STT 供应商）。可从检查点创建会话分支。通过 Sigstore 无密钥签名进行签名发布。注意：项目在 workspace 级别设置了 `#[deny(unsafe_code)]`，但在特定 crate 中使用了 `#[allow(unsafe_code)]` 以支持 FFI/WASM 互操作 — 这是常见的 Rust 模式，但如果"零 unsafe"是你的决定性因素则值得注意。

**核心取舍**：以较大的二进制体积（据项目 README 为 44MB — 包含 Web UI + 语音引擎）为代价换取安全性和可审计性。

**适用场景**：你想要 Rust 的安全保证，同时需要语音支持和一个紧凑、可审查的 Agent 循环。

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **概念**：9 层安全防护全部默认开启，零配置即可使用。约 6MB 二进制、每个 workspace 约 6MB 内存。

**架构**：MessageBus 从 Channels → Agent Loop → Provider Stack 进行路由。9 层安全防护全部默认启用：(1) 沙箱（6 种运行时选项）、(2) 提示词注入检测、(3) 密钥泄露扫描、(4) 策略引擎、(5) 输入验证、(6) Shell 黑名单、(7) SSRF 防护、(8) 链式告警（检测写入→执行等危险序列）、(9) 工具审批关卡。

**核心取舍**：以灵活性为代价换取开箱即用的安全性（9 层，而非某些来源声称的 7 层）。支持多租户（每个 workspace 约 6MB，可运行数百个），但对允许的操作有明确约束。

**适用场景**：你为多个用户托管 Agent，需要强大的默认安全性且无需逐租户配置。

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **概念**：自我修改的 Agent。可以编辑自身源码、重新编译并通过 `exec()` 热重启。

**架构**：Brain 系统包含可在对话轮次间实时编辑的文件（SOUL、IDENTITY、USER、AGENTS、TOOLS、MEMORY）。`/rebuild` 将源码克隆到 `~/.opencrabs/source/`，编译后通过 `exec()` 替换当前运行的进程。本地嵌入使用 embeddinggemma-300M（768 维，无需外部 API）。`zeroize` crate 从内存中清除 API 密钥。通过 JSON-RPC 2.0 实现 A2A Protocol（Agent-to-Agent）。

**核心取舍**：以稳定性为代价换取真正的自我修改能力。一个能重写自己的 Agent 也可能搞坏自己。

**适用场景**：你想要一个通过修改自身代码和工具来学习的 Agent，并且喜欢 tmux 风格的 TUI 来管理并行会话。

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **概念**：Rust Agent，具备 16 个渠道适配器（源码审计确认：Telegram、Discord、Slack、Feishu/Lark、IRC、Web、Matrix、DingTalk、Email、iMessage、Nostr、QQ、Signal、WeChat、WhatsApp、ACP）。

**架构**：用 Rust 重写的统一 Agent 循环。内置文档处理（PDF、DOCX、XLSX、PPTX）。ACP（Agent Client Protocol）支持 stdio 服务器模式。包含 MCP 支持。`microclaw doctor` 用于诊断，`microclaw upgrade` 用于自更新。

**核心取舍**：以成熟度为代价换取渠道广度。支持 Telegram、Discord、Slack、Feishu/Lark、IRC、Web、Matrix 等，但项目仍处于 v1.0 之前（v0.1.x）。

**适用场景**：你需要一个同时支持 Feishu/Lark 和中文平台以及西方渠道的 Rust Agent，且不介意使用早期阶段的软件。

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### 嵌入式 / 边缘端

#### NullClaw

> **概念**：678KB 二进制。50+ 供应商、19 个渠道、35+ 工具 — 全部在 1MB 内存以内运行。启动时间 <2ms。

**架构**：Zig 语言，手动 vtable 接口（函数指针表 — 无编译器生成的 trait 对象开销）。`comptime` 元编程避免了 proc macro / codegen 膨胀。SQLite 混合方案：vector BLOBs + FTS5 + BM25。通过单个 `build.zig` 交叉编译到 ARM、x86、RISC-V。分层沙箱自动检测：Landlock → Firejail → Bubblewrap → Docker。

**核心取舍**：以生态成熟度为代价换取极致精简。Zig 的社区规模小于 Rust 或 Go。

**适用场景**：你想要一个极小的 Agent 二进制，从 Raspberry Pi GPIO 控制到 VPS 部署都能运行。

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **概念**：Go 单二进制，可在 10 美元硬件上运行。交叉编译支持 RISC-V、ARM、MIPS、x86。

**架构**：`cmd/` + `pkg/` + `config/` + `web/` 结构。供应商抽象层覆盖 30+ LLM 后端。原生 MCP 集成。参考目标硬件：LicheeRV-Nano（9.90 美元，0.8GHz 单核）。95% 的核心代码由 AI 生成（受 nanobot 架构启发，但用 Go 从零重建）。

**核心取舍**：以功能深度为代价换取硬件可及性。Go 的简洁性使 10 美元部署成为可能，但限制了 Rust 中可用的高级模式。

**适用场景**：你想在廉价硬件上运行 Agent（旧 Android 手机 + Termux、RISC-V 开发板、RPi），且 Go 是你的首选语言。

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **概念**：基于 ESP32-S3 的 C 语言实现，运行 FreeRTOS。无 Linux、无 Node.js、无 Shell。USB 供电即可运行。

**架构**：双核：Core 0 处理 I/O（WiFi、Telegram、WebSocket、串口），Core 1 专门运行 Agent 循环（通过 `xTaskCreatePinnedToCore` 固定）。16MB Flash、8MB PSRAM。ReAct Agent 循环，每轮最多 10 次迭代（每次 LLM 响应最多 4 个并行工具调用）。

**核心取舍**：以有限的算力和渠道为代价换取最低的功耗和成本（5-10 美元开发板，约 0.5W）。

**适用场景**：你想要一个放在桌上、USB 供电、始终在线的实体 AI 设备 — 而不是运行在电脑上的软件 Agent。

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### 独特范式

#### Hermes Agent

> **概念**：唯一具有闭环学习能力的 Agent。复杂任务会自动转化为可复用的技能，并在后续使用中持续改进。

**架构**：同步 `AIAgent` 类执行循环：构建提示词 → 调用 LLM → 分发工具 → 追加结果 → 循环（最多 90 次迭代）。学习闭环：复杂任务触发自动技能创建 → 技能以 agentskills.io 文档存储 → 技能在后续使用中自我修改 → Honcho 辩证法用户建模跨会话构建对用户的理解。6 种终端后端：本地、Docker、SSH、Modal（无服务器）、Daytona（云工作区）、Singularity（HPC）。MCP 一等公民，支持 OAuth 和采样。

**核心取舍**：以打磨程度为代价换取学习能力和灵活性。没有原生应用、没有 GUI — 仅 CLI/TUI + 消息平台。多 LLM 供应商支持（Anthropic、OpenAI、Google、xAI、DeepSeek、Kimi、MiniMax，以及通过 OpenRouter 接入 200+ 模型），支持 `/model` 实时切换（无需重启）。

**适用场景**：你想要一个随时间不断进步的 Agent，可在任何地方运行（笔记本到 5 美元 VPS 再到 HPC 集群），且你更看重模型自由度而非 GUI 精致度。也适用于自训练模型的场景（Atropos RL 管线）。

`Python` · `MIT` · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · ![Stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square)

---

#### HermitClaw

> **概念**：不是工具 — 是一个自主的数字生物。它自己选择研究课题、撰写报告，并在数天和数周内发展出涌现性信念。

**架构**：持续 5 秒循环：上下文 → LLM → 工具 → 存储 → 反思。SHA-512 人格基因组由键盘熵确定性地选择 3 个好奇心领域（50 个选项）、2 种思维风格（16 个选项）、1 种气质（8 个选项）。记忆受 Park et al. 2023 生成式 Agent 论文启发：近期度（指数衰减）+ 重要性（LLM 评分 1-10）+ 相关性（余弦相似度）。层次化反思：depth-0（想法）→ depth-1（模式）→ depth-2+（信念）。

**核心取舍**：以实用性为代价换取哲学上的新颖性。这更接近艺术而非工程。

**适用场景**：你想探索自主 AI 生物是什么样子，而不是构建生产力工具。"一个会做研究的电子宠物。"

`Python` · `No LICENSE file` · [brendanhogan/hermitclaw](https://github.com/brendanhogan/hermitclaw) · ![Stars](https://img.shields.io/github/stars/brendanhogan/hermitclaw?style=flat-square)

---

#### SupaClaw

> **概念**：零守护进程。PostgreSQL 就是应用 — 消息代理、状态存储、调度器、审计日志。Edge Functions 负责计算。

**架构**：Supabase Edge Functions（Deno）用于无状态计算。pg_cron 用于持久化调度（不是自定义调度器 — SQL 保证）。Row Level Security 防止凭证暴露给 Agent。Vercel AI SDK 实现多供应商支持。数据库备份等于完整系统快照。所有执行状态都是可查询的 SQL。

**核心取舍**：以 Supabase 锁定和有限计算能力（Edge Function 限制）为代价换取零基础设施管理。

**适用场景**：你已经在使用 Supabase，想要一个零服务器管理的 Agent。`SELECT * FROM jobs WHERE status = 'failed'` 就是你的调试工具。

`TypeScript` · `MIT` · [vincenzodomina/supaclaw](https://github.com/vincenzodomina/supaclaw) · ![Stars](https://img.shields.io/github/stars/vincenzodomina/supaclaw?style=flat-square)

---

#### TinyClaw (TinyAGI)

> **概念**：按渠道进行进程隔离。每个消息渠道（Discord、Telegram、WhatsApp）以 fork 的子进程运行。SQLite WAL 充当消息代理 — 无需 Redis、无需 RabbitMQ。

**架构**：双运行时：TypeScript（队列管理）、Node.js `fork()`（渠道进程）。Agent 通过 WAL 模式的共享 SQLite 队列通信，保证原子事务。链式执行（Agent A 输出 → Agent B 输入）和扇出并行。死信队列支持 5 次重试。

**核心取舍**：以开销为代价（每个渠道 fork 一个子进程）换取强渠道隔离。

**适用场景**：你想要一个"一人公司"的多 Agent 团队编排器，基于 SQLite 的持久化队列。

`TypeScript` · `MIT` · [TinyAGI/tinyagi](https://github.com/TinyAGI/tinyagi) · ![Stars](https://img.shields.io/github/stars/TinyAGI/tinyagi?style=flat-square)

---

### Python 生态

#### AstrBot

> **概念**：14+ IM 平台、大型插件市场、桌面应用。早于 Claw 生态（最初名为 QQChannelChatGPT，创建于 2022 年 12 月）— 本指南中代码库最成熟的项目。

**架构**：事件总线 + 消息管线（自 2022 年以来经历 3 次大型重构）。插件市场（项目声称 1,000+ 社区插件）。自动上下文压缩。桌面版（AstrBot-desktop）支持 Linux/macOS。WebUI 中集成 Monaco Editor。

**核心取舍**：以 AGPL-3.0 许可证为代价（生态中最严格 — 商用需开源）换取最广泛的平台覆盖和插件生态。

**适用场景**：你需要广泛的 IM 平台覆盖（尤其是中文平台：QQ、企业微信、飞书、钉钉），且需要成熟的插件生态。注意：部分列出的平台（如 WhatsApp）标记为"即将推出"。请注意 AGPL 许可证。

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **概念**："神经系统"架构，具备动态技能生成能力 — Agent 自己编写新工具，通过 AST 解析验证。

**架构**：中央 `app.py` 协调 29 个只读核心技能和一个动态技能目录，Agent 在运行时生成新工具并通过 AST 验证。可通过 CDP 附加到现有 Chrome 会话 — 直接访问你已登录的账户（无需 API 密钥）。深度 Google 生态集成（Calendar、Gmail、Drive、Maps）。ChromaDB 向量存储 + JSONL 日志。

**核心取舍**：以显著的安全攻击面为代价换取最大能力（Agent 创建自己的工具 + 使用你的浏览器会话）。README 警告：仅限本地使用。

**适用场景**：你想要一个仅在本地运行的 Agent，深度集成 Google 服务并能自动化你现有的浏览器会话。

`Python` · `MIT` · [TrinityClaw/trinity-claw](https://github.com/TrinityClaw/trinity-claw) · ![Stars](https://img.shields.io/github/stars/TrinityClaw/trinity-claw?style=flat-square)

---

#### QwenPaw

> **概念**：阿里巴巴 AgentScope 团队的个人助手，原名 CoPaw。可在本地或云端运行，并提供针对自身 Agent 任务训练的小模型。

**架构**：基于 AgentScope 2.x 的 Python 项目。记忆由 ReMe 负责，同时保存逐字历史和相互链接的 Markdown 知识库。渠道以插件形式提供，仓库中有 18 个，包括钉钉、飞书、微信、QQ、Telegram、iMessage、Matrix 和 SIP。Shell 命令在各平台的沙箱中运行：macOS 使用 Seatbelt，Linux 使用 Bubblewrap 或 Landlock，Windows 使用 AppContainer。其上还有 Tool Guard、File Guard、Skill Scanner 和 Access Policy。

**核心取舍**：以庞大的体量换取功能广度。仅 Python 文件就超过 3,300 个，另有 Web 控制台。它是用来配置的平台，而不是用来通读的代码库。

**适用场景**：你需要用一个助手同时覆盖中文和海外渠道，并要求宽松许可证（AstrBot 为 AGPL），或者想用本地小模型完全离线运行。

`Python` · `Apache-2.0` · [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) · ![Stars](https://img.shields.io/github/stars/agentscope-ai/QwenPaw?style=flat-square)

---

#### Octop

> **概念**：腾讯云面向家庭和小团队的自托管助手。一台服务器供多个用户使用，每人拥有自己的一组专家 Agent（“expert”）。

**架构**：单个 FastAPI 进程同时提供仪表盘、CLI、聊天渠道和 cron，并全部经由一个进程内消息处理器，无需外部消息中间件。启动时从 SQLite（WAL）或 PostgreSQL 重建状态。Agent 循环、聊天网关、记忆和浏览器是独立的包（`octop-harness`、`octop-gateway`、`octop-memory`、`octop-browser`）。渠道目录中定义了 12 种类型。Agent 文件可存放在本地磁盘、Docker、PostgreSQL 或对象存储中。

**核心取舍**：以多一层间接结构为代价换取多用户隔离和简单运维。Agent 循环不在这个仓库里，审计时还需要阅读 `octop-harness`。Docker 沙箱需要手动启用。

**适用场景**：多人需要共用一套部署，同时各自保有独立的 Agent、凭证和工作区。

`Python` · `MIT` · [TencentCloud/Octop](https://github.com/TencentCloud/Octop) · ![Stars](https://img.shields.io/github/stars/TencentCloud/Octop?style=flat-square)

---

#### CowAgent

> **概念**：从 2022 年的微信聊天机器人（chatgpt-on-wechat）成长为完整的个人 Agent。它会复盘自己的空闲会话，并改进记忆和技能。

**架构**：Python 编写，渠道、Agent 核心和模型相互解耦。每次运行默认最多 100 个决策步骤。后台线程会寻找已积累足够新内容的空闲会话，然后启动一个工具受限的隔离复盘 Agent。它在修改前会为记忆和技能创建快照，因此可以撤销；按照设计，大多数复盘不会改动任何内容。记忆分为三层（上下文、每日、核心），结合关键词与向量检索。

**核心取舍**：以较宽松的默认边界换取成熟的渠道层和谨慎的自我改进。项目自己的 SECURITY.md 写明，权限模式是参数级检查，而不是操作系统沙箱。Seatbelt/bubblewrap 沙箱需要手动开启，且只覆盖 shell 命令。

**适用场景**：你日常使用微信、飞书、钉钉或企业微信，想要一个 MIT 许可、越用越好且改动可以回滚的 Agent。

`Python` · `MIT` · [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) · ![Stars](https://img.shields.io/github/stars/zhayujie/CowAgent?style=flat-square)

---

#### Agent Zero

> **概念**：给 Agent 一台完整的 Linux 电脑。终端、浏览器和桌面都运行在 Docker 容器中，你可以旁观，也可以随时接管。

**架构**：Python 编写。`Agent.monologue()` 会一直循环，直到模型调用 `response` 工具。几乎每一步都会触发扩展钩子（`message_loop_start`、`tool_execute_before`、`response_stream_chunk` 等），因此大部分行为位于 `extensions/`、`plugins/` 和 `prompts/`，而不在核心中。`call_subordinate` 会启动拥有独立配置的子 Agent。模型通过 LiteLLM 接入。

**核心取舍**：以较少的护栏换取开放性。容器是主要边界，而可选的 A0 CLI 连接器会有意越过这条边界，把访问范围扩展到你的宿主机。

**适用场景**：你想深度定制提示词和循环行为，或者需要能操作 LibreOffice、Blender 等真实桌面软件的 Agent。

`Python` · `MIT` · [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero) · ![Stars](https://img.shields.io/github/stars/agent0ai/agent-zero?style=flat-square)

---

### 桌面端

#### goose

> **概念**：由 Block 发起、现由 Agentic AI Foundation（Linux 基金会）管理的通用 Agent。仓库中还包含构成 goose 的 Rust 组件集 oi-kit。

**架构**：循环是一个运行在已保存会话之上的有序、可重入状态机。LLM 调用、工具调用、审批、压缩和子 Agent 各自是一个操作，因此会话可以从保存的状态恢复。工具通过 MCP 接入。桌面应用通过 ACP 与后端通信，其他客户端也可以这样接入。受支持的本地模型直接在进程内运行，无需单独的推理服务器。

**核心取舍**：以较窄的聊天渠道覆盖换取可嵌入性和厂商中立的治理：源码中的消息网关只有 Telegram。默认模式会自动批准工具调用（`GooseMode::Auto`），`approve` 和 `smart_approve` 需要自行选择。

**适用场景**：你想要由基金会管理的桌面或 CLI Agent，或者需要一个可嵌入自家产品的 Agent 后端。

`Rust` · `Apache-2.0` · [aaif-goose/goose](https://github.com/aaif-goose/goose) · ![Stars](https://img.shields.io/github/stars/aaif-goose/goose?style=flat-square)

---

#### LobsterAI

> **概念**：网易有道的桌面 Agent。工作由电脑完成，你通过 iOS、Android 和鸿蒙原生应用进行监督。

**架构**：基于 Electron 和 React，底层是内置的 DeepSeek Harness（DSH）运行时。DSH 取代了早期的 OpenClaw 引擎，首次启动时会迁移旧的 OpenClaw 数据。两个自研扩展包叠加在 DSH 之上：一个提供宿主工具和审批防护，另一个提供聊天渠道驱动。任务由 SQLite 调度器运行，并采用三种权限预设之一（`read-only`、`workspace-write`、`danger-full-access`）。Word、Excel 和 PowerPoint 文件可以与 Agent 并排实时编辑。

**核心取舍**：以依赖外部 Agent 运行时为代价换取成熟的跨设备体验。桌面应用面向 macOS 和 Windows，未列出 Linux 版本。

**适用场景**：你的工作以 Office 文档和本地文件为主，并希望用手机派发和审批任务。

`TypeScript` · `MIT` · [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) · ![Stars](https://img.shields.io/github/stars/netease-youdao/LobsterAI?style=flat-square)

---

#### MagenticLite (Magentic-UI)

> **概念**：Microsoft AI Frontiers 面向小模型的 Agent。一个模型负责规划，另一个专门操作浏览器的模型负责点击。

**架构**：Python 编写。编排器（MagenticBrain）处理文件和 shell 命令，并把浏览器工作交给 Fara。两个角色都可以使用任何 OpenAI 兼容端点。代码和浏览器会话运行在 Quicksand 中，这是一个轻量级 QEMU 虚拟机。默认审批策略会在执行其认为不可信的工具调用前询问用户。

**核心取舍**：以能力受限为代价换取低算力需求和虚拟机隔离。项目自己的局限性文档列出了摘要能力弱、长对话质量下降以及不支持图片输入。它是研究原型，只有 Web 界面，没有聊天渠道。

**适用场景**：你想用自己托管的模型自动处理浏览器和文件任务，并由人来批准有风险的步骤。

`Python` · `MIT` · [microsoft/magentic-ui](https://github.com/microsoft/magentic-ui) · ![Stars](https://img.shields.io/github/stars/microsoft/magentic-ui?style=flat-square)

---

#### nod

> **概念**：n8n 推出的个人 Agent，在真实网站上帮你跑腿。Agent 能做什么由服务器决定，而不是由提示词决定。

**架构**：由一个 Node 进程、用于 Linux 工作区和 Chromium 的 Docker 容器，以及保存状态的 PostgreSQL 组成，构建于 Pi Agent 运行时之上。每件差事都是独立保存的会话。要放行一个操作，检查模型必须引用你说过的、允许该操作的原话，服务器会核实这段引用确实存在。Vault 会把密码和卡号直接填入页面，因此模型看不到它们。

**核心取舍**：以较重的部署和较低的成熟度换取强授权控制。它需要容器和 PostgreSQL，目前是 v0.1.0 研究预览版。应用连接默认经过 n8n 托管的服务，使用数据共享也默认开启。

**适用场景**：你想要一个能代你登录、填表和付款的 Agent，并且比起渠道数量更看重审批记录。

`TypeScript` · `Apache-2.0` · [n8n-io/nod](https://github.com/n8n-io/nod) · ![Stars](https://img.shields.io/github/stars/n8n-io/nod?style=flat-square)

---

#### OpenHuman

> **概念**：既是桌面应用、又是可嵌入库的 Rust 外壳，专为在单个进程中运行大量 Agent 而设计。

**架构**：crate 严格分层：`openhuman-core` → `embed` → `tinyhumans` → `rpc` → 应用、CLI 或 TUI。各项功能是内部总线上的模块，按需加载。一个 `Runtime` 可承载任意数量的 Agent，每个 Agent 都有自己的模型、工具和沙箱模式。较大的工具结果会被压缩，或替换为可搜索的句柄。命令可以在 Landlock/bubblewrap 隔离环境或 Docker 中运行。

**核心取舍**：以不够谨慎的默认值换取高密度。项目声称一台 10 美元的 VPS 可运行 500 个以上 Agent（自家基准测试）。自主性策略（包含大部分审批关卡）默认关闭，因为文档假定 Agent 已经运行在容器中。GPL-3.0 也限制了在闭源产品中的嵌入。

**适用场景**：你在构建为每位客户配备一个 Agent 的产品，或者想要快速的桌面 Agent，并愿意自行开启审批策略。

`Rust` · `GPL-3.0` · [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) · ![Stars](https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat-square)

---

#### Osaurus

> **概念**：面向 Apple Silicon Mac 的原生 Swift Agent。记忆、工具和身份都留在 Mac 上，模型可以随意更换。

**架构**：本地推理基于 MLX，云端供应商可选。Orchestrator 只负责分派请求，自身从不持有文件、浏览器或沙箱工具。自定义 Agent 通过明确的 `todo`、`clarify` 和 `complete` 工具运行循环。代码在基于 Apple Containerization 框架的 Linux 虚拟机中运行，每个 Agent 使用独立容器。向云端发送请求前，设备端过滤器会把姓名、密钥等敏感信息替换为占位符，一旦发现泄漏就会拦截请求。

**核心取舍**：以可移植性为代价换取与 macOS 的深度集成。需要 Apple Silicon 和 macOS 15.5 以上版本，沙箱则需要 macOS 26 以上版本。

**适用场景**：你使用 Mac，希望用本地模型离线工作，并把日历、邮件和备忘录作为原生工具。

`Swift` · `MIT` · [osaurus-ai/osaurus](https://github.com/osaurus-ai/osaurus) · ![Stars](https://img.shields.io/github/stars/osaurus-ai/osaurus?style=flat-square)

---

### 移动端

#### ClawDroid

> **概念**：原生 Android APK，内嵌 Go 后端。整个 Agent 在设备上运行 — 无需服务器。

**架构**：Kotlin/Jetpack Compose 前端 + Go 后端编译为 APK 内的原生库。本地 WebSocket 位于 `ws://127.0.0.1:18793`。40+ 工具按类别组织（闹钟、日历、通讯录、通信、媒体、导航、设备控制、设置、网页）。无障碍服务用于设备自动化。

**核心取舍**：以有限算力为代价换取真正的设备端执行。你手机的 CPU 在运行 Agent 循环。

**适用场景**：你想要一个无需服务器的原生 Android AI 助手应用，可以设置为默认数字助手。

`Go/Kotlin` · `MIT` · [KarakuriAgent/clawdroid](https://github.com/KarakuriAgent/clawdroid) · ![Stars](https://img.shields.io/github/stars/KarakuriAgent/clawdroid?style=flat-square)

---

#### DroidClaw

> **概念**：将旧手机变成 AI Agent。给它一个目标，它通过 ADB 无障碍树读取屏幕、思考、点击。

**架构**：感知-推理-行动循环。解析 ADB 无障碍树（对 WebViews/Flutter/游戏回退到截图视觉）。三种执行模式：Interactive（每步 LLM 推理）、Workflows（JSON 模板，AI 驱动）、Flows（YAML，确定性，无 LLM）。卡住循环检测 + 漂移检测以增强鲁棒性。

**核心取舍**：以速度和可靠性为代价实现无需 API 集成即可操作任何应用。屏幕读取天然脆弱。

**适用场景**：你想用一台 30 美元的旧手机自动化没有 API 的 Android 应用（消息、社交媒体、遗留应用）。

`TypeScript` · `No LICENSE file` · [unitedbyai/droidclaw](https://github.com/unitedbyai/droidclaw) · ![Stars](https://img.shields.io/github/stars/unitedbyai/droidclaw?style=flat-square)

---

### 其他语言

#### Autobot

> **概念**：Crystal 语言 — Ruby 语法，C 性能。2MB 二进制、5MB 内存、<20ms 启动。内核级强制沙箱。

**架构**：98.9% Crystal。通过 Docker/bubblewrap mount namespaces 实现内核级强制沙箱（不是应用级路径检查）。Cron 任务通过向事件总线发布 `InboundMessage`（`channel: "system"`）来触发 — cron 任务本质上就是一条消息，触发一次完整的 Agent 轮次。JSONL 会话管理，50 条消息阈值时进行记忆整合。

**核心取舍**：以 Crystal 社区规模小为代价换取生态中最佳的资源效率。找贡献者很难。

**适用场景**：你想在单台机器上运行数十个隔离的 Bot 实例，且欣赏 Ruby 式语法与 C 级性能的结合。

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **概念**：Go 单二进制，零依赖。内置 Telegram/Discord/Slack，嵌入式 Web 仪表盘，通过 goroutine 实现并发工具执行。

**架构**：完整的 ReAct Agent 循环位于 `internal/agent/loop.go`（约 836 行）。Gateway 编排多 Agent 团队，配备 pub/sub 消息总线。13 个内置工具（exec、文件 I/O、web fetch/search、记忆搜索、cron、子 Agent 生成）。通过 JSON-RPC 2.0 子进程实现的插件系统。MCP 支持（stdio + HTTP）。2 个原生 LLM 供应商：OpenAI 兼容（覆盖 OpenAI、DeepSeek、Gemini、Groq、Ollama、OpenRouter）+ Anthropic Messages API。双层记忆：MEMORY.md（LLM 更新的持久化事实）+ FTS5 可搜索对话日志。Skills learner 在 N 次工具调用后自动提取模式。通过连续参数的 SHA256 哈希进行循环检测。

**核心取舍**：以较小的社区和默认宽松的安全性（可选 Docker 沙箱，无内核级隔离）为代价换取 Go 的简洁性和零依赖部署。提供 OpenClaw 插件桥接。

**适用场景**：你想要一个无需 Node.js/Python 即可在任何地方部署的单二进制 Agent，内置渠道、Web 仪表盘，以及 Go 的并发模型用于并行工具执行。

`Go` · `MIT` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

---

### 运行时与托管

#### OpenShell

> **概念**：它不是 Agent，而是 Agent 之下的一层。始于 NVIDIA，现为 CNCF 项目，也是 NemoClaw 所基于的沙箱。

**架构**：Rust 编写。网关管理策略和沙箱生命周期。每个 Agent 都在 Landlock 和 seccomp 约束下运行，唯一的出口是与受信任的 supervisor 之间的连接。supervisor 根据策略检查每个请求，只为发往已批准端点的请求添加真实凭证，Agent 看到的只是占位符。策略变更获批之前，基于 Z3 的证明器会检查它是否扩大了访问范围；如果扩大，就阻止自动批准。可运行于 Docker、Podman、Kubernetes 或 MicroVM。

**核心取舍**：以多运维一个控制平面为代价换取适用于任何 Agent 的强制约束。它没有自己的 Agent 循环、记忆或渠道，Windows 支持仍处于实验阶段。

**适用场景**：你已经有了 Agent，需要以可审计的方式控制它能访问哪些文件、主机和凭证。

`Rust` · `Apache-2.0` · [ai-openshell/openshell](https://github.com/ai-openshell/openshell) · ![Stars](https://img.shields.io/github/stars/ai-openshell/openshell?style=flat-square)

---

#### moltworker

> **概念**：Cloudflare 的概念验证项目，让你无需自备机器即可运行 OpenClaw。网关运行在 Worker 后面的 Cloudflare Sandbox 容器中。

**架构**：Worker 把流量代理到一个容器（½ vCPU、4 GiB）。状态以快照形式保存到 R2，并在启动时恢复。每分钟触发一次的 cron 会读取 OpenClaw 的任务列表，并为即将执行的任务唤醒容器。管理界面由 Cloudflare Access 保护，浏览器由 Browser Rendering 提供。

**核心取舍**：以缺乏支持和时效性为代价换取免服务器托管。README 称其为实验性且不受官方支持，最近一次推送在 2026 年 5 月，并将 OpenClaw 固定在 2026.3.23-2。README 估算，容器全天候运行的费用约为每月 34.50 美元。

**适用场景**：你想在 Cloudflare 上试用常驻的 OpenClaw，或者需要在 Workers 和 Containers 上托管 Agent 的参考实现。

`TypeScript` · `Apache-2.0` · [cloudflare/moltworker](https://github.com/cloudflare/moltworker) · ![Stars](https://img.shields.io/github/stars/cloudflare/moltworker?style=flat-square)

---

## 横向对比

### 安全模型

| 方案 | 框架 | 工作原理 |
|---|---|---|
| **WASM 沙箱** | IronClaw, OpenFang | 工具在 WASM 沙箱中运行 — 凭证在host/guest 边界注入 |
| **内核沙箱 (Landlock+seccomp)** | NemoClaw (用于 OpenClaw), OpenShell (适用于任何 Agent) | 通过 NVIDIA OpenShell 实现 Landlock LSM + seccomp + 网络命名空间。逐二进制网络策略 |
| **容器隔离** | NanoClaw, Moltis, Agent Zero, nod, moltworker | 每会话 Docker/Apple Container。NanoClaw 的 OneCLI Agent Vault 将密钥保存在容器外。Agent Zero、nod 和 moltworker 隔离的是一个共享工作区，而不是每个会话 |
| **多层防护（默认开启）** | ZeptoClaw, NullClaw | ZeptoClaw：6 种沙箱选项 + 9 层安全防护。NullClaw：分层自动检测（Landlock → Firejail → Bubblewrap → Docker） |
| **内核级强制** | Autobot | 通过 bubblewrap 的 mount namespaces（OS 级别，非应用级别） |
| **命令审批** | OpenClaw, Hermes, OpenCrabs, goose, LobsterAI | 白名单和用户审批关卡。Hermes 额外提供 SSRF 防护 + OSV 恶意软件扫描。goose 默认自动批准 |
| **进程隔离** | TinyClaw | 每个消息渠道以 fork 的子进程运行 |
| **硬件隔离** | MimiClaw | 专用微控制器上的 FreeRTOS — 无共享 OS |
| **平台沙箱 (Seatbelt / bubblewrap / Landlock)** | QwenPaw, OpenHuman, CowAgent, JiuwenSwarm | 在操作系统层面限制 shell 命令。CowAgent 需手动开启；JiuwenSwarm 在我们读到的配置模板中为关闭状态 |
| **虚拟机** | MagenticLite, Osaurus | 代码在独立的 Linux 虚拟机中运行：QEMU（Quicksand）或 Apple Containerization |
| **服务端授权** | Cloudflare OS, nod | 所有外部操作都要经过模型之外的策略层。Cloudflare OS 模拟结果并让审批排队；nod 则要求操作与用户自己说过的话相符 |

### 渠道覆盖

| 渠道数量 | 框架 |
|---|---|
| **40+** | OpenFang |
| **22+** | OpenClaw |
| **14-29** | AstrBot, MicroClaw, NullClaw, Hermes Agent, PicoClaw, ZeroClaw (源码审计确认 29 个), QwenPaw (18), OpenHuman (14) |
| **5-13** | nanobot, ZeptoClaw, Moltis, OpenCrabs, NanoClaw, ClawDroid, DroidClaw, FastClaw, CowAgent, Octop (12), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Osaurus (7) |
| **1-4** | SupaClaw, Autobot, TinyClaw, BabyClaw, MimiClaw (Telegram + WebSocket), nod (Telegram + WhatsApp), goose (Telegram) |

### LLM 供应商策略

| 策略 | 框架 | 方式 |
|---|---|---|
| **供应商无关（20+）** | Hermes Agent | 20+ 供应商原生 SDK，实时 `/model` 切换，无需重启 |
| **原生多供应商** | ZeroClaw (17+ 实际实现), NullClaw (40-50 独立服务), PicoClaw (30+) | 直接供应商集成，配置驱动选择 |
| **混合原生 + 兼容** | ZeptoClaw (仓库声称不一：9-16), OpenFang (26-27), AstrBot (10+) | 核心供应商原生接入，其余通过 OpenAI 兼容 API |
| **多供应商回退** | OpenCrabs | 优先级顺序：Anthropic → OpenAI → GitHub → Gemini → OpenRouter → 其他 |
| **Claude 为主 + 兼容** | NanoClaw | Claude Agent SDK 为主，同时支持 Ollama、Together AI、Fireworks 及任何 Anthropic 兼容端点 |
| **LiteLLM 抽象** | TrinityClaw, Agent Zero | Python LiteLLM 实现多供应商路由 |
| **Vercel AI SDK** | SupaClaw | TypeScript 通过 Vercel 实现多供应商 |
| **内置本地模型** | Osaurus (MLX), goose (进程内), QwenPaw (自有 QwenPaw-Flash 模型) | 推理在应用内部或旁边运行，云端供应商可选 |
| **OpenAI 兼容端点** | MagenticLite | 规划模型与浏览器模型分别指定端点 |

### 记忆与学习

| 方案 | 框架 | 描述 |
|---|---|---|
| **闭环学习** | Hermes Agent | 自动技能创建 → 技能自我改进 → 用户建模 |
| **自我修改** | OpenCrabs | Agent 编辑自身源码、重建、热重启 |
| **动态技能生成** | TrinityClaw | Agent 编写新工具，通过 AST 验证 |
| **人格进化** | BabyClaw, HermitClaw | Cron 重写身份；层次化反思 |
| **Dream/整合** | OpenClaw, nanobot | Grounded REM 回填；两阶段 Dream 记忆 |
| **向量 + FTS 混合** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + 向量嵌入 |
| **基于证据的技能更新** | CowAgent, JiuwenSwarm, nod | 根据真实任务结果修订技能或已保存的步骤。CowAgent 会先创建快照，因此可以撤销 |
| **Markdown 知识库** | QwenPaw, CowAgent | 将对话整理为相互链接、可人工编辑的 Markdown |
| **静态技能** | 其他所有 | 由人类创建技能，由 Agent 执行 |

### 部署目标

| 目标 | 框架 |
|---|---|
| **裸金属（5-10 美元）** | MimiClaw (ESP32-S3 约 5 美元), PicoClaw (10 美元), NullClaw |
| **10 美元硬件** | PicoClaw (LicheeRV-Nano), ZeroClaw (ESP32) |
| **Android 设备** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **5 美元 VPS** | Hermes (Modal hibernation), NullClaw, Autobot |
| **Docker** | 多数（OpenClaw, NanoClaw, Moltis, ZeptoClaw...） |
| **无服务器 / 云工作区** | Hermes (Modal serverless, Daytona workspace), SupaClaw (Supabase Edge) |
| **企业沙箱** | NemoClaw (将 OpenClaw 封装在 NVIDIA OpenShell 中), OpenShell (可封装任何 Agent) |
| **HPC 集群** | Hermes (Singularity) |
| **桌面原生** | OpenClaw (macOS/iOS/Android), OpenFang (Tauri), OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (仅 macOS) |
| **无服务器（Supabase）** | SupaClaw (Edge Functions + pg_cron，带管理面板) |
| **Cloudflare Workers** | moltworker (在 Sandbox 容器中运行 OpenClaw), Cloudflare OS |
| **Kubernetes** | DeerFlow (沙箱 Pod), OpenShell (Helm), Octop (Helm) |
| **手机远程控制** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (相同平台，公测中) |

---

## 按热度排名

按 GitHub Stars 排序（实时徽章见上方，以下为参考快照）。

| # | 项目 | 语言 | 类别 | Stars (2026 年 12 月) |
|---|---------|------|----------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | 全功能平台 | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 自我进化 | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | 超级 Agent 外壳 | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | 桌面 / 可嵌入 | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 轻量级 | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM 聊天机器人 | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | 自我改进 | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | 可嵌入外壳 | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 多渠道助手 | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust 原生 | ~34K |
| 11 | [NanoClaw](https://github.com/qwibitai/nanoclaw) | TypeScript | 轻量级 | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 嵌入式 | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | TypeScript | 安全外壳 | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | Agent 沙箱运行时 | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | 完整 Linux 电脑 | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (已归档) | Rust | Agent OS | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | 多用户 | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | 隐私优先 | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | 基于能力的安全 | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | 小模型 | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClaw 托管 | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOS 原生 | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 嵌入式 | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | 代办差事 | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | 桌面 + 移动 | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | 分布式群体 | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | 裸金属 | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | 多 Agent | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 可审计 | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | 移动端 | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | 零依赖 | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | 自我修改 | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 多渠道 | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | 安全优先 | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 自主生物 | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | 无服务器 | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 高效率 | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | 极简 | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 动态技能 | ~12 |

---

## 选型指南

### "我想要最受欢迎、最完整的 Agent"
→ **OpenClaw** — 原生应用，最大的社区和插件生态

### "我想让它能学习和自我进化"
→ **Hermes Agent** — 闭环学习，20+ 供应商，无服务器部署

### "我想要最大安全性"
→ **IronClaw**（WASM 沙箱）或 **ZeptoClaw**（9 层默认安全防护）

### "我想要最小的二进制"
→ **NullClaw**（678KB Zig）或 **Autobot**（2MB Crystal）

### "我想在廉价硬件上运行（5-10 美元）"
→ **MimiClaw**（ESP32-S3，约 5 美元）或 **PicoClaw**（10 美元 Go 二进制）

### "我想理解每一行代码"
→ **nanobot**（精简 Python 核心）或 **NanoClaw**（精简 TypeScript 核心）

### "我想要 24/7 自主运行的 Agent"
→ **OpenFang**（7 个内置 Hands）或 **HermitClaw**（自主生物）

### "我想要零基础设施"
→ **SupaClaw**（Supabase 原生）或 **BabyClaw**（单文件）

### "我想在 Android 手机上使用"
→ **ClawDroid**（原生 APK）或 **DroidClaw**（ADB 自动化）

### "我需要中文平台支持"
→ **AstrBot**（QQ、微信、钉钉、飞书）或 **MicroClaw**（14+ 渠道，含中文平台），也可选 **QwenPaw**（18 个渠道插件，Apache-2.0）

### "我想要有大公司或基金会支持的项目"
→ **goose**（Linux 基金会）、**OpenShell**（CNCF）、**DeerFlow**（字节跳动）或 **QwenPaw**（阿里巴巴）

### "我想要桌面应用，而不是聊天机器人"
→ **goose**（跨平台）、**LobsterAI**（Office 工作加手机控制）或 **Osaurus**（Mac，离线）

### "我已经有 Agent，需要一个安全的运行环境"
→ **OpenShell**（沙箱与出口策略）或 **moltworker**（在 Cloudflare 上运行 OpenClaw，实验性）

### "会有多人共用"
→ **Octop**（家庭或小团队）或 **Cloudflare OS**（整个公司）

---

## 参与贡献

这是一份有观点的架构指南，不是无所不包的清单。如需建议添加新条目：

1. 该框架必须是开源的
2. 必须具有与现有条目有实质性差异的架构
3. 请提交 issue，包含：概念（1 句话）、架构（Agent 循环如何运作）、核心取舍

仅添加链接而不附带架构分析的 PR 将会被关闭。

---

*最后更新：2026 年 12 月 24 日*
