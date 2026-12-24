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

**许可证警告**：两个项目（HermitClaw、DroidClaw）在我们审计时没有 LICENSE 文件。缺少许可证文件意味着无论口头声明如何，代码在法律上都是"保留所有权利"。使用前请自行检查仓库。FastClaw 使用自己的 Community License，限制为他人提供托管服务，因此属于源码可用（source-available），而非开源。

**时效性**：Star 数量和版本号均为快照数据。每个条目上方的 shields.io 徽章是实时的。"按热度排名"表格为某一时间点的参考。全部 40 个条目均以 2026 年 12 月 24 日各仓库的默认分支和最新版本为准进行核对。架构图中的二进制体积取自这些发布文件。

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

**阅读方式**：左侧是按体积排序的小型编译型 Agent。右侧是服务器级 Agent，既包括依赖运行时的，也包括体积较大的 Rust Agent。体积取自各项目最新发布版本解压后的二进制，区间表示不同平台的差异。底部坐标标出能够学习或自我改进的 Agent。下方区域列出桌面应用，以及用来托管其他 Agent 的层。

---

## 按类别浏览

### 全功能平台

#### OpenClaw

> **概念**：开山之作。一个 Gateway 进程把助手连接到 25+ 消息渠道，以及桌面和移动端的原生应用。

**架构**：规模极大的 TypeScript Monorepo：仅 `src/` 和 `extensions/` 中的非测试 TypeScript，我们就数出约 410 万行。Gateway 监听 18789 端口，负责管理会话、工具、事件和渠道。渠道、模型供应商，甚至 Agent harness（Claude、Codex、本地模型）都是插件。技能重名时，工作区中的版本优先于个人、托管和内置版本。记忆以普通 Markdown 保存在工作区。负责整合记忆的“Dreaming”任务已于 2026 年 12 月移除。

**核心取舍**：以复杂度为代价换取最全面的功能。没有人能独自审查整个代码库。沙箱默认关闭，在启用某个后端（Docker、Podman、SSH 或 OpenShell）之前，主会话的工具直接在宿主机上运行。

**适用场景**：你想要功能最广的助手，具备 macOS、iOS、Android、Windows 和 Linux 原生应用，以及最大的社区。项目由独立的非营利组织 OpenClaw Foundation 负责开发。

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **概念**：它不是 Agent，而是部署工具。用一个 YAML 文件描述 Agent，NemoClaw 会让每个 Agent 运行在 NVIDIA OpenShell 沙箱中。

**架构**：v0.1 用 Rust 重写；此前仅支持 OpenClaw 的 TypeScript 版本保留在 `v0` 分支。`nemoclaw plan` 预览变更，`nemoclaw apply` 执行变更，底层使用 OpenTofu provider。文档以 OpenClaw 和 Hermes 作为入门选择，也支持 LangChain Deep Agents、Claude、Codex、OpenCode、Pi 等 harness。OpenShell 负责执行 Landlock 和进程限制，以及按目标地址和二进制划分的网络规则。模型可来自托管端点，也可来自由 NemoClaw 管理的 vLLM、Ollama 或 llama.cpp 服务。

**核心取舍**：以更多组件为代价换取可重复、可审查的部署：你需要依赖 OpenShell，以及容器运行时或 Kubernetes。隔离预设以 `best_effort` 模式使用 Landlock，因此在无法强制执行的主机上仍会启动。

**适用场景**：你在运行 OpenClaw、Hermes，或同时运行多个 Agent，并希望把沙箱、出口规则和模型路由纳入版本控制。项目仍处于 alpha 阶段：不同版本之间 schema 可能变化，且不提供状态迁移。

`Rust` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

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

> **概念**：每个 Agent 会话都运行在自己的容器中。几乎没有配置项：你 fork 源码，再让编程 Agent 替你修改。

