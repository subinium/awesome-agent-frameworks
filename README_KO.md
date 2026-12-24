[English](README.md) | [中文](README_CN.md) | [日本語](README_JA.md) | **한국어**

# Awesome Agent Frameworks

오픈소스 개인 AI 에이전트 생태계("Claw" 계열)를 아키텍처 관점에서 정리한 가이드입니다.

단순한 링크 모음이 아닙니다. 각 항목은 **어떤 문제를 해결하는지, 어떻게 해결하는지, 그 접근 방식이 왜 중요한지** 설명합니다.

---

## 목차

- [이 가이드를 읽는 방법](#이-가이드를-읽는-방법)
- [탄생 배경](#탄생-배경)
- [아키텍처 맵](#아키텍처-맵)
- [카테고리별 분류](#카테고리별-분류)
  - [풀 플랫폼](#풀-플랫폼)
  - [경량 프레임워크](#경량-프레임워크)
  - [Rust 네이티브](#rust-네이티브)
  - [임베디드 / 엣지](#임베디드--엣지)
  - [독자적 패러다임](#독자적-패러다임)
  - [Python 생태계](#python-생태계)
  - [데스크톱](#데스크톱)
  - [모바일](#모바일)
  - [기타 언어](#기타-언어)
  - [런타임 및 호스팅](#런타임-및-호스팅)
- [횡단 비교](#횡단-비교)
  - [보안 모델](#보안-모델)
  - [채널 지원 범위](#채널-지원-범위)
  - [LLM 프로바이더 전략](#llm-프로바이더-전략)
  - [메모리 및 학습](#메모리-및-학습)
  - [배포 대상](#배포-대상)
- [선택 가이드](#선택-가이드)
- [기여하기](#기여하기)

---

## 면책 조항

이 가이드는 **아키텍처와 설계 의도**를 설명하며, 완벽하게 동작하는 소프트웨어를 보장하지 않습니다.

**검증 범위**: 모든 리포지토리를 클론하고 소스 코드를 읽어 리포지토리 존재 여부, 라이선스 파일, 주요 언어, 구조적 주장(파일 수, 모듈 구성, trait 정의)을 확인했습니다. 바이너리 빌드, 테스트 실행, 런타임 동작 검증은 수행하지 **않았습니다**. 성능 수치(바이너리 크기, RAM, 부팅 시간)는 프로젝트 README에서 가져온 것이며, 독립적으로 측정한 값이 아닙니다. 채널 및 도구 수는 코드 정의를 기준으로 하며, 실제 통합 여부를 확인한 것은 아닙니다.

**LOC 및 수치 관련 주장**: 많은 프로젝트가 선별적인 지표로 홍보합니다. "~4K LOC"는 핵심 일부만을 가리키는 것일 수 있으며, 전체 코드베이스는 10-50배 더 클 수 있습니다. "Zero unsafe code"는 워크스페이스 수준의 deny에 크레이트별 예외가 있는 경우일 수 있습니다. 발견한 부분에는 이런 뉘앙스를 표기했지만, 누락된 부분이 있을 수 있습니다.

**의견 및 최상급 표현**: "가장 감사하기 쉬운", "최대 보안을 위해 설계된" 등의 표현은 설계 의도와 이 생태계 내에서의 상대적 위치를 나타내며, 절대적인 벤치마크가 아닙니다. 공식적인 보안 감사나 성능 비교는 수행하지 않았습니다.

**라이선스 경고**: 감사 시점 기준으로 두 프로젝트(HermitClaw, DroidClaw)에 LICENSE 파일이 없었습니다. 라이선스 파일이 없는 코드는 구두 주장과 관계없이 법적으로 "All Rights Reserved"입니다. 의존하기 전에 반드시 리포지토리를 확인하세요.

**최신성**: 스타 수와 버전 번호는 특정 시점의 스냅샷입니다. 각 항목 위의 shields.io 배지는 실시간입니다. "인기순" 테이블은 특정 시점 기준입니다. 2026년 12월에 추가된 항목은 2026년 12월 24일 기준 각 리포지토리의 기본 브랜치에서 확인했습니다.

**비공식**: 이 가이드는 나열된 어떤 프로젝트와도 관련이 없으며, 공식 보증을 받지 않았습니다. 메인테이너분 중 부정확한 내용이 있다고 판단되시면 이슈를 열어주세요.

---

## 이 가이드를 읽는 방법

각 프레임워크 항목은 다음 구조를 따릅니다:

> **컨셉** — 핵심 아이디어를 한 문장으로 요약합니다.
>
> **아키텍처** — 에이전트 루프, 도구, 상태 관리의 동작 방식을 설명합니다.
>
> **핵심 트레이드오프** — 이 프레임워크가 최적화하는 부분과 그 대가로 포기하는 부분을 설명합니다.
>
> **이런 경우에 선택하세요** — 이 프레임워크가 최적인 시나리오를 설명합니다.

---

## 탄생 배경

2025년 11월, Peter Steinberger가 **Clawdbot**을 출시했습니다. 여러 메시징 채널을 통해 동작하는 개인 AI 어시스턴트였습니다. 2026년 1월 **OpenClaw**로 이름을 바꾸며 GitHub에서 가장 빠르게 성장하는 오픈소스 프로젝트 중 하나가 되었습니다.

커뮤니티 반응은 갈렸습니다. 좋아하는 사람도 있었지만, 개인 어시스턴트치고 수십만 줄의 TypeScript는 과하다고 생각하는 사람도 있었습니다. 3개월 만에 수십 개의 대안이 등장했고, 각각 다른 트레이드오프를 선택했습니다:

- "감사 가능한 작은 코어로 줄이면 어떨까?" → NanoClaw
- "$5 마이크로컨트롤러에서 돌아가면 어떨까?" → MimiClaw
- "에이전트가 자기 자신을 개선하면 어떨까?" → Hermes Agent
- "데이터베이스가 곧 에이전트라면 어떨까?" → SupaClaw
- "도구가 아니라 생명체라면 어떨까?" → HermitClaw

2026년에는 대기업도 뒤따랐습니다. Alibaba(QwenPaw), Tencent Cloud(Octop), NetEase Youdao(LobsterAI), Huawei(JiuwenSwarm)는 자체 어시스턴트를 내놓았고, NVIDIA(OpenShell, NemoClaw)와 Cloudflare(moltworker, Cloudflare OS)는 에이전트를 어디서 실행하고 무엇에 접근하게 할지에 집중했습니다.

이 가이드는 그 설계 공간을 정리합니다.

---

## 아키텍처 맵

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

**읽는 법**: 왼쪽은 바이너리 크기 순으로 정렬된 컴파일 기반 단일 바이너리 에이전트입니다. 오른쪽은 런타임이 필요한 에이전트입니다. 하단 축은 학습/자기 개선 기능을 가진 에이전트를 표시합니다. 아래쪽 구역에는 데스크톱 앱과 다른 에이전트를 실행하는 기반 계층을 따로 정리했습니다.

---

## 카테고리별 분류

### 풀 플랫폼

#### OpenClaw

> **컨셉**: 원조 프레임워크. 22개 이상의 채널에서 들어오는 메시지를 재시도/폴백 로직이 포함된 실행 파이프라인으로 라우팅하는 허브 앤 스포크 게이트웨이입니다.

**아키텍처**: 대규모 TypeScript 모노레포(소스 감사 결과 .ts/.js 파일 기준 ~200K LOC 측정; 커뮤니티에서는 ~500K를 언급하지만 미검증). 메시지는 포트 18789의 Gateway WebSocket을 통해 진입합니다. 실행 파이프라인은 큐 정책, 재시도/폴백, 우선순위 시스템(workspace → bundled → plugins)을 통한 스킬 해석을 처리합니다. 상태 관리와 메모리 인덱싱은 내부적으로 처리됩니다.

**핵심 트레이드오프**: 복잡성을 대가로 최대한의 기능 완성도를 추구합니다. 코드베이스가 너무 커서 한 사람이 전체를 리뷰하기 어렵습니다. 시스템의 실패 모드가 다양하기 때문에 `openclaw doctor --fix` 명령어가 별도로 존재합니다.

**이런 경우에 선택하세요**: 네이티브 iOS/Android 앱, 음성 웨이크, 라이브 캔버스, 브라우저 기반 온보딩, 그리고 생태계 최대 커뮤니티를 갖춘 프로덕션 레디 어시스턴트가 필요할 때.

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **컨셉**: 에이전트가 아닌 보안 하네스입니다. OpenClaw를 NVIDIA OpenShell 내에서 실행하여 커널 수준 샌드박싱과 관리형 NVIDIA 추론을 제공합니다.

**아키텍처**: NemoClaw는 OpenClaw 플러그인 + CLI 오케스트레이터이며, 독립형 에이전트가 아닙니다. NVIDIA OpenShell을 통해 Landlock + seccomp + 네트워크 네임스페이스 샌드박스를 생성하고, 추론을 NVIDIA Nemotron 모델(120B/253B/49B/30B)로 라우팅하며, 바이너리별 네트워크 정책을 강제합니다(예: Claude Code는 `api.anthropic.com/v1/messages`로의 POST만 허용). SSRF 보호는 전체 IPv4/IPv6 CIDR 범위를 검증합니다. 샌드박스 이미지는 SHA256 다이제스트로 고정됩니다. 에이전트 루프는 없습니다 — 그 부분은 OpenClaw에 존재합니다.

**핵심 트레이드오프**: OpenClaw + NVIDIA OpenShell을 전제 조건으로 요구하는 대신 엔터프라이즈급 커널 격리를 제공합니다. 독립 실행은 불가능합니다.

**이런 경우에 선택하세요**: 규제 대상이거나 보안에 민감한 환경에서 OpenClaw를 운영하며, Landlock/seccomp 격리, 세밀한 네트워크 이그레스 제어, 관리형 NVIDIA 추론이 필요할 때. 알파 상태이며 프로젝트 자체 문서 기준으로 프로덕션 레디가 아닙니다.

`TypeScript` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

---

#### DeerFlow

> **컨셉**: ByteDance의 "슈퍼 에이전트 하네스"입니다. 리드 에이전트가 장시간 작업을 계획하고, 일부를 서브 에이전트에 맡기며, 교체 가능한 샌드박스에서 실행합니다.

**아키텍처**: 2.0은 LangChain/LangGraph 기반으로 처음부터 다시 작성되었으며 v1과 코드를 공유하지 않습니다. `create_agent()` 그래프를 루프 감지, 토큰 예산, 요약, 서브 에이전트 제한, 도구 결과 정제 등 여러 겹의 미들웨어로 감쌉니다. 내장 샌드박스 프로바이더는 8종(`local`, `aio`, `vefaas`, `opensandbox`, `e2b`, `boxlite`, `boxd`, `tenki`)입니다. 로컬 프로바이더는 파일 도구용이며, Bash가 필요한 작업에는 격리된 프로바이더를 써야 합니다. 채팅 채널 9개와 GitHub 웹훅으로 실행되는 에이전트를 지원합니다.

**핵심 트레이드오프**: 긴 작업을 깊이 있게 처리하는 대신 운영 부담(게이트웨이, 프론트엔드, nginx, 샌드박스 이미지)이 큽니다. 런타임 도구 승인은 기본으로 꺼져 있으며, 프로젝트 문서는 Gateway 관리자 계정을 호스트 코드 실행 권한과 동등하게 취급합니다.

**이런 경우에 선택하세요**: 오래 걸리는 리서치, 코딩, 콘텐츠 작업을 서브 에이전트로 나눠 처리하고 싶고, 신뢰할 수 있는 네트워크에서 여러 서비스를 직접 운영할 수 있을 때.

`Python` · `MIT` · [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · ![Stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square)

---

#### JiuwenSwarm

> **컨셉**: Huawei가 플랫폼을 뒷받침하는 openJiuwen 커뮤니티의 스웜 에이전트입니다. Leader가 작업을 분해하고, 다른 프로세스나 다른 머신에서도 실행되는 Teammate를 모아 팀을 구성합니다.

**아키텍처**: Python 기반이며 JiuwenClaw의 후속 프로젝트입니다. 팀 통신은 인프로세스 또는 ZeroMQ(`pyzmq`) 방식이라 리더와 팀원을 서로 다른 호스트에 둘 수 있습니다. Swarmflow는 결정론적 다단계 워크플로를 Python 스크립트로 기술합니다. 스킬은 실제 작업에서 모은 근거를 바탕으로 진화하고, Auto Harness는 하네스 자체를 벤치마크하고 수정합니다. 번들된 `jiuwenbox` 샌드박스는 bubblewrap, Landlock, seccomp를 겹쳐 사용합니다.

**핵심 트레이드오프**: 실제 다중 머신 협업이 가능한 대신 설정에 주의가 필요합니다. README는 도구가 기본적으로 승인을 요청한다고 설명하지만, 저희가 읽은 패키지 기본 `config.yaml`에는 `permissions.enabled`와 `sandbox.enabled`가 모두 `false`입니다. 실제 적용된 설정을 확인하세요. 분산 모드에서는 채널당 활성 세션이 하나로 제한됩니다.

**이런 경우에 선택하세요**: 여러 머신에 걸쳐 협력하는 에이전트가 필요하거나, Huawei 생태계(Xiaoyi 채널, HarmonyOS PC 빌드, Huawei Cloud MaaS)에서 작업할 때.

`Python` · `Apache-2.0` · [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) · ![Stars](https://img.shields.io/github/stars/openJiuwen-ai/jiuwenswarm?style=flat-square)

---

#### Cloudflare OS

> **컨셉**: Cloudflare가 사내에서 쓰던 AI 작업 환경을 오픈소스로 공개한 것입니다. 에이전트와 에이전트가 만든 작은 앱("gadget")은 권한(capability) 기반의 Gatekeeper를 통해서만 외부 서비스에 접근합니다.

**아키텍처**: Workers, Durable Objects, Dynamic Workers 위에 구축되었으며, 오픈소스 `workerd`로 자체 서버에서도 실행할 수 있습니다. 에이전트는 Code Mode로 동작합니다. 즉, 짧은 프로그램을 작성하고 실행하는 방식으로 작업합니다. 리포지토리에는 `gatekeeper-*` 패키지 22개(GitHub, Google, Slack, Notion, Home Assistant, MCP 등)가 있습니다. Gatekeeper는 사용자가 고른 리소스로만 접근을 제한하고, 모든 동작을 기록하며, 부수 효과를 *시뮬레이션*합니다. 덕분에 승인 요청이 쌓이는 동안에도 에이전트는 작업을 계속합니다.

**핵심 트레이드오프**: 비동기 승인과 사용자별 앱 격리를 얻는 대신 Workers 프로그래밍 모델을 받아들여야 합니다. 개인보다는 회사를 위해 설계되었고, 얼리 액세스 단계입니다.

**이런 경우에 선택하세요**: 에이전트에 광범위한 자격 증명을 주지 않으면서, 비개발 직군 동료들이 AI가 작성한 작은 앱을 만들고 공유하게 하고 싶을 때.

`TypeScript` · `Apache-2.0` · [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os) · ![Stars](https://img.shields.io/github/stars/cloudflare/cloudflare-os?style=flat-square)

---

### 경량 프레임워크

#### NanoClaw

> **컨셉**: 작은 코어를 가진 컨테이너 샌드박스 어시스턴트. 설정 파일 없이, 소스를 포크해서 Claude Code로 직접 수정합니다.

**아키텍처**: `src/`에 ~20개의 핵심 TypeScript 소스 파일(테스트와 스킬 포함 총 70개 이상). 각 채팅 세션마다 독립된 Docker 컨테이너(또는 macOS에서 거의 즉시 시작되는 Apple Container)가 할당됩니다. OneCLI Agent Vault를 통한 자격 증명 처리로 API 키가 컨테이너 외부에 유지됩니다. 상태는 파일시스템 기반 IPC(`data/ipc/{group}/`의 JSON 파일)입니다. Claude Agent SDK를 통한 Claude 기반이 기본이지만, API 프록시를 통해 Ollama 로컬 모델도 지원합니다.

**핵심 트레이드오프**: 업그레이드 용이성을 대가로 단순성과 보안을 추구합니다. 각 포크는 의도적으로 분기합니다 — "맞춤형이지, 비대한 소프트웨어가 아닙니다."

**이런 경우에 선택하세요**: 강력한 컨테이너 격리를 갖춘 작고 감사 가능한 코드베이스를 원하며, 설정 파일 대신 소스 코드를 직접 수정하는 것이 편할 때.

`TypeScript` · `MIT` · [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/qwibitai/nanoclaw?style=flat-square)

---

#### nanobot

> **컨셉**: OpenClaw 기능의 99%를 ~4,000줄의 Python으로 구현. 학술 기반(HKU Data Intelligence Lab).

**아키텍처**: `nanobot/`은 18개 이상의 하위 디렉토리(agent, channels, providers, skills, security 등 — 총 97개 이상의 Python 파일)를 가진 Python 패키지입니다. "~4K 핵심 LOC"라고 주장하지만, 이는 에이전트 루프 하위 집합만 계산한 것입니다(`core_agent_lines.sh`로 검증, commands, providers, security, templates를 명시적으로 제외). Anthropic 프롬프트 캐싱을 통한 End-to-end 스트리밍. "Dream" 2단계 메모리가 실시간 대화와 통합된 장기 지식을 분리합니다.

**핵심 트레이드오프**: 더 큰 주변 코드베이스를 대가로 작은 핵심 에이전트 루프를 추구합니다. "4K LOC"라는 주장은 전체 프로젝트가 아닌 감사 가능한 코어를 가리킵니다.

**이런 경우에 선택하세요**: 오후 한나절이면 읽을 수 있을 정도로 작은 Python 네이티브 에이전트를 원하며, 강력한 멀티채널 지원(중국 플랫폼 포함 12개 이상)과 학술적 엄밀함이 필요할 때.

`Python` · `MIT` · [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · ![Stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square)

---

#### BabyClaw

> **컨셉**: Claude Agent SDK 위의 단일 JavaScript 파일. 에이전트의 성격이 진화합니다 — 3일마다 cron 작업이 커뮤니케이션 패턴을 분석하고 에이전트의 정체성을 재작성합니다.

**아키텍처**: 모든 것이 `index.js` 안에 있습니다. 3계층 영속성: `state.json`(현재 상태), 날짜별 마크다운 파일(히스토리), 50개 항목의 롤링 `recent.md`. 4개의 내장 cron이 성격 진화, 패턴 감지, 스킬 제안, 일일 다이제스트를 처리합니다.

**핵심 트레이드오프**: 다른 모든 것을 대가로 극한의 단순성을 추구합니다. 단일 채널(Telegram), 단일 프로바이더(Claude), 데이터베이스 없음.

**이런 경우에 선택하세요**: 흥미로운 성격 진화 메커니즘을 가진, 가능한 한 가장 단순한 에이전트를 원할 때.

`JavaScript` · `MIT` · [yogesharc/babyclaw](https://github.com/yogesharc/babyclaw) · ![Stars](https://img.shields.io/github/stars/yogesharc/babyclaw?style=flat-square)

---

### Rust 네이티브

#### ZeroClaw

> **컨셉**: 7개의 Rust trait으로 전체 시스템을 정의합니다. 설정을 통해 어떤 컴포넌트든 교체 가능합니다. ESP32 펌웨어부터 클라우드까지 배포할 수 있습니다.

**아키텍처**: 핵심 시스템이 Rust trait(providers, channels, tools, memory, tunnels, peripherals)으로 정의됩니다. 모든 것이 컴파일 타임 다형성 — 런타임 오버헤드 제로. 설정 기반 컴포넌트 교체로 코드 변경 없이 TOML을 통해 구현을 선택합니다. 시크릿은 저장 시 암호화됩니다. CI에 129개 이상의 보안 테스트가 포함되어 있습니다.

**핵심 트레이드오프**: 기여자 접근성을 대가로 Rust의 컴파일 타임 보장과 제로 오버헤드를 추구합니다. 확장하려면 Rust를 알아야 합니다.

**이런 경우에 선택하세요**: 가장 넓은 배포 범위(ESP32부터 클라우드까지)와 최소 풋프린트(<5MB RAM, <10ms 시작, 8.8MB 바이너리)를 원하며 Rust에 거부감이 없을 때.

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **컨셉**: 프라이버시 최우선. 자격 증명이 게스트 WASM 메모리에 절대 진입하지 않습니다. 모든 요청과 응답에 대해 유출 스캔이 수행됩니다.

**아키텍처**: WASM 샌드박스 파이프라인: WASM → Allowlist → Leak Scan → Credential → Execute → Leak Scan → WASM. 전용 안전 계층이 프롬프트 인젝션 방어를 담당합니다. ZeroClaw의 모델을 확장한 trait 시스템이 추가 기능(database, embedding, network policy)을 제공합니다. WASM capabilities가 리소스 접근을 제어합니다.

**핵심 트레이드오프**: WASM 샌드박싱과 이중 유출 스캔으로 인한 성능 오버헤드를 대가로 최대 보안을 추구합니다.

**이런 경우에 선택하세요**: 민감한 데이터를 다루며 자격 증명 경계 강제가 포함된 WASM 수준의 격리가 필요할 때. NEAR AI가 후원합니다.

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **컨셉**: 7개의 번들 자율 "Hands"가 24/7 사람의 프롬프트 없이 실행되는 "Agent OS"입니다.

**아키텍처**: 14개의 Rust 크레이트: kernel, runtime, api, channels, memory, types, skills, hands, extensions, wire, cli, desktop, migrate, xtask. 7개의 번들 Hands(Clip, Lead, Collector, Predictor, Researcher, Twitter, Browser)는 항상 동작하는 자율 에이전트로, 사용자 메시지를 기다리지 않습니다. HMAC-SHA256 상호 인증을 사용하는 커스텀 OFP P2P 프로토콜. Merkle 해시 체인 감사와 오염 추적을 갖춘 WASM 이중 미터링 샌드박스.

**핵심 트레이드오프**: Rust 생태계에서 큰 범위(프로젝트 주장 137K LOC, 40개 채널 어댑터, 26-27개 프로바이더 — 소스에 따라 다름)를 다루는 대신 OpenClaw에 버금가는 복잡성을 갖습니다.

**이런 경우에 선택하세요**: 반응형이 아닌 선제적으로 동작하는 자율 에이전트와 강력한 보안(16개 개별 보안 시스템), 그리고 Tauri 데스크톱 앱을 원할 때.

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **컨셉**: ~46개의 모듈형 크레이트(프로젝트 README 기준). 감사 용이성을 위해 설계 — 에이전트 루프가 ~5,000 LOC 안에 들어갑니다.

**아키텍처**: 게이트웨이 패턴: User → Moltis → Axum HTTP/WS를 통한 LLM 프로바이더. SQLite FTS와 벡터 임베딩을 결합한 하이브리드 메모리로 세션 간 회상이 가능합니다. Argon2id 키 유도를 사용하는 XChaCha20-Poly1305 암호화. 음성 지원(다수의 TTS 및 STT 프로바이더). 체크포인트로부터의 세션 분기. Sigstore keyless 서명을 통한 서명된 릴리스. 참고: 프로젝트는 워크스페이스 수준에서 `#[deny(unsafe_code)]`를 설정하지만, FFI/WASM 인터롭을 위해 특정 크레이트에서 `#[allow(unsafe_code)]`를 사용합니다 — 일반적인 Rust 패턴이지만, "zero unsafe"가 결정 요인이라면 참고할 필요가 있습니다.

**핵심 트레이드오프**: 큰 바이너리(프로젝트 README 기준 44MB — 웹 UI + 음성 엔진 포함)를 대가로 보안과 감사 용이성을 추구합니다.

**이런 경우에 선택하세요**: 음성 지원과 컴팩트하고 리뷰 가능한 에이전트 루프를 갖춘 Rust의 안전성 보장을 원할 때.

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **컨셉**: 9계층 보안이 기본으로 전부 활성화되며, 설정이 필요 없습니다. ~6MB 바이너리, 워크스페이스당 ~6MB RAM.

**아키텍처**: MessageBus가 Channels → Agent Loop → Provider Stack으로 라우팅합니다. 기본 활성화된 9개 보안 계층: (1) Sandbox(6가지 런타임 옵션), (2) Prompt Injection Detection, (3) Secret Leak Scanner, (4) Policy Engine, (5) Input Validator, (6) Shell Blocklist, (7) SSRF Prevention, (8) Chain Alerting(write→execute 같은 위험한 시퀀스 감지), (9) Tool Approval Gate.

**핵심 트레이드오프**: 유연성을 대가로 기본 보안을 추구합니다(일부 소스에서 주장하는 7개가 아닌 9개 계층). 멀티테넌트 지원(워크스페이스당 ~6MB로 수백 개 운용 가능)하지만 허용 범위에 대해 독자적인 기준을 가집니다.

**이런 경우에 선택하세요**: 여러 사용자를 위해 에이전트를 호스팅하며, 테넌트별 설정 없이 강력한 기본 보안이 필요할 때.

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **컨셉**: 자기 수정 에이전트. 자신의 소스 코드를 편집하고, 재빌드하고, `exec()`로 핫 리스타트합니다.

**아키텍처**: 턴 사이에 수정 가능한 라이브 편집 파일(SOUL, IDENTITY, USER, AGENTS, TOOLS, MEMORY)을 가진 Brain 시스템. `/rebuild`는 소스를 `~/.opencrabs/source/`에 클론하고, 빌드 후 `exec()`로 실행 중인 프로세스를 교체합니다. embeddinggemma-300M(768-dim, 외부 API 불필요)을 통한 로컬 임베딩. `zeroize` 크레이트가 RAM에서 API 키를 소거합니다. JSON-RPC 2.0 기반 A2A Protocol(Agent-to-Agent).

**핵심 트레이드오프**: 안정성을 대가로 진정한 자기 수정을 추구합니다. 자기 자신을 재작성하는 에이전트는 스스로 망가질 수도 있습니다.

**이런 경우에 선택하세요**: 자체 코드와 도구를 수정하며 학습하는 에이전트와, 병렬 세션을 위한 tmux 스타일 TUI를 원할 때.

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **컨셉**: 16개 채널 어댑터를 갖춘 Rust 에이전트(소스 감사 기준: Telegram, Discord, Slack, Feishu/Lark, IRC, Web, Matrix, DingTalk, Email, iMessage, Nostr, QQ, Signal, WeChat, WhatsApp, ACP).

**아키텍처**: Rust로 재작성된 통합 에이전트 루프. 내장 문서 처리(PDF, DOCX, XLSX, PPTX). stdio 서버 모드를 위한 ACP(Agent Client Protocol). MCP 지원 포함. 진단을 위한 `microclaw doctor`와 자체 업데이트를 위한 `microclaw upgrade`.

**핵심 트레이드오프**: 성숙도를 대가로 채널 폭을 추구합니다. Telegram, Discord, Slack, Feishu/Lark, IRC, Web, Matrix 등을 지원하지만, pre-v1.0(v0.1.x) 단계입니다.

**이런 경우에 선택하세요**: 서양 채널과 함께 Feishu/Lark 및 중국 플랫폼을 지원하는 Rust 에이전트가 필요하며, 초기 단계 소프트웨어에 거부감이 없을 때.

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### 임베디드 / 엣지

#### NullClaw

> **컨셉**: 678KB 바이너리. 50개 이상의 프로바이더, 19개 채널, 35개 이상의 도구 — 모두 1MB 미만의 RAM에서 동작. 부팅 시간 <2ms.

**아키텍처**: 수동 vtable 인터페이스(함수 포인터 테이블 — 컴파일러 생성 trait object 오버헤드 없음)를 사용하는 Zig. `comptime` 메타프로그래밍으로 proc macro / codegen 비대화를 방지합니다. SQLite 하이브리드: vector BLOBs + FTS5 + BM25. 단일 `build.zig`에서 ARM, x86, RISC-V로 크로스 컴파일. 계층적 샌드박스 자동 감지: Landlock → Firejail → Bubblewrap → Docker.

**핵심 트레이드오프**: 생태계 성숙도를 대가로 극한의 미니멀리즘을 추구합니다. Zig는 Rust나 Go보다 커뮤니티가 작습니다.

**이런 경우에 선택하세요**: Raspberry Pi GPIO 제어부터 VPS 배포까지 실행 가능한 극도로 작은 에이전트 바이너리를 원할 때.

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **컨셉**: $10 하드웨어에서 동작하는 Go 단일 바이너리. RISC-V, ARM, MIPS, x86로 크로스 컴파일됩니다.

**아키텍처**: `cmd/` + `pkg/` + `config/` + `web/` 구조. 30개 이상의 LLM 백엔드에 대한 프로바이더 추상화. 네이티브 MCP 통합. 참조 타겟: LicheeRV-Nano($9.90, 0.8GHz 싱글코어). 핵심 코드의 95%가 AI 생성(nanobot 아키텍처에서 영감을 받았으나 Go로 처음부터 재구축).

**핵심 트레이드오프**: 기능 깊이를 대가로 하드웨어 접근성을 추구합니다. Go의 단순성이 $10 배포를 가능하게 하지만, Rust에서 가능한 고급 패턴은 제한됩니다.

**이런 경우에 선택하세요**: 저가 하드웨어(Termux를 통한 구형 안드로이드폰, RISC-V 보드, RPi)에서 에이전트를 실행하고 싶으며, Go가 주력 언어일 때.

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **컨셉**: ESP32-S3에서 FreeRTOS 위의 C. Linux도, Node.js도, 셸도 없습니다. USB 전원으로 동작합니다.

**아키텍처**: 듀얼 코어: Core 0은 I/O(WiFi, Telegram, WebSocket, serial)를 처리하고, Core 1은 에이전트 루프만 전담 실행합니다(`xTaskCreatePinnedToCore`로 고정). 16MB 플래시, 8MB PSRAM. 턴당 최대 10회 반복의 ReAct 에이전트 루프(LLM 응답당 4개 병렬 도구 호출).

**핵심 트레이드오프**: 제한된 컴퓨팅과 채널을 대가로 가능한 한 가장 낮은 전력과 비용($5-10 보드, ~0.5W)을 추구합니다.

**이런 경우에 선택하세요**: 컴퓨터 위의 소프트웨어 에이전트가 아니라, 책상 위에 놓고 USB 전원으로 상시 동작하는 물리적인 AI 디바이스를 원할 때.

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### 독자적 패러다임

#### Hermes Agent

> **컨셉**: 폐쇄형 학습 루프를 가진 유일한 에이전트. 복잡한 작업이 자동으로 재사용 가능한 스킬이 되고, 이후 사용 시 스킬이 개선됩니다.

**아키텍처**: 동기식 `AIAgent` 클래스 실행: 프롬프트 구성 → LLM 호출 → 도구 디스패치 → 결과 추가 → 루프(최대 90회 반복). 학습 루프: 복잡한 작업이 자동 스킬 생성을 트리거 → 스킬이 agentskills.io 문서로 저장 → 이후 사용 시 스킬이 자기 수정 → Honcho 변증법적 사용자 모델링이 세션 간 사용자 이해를 구축합니다. 6개 터미널 백엔드: local, Docker, SSH, Modal(서버리스), Daytona(클라우드 워크스페이스), Singularity(HPC). OAuth 및 sampling 지원을 갖춘 MCP 퍼스트클래스.

**핵심 트레이드오프**: 완성도를 대가로 학습과 유연성을 추구합니다. 네이티브 앱도, GUI도 없이 CLI/TUI + 메시징 플랫폼만 지원합니다. 다수의 LLM 프로바이더(Anthropic, OpenAI, Google, xAI, DeepSeek, Kimi, MiniMax, 그리고 200개 이상 모델을 위한 OpenRouter)를 지원하며, 재시작 없이 `/model`로 실시간 전환이 가능합니다.

**이런 경우에 선택하세요**: 시간이 지날수록 개선되는 에이전트, 어디서든(노트북에서 $5 VPS, HPC 클러스터까지) 실행 가능한 에이전트를 원하며, GUI 완성도보다 모델 자유도를 중시할 때. 자체 모델을 훈련하는 경우(Atropos RL 파이프라인)에도 적합합니다.

`Python` · `MIT` · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · ![Stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square)

---

#### HermitClaw

> **컨셉**: 도구가 아닌 자율적인 디지털 생명체입니다. 스스로 연구 주제를 선택하고, 보고서를 작성하며, 수일에서 수주에 걸쳐 자발적인 신념을 형성합니다.

**아키텍처**: 5초 간격의 연속 루프: context → LLM → tool → store → reflect. 키보드 엔트로피에서 생성된 SHA-512 성격 게놈이 3개의 호기심 도메인(50개 옵션 중), 2개의 사고 스타일(16개 옵션 중), 1개의 기질(8개 옵션 중)을 결정론적으로 선택합니다. Park et al. 2023 Generative Agents 논문에서 영감을 받은 메모리: recency(지수 감쇠) + importance(LLM이 1-10으로 평가) + relevance(코사인 유사도). 계층적 반성: depth-0(생각) → depth-1(패턴) → depth-2+(신념).

**핵심 트레이드오프**: 실용성을 대가로 철학적 참신함을 추구합니다. 엔지니어링보다 예술에 가깝습니다.

**이런 경우에 선택하세요**: 생산성 도구가 아닌, 자율적인 AI 생명체가 어떤 모습인지 탐구하고 싶을 때. "연구하는 다마고치."

`Python` · `No LICENSE file` · [brendanhogan/hermitclaw](https://github.com/brendanhogan/hermitclaw) · ![Stars](https://img.shields.io/github/stars/brendanhogan/hermitclaw?style=flat-square)

---

#### SupaClaw

> **컨셉**: 데몬 제로. PostgreSQL이 곧 애플리케이션입니다 — 메시지 브로커, 상태 저장소, 스케줄러, 감사 로그. 컴퓨팅은 Edge Functions로 처리합니다.

**아키텍처**: 상태 비저장 컴퓨팅을 위한 Supabase Edge Functions(Deno). 커스텀 스케줄러가 아닌 pg_cron을 통한 내구성 있는 스케줄링(SQL이 보장). Row Level Security가 에이전트에 대한 자격 증명 노출을 방지합니다. 멀티 프로바이더 지원을 위한 Vercel AI SDK. 데이터베이스 백업이 곧 완전한 시스템 스냅샷입니다. 모든 실행 상태를 SQL로 조회할 수 있습니다.

**핵심 트레이드오프**: Supabase 종속과 제한된 컴퓨팅(Edge Function 제약)을 대가로 인프라 관리 제로를 추구합니다.

**이런 경우에 선택하세요**: 이미 Supabase를 사용하고 있으며, 서버 관리 없는 에이전트를 원할 때. `SELECT * FROM jobs WHERE status = 'failed'`가 디버깅 도구입니다.

`TypeScript` · `MIT` · [vincenzodomina/supaclaw](https://github.com/vincenzodomina/supaclaw) · ![Stars](https://img.shields.io/github/stars/vincenzodomina/supaclaw?style=flat-square)

---

#### TinyClaw (TinyAGI)

> **컨셉**: 채널별 프로세스 격리. 각 메시징 채널(Discord, Telegram, WhatsApp)이 포크된 자식 프로세스로 실행됩니다. SQLite WAL이 메시지 브로커 — Redis도, RabbitMQ도 필요 없습니다.

**아키텍처**: 듀얼 런타임: TypeScript(큐 관리), Node.js `fork()`(채널 프로세스). 에이전트 간 통신은 WAL 모드의 공유 SQLite 큐를 통해 원자적 트랜잭션으로 이루어집니다. 체인 실행(Agent A 출력 → Agent B 입력)과 팬아웃 병렬 처리. 5회 재시도의 Dead-letter 큐.

**핵심 트레이드오프**: 채널별 포크 프로세스 생성 오버헤드를 대가로 강력한 채널 격리를 추구합니다.

**이런 경우에 선택하세요**: "1인 기업"을 위한 멀티에이전트 팀 오케스트레이터와 SQLite 기반 내구성 있는 큐잉을 원할 때.

`TypeScript` · `MIT` · [TinyAGI/tinyagi](https://github.com/TinyAGI/tinyagi) · ![Stars](https://img.shields.io/github/stars/TinyAGI/tinyagi?style=flat-square)

---

### Python 생태계

#### AstrBot

> **컨셉**: 14개 이상의 IM 플랫폼, 대규모 플러그인 마켓플레이스, 데스크톱 앱. Claw 생태계보다 먼저 존재한 프로젝트(원래 QQChannelChatGPT, 2022년 12월 생성) — 이 목록에서 가장 성숙한 코드베이스입니다.

**아키텍처**: 이벤트 버스 + 메시지 파이프라인(2022년 이후 3차 대규모 리팩토링). 플러그인 마켓플레이스(프로젝트 주장 1,000개 이상의 커뮤니티 플러그인). 자동 컨텍스트 압축. Linux/macOS용 데스크톱 에디션(AstrBot-desktop). WebUI에 Monaco Editor 탑재.

**핵심 트레이드오프**: AGPL-3.0 라이선스(생태계에서 가장 제한적 — 상업적 사용 시 소스 공개 필수)를 대가로 최대 플랫폼 커버리지와 플러그인 생태계를 추구합니다.

**이런 경우에 선택하세요**: 성숙한 플러그인 생태계와 함께 폭넓은 IM 플랫폼 지원(특히 중국 플랫폼: QQ, WeChat Work, Feishu, DingTalk)이 필요할 때. 참고: WhatsApp 등 일부 플랫폼은 "Coming Soon"으로 표시되어 있습니다. AGPL 라이선스에 유의하세요.

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **컨셉**: 동적 스킬 생성을 갖춘 "신경계" 아키텍처 — 에이전트가 자체 도구를 작성하고, AST 파싱으로 검증합니다.

**아키텍처**: 중앙 `app.py`가 29개의 읽기 전용 핵심 스킬과, 에이전트가 런타임에 AST 검증을 통해 새 도구를 생성하는 동적 스킬 디렉토리를 조율합니다. CDP를 통해 기존 Chrome 세션에 연결 가능 — 로그인된 계정에 직접 접근합니다(API 키 불필요). 깊은 Google 생태계 통합(Calendar, Gmail, Drive, Maps). ChromaDB 벡터 저장소 + JSONL 로그.

**핵심 트레이드오프**: 최대 기능(에이전트가 자체 도구를 생성 + 기존 브라우저 세션 사용)을 제공하는 대신 보안 공격 표면이 상당히 넓어집니다. README에 경고: 로컬 전용.

**이런 경우에 선택하세요**: Google 서비스와 깊이 통합되고, 기존 브라우저 세션을 자동화할 수 있는 로컬 전용 에이전트를 원할 때.

`Python` · `MIT` · [TrinityClaw/trinity-claw](https://github.com/TrinityClaw/trinity-claw) · ![Stars](https://img.shields.io/github/stars/TrinityClaw/trinity-claw?style=flat-square)

---

#### QwenPaw

> **컨셉**: Alibaba AgentScope 팀의 개인 어시스턴트로, 이전 이름은 CoPaw입니다. 로컬이나 클라우드에서 실행되며, 자체 에이전트 작업용으로 학습한 소형 모델을 제공합니다.

**아키텍처**: AgentScope 2.x 기반 Python 프로젝트입니다. 메모리는 ReMe가 담당하며, 원문 그대로의 대화 기록과 서로 연결된 Markdown 지식 베이스를 함께 유지합니다. 채널은 플러그인이고 리포지토리에 18개(DingTalk, Feishu, WeChat, QQ, Telegram, iMessage, Matrix, SIP 등)가 있습니다. 셸 명령은 플랫폼별 샌드박스에서 실행됩니다: macOS는 Seatbelt, Linux는 Bubblewrap 또는 Landlock, Windows는 AppContainer. 그 위에 Tool Guard, File Guard, Skill Scanner, Access Policy가 있습니다.

**핵심 트레이드오프**: 폭넓은 기능을 얻는 대신 규모가 큽니다. Python 파일만 3,300개가 넘고 웹 콘솔도 별도로 있어, 읽고 이해할 코드베이스라기보다 설정해서 쓰는 플랫폼입니다.

**이런 경우에 선택하세요**: 중국 채널과 서구권 채널을 하나의 어시스턴트로 묶되 관대한 라이선스가 필요하거나(AstrBot은 AGPL), 소형 로컬 모델로 완전히 오프라인에서 운영하고 싶을 때.

`Python` · `Apache-2.0` · [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) · ![Stars](https://img.shields.io/github/stars/agentscope-ai/QwenPaw?style=flat-square)

---

#### Octop

> **컨셉**: 가정이나 소규모 팀을 위한 Tencent Cloud의 셀프 호스팅 어시스턴트입니다. 서버 하나를 여러 사용자가 쓰고, 각자 자신만의 전문 에이전트("expert")를 둡니다.

**아키텍처**: 단일 FastAPI 프로세스가 대시보드, CLI, 채팅 채널, cron을 모두 제공하며, 외부 브로커 없이 하나의 인프로세스 메시지 프로세서로 처리합니다. 상태는 부팅 시 SQLite(WAL) 또는 PostgreSQL에서 복원합니다. 에이전트 루프, 채팅 게이트웨이, 메모리, 브라우저는 별도 패키지(`octop-harness`, `octop-gateway`, `octop-memory`, `octop-browser`)입니다. 채널 카탈로그에는 12종이 정의되어 있습니다. 에이전트 파일은 로컬 디스크, Docker, PostgreSQL, 오브젝트 스토리지에 둘 수 있습니다.

**핵심 트레이드오프**: 다중 사용자 격리와 단순한 운영을 얻는 대신 구조를 한 단계 더 따라가야 합니다. 에이전트 루프가 이 리포지토리에 없으므로 감사하려면 `octop-harness`도 읽어야 합니다. Docker 샌드박스는 직접 켜야 합니다.

**이런 경우에 선택하세요**: 여러 사람이 에이전트, 자격 증명, 작업 공간을 분리한 채 하나의 배포를 함께 써야 할 때.

`Python` · `MIT` · [TencentCloud/Octop](https://github.com/TencentCloud/Octop) · ![Stars](https://img.shields.io/github/stars/TencentCloud/Octop?style=flat-square)

---

#### CowAgent

> **컨셉**: 2022년 WeChat 챗봇(chatgpt-on-wechat)으로 시작해 본격적인 개인 에이전트로 성장한 프로젝트입니다. 유휴 상태의 대화를 스스로 검토해 메모리와 스킬을 개선합니다.

**아키텍처**: Python 기반이며 채널, 에이전트 코어, 모델이 분리되어 있습니다. 실행당 의사 결정은 기본 100단계로 제한됩니다. 백그라운드 스레드가 새 내용이 충분히 쌓인 유휴 세션을 찾아, 제한된 도구만 가진 격리된 검토 에이전트를 실행합니다. 검토 에이전트는 수정 전에 메모리와 스킬의 스냅샷을 남기므로 되돌릴 수 있으며, 대부분의 검토는 아무것도 바꾸지 않도록 설계되었습니다. 메모리는 3계층(컨텍스트, 일일, 코어)이며 키워드와 벡터 검색을 함께 씁니다.

**핵심 트레이드오프**: 성숙한 채널 계층과 신중한 자기 개선을 얻는 대신 기본 보안 경계가 느슨합니다. 프로젝트의 SECURITY.md도 권한 모드가 OS 샌드박스가 아니라 인자 수준의 검사라고 명시합니다. Seatbelt/bubblewrap 샌드박스는 직접 켜야 하며 셸 명령에만 적용됩니다.

**이런 경우에 선택하세요**: WeChat, Feishu, DingTalk, WeCom을 주로 쓰면서, 사용할수록 나아지되 변경을 되돌릴 수 있는 MIT 라이선스 에이전트를 원할 때.

`Python` · `MIT` · [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) · ![Stars](https://img.shields.io/github/stars/zhayujie/CowAgent?style=flat-square)

---

#### Agent Zero

> **컨셉**: 에이전트에게 Linux 컴퓨터 한 대를 통째로 줍니다. 터미널, 브라우저, 데스크톱이 Docker 컨테이너에서 실행되며, 사용자가 지켜보다가 직접 조작할 수 있습니다.

**아키텍처**: Python 기반입니다. `Agent.monologue()`는 모델이 `response` 도구를 호출할 때까지 반복합니다. 거의 모든 단계에서 확장 훅(`message_loop_start`, `tool_execute_before`, `response_stream_chunk` 등)이 호출되므로, 동작의 대부분은 코어가 아니라 `extensions/`, `plugins/`, `prompts/`에 있습니다. `call_subordinate`는 자체 프로필을 가진 하위 에이전트를 실행합니다. 모델은 LiteLLM을 거칩니다.

**핵심 트레이드오프**: 개방성을 얻는 대신 안전장치가 적습니다. 컨테이너가 주된 경계이며, 선택 사항인 A0 CLI 커넥터는 의도적으로 그 경계를 넘어 호스트까지 접근을 넓힙니다.

**이런 경우에 선택하세요**: 프롬프트와 루프 동작을 깊이 커스터마이징하고 싶거나, LibreOffice나 Blender 같은 실제 데스크톱 소프트웨어를 다루는 에이전트가 필요할 때.

`Python` · `MIT` · [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero) · ![Stars](https://img.shields.io/github/stars/agent0ai/agent-zero?style=flat-square)

---

### 데스크톱

#### goose

> **컨셉**: Block에서 시작해 지금은 Agentic AI Foundation(Linux Foundation)이 관리하는 범용 에이전트입니다. 리포지토리에는 goose를 구성하는 Rust 컴포넌트 모음인 oi-kit도 함께 들어 있습니다.

**아키텍처**: 에이전트 루프는 저장된 대화 위에서 동작하는, 순서가 정해진 재진입 가능 상태 머신입니다. LLM 호출, 도구 호출, 승인, 압축, 서브 에이전트가 각각 하나의 연산이므로 저장된 상태에서 세션을 재개할 수 있습니다. 도구는 MCP로 연결합니다. 데스크톱 앱은 ACP로 백엔드와 통신하며, 다른 클라이언트도 같은 방식으로 연결할 수 있습니다. 지원되는 로컬 모델은 별도 추론 서버 없이 프로세스 안에서 실행됩니다.

**핵심 트레이드오프**: 임베딩하기 쉽고 거버넌스가 벤더 중립적인 대신 채팅 채널 지원은 좁습니다. 소스에 있는 메시징 게이트웨이는 Telegram뿐입니다. 기본 모드는 도구 호출을 자동 승인하며(`GooseMode::Auto`), `approve`와 `smart_approve`는 직접 선택해야 합니다.

**이런 경우에 선택하세요**: 재단이 관리하는 데스크톱 또는 CLI 에이전트를 원하거나, 자사 제품에 넣을 에이전트 백엔드가 필요할 때.

`Rust` · `Apache-2.0` · [aaif-goose/goose](https://github.com/aaif-goose/goose) · ![Stars](https://img.shields.io/github/stars/aaif-goose/goose?style=flat-square)

---

#### LobsterAI

> **컨셉**: NetEase Youdao의 데스크톱 에이전트입니다. 작업은 컴퓨터가 하고, iOS, Android, HarmonyOS 네이티브 앱으로 감독합니다.

**아키텍처**: 번들된 DeepSeek Harness(DSH) 런타임 위에 Electron과 React로 만들었습니다. DSH는 이전의 OpenClaw 엔진을 대체했으며, 첫 실행 시 기존 OpenClaw 데이터를 마이그레이션합니다. 자체 번들 두 개가 DSH를 확장합니다: 하나는 호스트 도구와 승인 가드, 다른 하나는 채팅 채널 드라이버입니다. 작업은 SQLite 스케줄러에서 세 가지 권한 프리셋(`read-only`, `workspace-write`, `danger-full-access`) 중 하나로 실행됩니다. Word, Excel, PowerPoint 파일을 에이전트와 나란히 실시간으로 편집할 수 있습니다.

**핵심 트레이드오프**: 완성도 높은 기기 간 경험을 얻는 대신 외부 에이전트 런타임에 의존합니다. 데스크톱 앱은 macOS와 Windows용이며, Linux 빌드는 안내되어 있지 않습니다.

**이런 경우에 선택하세요**: 주로 Office 문서와 로컬 파일로 일하고, 휴대폰에서 작업을 지시하고 승인하고 싶을 때.

`TypeScript` · `MIT` · [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) · ![Stars](https://img.shields.io/github/stars/netease-youdao/LobsterAI?style=flat-square)

---

#### MagenticLite (Magentic-UI)

> **컨셉**: 소형 모델을 위한 Microsoft AI Frontiers의 에이전트입니다. 한 모델이 계획하고, 별도의 브라우저 전용 모델이 클릭합니다.

**아키텍처**: Python 기반입니다. 오케스트레이터(MagenticBrain)가 파일과 셸 명령을 처리하고 브라우저 작업은 Fara에 넘깁니다. 두 역할 모두 OpenAI 호환 엔드포인트라면 무엇이든 쓸 수 있습니다. 코드와 브라우저 세션은 경량 QEMU 가상 머신인 Quicksand에서 실행됩니다. 기본 승인 정책은 신뢰할 수 없다고 판단한 도구 호출 전에 사용자에게 묻습니다.

**핵심 트레이드오프**: 적은 연산 자원과 VM 격리를 얻는 대신 능력이 제한됩니다. 프로젝트의 한계 문서는 약한 요약 능력, 긴 대화에서의 품질 저하, 이미지 입력 미지원을 명시합니다. 웹 UI만 있고 채팅 채널은 없는 연구용 프로토타입입니다.

**이런 경우에 선택하세요**: 직접 호스팅하는 모델로 브라우저와 파일 작업을 자동화하고, 위험한 단계는 사람이 승인하게 하고 싶을 때.

`Python` · `MIT` · [microsoft/magentic-ui](https://github.com/microsoft/magentic-ui) · ![Stars](https://img.shields.io/github/stars/microsoft/magentic-ui?style=flat-square)

---

#### nod

> **컨셉**: 실제 웹사이트에서 잡무를 처리하는 n8n의 개인 에이전트입니다. 에이전트가 무엇을 할 수 있는지는 프롬프트가 아니라 서버가 결정합니다.

**아키텍처**: Node 프로세스 하나와 Linux 작업 공간 및 Chromium용 Docker 컨테이너, 상태 저장용 PostgreSQL로 구성되며, Pi 에이전트 런타임 위에 구축되었습니다. 각 잡무는 별도로 저장되는 세션입니다. 어떤 동작을 허용하려면 검사 모델이 이를 허락한 사용자의 말을 그대로 인용해야 하고, 서버는 그 인용이 실제로 있는지 확인합니다. Vault가 비밀번호와 카드 번호를 페이지에 직접 입력하므로 모델은 이를 보지 못합니다.

**핵심 트레이드오프**: 강력한 권한 통제를 얻는 대신 구성이 무겁고 성숙도가 낮습니다. 컨테이너와 PostgreSQL이 필요하고, v0.1.0 연구 프리뷰 단계입니다. 앱 연결은 기본적으로 n8n이 호스팅하는 서비스를 거치며, 사용 데이터 공유도 기본으로 켜져 있습니다.

**이런 경우에 선택하세요**: 로그인, 양식 작성, 결제를 대신해 줄 에이전트가 필요하고, 채널 수보다 승인 기록이 더 중요할 때.

`TypeScript` · `Apache-2.0` · [n8n-io/nod](https://github.com/n8n-io/nod) · ![Stars](https://img.shields.io/github/stars/n8n-io/nod?style=flat-square)

---

#### OpenHuman

> **컨셉**: 데스크톱 앱이면서 임베딩 가능한 라이브러리이기도 한 Rust 하네스입니다. 한 프로세스에서 많은 에이전트를 실행하도록 만들었습니다.

**아키텍처**: 크레이트가 엄격하게 계층화되어 있습니다: `openhuman-core` → `embed` → `tinyhumans` → `rpc` → 앱, CLI 또는 TUI. 기능은 내부 버스에 연결된 모듈이며 필요할 때 로드됩니다. `Runtime` 하나가 에이전트를 개수 제한 없이 호스팅하고, 각 에이전트는 자체 모델, 도구, 샌드박스 모드를 가집니다. 큰 도구 결과는 압축하거나 검색 가능한 핸들로 대체합니다. 명령은 Landlock/bubblewrap 격리 환경이나 Docker에서 실행할 수 있습니다.

**핵심 트레이드오프**: 높은 집적도를 얻는 대신 기본값이 느슨합니다. 프로젝트는 $10 VPS에서 500개 이상의 에이전트를 실행한다고 주장합니다(자체 벤치마크). 승인 게이트의 대부분을 포함하는 자율성 정책은 기본으로 꺼져 있는데, 문서가 에이전트가 이미 컨테이너 안에서 실행된다고 가정하기 때문입니다. GPL-3.0이라 비공개 소스 제품에 넣는 데도 제약이 있습니다.

**이런 경우에 선택하세요**: 고객마다 에이전트를 하나씩 두는 제품을 만들거나, 빠른 데스크톱 에이전트를 원하면서 승인 정책을 직접 켤 수 있을 때.

`Rust` · `GPL-3.0` · [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) · ![Stars](https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat-square)

---

#### Osaurus

> **컨셉**: Apple Silicon Mac을 위한 네이티브 Swift 에이전트입니다. 메모리, 도구, 신원은 Mac에 남고 모델은 바꿔 끼울 수 있습니다.

**아키텍처**: 로컬 추론은 MLX에서 실행되며 클라우드 프로바이더는 선택 사항입니다. Orchestrator는 요청을 분배할 뿐 파일, 브라우저, 샌드박스 도구를 직접 갖지 않습니다. 커스텀 에이전트는 명시적인 `todo`, `clarify`, `complete` 도구로 루프를 실행합니다. 코드는 Apple의 Containerization 프레임워크로 만든 Linux VM에서 에이전트마다 별도의 컨테이너로 실행됩니다. 클라우드로 요청을 보내기 전에 온디바이스 필터가 이름, 키 등 민감 정보를 자리표시자로 바꾸고, 유출이 감지되면 요청을 차단합니다.

**핵심 트레이드오프**: macOS와 깊이 통합되는 대신 이식성이 없습니다. Apple Silicon과 macOS 15.5 이상이 필요하고, 샌드박스에는 macOS 26 이상이 필요합니다.

**이런 경우에 선택하세요**: Mac을 쓰면서 로컬 모델로 오프라인 작업을 하고 싶고, 캘린더, 메일, 메모를 네이티브 도구로 쓰고 싶을 때.

`Swift` · `MIT` · [osaurus-ai/osaurus](https://github.com/osaurus-ai/osaurus) · ![Stars](https://img.shields.io/github/stars/osaurus-ai/osaurus?style=flat-square)

---

### 모바일

#### ClawDroid

> **컨셉**: Go 백엔드가 내장된 네이티브 Android APK. 전체 에이전트가 디바이스 위에서 실행됩니다 — 서버 불필요.

**아키텍처**: Kotlin/Jetpack Compose 프론트엔드 + APK 내부에 네이티브 라이브러리로 컴파일된 Go 백엔드. `ws://127.0.0.1:18793`의 로컬 WebSocket. 카테고리별로 정리된 40개 이상의 도구(alarm, calendar, contacts, communication, media, navigation, device control, settings, web). 디바이스 자동화를 위한 접근성 서비스.

**핵심 트레이드오프**: 제한된 컴퓨팅을 대가로 진정한 온디바이스 실행을 추구합니다. 휴대폰 CPU가 에이전트 루프를 실행합니다.

**이런 경우에 선택하세요**: 서버 없이 동작하는 네이티브 Android 앱 형태의 AI 어시스턴트를 원하며, 기본 디지털 어시스턴트로 설정할 수 있길 원할 때.

`Go/Kotlin` · `MIT` · [KarakuriAgent/clawdroid](https://github.com/KarakuriAgent/clawdroid) · ![Stars](https://img.shields.io/github/stars/KarakuriAgent/clawdroid?style=flat-square)

---

#### DroidClaw

> **컨셉**: 구형 폰을 AI 에이전트로 전환합니다. 목표를 주면, ADB 접근성 트리를 통해 화면을 읽고, 생각하고, 탭합니다.

**아키텍처**: 인지-추론-행동 루프. ADB 접근성 트리를 파싱합니다(WebViews/Flutter/게임에서는 스크린샷 비전으로 폴백). 세 가지 실행 모드: Interactive(단계별 LLM 추론), Workflows(JSON 템플릿, AI 기반), Flows(YAML, 결정론적, LLM 없음). 복원력을 위한 stuck 루프 감지 + 드리프트 감지.

**핵심 트레이드오프**: 속도와 안정성을 대가로, API 통합 없이 모든 앱에서 동작합니다. 화면 읽기는 본질적으로 불안정합니다.

**이런 경우에 선택하세요**: API가 없는 Android 앱(메시징, 소셜 미디어, 레거시 앱)을 $30 구형 폰으로 자동화하고 싶을 때.

`TypeScript` · `No LICENSE file` · [unitedbyai/droidclaw](https://github.com/unitedbyai/droidclaw) · ![Stars](https://img.shields.io/github/stars/unitedbyai/droidclaw?style=flat-square)

---

### 기타 언어

#### Autobot

> **컨셉**: Crystal 언어 — Ruby 문법에 C 성능. 2MB 바이너리, 5MB RAM, <20ms 시작. 커널 수준 샌드박싱.

**아키텍처**: 98.9% Crystal. Docker/bubblewrap 마운트 네임스페이스를 통한 커널 수준 샌드박싱(애플리케이션 수준 경로 검사가 아님). Cron 작업은 `channel: "system"`으로 이벤트 버스에 `InboundMessage`를 발행 — cron 작업은 말 그대로 메시지일 뿐이며, 완전한 에이전트 턴을 트리거합니다. 50개 메시지 임계치에서 메모리 통합이 이루어지는 JSONL 세션 관리.

**핵심 트레이드오프**: Crystal의 작은 커뮤니티를 대가로 생태계 최고의 리소스 효율성을 추구합니다. 기여자를 찾기가 어렵습니다.

**이런 경우에 선택하세요**: 단일 머신에서 수십 개의 격리된 봇 인스턴스를 실행하고 싶으며, C급 성능의 Ruby 유사 문법을 선호할 때.

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **컨셉**: 의존성 제로의 Go 단일 바이너리. Telegram/Discord/Slack 내장, 임베디드 웹 대시보드, goroutine을 통한 동시 도구 실행.

**아키텍처**: `internal/agent/loop.go`(~836줄)에 완전한 ReAct 에이전트 루프를 구현합니다. Gateway가 pub/sub 메시지 버스로 멀티에이전트 팀을 오케스트레이션합니다. 13개 내장 도구(exec, 파일 I/O, web fetch/search, 메모리 검색, cron, 서브에이전트 생성). JSON-RPC 2.0 서브프로세스를 통한 플러그인 시스템. MCP 지원(stdio + HTTP). 2개의 네이티브 LLM 프로바이더: OpenAI 호환(OpenAI, DeepSeek, Gemini, Groq, Ollama, OpenRouter 커버) + Anthropic Messages API. 이중 레이어 메모리: MEMORY.md(LLM이 업데이트하는 영속적 사실) + FTS5 검색 가능한 대화 로그. Skills learner가 N회 도구 호출 후 패턴을 자동 추출합니다. 연속 인자의 SHA256 해시를 통한 루프 감지.

**핵심 트레이드오프**: 작은 커뮤니티와 기본적으로 관대한 보안(선택적 Docker 샌드박스, 커널 수준 격리 없음)을 대가로 Go의 단순성과 제로 의존성 배포를 추구합니다. OpenClaw 플러그인 브릿지가 제공됩니다.

**이런 경우에 선택하세요**: Node.js/Python 없이 어디에나 배포할 수 있는 단일 바이너리 에이전트를 원하며, 내장 채널, 웹 대시보드, 그리고 병렬 도구 실행을 위한 Go의 동시성 모델이 필요할 때.

`Go` · `MIT` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

---

### 런타임 및 호스팅

#### OpenShell

> **컨셉**: 에이전트가 아니라 에이전트 아래에 놓이는 계층입니다. NVIDIA에서 시작해 지금은 CNCF 프로젝트이며, NemoClaw의 기반이 되는 샌드박스입니다.

**아키텍처**: Rust 기반입니다. 게이트웨이가 정책과 샌드박스 수명 주기를 관리합니다. 각 에이전트는 Landlock과 seccomp 아래에서 실행되며, 외부로 나가는 유일한 통로는 신뢰된 supervisor와의 연결입니다. supervisor는 모든 요청을 정책과 대조하고, 승인된 엔드포인트로 가는 요청에만 실제 자격 증명을 넣습니다. 에이전트에게는 자리표시자만 보입니다. 정책 변경을 승인하기 전에는 Z3 기반 증명기가 접근 범위가 넓어지는지 검사하고, 넓어진다면 자동 승인을 막습니다. Docker, Podman, Kubernetes, MicroVM에서 실행됩니다.

**핵심 트레이드오프**: 어떤 에이전트에나 적용되는 통제를 얻는 대신 운영할 컨트롤 플레인이 하나 늘어납니다. 자체 에이전트 루프, 메모리, 채널은 없으며 Windows 지원은 실험 단계입니다.

**이런 경우에 선택하세요**: 이미 쓰는 에이전트가 있고, 그 에이전트가 접근할 수 있는 파일, 호스트, 자격 증명을 감사 가능한 방식으로 통제해야 할 때.

`Rust` · `Apache-2.0` · [ai-openshell/openshell](https://github.com/ai-openshell/openshell) · ![Stars](https://img.shields.io/github/stars/ai-openshell/openshell?style=flat-square)

---

#### moltworker

> **컨셉**: 자기 머신 없이 OpenClaw를 실행하기 위한 Cloudflare의 개념 증명입니다. 게이트웨이가 Worker 뒤의 Cloudflare Sandbox 컨테이너에서 실행됩니다.

**아키텍처**: Worker가 트래픽을 컨테이너 하나(½ vCPU, 4 GiB)로 전달합니다. 상태는 스냅샷으로 R2에 저장하고 시작할 때 복원합니다. 매분 실행되는 cron 트리거가 OpenClaw의 작업 목록을 읽어 예정된 작업에 맞춰 컨테이너를 깨웁니다. 관리 UI는 Cloudflare Access가 보호하고, 브라우저는 Browser Rendering이 제공합니다.

**핵심 트레이드오프**: 서버 없이 호스팅하는 대신 지원과 최신성을 포기합니다. README는 실험적이며 공식 지원하지 않는다고 밝히고 있고, 마지막 푸시는 2026년 5월이며, OpenClaw 버전은 2026.3.23-2로 고정되어 있습니다. README의 추정 비용은 컨테이너를 24시간 켜 둘 때 월 약 $34.50입니다.

**이런 경우에 선택하세요**: Cloudflare에서 상시 구동되는 OpenClaw를 시험해 보고 싶거나, Workers와 Containers에 에이전트를 호스팅하는 참고 구현이 필요할 때.

`TypeScript` · `Apache-2.0` · [cloudflare/moltworker](https://github.com/cloudflare/moltworker) · ![Stars](https://img.shields.io/github/stars/cloudflare/moltworker?style=flat-square)

---

## 횡단 비교

### 보안 모델

| 접근 방식 | 프레임워크 | 동작 방식 |
|---|---|---|
| **WASM Sandbox** | IronClaw, OpenFang | 도구가 샌드박스된 WASM에서 실행 — 자격 증명은 호스트/게스트 경계에서 주입 |
| **Kernel Sandbox (Landlock+seccomp)** | NemoClaw (OpenClaw용), OpenShell (모든 에이전트) | NVIDIA OpenShell을 통한 Landlock LSM + seccomp + 네트워크 네임스페이스. 바이너리별 네트워크 정책 |
| **Container Isolation** | NanoClaw, Moltis, Agent Zero, nod, moltworker | 세션별 Docker/Apple Container. NanoClaw의 OneCLI Agent Vault는 키를 컨테이너 외부에 유지. Agent Zero, nod, moltworker는 세션마다가 아니라 공유 작업 공간 하나를 격리 |
| **Multi-layer (default-on)** | ZeptoClaw, NullClaw | ZeptoClaw: 6가지 샌드박스 옵션 + 9개 보안 계층. NullClaw: 계층적 자동 감지(Landlock → Firejail → Bubblewrap → Docker) |
| **Kernel Enforcement** | Autobot | bubblewrap을 통한 마운트 네임스페이스(애플리케이션 수준이 아닌 OS 수준) |
| **Command Approval** | OpenClaw, Hermes, OpenCrabs, goose, LobsterAI | 허용 목록과 사용자 승인 게이트. Hermes는 SSRF 방지 + OSV 악성코드 스캔 추가. goose는 기본값이 자동 승인 |
| **Process Isolation** | TinyClaw | 각 메시징 채널이 포크된 자식 프로세스로 실행 |
| **Hardware Isolation** | MimiClaw | 전용 마이크로컨트롤러의 FreeRTOS — 공유 OS 없음 |
| **Platform Sandbox (Seatbelt / bubblewrap / Landlock)** | QwenPaw, OpenHuman, CowAgent, JiuwenSwarm | 셸 명령을 OS 수준에서 제한. CowAgent는 직접 켜야 하고, JiuwenSwarm은 저희가 읽은 설정 템플릿에서 꺼져 있음 |
| **Virtual Machine** | MagenticLite, Osaurus | 코드를 별도 Linux VM에서 실행: QEMU(Quicksand) 또는 Apple Containerization |
| **Server-side Authorization** | Cloudflare OS, nod | 모든 외부 동작이 모델 바깥의 정책 계층을 거침. Cloudflare OS는 결과를 시뮬레이션하고 승인을 대기열에 쌓으며, nod는 동작을 사용자가 직접 한 말과 대조 |

### 채널 지원 범위

| 채널 수 | 프레임워크 |
|---|---|
| **40+** | OpenFang |
| **22+** | OpenClaw |
| **14-29** | AstrBot, MicroClaw, NullClaw, Hermes Agent, PicoClaw, ZeroClaw (소스 감사 기준 29개), QwenPaw (18), OpenHuman (14) |
| **5-13** | nanobot, ZeptoClaw, Moltis, OpenCrabs, NanoClaw, ClawDroid, DroidClaw, FastClaw, CowAgent, Octop (12), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Osaurus (7) |
| **1-4** | SupaClaw, Autobot, TinyClaw, BabyClaw, MimiClaw (Telegram + WebSocket), nod (Telegram + WhatsApp), goose (Telegram) |

### LLM 프로바이더 전략

| 전략 | 프레임워크 | 방식 |
|---|---|---|
| **프로바이더 무관 (20+)** | Hermes Agent | 20개 이상 프로바이더용 네이티브 SDK, 재시작 없이 `/model`로 실시간 전환 |
| **네이티브 멀티 프로바이더** | ZeroClaw (17개 이상 실제 구현), NullClaw (40-50개 고유 서비스), PicoClaw (30+) | 설정 기반 선택의 직접 프로바이더 통합 |
| **네이티브 + 호환 혼합** | ZeptoClaw (리포지토리 주장 상이: 9-16), OpenFang (26-27), AstrBot (10+) | 핵심 프로바이더는 네이티브, 나머지는 OpenAI 호환 API |
| **폴백 포함 멀티 프로바이더** | OpenCrabs | 우선순위: Anthropic → OpenAI → GitHub → Gemini → OpenRouter → 기타 |
| **Claude 기본 + 호환** | NanoClaw | Claude Agent SDK 기본, Ollama, Together AI, Fireworks 및 Anthropic 호환 엔드포인트도 지원 |
| **LiteLLM 추상화** | TrinityClaw, Agent Zero | Python LiteLLM을 통한 멀티 프로바이더 라우팅 |
| **Vercel AI SDK** | SupaClaw | Vercel을 통한 TypeScript 멀티 프로바이더 |
| **내장 로컬 모델** | Osaurus (MLX), goose (인프로세스), QwenPaw (자체 QwenPaw-Flash 모델) | 추론이 앱 내부 또는 바로 옆에서 실행되며 클라우드 프로바이더는 선택 사항 |
| **OpenAI 호환 엔드포인트** | MagenticLite | 계획 모델과 브라우저 모델에 각각 엔드포인트 지정 |

### 메모리 및 학습

| 접근 방식 | 프레임워크 | 설명 |
|---|---|---|
| **폐쇄형 학습 루프** | Hermes Agent | 자동 스킬 생성 → 스킬 자기 개선 → 사용자 모델링 |
| **자기 수정** | OpenCrabs | 에이전트가 자체 소스를 편집, 재빌드, 핫 리스타트 |
| **동적 스킬 생성** | TrinityClaw | 에이전트가 새 도구를 작성, AST로 검증 |
| **성격 진화** | BabyClaw, HermitClaw | Cron이 정체성을 재작성; 계층적 반성 |
| **Dream/통합** | OpenClaw, nanobot | Grounded REM 백필; 2단계 Dream 메모리 |
| **벡터 + FTS 하이브리드** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + 벡터 임베딩 |
| **근거 기반 스킬 갱신** | CowAgent, JiuwenSwarm, nod | 실제 작업 결과를 바탕으로 스킬이나 저장된 절차를 수정. CowAgent는 먼저 스냅샷을 남겨 되돌릴 수 있음 |
| **Markdown 지식 베이스** | QwenPaw, CowAgent | 대화를 서로 연결되고 사람이 편집할 수 있는 Markdown으로 정리 |
| **정적 스킬** | 그 외 전체 | 사람이 생성한 스킬을 에이전트가 실행 |

### 배포 대상

| 대상 | 프레임워크 |
|---|---|
| **베어메탈 ($5-10)** | MimiClaw (ESP32-S3 ~$5), PicoClaw ($10), NullClaw |
| **$10 하드웨어** | PicoClaw (LicheeRV-Nano), ZeroClaw (ESP32) |
| **Android 디바이스** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **$5 VPS** | Hermes (Modal hibernation), NullClaw, Autobot |
| **Docker** | 대부분 (OpenClaw, NanoClaw, Moltis, ZeptoClaw...) |
| **서버리스 / 클라우드 워크스페이스** | Hermes (Modal 서버리스, Daytona 워크스페이스), SupaClaw (Supabase Edge) |
| **엔터프라이즈 샌드박스** | NemoClaw (OpenClaw를 NVIDIA OpenShell로 래핑), OpenShell (모든 에이전트를 래핑) |
| **HPC 클러스터** | Hermes (Singularity) |
| **데스크톱 네이티브** | OpenClaw (macOS/iOS/Android), OpenFang (Tauri), OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (macOS 전용) |
| **서버리스 (Supabase)** | SupaClaw (Edge Functions + pg_cron, 관리용 대시보드) |
| **Cloudflare Workers** | moltworker (Sandbox 컨테이너에서 OpenClaw 실행), Cloudflare OS |
| **Kubernetes** | DeerFlow (샌드박스 파드), OpenShell (Helm), Octop (Helm) |
| **휴대폰을 리모컨으로** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (동일 플랫폼, 공개 베타) |

---

## 인기순

GitHub 스타 기준 정렬(실시간 배지는 상단 참조, 아래는 참고용 스냅샷).

| # | 프로젝트 | 언어 | 카테고리 | Stars (2026년 12월) |
|---|---------|------|----------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | 풀 플랫폼 | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 자기 개선형 | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | 슈퍼 에이전트 하네스 | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | 데스크톱 / 임베딩 | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 경량 | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM 챗봇 | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | 자기 개선형 | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | 임베딩용 하네스 | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 멀티채널 어시스턴트 | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust 네이티브 | ~34K |
| 11 | [NanoClaw](https://github.com/qwibitai/nanoclaw) | TypeScript | 경량 | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 임베디드 | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | TypeScript | 보안 하네스 | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | 에이전트 샌드박스 런타임 | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | Linux 컴퓨터 제공 | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (보관됨) | Rust | Agent OS | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | 다중 사용자 | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | 프라이버시 최우선 | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | 권한 기반 보안 | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | 소형 모델 | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClaw 호스팅 | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOS 네이티브 | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 임베디드 | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | 잡무 처리 | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | 데스크톱 + 모바일 | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | 분산 스웜 | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | 베어메탈 | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | 멀티에이전트 | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 감사 용이형 | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | 모바일 | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | 제로 의존성 | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | 자기 수정형 | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 멀티채널 | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | 보안 최우선 | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 자율 생명체 | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | 서버리스 | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 고효율 | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | 미니멀 | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 동적 스킬 | ~12 |

---

## 선택 가이드

### "가장 인기 있고 가장 완성도 높은 에이전트를 원합니다"
→ **OpenClaw** — 네이티브 앱, 최대 규모의 커뮤니티와 플러그인 생태계

### "학습하고 스스로 개선되는 에이전트를 원합니다"
→ **Hermes Agent** — 폐쇄형 학습 루프, 20개 이상 프로바이더, 서버리스 배포

### "최대한의 보안을 원합니다"
→ **IronClaw** (WASM 샌드박스) 또는 **ZeptoClaw** (9계층 기본 보안)

### "가능한 한 가장 작은 바이너리를 원합니다"
→ **NullClaw** (678KB Zig) 또는 **Autobot** (2MB Crystal)

### "저가 하드웨어($5-10)에서 실행하고 싶습니다"
→ **MimiClaw** (ESP32-S3, ~$5) 또는 **PicoClaw** ($10 Go 바이너리)

### "모든 코드를 한 줄 한 줄 이해하고 싶습니다"
→ **nanobot** (작은 Python 코어) 또는 **NanoClaw** (작은 TypeScript 코어)

### "24/7 자율 동작하는 에이전트를 원합니다"
→ **OpenFang** (7개 번들 Hands) 또는 **HermitClaw** (자율 생명체)

### "인프라 없이 운영하고 싶습니다"
→ **SupaClaw** (Supabase 네이티브) 또는 **BabyClaw** (단일 파일)

### "Android 폰에서 실행하고 싶습니다"
→ **ClawDroid** (네이티브 APK) 또는 **DroidClaw** (ADB 자동화)

### "중국 플랫폼 지원이 필요합니다"
→ **AstrBot** (QQ, WeChat, DingTalk, Feishu) 또는 **MicroClaw** (중국 플랫폼 포함 14개 이상), **QwenPaw** (채널 플러그인 18개, Apache-2.0)

### "대기업이나 재단이 뒷받침하는 프로젝트를 원합니다"
→ **goose** (Linux Foundation), **OpenShell** (CNCF), **DeerFlow** (ByteDance), **QwenPaw** (Alibaba)

### "채팅 봇이 아니라 데스크톱 앱을 원합니다"
→ **goose** (크로스 플랫폼), **LobsterAI** (Office 작업과 휴대폰 제어), **Osaurus** (Mac, 오프라인)

### "이미 에이전트가 있고, 안전하게 실행할 곳이 필요합니다"
→ **OpenShell** (샌드박스와 이그레스 정책) 또는 **moltworker** (Cloudflare에서 OpenClaw 실행, 실험 단계)

### "여러 사람이 함께 쓸 것입니다"
→ **Octop** (가정이나 소규모 팀) 또는 **Cloudflare OS** (회사 전체)

---

## 기여하기

이 가이드는 주관적인 아키텍처 가이드이며, 완전한 목록이 아닙니다. 추가를 제안하려면:

1. 오픈소스 프레임워크여야 합니다
2. 기존 항목과 의미 있게 다른 아키텍처를 가져야 합니다
3. 이슈를 열어주세요: 컨셉(1문장), 아키텍처(에이전트 루프 동작 방식), 핵심 트레이드오프

아키텍처 분석 없이 "또 하나의 링크"만 추가하는 PR은 닫힐 것입니다.

---

*최종 업데이트: 2026년 12월 24일*