**架构**：只有一个 Node.js 宿主进程，`src/` 中不含测试约有 245 个 TypeScript 文件（约 4 万行）。宿主与容器之间只通过每个会话的一对 SQLite 文件通信，每个文件只有一个写入方。渠道和其他运行时不在核心中，由 `/add-slack`、`/add-codex` 等技能复制到你的 fork。默认运行时是 Claude Agent SDK，也可选择 Codex、Cursor 和 OpenCode；Ollama 可通过其 Anthropic 兼容端点使用。凭证网关（默认为 OneCLI Agent Vault）在容器外注入 API 密钥。

**核心取舍**：以升级难度为代价换取强隔离和为你量身定制的代码库：每个 fork 都会有意分化。核心也早已超出早期“约 20 个文件”的规模。阻断其他所有出站流量的功能需手动开启。

**适用场景**：你希望默认就有容器隔离，并且更愿意在编程 Agent 的帮助下改代码，而不是写配置文件。

`TypeScript` · `MIT` · [nanocoai/nanoclaw](https://github.com/nanocoai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/nanocoai/nanoclaw?style=flat-square)

---

#### nanobot

> **概念**：来自香港大学数据智能实验室的自托管 Python Agent 工作台。最初是约 4,000 行的 Agent，如今已是具备 Web、终端和聊天界面的完整产品。

**架构**：一个 Python 网关同时服务 WebUI、终端 UI 和 18 个渠道包。`nanobot/` 包不含测试约有 520 个 Python 文件（约 14.1 万行），原来统计“4K 核心行数”的脚本已不复存在。“Dream”是一个定期任务，回顾已总结的对话并更新长期记忆。exec 工具在 Linux 上可用 bubblewrap、在 macOS 上可用 Seatbelt 进行沙箱隔离。

**核心取舍**：以失去当初使其成名的小巧易读核心为代价，换来精致的界面和广泛的渠道支持。exec 沙箱需手动开启。

**适用场景**：你想要一个 Python Agent，既有好用的浏览器界面，又同时支持海外和国内渠道（钉钉、飞书、QQ、微信、企业微信），且不再需要通读全部代码。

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

> **概念**：单个 Rust 二进制，供应商、渠道、工具、记忆和硬件全部以 trait 定义。编译哪些功能由 Cargo feature 决定，使用哪些由 TOML 决定。

**架构**：约 30 个 crate 围绕一个小内核，共用 trait 集中在 `zeroclaw-api`。README 列出 30+ 渠道和约 20 个模型供应商，支持回退和路由。SOP 引擎按事件触发带审批关卡的流程。ESP32、STM32、Arduino 等开发板是外设：板上只运行小型固件，由宿主机通过串口控制，Agent 本身运行在宿主机上。默认自主级别为 `supervised`：中风险操作需要审批，高风险操作会被阻止。

**核心取舍**：以体积为代价换取广泛的功能和安全的默认设置。v0.9.1 二进制在 Apple Silicon 上为 46MB，在 x86-64 Linux 上为 82MB，与早期的 8.8MB 相去甚远。如果没有可用的操作系统沙箱，`auto` 模式会退回到无沙箱运行。

**适用场景**：你想要一个集多渠道、硬件控制和审批规则于一身的 Rust 服务，并且在体积重要时可以自行裁剪编译。

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **概念**：隐私优先。不受信任的工具在 WebAssembly 中运行，永远看不到凭证。请求和响应都会经过泄漏扫描。

**架构**：受 OpenClaw 启发的 Rust 重新实现。原引擎已被删除，由“Reborn”取代：它由十个 crate 家族组成，所有副作用都必须经过掌管权限与恢复的内核边界。WASM 工具调用依次经过白名单、泄漏扫描、凭证注入、执行和第二次泄漏扫描。密钥使用 AES-256-GCM 加密。较长的任务可以在带有独立令牌的 Docker worker 中运行。

**核心取舍**：以额外开销和较窄的接入范围为代价换取严格隔离：打包提供的聊天渠道只有 Telegram 和 Slack，此外还有 Web UI、终端和 webhook。

**适用场景**：你要处理敏感数据，并希望从设计上让工具接触不到凭证。由 NEAR AI 支持。

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **概念**：**上游已归档。** 一个“Agent OS”，内置的“Hands”是无需提示、按计划运行的自主 Agent。

**架构**：由 14 个 Rust crate 组成。源码中内置了 9 个 Hands（README 仍写 7 个）：Clip、Lead、Collector、Predictor、Researcher、Twitter、Browser、Trading 和 Infisical Sync。项目文档还介绍了带双向认证的 P2P 协议、有计量限制的 WASM 沙箱、哈希链审计日志和污点追踪。

**核心取舍**：范围很大（项目声称 137K 行代码、40 个渠道适配器、27 个供应商），但已无人维护。最后一个版本是 2026 年 5 月的 v0.6.9，仓库处于只读状态，安全修复也已停止。

**适用场景**：你想研究按计划主动运行的设计，或打算自己维护一个 fork。不建议用于新部署。

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **概念**：以单个 Rust 二进制运行的常驻个人 Agent 服务器，拆分为众多 crate，便于逐一审计。

**架构**：仓库目前有 76 个 crate（README 写的是 59 个）。据 README，Agent 运行器和模型接口约 7,500 行。命令在 Docker、Podman 或 Apple Container 沙箱中运行，并按会话隔离。记忆结合 SQLite 全文检索与向量，保险库使用 XChaCha20-Poly1305 和 Argon2id。它包含语音功能（8 个 TTS、7 个 STT 供应商）以及桌面、iOS 和 Android 客户端，还能通过 ACP 驱动外部 Agent。`unsafe` 代码在整个 workspace 中被禁止，但 Swift 桥接、工具和本地模型封装等 crate 有例外。

**核心取舍**：以体积为代价换取安全性和可审计性：2026 年 10 月版本的 Linux x86-64 二进制解压后为 186MB。

**适用场景**：你想要 Rust 的安全保证，同时需要语音、原生客户端和可审查的 Agent 循环。

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **概念**：9 层安全防护全部默认开启，无需配置。README 称二进制约 6MB，每个租户约占 6MB 内存。

**架构**：MessageBus 从 Channels → Agent Loop → Provider Stack 进行路由。9 层安全防护全部默认启用：(1) 沙箱（6 种运行时选项）、(2) 提示词注入检测、(3) 密钥泄露扫描、(4) 策略引擎、(5) 输入验证、(6) Shell 黑名单、(7) SSRF 防护、(8) 链式告警（检测写入→执行等危险序列）、(9) 工具审批关卡。

**核心取舍**：以灵活性为代价换取默认安全。它面向单台 VPS 上的数百个租户，但对允许的操作有明确限制。v0.9.2 发布的二进制因平台不同为 7-11MB。支持 18 个供应商和 10 个内置渠道。

**适用场景**：你为多个用户托管 Agent，需要强大的默认安全性且无需逐租户配置。

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **概念**：自修改 Agent。它可以编辑自己的源码，编译、测试，然后通过 `exec()` 热重启。

**架构**：同一套 Rust 代码生成终端应用，并从 v0.6 起提供桌面应用。Brain 文件（SOUL、IDENTITY、USER、AGENTS、TOOLS、MEMORY）可在运行时编辑。实验性的自我改进循环会记录工具结果和用户纠正，并在不询问的情况下修改 Brain 文件。`/evolve` 安装经过校验的发布版本，自动更新默认开启。检索结合 FTS5 与本地 embeddinggemma-300M 向量。`zeroize` 会清除内存中的 API 密钥，Agent 之间可通过 A2A 协议通信。

**核心取舍**：以稳定性和监督为代价换取真正的自我修改。工具默认无需确认即可运行（`approval_policy = "auto-always"`），因此渠道白名单是主要的访问边界。发布的二进制超过 100MB。

**适用场景**：你想要一个通过修改自身代码和工具来学习的 Agent，并且喜欢 tmux 风格的 TUI 来管理并行会话。

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **概念**：同一个 Rust Agent 引擎，两种形态：常驻服务器和可嵌入的 SDK crate。

**架构**：会话、工具步骤和待发送消息都保存在 SQLite 中，因此重启后可以继续工作。如果写操作被中断，恢复流程会停下来请你确认，而不是重复执行。Shell 命令默认在沙箱中运行（Seatbelt、bubblewrap/Landlock 或 Docker）。记忆可使用 SQLite，或带 pgvector 的 Postgres。它还支持技能、插件、hooks、MCP、A2A 和 ACP。

**核心取舍**：以渠道广度为代价换取持久性和可嵌入性。早期版本有 16 个适配器；自 v1.0 起，原生渠道缩减为 Telegram、Discord 和 Slack，外加 Web UI 和通用 webhook。飞书、微信、IRC 等现在需要自己搭建桥接。

**适用场景**：你想在 Rust 应用中嵌入 Agent，或需要能跨重启持续的长时间任务。生产环境请使用 `stable` 分支。

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### 嵌入式 / 边缘端

#### NullClaw

> **概念**：用 Zig 编写的超小型 Agent：一个静态二进制包含 50+ 供应商、19 个渠道和 35+ 工具。

**架构**：Zig 语言，手动 vtable 接口（函数指针表 — 无编译器生成的 trait 对象开销）。`comptime` 元编程避免了 proc macro / codegen 膨胀。SQLite 混合方案：vector BLOBs + FTS5 + BM25。通过单个 `build.zig` 交叉编译到 ARM、x86、RISC-V。分层沙箱自动检测：Landlock → Firejail → Bubblewrap → Docker。

**核心取舍**：以生态成熟度为代价换取极致精简。README 中 678KB、约 1MB 内存的数据，来自 2026 年 2 月对体积优化版本的测试；v2026.5.29 发布的二进制为 4-6MB。

**适用场景**：你想要一个极小的 Agent 二进制，从 Raspberry Pi GPIO 控制到 VPS 部署都能运行。

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **概念**：硬件厂商 Sipeed 推出的 Go 单一二进制，面向 10 美元级开发板。可交叉编译到 RISC-V、ARM、MIPS 和 x86。

**架构**：供应商（30+）和渠道（19 个）都通过 Go 接口抽象，原生支持 MCP，并按规则把简单查询路由到更便宜的模型。两项较新的功能需手动开启：子进程隔离（Linux 用 bubblewrap，Windows 用受限令牌），以及从过往轮次中起草技能的自我进化。参考开发板为 LicheeRV-Nano。项目称 95% 的核心代码由 Agent 编写。

**核心取舍**：以成熟度为代价换取硬件覆盖面。README 承认近期版本可能占用 10-20MB 内存，而非不到 10MB；v0.3.1 二进制约 35MB。它还建议在 v1.0 之前不要用于生产环境。

**适用场景**：你想在廉价硬件上运行 Agent（旧 Android 手机 + Termux、RISC-V 开发板、RPi），且 Go 是你的首选语言。

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **概念**：基于 ESP32-S3 的 C 语言实现，运行 FreeRTOS。无 Linux、无 Node.js、无 Shell。USB 供电即可运行。

**架构**：Core 0 处理 I/O（Wi-Fi、Telegram、飞书、串口），Core 1 运行 Agent 循环，通过 `xTaskCreatePinnedToCore` 绑定。目标硬件是带 16MB 闪存和 8MB PSRAM 的 ESP32-S3。每轮最多 24 次工具迭代，每次响应最多 4 个工具调用。技能可以包含在芯片上运行的 Lua 脚本。记忆会按与查询的相关度排序，以放入很小的字节预算。模型在远端运行：Anthropic、OpenAI 或 Gemini。

**核心取舍**：以有限的算力和渠道为代价换取最低的功耗和成本（5-10 美元开发板，约 0.5W）。

**适用场景**：你想要一个放在桌上、USB 供电、始终在线的实体 AI 设备 — 而不是运行在电脑上的软件 Agent。

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### 独特范式

#### Hermes Agent

> **概念**：围绕闭环学习构建。复杂任务会变成可复用的技能，并在使用中不断改进。

**架构**：`AIAgent` 循环反复构建提示、调用模型、执行工具，默认没有迭代次数上限。完成复杂任务后，它会以 agentskills.io 格式编写技能，并在之后使用时修订。过往会话可用 FTS5 检索，用户建模通过 Honcho 插件提供。共有 21 个消息平台插件和 30 多个模型供应商。内置六种终端后端：本地、Docker、SSH、Modal、Daytona 和 Vercel Sandbox；Singularity 以插件形式提供。

**核心取舍**：以隔离性为代价换取学习能力和灵活性。命令默认在宿主机上运行，项目自己的安全策略也指出，只有操作系统级隔离才算安全边界，审批提示不算。

**适用场景**：你想要一个越用越好、可以在笔记本、服务器和手机之间延续使用的 Agent。Hermes 现在有桌面和移动应用，还能导出轨迹用于训练自己的模型。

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

> **概念**：面向 IM 应用的聊天机器人平台，拥有 18 个平台适配器和大型插件市场。它早于 Claw 生态（2022 年 12 月以 QQChannelChatGPT 起步）。

**架构**：事件总线连接消息管线。项目称有 3,000+ 插件。Agent 可以在本地或第三方沙箱中运行 shell 和 Python 代码；在本地时，AstrBot 会尝试启用 Seatbelt 等操作系统隔离。该隔离不覆盖插件和 MCP 服务器。桌面版和启动器位于独立仓库。

**核心取舍**：以 AGPL-3.0 许可证为代价换取广泛的平台覆盖和丰富的插件生态：如果通过网络提供修改后的版本，就必须公开源码。

**适用场景**：你需要广泛的 IM 覆盖，尤其是国内平台（QQ、微信、企业微信、飞书、钉钉）。WhatsApp 仍标注为“Coming Soon”。

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **概念**："神经系统"架构，具备动态技能生成能力 — Agent 自己编写新工具，通过 AST 解析验证。

**架构**：核心的 `app.py`（约 6,900 行）协调 37 个只读核心技能，以及一个供 Agent 自行添加技能的可写目录；新增技能会经过 AST 解析和模块禁用列表检查。它可以通过 CDP 接入你已登录的 Chrome，因此无需 API 密钥就能操作你的账户。它集成 Google 日历、Gmail、Drive 和 Maps，可连接 MCP 服务器，还能通过 15 分钟一次的心跳主动联系你。模型通过 LiteLLM 路由。记忆使用 ChromaDB 和 JSONL 日志。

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

> **概念**：内嵌 Go 后端的原生 Android APK，fork 自 PicoClaw。整个 Agent 在设备上运行，无需服务器。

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

> **概念**：用 Crystal 编写，兼具类 Ruby 语法和编译型语言的速度。README 称二进制 3MB、内存约 5MB、启动不到 20ms。命令在由内核强制的沙箱中运行。

**架构**：命令在 Docker 或 bubblewrap 的挂载命名空间中运行，因此工作区以外的文件对 Agent 来说并不存在。Cron 任务以 `channel: "system"` 向事件总线发布 `InboundMessage`，触发一次完整的 Agent 轮次。会话为 JSONL 格式，以 50 条消息为窗口整合记忆。渠道包括 Telegram、Slack、WhatsApp 和 Zulip。

**核心取舍**：以 Crystal 社区规模小、难找贡献者为代价换取低资源占用。v0.9.1 二进制在 macOS 上约 3MB，但在 Linux 上为 9-10MB。

**适用场景**：你想在单台机器上运行数十个隔离的 Bot 实例，且欣赏 Ruby 式语法与 C 级性能的结合。

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **概念**：单个 Go 二进制的“Agent 工厂”。它为众多用户托管大量 Agent，每个 Agent 都有自己的人格、记忆、技能和渠道。

**架构**：`internal/agent/loop.go` 中的 Agent 循环已增长到约 4,500 行。除技能目录外，所有数据都存放在数据库中：默认 SQLite，多副本部署时使用 Postgres 加 Redis。Bot 可接入 9 种聊天服务，包括 Telegram、Slack、WhatsApp、微信和飞书。代码可在 Docker、E2B 或 BoxLite 沙箱中运行。学习器会把包含多次工具调用的任务提炼为技能，插件以 JSON-RPC 子进程运行。它提供 OpenAI 兼容 API，可作为后端使用。

**核心取舍**：以许可证的开放性为代价换取便捷的多用户托管。FastClaw 使用自己的 Community License：在 Apache-2.0 基础上附加条款，为其他组织托管或移除品牌标识都需要取得商业许可。在自托管环境中，除非强制启用沙箱，否则命令直接在宿主机上运行。

**适用场景**：你想用一个二进制为自己的团队或产品用户提供 Agent，且许可证条款符合你的用途。

`Go` · `FastClaw Community License` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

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
| **内核沙箱 (Landlock+seccomp)** | NemoClaw (OpenClaw、Hermes 等), OpenShell (适用于任何 Agent) | 通过 NVIDIA OpenShell 实现 Landlock LSM + seccomp + 网络命名空间。逐二进制网络策略 |
| **容器隔离** | NanoClaw, Moltis, Agent Zero, nod, moltworker | NanoClaw（Docker）和 Moltis（Docker、Podman 或 Apple Container）为每个会话使用独立容器。NanoClaw 的凭证网关将密钥保存在容器外。Agent Zero、nod 和 moltworker 隔离的是一个共享工作区，而不是每个会话 |
| **多层防护（默认开启）** | ZeptoClaw, NullClaw | ZeptoClaw：6 种沙箱选项 + 9 层安全防护。NullClaw：分层自动检测（Landlock → Firejail → Bubblewrap → Docker） |
| **内核级强制** | Autobot | 通过 bubblewrap 的 mount namespaces（OS 级别，非应用级别） |
| **命令审批** | OpenClaw, Hermes, ZeroClaw, OpenCrabs, goose, LobsterAI | 白名单和用户审批关卡。ZeroClaw 对中风险操作进行询问，并阻止高风险操作。Hermes 额外提供 SSRF 防护 + OSV 恶意软件扫描。goose 和 OpenCrabs 默认自动批准 |
| **进程隔离** | TinyClaw | 每个消息渠道以 fork 的子进程运行 |
| **硬件隔离** | MimiClaw | 专用微控制器上的 FreeRTOS — 无共享 OS |
| **平台沙箱 (Seatbelt / bubblewrap / Landlock)** | MicroClaw, ZeroClaw, QwenPaw, OpenHuman, AstrBot, nanobot, PicoClaw, CowAgent, JiuwenSwarm | 在操作系统层面限制 shell 命令。MicroClaw 默认开启。ZeroClaw 和 AstrBot 使用宿主机提供的机制，若没有则可能不隔离。nanobot、PicoClaw 和 CowAgent 需手动开启；JiuwenSwarm 在我们读到的配置模板中为关闭状态 |
| **虚拟机** | MagenticLite, Osaurus | 代码在独立的 Linux 虚拟机中运行：QEMU（Quicksand）或 Apple Containerization |
| **服务端授权** | Cloudflare OS, nod | 所有外部操作都要经过模型之外的策略层。Cloudflare OS 模拟结果并让审批排队；nod 则要求操作与用户自己说过的话相符 |

### 渠道覆盖

| 渠道数量 | 框架 |
|---|---|
| **40+** | OpenFang (已归档) |
| **25+** | OpenClaw, ZeroClaw (README 称 30+) |
| **14-29** | Hermes Agent (21), PicoClaw (19), NanoClaw (19), NullClaw (19), AstrBot (18), nanobot (18), QwenPaw (18), OpenHuman (14) |
| **5-13** | Octop (12), ZeptoClaw (10), FastClaw (9), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Moltis (8), Osaurus (7), ClawDroid (6), OpenCrabs (5), MicroClaw (5), CowAgent |
| **1-4** | Autobot (4), SupaClaw (4), TinyClaw (3), MimiClaw (Telegram, Feishu, WebSocket), IronClaw (Telegram, Slack), nod (Telegram, WhatsApp), BabyClaw, TrinityClaw, goose (Telegram) |

### LLM 供应商策略

| 策略 | 框架 | 方式 |
|---|---|---|
| **供应商无关（30+）** | Hermes Agent | 30 多个供应商插件，实时 `/model` 切换，无需重启 |
| **原生多供应商** | ZeroClaw (约 20), NullClaw (50+), PicoClaw (30+) | 直接供应商集成，配置驱动选择 |
| **混合原生 + 兼容** | ZeptoClaw (18), OpenFang (27), AstrBot (10+), MicroClaw | 核心供应商原生接入，其余通过 OpenAI 兼容 API |
| **多供应商回退** | OpenCrabs | 在配置中自行定义回退链，任何已配置的供应商都可加入 |
| **Claude 为主 + 兼容** | NanoClaw | 默认使用 Claude Agent SDK。可选 Codex、Cursor 和 OpenCode 作为运行时，Ollama 可通过其 Anthropic 兼容端点使用 |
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
| **Dream/整合** | nanobot | 定期回顾已总结的对话并更新长期记忆。OpenClaw 已于 2026 年 12 月移除类似功能 |
| **向量 + FTS 混合** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + 向量嵌入 |
| **基于证据的技能更新** | CowAgent, JiuwenSwarm, nod, PicoClaw (需手动开启) | 根据真实任务结果修订技能或已保存的步骤。CowAgent 会先创建快照，因此可以撤销 |
| **Markdown 知识库** | QwenPaw, CowAgent | 将对话整理为相互链接、可人工编辑的 Markdown |
| **静态技能** | 其他所有 | 由人类创建技能，由 Agent 执行 |

### 部署目标

| 目标 | 框架 |
|---|---|
| **裸金属（5-10 美元）** | MimiClaw (ESP32-S3 约 5 美元), PicoClaw (10 美元), NullClaw |
| **10 美元硬件** | PicoClaw (LicheeRV-Nano) |
| **Android 设备** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **5 美元 VPS** | Hermes (Modal hibernation), NullClaw, Autobot |
| **Docker** | 多数（OpenClaw, NanoClaw, Moltis, ZeptoClaw...） |
| **无服务器 / 云工作区** | Hermes (Modal serverless, Daytona workspace), SupaClaw (Supabase Edge) |
| **企业沙箱** | NemoClaw (将多个 Agent 部署到 NVIDIA OpenShell), OpenShell (可封装任何 Agent) |
| **HPC 集群** | Hermes (Singularity 插件) |
| **桌面原生** | OpenClaw (macOS, Windows, Linux, iOS, Android), Hermes (桌面和移动端), Moltis (桌面和移动端), OpenCrabs, OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (仅 macOS) |
| **无服务器（Supabase）** | SupaClaw (Edge Functions + pg_cron，带管理面板) |
| **Cloudflare Workers** | moltworker (在 Sandbox 容器中运行 OpenClaw), Cloudflare OS |
| **Kubernetes** | DeerFlow (沙箱 Pod), OpenShell (Helm), NemoClaw, Octop (Helm), FastClaw (Helm) |
| **手机远程控制** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (相同平台，公测中) |

---

## 按热度排名

按 GitHub Stars 排序（实时徽章见上方，以下为参考快照）。

| # | 项目 | 语言 | 类别 | 最新版本 | Stars (2026 年 12 月) |
|---|---------|------|----------|----------------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | 全功能平台 | v2026.12.20 (2026-12) | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 自我进化 | v1.1.0 (2026-12) | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | 超级 Agent 外壳 | v2.2.0 (2026-11) | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | 桌面 / 可嵌入 | v1.64.0 (2026-12) | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 轻量级 | v0.5.1 (2026-12) | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM 聊天机器人 | v4.30.5 (2026-12) | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | 自我改进 | 2.3.1 (2026-12) | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | 可嵌入外壳 | v0.64.15 (2026-10) | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 多渠道助手 | v2.3.1 (2026-12) | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust 原生 | v0.9.1 (2026-12) | ~34K |
| 11 | [NanoClaw](https://github.com/nanocoai/nanoclaw) | TypeScript | 轻量级 | v2026.11.0 (2026-11) | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 嵌入式 | v0.3.1 (2026-07) | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | Rust | 安全外壳 | v0.1.2 (2026-12) | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | Agent 沙箱运行时 | v0.1.14 (2026-12) | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | 完整 Linux 电脑 | v2.16 (2026-11) | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (已归档) | Rust | Agent OS | v0.6.9 (2026-05) | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | 多用户 | v1.0.3b14 (2026-12) | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | 隐私优先 | v1.4.1 (2026-09) | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | 基于能力的安全 | — (2026-12) | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | 小模型 | v0.2.1 (2026-05) | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClaw 托管 | — (2026-03) | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOS 原生 | 1.0.25 (2026-12) | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 嵌入式 | v2026.5.29 (2026-05) | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | 代办差事 | v0.11.3 (2026-12) | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | 桌面 + 移动 | 2026.12.22 (2026-12) | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | 分布式群体 | v0.2.10 (2026-12) | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | 裸金属 | v0.1.1 (2026-03) | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | 多 Agent | v0.0.20 (2026-03) | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 可审计 | 20261023.01 (2026-10) | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | 移动端 | v0.5.3 (2026-02) | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | 零依赖 | v1.7.8 (2026-12) | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | 自我修改 | v0.6.2 (2026-12) | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 持久化服务器 + SDK | v1.8.7 (2026-12) | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | 安全优先 | v0.9.2 (2026-04) | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 自主生物 | — (2026-02) | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | 无服务器 | — (2026-03) | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 高效率 | v0.9.1 (2026-10) | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | 0.4.1 (2026-03) | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | 极简 | — (2026-02) | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 动态技能 | — (2026-11) | ~12 |

“—”表示该项目没有发布过版本，此时所示月份为最后一次提交的时间。

---

## 选型指南

### "我想要最受欢迎、最完整的 Agent"
→ **OpenClaw** — 原生应用，最大的社区和插件生态

### "我想让它能学习和自我进化"
→ **Hermes Agent** — 闭环学习，30+ 供应商，无服务器部署

### "我想要最大安全性"
→ **IronClaw**（WASM 沙箱）或 **ZeptoClaw**（9 层默认安全防护）

### "我想要最小的二进制"
→ **NullClaw**（4-6MB，Zig）或 **Autobot**（macOS 3MB，Linux 9-10MB，Crystal）

### "我想在廉价硬件上运行（5-10 美元）"
→ **MimiClaw**（ESP32-S3，约 5 美元）或 **PicoClaw**（10 美元 Go 二进制）

### "我想理解每一行代码"
→ **BabyClaw**（仅一个 628 行的文件）或 **NanoClaw**（单个宿主进程，约 4 万行）

### "我想要 24/7 自主运行的 Agent"
→ **MicroClaw**（可跨重启持续的定时任务）或 **HermitClaw**（自主生物）

### "我想要零基础设施"
→ **SupaClaw**（Supabase 原生）或 **BabyClaw**（单文件）

### "我想在 Android 手机上使用"
→ **ClawDroid**（原生 APK）或 **DroidClaw**（ADB 自动化）

### "我需要中文平台支持"
→ **AstrBot**（QQ、微信、企业微信、钉钉、飞书）、**QwenPaw**（18 个渠道插件，Apache-2.0）或 **nanobot**（18 个渠道，MIT）

### "我想要有大公司或基金会支持的项目"
→ **goose**（Linux 基金会）、**OpenShell**（CNCF）、**DeerFlow**（字节跳动）或 **QwenPaw**（阿里巴巴）

### "我想要桌面应用，而不是聊天机器人"
→ **goose**（跨平台）、**LobsterAI**（Office 工作加手机控制）或 **Osaurus**（Mac，离线）

### "我已经有 Agent，需要一个安全的运行环境"
→ **OpenShell**（沙箱与出口策略）、**NemoClaw**（用 YAML 部署同样的沙箱）或 **moltworker**（在 Cloudflare 上运行 OpenClaw，实验性）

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
