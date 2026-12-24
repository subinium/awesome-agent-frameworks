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

**라이선스 경고**: 감사 시점 기준으로 두 프로젝트(HermitClaw, DroidClaw)에 LICENSE 파일이 없었습니다. 라이선스 파일이 없는 코드는 구두 주장과 관계없이 법적으로 "All Rights Reserved"입니다. 의존하기 전에 반드시 리포지토리를 확인하세요. FastClaw는 타인을 위한 호스팅을 제한하는 자체 Community License를 쓰므로, 오픈소스가 아니라 소스 공개(source-available) 프로젝트입니다.

**최신성**: 스타 수와 버전 번호는 특정 시점의 스냅샷입니다. 각 항목 위의 shields.io 배지는 실시간입니다. "인기순" 테이블은 특정 시점 기준입니다. 40개 항목 모두 2026년 12월 24일 기준 각 리포지토리의 기본 브랜치와 최신 릴리스에서 확인했습니다. 아키텍처 맵의 바이너리 크기는 해당 릴리스 파일에서 가져왔습니다.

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

**읽는 법**: 왼쪽은 크기 순으로 정렬한 소형 컴파일 에이전트입니다. 오른쪽은 서버급 에이전트로, 런타임이 필요한 것과 규모가 큰 Rust 에이전트를 함께 담았습니다. 크기는 각 프로젝트 최신 릴리스 바이너리의 압축 해제 기준이며, 범위는 플랫폼별 차이입니다. 하단 축은 학습하거나 스스로 개선하는 에이전트를 표시합니다. 아래쪽 칸에는 데스크톱 앱과 다른 에이전트를 호스팅하는 계층을 정리했습니다.

---

## 카테고리별 분류

### 풀 플랫폼

#### OpenClaw

> **컨셉**: 원조 프레임워크. Gateway 프로세스 하나가 어시스턴트를 25개 이상의 메시징 채널과 데스크톱·모바일 네이티브 앱에 연결합니다.

**아키텍처**: 매우 큰 TypeScript 모노레포입니다. 테스트를 뺀 `src/`와 `extensions/`의 TypeScript만 세어 약 410만 줄이었습니다. Gateway는 포트 18789에서 대기하며 세션, 도구, 이벤트, 채널을 관리합니다. 채널과 모델 프로바이더는 물론 에이전트 하네스(Claude, Codex, 로컬 모델)까지 플러그인입니다. 스킬 이름이 겹치면 워크스페이스 쪽이 개인, 관리형, 번들 스킬보다 우선합니다. 메모리는 워크스페이스에 일반 Markdown으로 저장됩니다. 기억을 통합하던 "Dreaming" 작업은 2026년 12월에 제거되었습니다.

**핵심 트레이드오프**: 복잡성을 대가로 최대한의 기능 완성도를 추구합니다. 한 사람이 코드베이스 전체를 리뷰하는 것은 불가능합니다. 샌드박스는 기본적으로 꺼져 있어, 백엔드(Docker, Podman, SSH, OpenShell)를 켜기 전까지 메인 세션의 도구는 호스트에서 실행됩니다.

**이런 경우에 선택하세요**: macOS, iOS, Android, Windows, Linux 네이티브 앱과 최대 규모의 커뮤니티를 갖춘, 기능이 가장 폭넓은 어시스턴트가 필요할 때. 개발은 독립 비영리 단체인 OpenClaw Foundation이 맡고 있습니다.

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **컨셉**: 에이전트가 아니라 배포 도구입니다. YAML 파일 하나에 에이전트를 기술하면, NemoClaw가 각각을 NVIDIA OpenShell 샌드박스에서 실행합니다.

**아키텍처**: v0.1에서 Rust로 다시 작성되었습니다. OpenClaw만 지원하던 이전 TypeScript 버전은 `v0` 브랜치에 남아 있습니다. `nemoclaw plan`으로 변경 내용을 미리 보고 `nemoclaw apply`로 적용하며, 내부적으로 OpenTofu 프로바이더를 사용합니다. 문서는 OpenClaw와 Hermes로 시작하도록 안내하고, LangChain Deep Agents, Claude, Codex, OpenCode, Pi 등의 하네스도 지원합니다. OpenShell이 Landlock과 프로세스 제한, 목적지별·바이너리별 네트워크 규칙을 적용합니다. 모델은 호스팅 엔드포인트를 쓰거나 NemoClaw가 관리하는 vLLM, Ollama, llama.cpp 서비스로 실행합니다.

**핵심 트레이드오프**: 구성 요소가 늘어나는 대신, 반복 가능하고 검토할 수 있는 배포를 얻습니다. OpenShell과 컨테이너 런타임 또는 Kubernetes가 필요합니다. 격리 프리셋은 Landlock을 `best_effort` 모드로 쓰므로, 이를 적용할 수 없는 호스트에서도 그대로 시작됩니다.

**이런 경우에 선택하세요**: OpenClaw나 Hermes, 또는 여러 에이전트를 함께 운영하면서 샌드박스, 이그레스 규칙, 모델 라우팅을 버전 관리하고 싶을 때. 아직 알파 단계라 릴리스마다 스키마가 바뀔 수 있고 상태 마이그레이션은 제공되지 않습니다.

`Rust` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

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

> **컨셉**: 에이전트 세션마다 전용 컨테이너에서 실행됩니다. 설정은 거의 없고, 소스를 포크한 뒤 코딩 에이전트에게 수정을 맡기는 방식입니다.

**아키텍처**: Node.js 호스트 프로세스 하나로 동작하며, 테스트를 뺀 `src/`는 TypeScript 파일 약 245개(약 4만 줄)입니다. 호스트와 컨테이너는 세션마다 있는 SQLite 파일 한 쌍으로만 통신하고, 파일마다 쓰는 쪽은 하나뿐입니다. 채널과 다른 런타임은 코어에 없으며, `/add-slack`이나 `/add-codex` 같은 스킬이 포크에 복사해 넣습니다. 기본 런타임은 Claude Agent SDK이고 Codex, Cursor, OpenCode를 고를 수 있으며, Ollama는 Anthropic 호환 엔드포인트로 연결됩니다. 자격 증명 게이트웨이(기본값 OneCLI Agent Vault)가 컨테이너 바깥에서 API 키를 주입합니다.

**핵심 트레이드오프**: 업그레이드가 어려워지는 대신, 강한 격리와 자신에게 맞춘 코드베이스를 얻습니다. 포크는 의도적으로 서로 달라집니다. 코어도 초기의 "약 20개 파일"보다 훨씬 커졌습니다. 그 밖의 외부 통신을 모두 차단하는 기능은 직접 켜야 합니다.

**이런 경우에 선택하세요**: 기본으로 컨테이너 격리가 필요하고, 설정 파일을 쓰기보다 코딩 에이전트의 도움을 받아 코드를 고치는 편을 선호할 때.

`TypeScript` · `MIT` · [nanocoai/nanoclaw](https://github.com/nanocoai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/nanocoai/nanoclaw?style=flat-square)

---

#### nanobot

> **컨셉**: HKU Data Intelligence Lab에서 만든 셀프 호스팅 Python 에이전트 워크스페이스. 약 4,000줄짜리 에이전트로 시작해, 지금은 웹·터미널·채팅 인터페이스를 갖춘 완성형 제품이 되었습니다.

**아키텍처**: Python 게이트웨이 하나가 WebUI, 터미널 UI, 채널 패키지 18개를 담당합니다. 테스트를 뺀 `nanobot/` 패키지는 Python 파일 약 520개(약 14만 1천 줄)이며, 예전의 "코어 4K 줄" 측정 스크립트는 사라졌습니다. "Dream"은 요약된 대화를 주기적으로 검토해 장기 기억을 갱신하는 작업입니다. exec 도구는 Linux에서 bubblewrap, macOS에서 Seatbelt로 샌드박싱할 수 있습니다.

**핵심 트레이드오프**: 다듬어진 인터페이스와 폭넓은 채널 지원을 얻은 대신, 이 프로젝트를 유명하게 만든 작고 읽기 쉬운 코어를 잃었습니다. exec 샌드박스는 직접 켜야 합니다.

**이런 경우에 선택하세요**: 좋은 브라우저 UI와 서구권·중국 채널(DingTalk, Feishu, QQ, WeChat, WeCom)을 모두 갖춘 Python 에이전트가 필요하고, 전체 코드를 읽을 필요는 없을 때.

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

> **컨셉**: 프로바이더, 채널, 도구, 메모리, 하드웨어를 모두 trait으로 정의한 단일 Rust 바이너리. 무엇을 컴파일할지는 Cargo feature로, 무엇을 쓸지는 TOML로 정합니다.

**아키텍처**: 작은 커널을 중심으로 약 30개의 크레이트가 있고, 공통 trait은 `zeroclaw-api`에 모여 있습니다. README에 따르면 채널은 30개 이상, 모델 프로바이더는 약 20개이며 폴백과 라우팅을 지원합니다. SOP 엔진은 승인 게이트가 있는 절차를 이벤트에 따라 실행합니다. ESP32, STM32, Arduino 같은 보드는 주변 장치입니다. 보드에서는 작은 펌웨어만 돌고 호스트가 시리얼로 제어하며, 에이전트 자체는 호스트에서 실행됩니다. 기본 자율성은 `supervised`라서 중간 위험 작업은 승인이 필요하고 고위험 작업은 차단됩니다.

**핵심 트레이드오프**: 크기를 대가로 폭넓은 기능과 안전한 기본값을 제공합니다. v0.9.1 바이너리는 Apple Silicon에서 46MB, x86-64 Linux에서 82MB로, 초기의 8.8MB와는 거리가 멉니다. 쓸 수 있는 OS 샌드박스가 없으면 `auto` 모드는 샌드박스 없이 실행됩니다.

**이런 경우에 선택하세요**: 많은 채널, 하드웨어 제어, 승인 규칙을 갖춘 Rust 서비스 하나가 필요하고, 크기가 중요하면 직접 줄여서 빌드할 수 있을 때.

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **컨셉**: 프라이버시 최우선. 신뢰할 수 없는 도구는 WebAssembly 안에서 실행되며 자격 증명을 볼 수 없습니다. 요청과 응답은 유출 여부를 검사합니다.

**아키텍처**: OpenClaw에서 영감을 받은 Rust 재구현입니다. 기존 엔진은 삭제되고 "Reborn"으로 교체되었습니다. Reborn은 10개 계열의 크레이트로 구성되며, 모든 부수 효과는 권한과 복구를 담당하는 커널 경계를 거쳐야 합니다. WASM 도구 호출은 허용 목록, 유출 검사, 자격 증명 주입, 실행, 두 번째 유출 검사 순으로 처리됩니다. 시크릿은 AES-256-GCM으로 암호화됩니다. 긴 작업은 작업별 토큰을 가진 Docker 워커에서 실행할 수 있습니다.

**핵심 트레이드오프**: 오버헤드와 좁은 연결 범위를 대가로 엄격한 격리를 추구합니다. 패키지로 제공되는 채팅 채널은 Telegram과 Slack이고, 그 외에 웹 UI, 터미널, 웹훅이 있습니다.

**이런 경우에 선택하세요**: 민감한 데이터를 다루며, 도구가 자격 증명에 접근하지 못하도록 설계된 구조를 원할 때. NEAR AI가 지원합니다.

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **컨셉**: **원본 저장소가 보관 처리됨.** 번들된 "Hands"가 사용자 입력 없이 일정에 따라 움직이는 "Agent OS"입니다.

**아키텍처**: 14개의 Rust 크레이트로 구성됩니다. 소스에는 Hands 9개가 번들되어 있습니다(README에는 아직 7개로 표기): Clip, Lead, Collector, Predictor, Researcher, Twitter, Browser, Trading, Infisical Sync. 상호 인증 P2P 프로토콜, 사용량을 제한하는 WASM 샌드박스, 해시 체인 감사 로그, taint 추적도 문서화되어 있습니다.

**핵심 트레이드오프**: 범위는 넓지만(프로젝트 주장 137K 줄, 채널 어댑터 40개, 프로바이더 27개) 유지보수가 끊겼습니다. 마지막 릴리스는 2026년 5월의 v0.6.9이고 저장소는 읽기 전용이라, 보안 수정도 더는 나오지 않습니다.

**이런 경우에 선택하세요**: 일정 기반으로 먼저 움직이는 설계를 연구하거나 포크를 직접 유지보수할 계획일 때. 새로 배포할 용도로는 권하지 않습니다.

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **컨셉**: 단일 Rust 바이너리로 동작하는 상시 구동 개인 에이전트 서버. 부분별로 따로 감사할 수 있도록 많은 크레이트로 나뉘어 있습니다.

**아키텍처**: 저장소에는 현재 크레이트가 76개 있습니다(README에는 59개). README에 따르면 에이전트 러너와 모델 인터페이스는 약 7,500줄입니다. 명령은 Docker, Podman, Apple Container 샌드박스에서 세션별로 격리되어 실행됩니다. 메모리는 SQLite 전문 검색과 벡터를 결합하고, 금고는 XChaCha20-Poly1305와 Argon2id를 씁니다. 음성(TTS 8종, STT 7종)과 데스크톱·iOS·Android 클라이언트를 제공하며, ACP로 외부 에이전트도 구동합니다. `unsafe` 코드는 워크스페이스 전체에서 금지되지만 Swift 브리지, 도구, 로컬 모델 래퍼 등 일부 크레이트는 예외입니다.

**핵심 트레이드오프**: 크기를 대가로 보안과 감사 용이성을 추구합니다. 2026년 10월 릴리스의 Linux x86-64 바이너리는 압축을 풀면 186MB입니다.

**이런 경우에 선택하세요**: Rust의 안전성 보장과 함께 음성, 네이티브 클라이언트, 검토 가능한 에이전트 루프가 필요할 때.

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **컨셉**: 9개 보안 계층이 별도 설정 없이 모두 기본으로 켜져 있습니다. README 기준 바이너리는 약 6MB, 테넌트당 RAM은 약 6MB입니다.

**아키텍처**: MessageBus가 Channels → Agent Loop → Provider Stack으로 라우팅합니다. 기본 활성화된 9개 보안 계층: (1) Sandbox(6가지 런타임 옵션), (2) Prompt Injection Detection, (3) Secret Leak Scanner, (4) Policy Engine, (5) Input Validator, (6) Shell Blocklist, (7) SSRF Prevention, (8) Chain Alerting(write→execute 같은 위험한 시퀀스 감지), (9) Tool Approval Gate.

**핵심 트레이드오프**: 유연성을 대가로 기본 보안을 추구합니다. VPS 한 대에서 수백 테넌트를 운영하도록 설계되었지만, 허용 범위는 엄격하게 정해져 있습니다. v0.9.2 릴리스 바이너리는 플랫폼에 따라 7-11MB입니다. 프로바이더 18개와 내장 채널 10개를 지원합니다.

**이런 경우에 선택하세요**: 여러 사용자를 위해 에이전트를 호스팅하며, 테넌트별 설정 없이 강력한 기본 보안이 필요할 때.

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **컨셉**: 자기 수정 에이전트. 자체 소스를 편집하고 빌드·테스트한 뒤 `exec()`로 핫 리스타트할 수 있습니다.

**아키텍처**: 하나의 Rust 코드베이스에서 터미널 앱과 데스크톱 앱(v0.6부터)이 함께 나옵니다. Brain 파일(SOUL, IDENTITY, USER, AGENTS, TOOLS, MEMORY)은 실행 중에도 편집할 수 있습니다. 실험적인 자기 개선 루프는 도구 실행 결과와 사용자 교정을 기록하고, 묻지 않고 Brain 파일을 고칩니다. `/evolve`는 검증된 릴리스 바이너리를 설치하며 자동 업데이트가 기본으로 켜져 있습니다. 검색은 FTS5와 로컬 embeddinggemma-300M 벡터를 결합합니다. `zeroize`로 RAM의 API 키를 지우고, A2A 프로토콜로 에이전트끼리 통신합니다.

**핵심 트레이드오프**: 안정성과 통제를 대가로 진정한 자기 수정을 추구합니다. 기본값에서는 도구가 확인 없이 실행되므로(`approval_policy = "auto-always"`) 채널 허용 목록이 사실상 주된 접근 경계입니다. 릴리스 바이너리는 100MB가 넘습니다.

**이런 경우에 선택하세요**: 자체 코드와 도구를 수정하며 학습하는 에이전트와, 병렬 세션을 위한 tmux 스타일 TUI를 원할 때.

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **컨셉**: 하나의 Rust 에이전트 엔진을 상시 구동 서버와 임베딩용 SDK 크레이트, 두 가지 형태로 제공합니다.

**아키텍처**: 세션, 도구 실행 단계, 발신 메시지를 SQLite에 저장하므로 재시작 후에도 작업을 이어 갑니다. 쓰기 작업이 중단되었다면 반복 실행하지 않고, 멈춘 뒤 사용자에게 확인을 요청합니다. 셸 명령은 기본적으로 샌드박스(Seatbelt, bubblewrap/Landlock, Docker)에서 실행됩니다. 메모리는 SQLite 또는 pgvector를 쓰는 Postgres에 저장합니다. 스킬, 플러그인, 훅, MCP, A2A, ACP도 지원합니다.

**핵심 트레이드오프**: 채널 범위를 줄이는 대신 내구성과 임베딩에 집중합니다. 초기에는 어댑터가 16개였지만, v1.0 이후 네이티브 채널을 Telegram, Discord, Slack으로 줄였고 웹 UI와 범용 웹훅만 남겼습니다. Feishu, WeChat, IRC 등은 이제 브리지를 직접 만들어야 합니다.

**이런 경우에 선택하세요**: Rust 애플리케이션에 에이전트를 내장하거나, 재시작해도 이어지는 장시간 작업이 필요할 때. 프로덕션에서는 `stable` 브랜치를 사용하세요.

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### 임베디드 / 엣지

#### NullClaw

> **컨셉**: Zig로 작성된 초소형 에이전트. 정적 바이너리 하나에 프로바이더 50개 이상, 채널 19개, 도구 35개 이상을 담았습니다.

**아키텍처**: 수동 vtable 인터페이스(함수 포인터 테이블 — 컴파일러 생성 trait object 오버헤드 없음)를 사용하는 Zig. `comptime` 메타프로그래밍으로 proc macro / codegen 비대화를 방지합니다. SQLite 하이브리드: vector BLOBs + FTS5 + BM25. 단일 `build.zig`에서 ARM, x86, RISC-V로 크로스 컴파일. 계층적 샌드박스 자동 감지: Landlock → Firejail → Bubblewrap → Docker.

**핵심 트레이드오프**: 생태계 성숙도를 대가로 극한의 미니멀리즘을 추구합니다. README의 678KB, RAM 약 1MB는 크기 최적화 빌드를 2026년 2월에 측정한 값이고, v2026.5.29 릴리스 바이너리는 4-6MB입니다.

**이런 경우에 선택하세요**: Raspberry Pi GPIO 제어부터 VPS 배포까지 실행 가능한 극도로 작은 에이전트 바이너리를 원할 때.

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **컨셉**: 하드웨어 제조사 Sipeed가 만든 Go 단일 바이너리로, $10 보드를 겨냥합니다. RISC-V, ARM, MIPS, x86으로 크로스 컴파일됩니다.

**아키텍처**: 프로바이더(30개 이상)와 채널(19개)을 Go 인터페이스로 추상화했고, MCP를 기본 지원하며, 단순한 질의는 규칙에 따라 저렴한 모델로 보냅니다. 새로 추가된 두 기능은 직접 켜야 합니다. 자식 프로세스 격리(Linux는 bubblewrap, Windows는 제한된 토큰)와 지난 턴에서 스킬 초안을 만드는 자기 진화입니다. 기준 보드는 LicheeRV-Nano입니다. 프로젝트는 코어 코드의 95%를 에이전트가 작성했다고 밝힙니다.

**핵심 트레이드오프**: 성숙도를 대가로 하드웨어 접근성을 추구합니다. README는 최근 빌드의 RAM 사용량이 10MB 미만이 아니라 10-20MB일 수 있다고 인정하며, v0.3.1 바이너리는 약 35MB입니다. v1.0 이전에는 프로덕션에 쓰지 말라고도 안내합니다.

**이런 경우에 선택하세요**: 저가 하드웨어(Termux를 통한 구형 안드로이드폰, RISC-V 보드, RPi)에서 에이전트를 실행하고 싶으며, Go가 주력 언어일 때.

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **컨셉**: ESP32-S3에서 FreeRTOS 위의 C. Linux도, Node.js도, 셸도 없습니다. USB 전원으로 동작합니다.

**아키텍처**: Core 0이 I/O(Wi-Fi, Telegram, Feishu, 시리얼)를 처리하고, Core 1은 `xTaskCreatePinnedToCore`로 고정된 에이전트 루프를 실행합니다. 대상 보드는 플래시 16MB와 PSRAM 8MB를 갖춘 ESP32-S3입니다. 턴당 최대 24회 도구를 반복 호출하고, 응답당 도구 호출은 4개까지입니다. 스킬에는 칩에서 실행되는 Lua 스크립트를 넣을 수 있습니다. 메모리는 질의와의 관련도로 순위를 매겨 작은 바이트 예산에 맞춥니다. 모델은 원격(Anthropic, OpenAI, Gemini)을 사용합니다.

**핵심 트레이드오프**: 제한된 컴퓨팅과 채널을 대가로 가능한 한 가장 낮은 전력과 비용($5-10 보드, ~0.5W)을 추구합니다.

**이런 경우에 선택하세요**: 컴퓨터 위의 소프트웨어 에이전트가 아니라, 책상 위에 놓고 USB 전원으로 상시 동작하는 물리적인 AI 디바이스를 원할 때.

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### 독자적 패러다임

#### Hermes Agent

> **컨셉**: 폐쇄형 학습 루프를 중심으로 만들어진 에이전트. 복잡한 작업이 재사용 가능한 스킬이 되고, 쓸수록 개선됩니다.

**아키텍처**: `AIAgent` 루프는 프롬프트 구성, 모델 호출, 도구 실행을 반복하며 기본 반복 횟수 제한이 없습니다. 복잡한 작업을 마치면 agentskills.io 형식으로 스킬을 작성하고, 이후 사용하면서 고칩니다. 지난 세션은 FTS5로 검색할 수 있고, 사용자 모델링은 Honcho 플러그인으로 제공됩니다. 메시징 플랫폼 플러그인은 21개, 모델 프로바이더는 30개 이상입니다. 터미널 백엔드는 로컬, Docker, SSH, Modal, Daytona, Vercel Sandbox 6가지가 내장되어 있고 Singularity는 플러그인입니다.

**핵심 트레이드오프**: 격리를 대가로 학습과 유연성을 추구합니다. 명령은 기본적으로 호스트에서 실행되며, 프로젝트의 보안 정책도 승인 프롬프트가 아니라 OS 수준 격리만을 보안 경계로 인정합니다.

**이런 경우에 선택하세요**: 쓸수록 나아지고 노트북, 서버, 휴대폰에서 이어서 쓸 수 있는 에이전트를 원할 때. 이제 데스크톱 앱과 모바일 앱이 있고, 자체 모델 학습용 궤적도 내보낼 수 있습니다.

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

> **컨셉**: 플랫폼 어댑터 18개와 대규모 플러그인 마켓을 갖춘 IM 챗봇 플랫폼. Claw 생태계보다 먼저 시작되었습니다(2022년 12월 QQChannelChatGPT로 출발).

**아키텍처**: 이벤트 버스가 메시지 파이프라인으로 이어집니다. 프로젝트는 플러그인이 3,000개 이상이라고 밝힙니다. 에이전트는 셸과 Python 코드를 로컬이나 외부 샌드박스에서 실행하며, 로컬에서는 Seatbelt 같은 OS 격리를 시도합니다. 이 격리는 플러그인과 MCP 서버에는 적용되지 않습니다. 데스크톱 버전과 런처는 별도 저장소에 있습니다.

**핵심 트레이드오프**: AGPL-3.0 라이선스를 대가로 폭넓은 플랫폼 지원과 플러그인 생태계를 제공합니다. 수정한 버전을 네트워크로 서비스하면 소스를 공개해야 합니다.

**이런 경우에 선택하세요**: 폭넓은 IM 지원, 특히 중국 플랫폼(QQ, WeChat, WeCom, Feishu, DingTalk)이 필요할 때. WhatsApp은 아직 "Coming Soon"으로 표시되어 있습니다.

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **컨셉**: 동적 스킬 생성을 갖춘 "신경계" 아키텍처 — 에이전트가 자체 도구를 작성하고, AST 파싱으로 검증합니다.

**아키텍처**: 중앙의 `app.py`(약 6,900줄)가 읽기 전용 코어 스킬 37개와, 에이전트가 직접 스킬을 추가하는 폴더를 조율합니다. 추가된 스킬은 AST 파싱과 모듈 금지 목록으로 검사합니다. CDP로 로그인된 Chrome에 연결하므로 API 키 없이 사용자 계정에서 작업할 수 있습니다. Google Calendar, Gmail, Drive, Maps와 연동되고 MCP 서버에 연결되며, 15분 주기 하트비트로 먼저 말을 걸 수도 있습니다. 모델은 LiteLLM으로 라우팅합니다. 메모리는 ChromaDB와 JSONL 로그를 사용합니다.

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

> **컨셉**: Go 백엔드를 내장한 네이티브 Android APK로, PicoClaw에서 포크되었습니다. 에이전트 전체가 디바이스에서 실행되어 서버가 필요 없습니다.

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

> **컨셉**: Ruby와 비슷한 문법에 컴파일 언어의 속도를 갖춘 Crystal로 작성되었습니다. README 기준 바이너리 3MB, RAM 약 5MB, 시작 시간 20ms 미만입니다. 명령은 커널이 강제하는 샌드박스에서 실행됩니다.

**아키텍처**: 명령은 Docker 또는 bubblewrap 마운트 네임스페이스 안에서 실행되므로, 워크스페이스 밖의 파일은 에이전트에게 존재하지 않습니다. cron 작업은 `channel: "system"`으로 이벤트 버스에 `InboundMessage`를 발행해 완전한 에이전트 턴을 트리거합니다. 세션은 JSONL이며, 메시지 50개 단위로 메모리를 통합합니다. 채널은 Telegram, Slack, WhatsApp, Zulip입니다.

**핵심 트레이드오프**: Crystal의 작은 커뮤니티를 대가로 낮은 리소스 사용량을 추구하며, 그만큼 기여자를 찾기가 어렵습니다. v0.9.1 바이너리는 macOS에서 약 3MB지만 Linux에서는 9-10MB입니다.

**이런 경우에 선택하세요**: 단일 머신에서 수십 개의 격리된 봇 인스턴스를 실행하고 싶으며, C급 성능의 Ruby 유사 문법을 선호할 때.

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **컨셉**: Go 바이너리 하나로 된 "에이전트 팩토리". 여러 사용자를 위해 많은 에이전트를 호스팅하며, 에이전트마다 성격, 메모리, 스킬, 채널이 따로 있습니다.

**아키텍처**: `internal/agent/loop.go`의 에이전트 루프는 약 4,500줄로 커졌습니다. 스킬 폴더를 제외한 모든 것이 데이터베이스에 저장됩니다. 기본은 SQLite이고, 여러 레플리카로 운영할 때는 Postgres와 Redis를 씁니다. Telegram, Slack, WhatsApp, WeChat, Feishu 등 채팅 서비스 9개에 봇을 연결합니다. 코드는 Docker, E2B, BoxLite 샌드박스에서 실행할 수 있습니다. 도구를 여러 번 호출한 작업은 스킬로 추출되고, 플러그인은 JSON-RPC 서브프로세스로 실행됩니다. OpenAI 호환 API를 제공해 백엔드로도 쓸 수 있습니다.

**핵심 트레이드오프**: 개방적인 라이선스를 포기하는 대신 쉬운 다중 사용자 호스팅을 제공합니다. FastClaw는 자체 Community License를 씁니다. Apache-2.0에 다른 조직에 호스팅해 주거나 브랜드 표시를 제거하려면 상업 라이선스를 받아야 한다는 조건을 더한 것입니다. 셀프 호스팅 환경에서는 샌드박스를 강제하지 않는 한 명령이 호스트에서 실행됩니다.

**이런 경우에 선택하세요**: 바이너리 하나로 팀이나 자사 제품 사용자에게 에이전트를 제공하고 싶고, 라이선스 조건이 용도에 맞을 때.

`Go` · `FastClaw Community License` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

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
| **Kernel Sandbox (Landlock+seccomp)** | NemoClaw (OpenClaw, Hermes 등), OpenShell (모든 에이전트) | NVIDIA OpenShell을 통한 Landlock LSM + seccomp + 네트워크 네임스페이스. 바이너리별 네트워크 정책 |
| **Container Isolation** | NanoClaw, Moltis, Agent Zero, nod, moltworker | NanoClaw(Docker)와 Moltis(Docker, Podman, Apple Container)는 세션별 컨테이너 사용. NanoClaw의 자격 증명 게이트웨이는 키를 컨테이너 외부에 유지. Agent Zero, nod, moltworker는 세션마다가 아니라 공유 작업 공간 하나를 격리 |
| **Multi-layer (default-on)** | ZeptoClaw, NullClaw | ZeptoClaw: 6가지 샌드박스 옵션 + 9개 보안 계층. NullClaw: 계층적 자동 감지(Landlock → Firejail → Bubblewrap → Docker) |
| **Kernel Enforcement** | Autobot | bubblewrap을 통한 마운트 네임스페이스(애플리케이션 수준이 아닌 OS 수준) |
| **Command Approval** | OpenClaw, Hermes, ZeroClaw, OpenCrabs, goose, LobsterAI | 허용 목록과 사용자 승인 게이트. ZeroClaw는 중간 위험 작업은 묻고 고위험 작업은 차단. Hermes는 SSRF 방지 + OSV 악성코드 스캔 추가. goose와 OpenCrabs는 기본값이 자동 승인 |
| **Process Isolation** | TinyClaw | 각 메시징 채널이 포크된 자식 프로세스로 실행 |
| **Hardware Isolation** | MimiClaw | 전용 마이크로컨트롤러의 FreeRTOS — 공유 OS 없음 |
| **Platform Sandbox (Seatbelt / bubblewrap / Landlock)** | MicroClaw, ZeroClaw, QwenPaw, OpenHuman, AstrBot, nanobot, PicoClaw, CowAgent, JiuwenSwarm | 셸 명령을 OS 수준에서 제한. MicroClaw는 기본으로 켜져 있음. ZeroClaw와 AstrBot은 호스트가 지원하는 방식을 쓰며, 없으면 격리되지 않을 수 있음. nanobot, PicoClaw, CowAgent는 직접 켜야 하고, JiuwenSwarm은 저희가 읽은 설정 템플릿에서 꺼져 있음 |
| **Virtual Machine** | MagenticLite, Osaurus | 코드를 별도 Linux VM에서 실행: QEMU(Quicksand) 또는 Apple Containerization |
| **Server-side Authorization** | Cloudflare OS, nod | 모든 외부 동작이 모델 바깥의 정책 계층을 거침. Cloudflare OS는 결과를 시뮬레이션하고 승인을 대기열에 쌓으며, nod는 동작을 사용자가 직접 한 말과 대조 |

### 채널 지원 범위

| 채널 수 | 프레임워크 |
|---|---|
| **40+** | OpenFang (보관됨) |
| **25+** | OpenClaw, ZeroClaw (README 기준 30개 이상) |
| **14-29** | Hermes Agent (21), PicoClaw (19), NanoClaw (19), NullClaw (19), AstrBot (18), nanobot (18), QwenPaw (18), OpenHuman (14) |
| **5-13** | Octop (12), ZeptoClaw (10), FastClaw (9), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Moltis (8), Osaurus (7), ClawDroid (6), OpenCrabs (5), MicroClaw (5), CowAgent |
| **1-4** | Autobot (4), SupaClaw (4), TinyClaw (3), MimiClaw (Telegram, Feishu, WebSocket), IronClaw (Telegram, Slack), nod (Telegram, WhatsApp), BabyClaw, TrinityClaw, goose (Telegram) |

### LLM 프로바이더 전략

| 전략 | 프레임워크 | 방식 |
|---|---|---|
| **프로바이더 무관 (30+)** | Hermes Agent | 30개 이상의 프로바이더 플러그인, 재시작 없이 `/model`로 실시간 전환 |
| **네이티브 멀티 프로바이더** | ZeroClaw (약 20개), NullClaw (50+), PicoClaw (30+) | 설정 기반 선택의 직접 프로바이더 통합 |
| **네이티브 + 호환 혼합** | ZeptoClaw (18), OpenFang (27), AstrBot (10+), MicroClaw | 핵심 프로바이더는 네이티브, 나머지는 OpenAI 호환 API |
| **폴백 포함 멀티 프로바이더** | OpenCrabs | 설정에서 직접 정하는 폴백 체인. 설정된 프로바이더라면 무엇이든 포함 가능 |
| **Claude 기본 + 호환** | NanoClaw | 기본은 Claude Agent SDK. Codex, Cursor, OpenCode를 런타임으로 선택할 수 있고, Ollama는 Anthropic 호환 엔드포인트로 연결 |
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
| **Dream/통합** | nanobot | 요약된 대화를 주기적으로 검토해 장기 기억을 갱신. OpenClaw는 비슷한 기능을 2026년 12월에 제거 |
| **벡터 + FTS 하이브리드** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + 벡터 임베딩 |
| **근거 기반 스킬 갱신** | CowAgent, JiuwenSwarm, nod, PicoClaw (직접 켜야 함) | 실제 작업 결과를 바탕으로 스킬이나 저장된 절차를 수정. CowAgent는 먼저 스냅샷을 남겨 되돌릴 수 있음 |
| **Markdown 지식 베이스** | QwenPaw, CowAgent | 대화를 서로 연결되고 사람이 편집할 수 있는 Markdown으로 정리 |
| **정적 스킬** | 그 외 전체 | 사람이 생성한 스킬을 에이전트가 실행 |

### 배포 대상

| 대상 | 프레임워크 |
|---|---|
| **베어메탈 ($5-10)** | MimiClaw (ESP32-S3 ~$5), PicoClaw ($10), NullClaw |
| **$10 하드웨어** | PicoClaw (LicheeRV-Nano) |
| **Android 디바이스** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **$5 VPS** | Hermes (Modal hibernation), NullClaw, Autobot |
| **Docker** | 대부분 (OpenClaw, NanoClaw, Moltis, ZeptoClaw...) |
| **서버리스 / 클라우드 워크스페이스** | Hermes (Modal 서버리스, Daytona 워크스페이스), SupaClaw (Supabase Edge) |
| **엔터프라이즈 샌드박스** | NemoClaw (여러 에이전트를 NVIDIA OpenShell에 배포), OpenShell (모든 에이전트를 래핑) |
| **HPC 클러스터** | Hermes (Singularity 플러그인) |
| **데스크톱 네이티브** | OpenClaw (macOS, Windows, Linux, iOS, Android), Hermes (데스크톱·모바일), Moltis (데스크톱·모바일), OpenCrabs, OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (macOS 전용) |
| **서버리스 (Supabase)** | SupaClaw (Edge Functions + pg_cron, 관리용 대시보드) |
| **Cloudflare Workers** | moltworker (Sandbox 컨테이너에서 OpenClaw 실행), Cloudflare OS |
| **Kubernetes** | DeerFlow (샌드박스 파드), OpenShell (Helm), NemoClaw, Octop (Helm), FastClaw (Helm) |
| **휴대폰을 리모컨으로** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (동일 플랫폼, 공개 베타) |

---

## 인기순

GitHub 스타 기준 정렬(실시간 배지는 상단 참조, 아래는 참고용 스냅샷).

| # | 프로젝트 | 언어 | 카테고리 | 최신 릴리스 | Stars (2026년 12월) |
|---|---------|------|----------|----------------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | 풀 플랫폼 | v2026.12.20 (2026-12) | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 자기 개선형 | v1.1.0 (2026-12) | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | 슈퍼 에이전트 하네스 | v2.2.0 (2026-11) | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | 데스크톱 / 임베딩 | v1.64.0 (2026-12) | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 경량 | v0.5.1 (2026-12) | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM 챗봇 | v4.30.5 (2026-12) | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | 자기 개선형 | 2.3.1 (2026-12) | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | 임베딩용 하네스 | v0.64.15 (2026-10) | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 멀티채널 어시스턴트 | v2.3.1 (2026-12) | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust 네이티브 | v0.9.1 (2026-12) | ~34K |
| 11 | [NanoClaw](https://github.com/nanocoai/nanoclaw) | TypeScript | 경량 | v2026.11.0 (2026-11) | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 임베디드 | v0.3.1 (2026-07) | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | Rust | 보안 하네스 | v0.1.2 (2026-12) | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | 에이전트 샌드박스 런타임 | v0.1.14 (2026-12) | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | Linux 컴퓨터 제공 | v2.16 (2026-11) | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (보관됨) | Rust | Agent OS | v0.6.9 (2026-05) | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | 다중 사용자 | v1.0.3b14 (2026-12) | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | 프라이버시 최우선 | v1.4.1 (2026-09) | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | 권한 기반 보안 | — (2026-12) | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | 소형 모델 | v0.2.1 (2026-05) | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClaw 호스팅 | — (2026-03) | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOS 네이티브 | 1.0.25 (2026-12) | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 임베디드 | v2026.5.29 (2026-05) | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | 잡무 처리 | v0.11.3 (2026-12) | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | 데스크톱 + 모바일 | 2026.12.22 (2026-12) | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | 분산 스웜 | v0.2.10 (2026-12) | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | 베어메탈 | v0.1.1 (2026-03) | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | 멀티에이전트 | v0.0.20 (2026-03) | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 감사 용이형 | 20261023.01 (2026-10) | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | 모바일 | v0.5.3 (2026-02) | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | 제로 의존성 | v1.7.8 (2026-12) | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | 자기 수정형 | v0.6.2 (2026-12) | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 내구성 서버 + SDK | v1.8.7 (2026-12) | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | 보안 최우선 | v0.9.2 (2026-04) | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 자율 생명체 | — (2026-02) | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | 서버리스 | — (2026-03) | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 고효율 | v0.9.1 (2026-10) | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | 0.4.1 (2026-03) | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | 미니멀 | — (2026-02) | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 동적 스킬 | — (2026-11) | ~12 |

"—"는 공개된 릴리스가 없다는 뜻이며, 이때 표시된 달은 마지막 커밋 시점입니다.

---

## 선택 가이드

### "가장 인기 있고 가장 완성도 높은 에이전트를 원합니다"
→ **OpenClaw** — 네이티브 앱, 최대 규모의 커뮤니티와 플러그인 생태계

### "학습하고 스스로 개선되는 에이전트를 원합니다"
→ **Hermes Agent** — 폐쇄형 학습 루프, 30개 이상 프로바이더, 서버리스 배포

### "최대한의 보안을 원합니다"
→ **IronClaw** (WASM 샌드박스) 또는 **ZeptoClaw** (9계층 기본 보안)

### "가능한 한 가장 작은 바이너리를 원합니다"
→ **NullClaw** (4-6MB, Zig) 또는 **Autobot** (macOS 3MB, Linux 9-10MB, Crystal)

### "저가 하드웨어($5-10)에서 실행하고 싶습니다"
→ **MimiClaw** (ESP32-S3, ~$5) 또는 **PicoClaw** ($10 Go 바이너리)

### "모든 코드를 한 줄 한 줄 이해하고 싶습니다"
→ **BabyClaw** (628줄짜리 파일 하나) 또는 **NanoClaw** (호스트 프로세스 하나, 약 4만 줄)

### "24/7 자율 동작하는 에이전트를 원합니다"
→ **MicroClaw** (재시작해도 이어지는 예약 작업) 또는 **HermitClaw** (자율 생명체)

### "인프라 없이 운영하고 싶습니다"
→ **SupaClaw** (Supabase 네이티브) 또는 **BabyClaw** (단일 파일)

### "Android 폰에서 실행하고 싶습니다"
→ **ClawDroid** (네이티브 APK) 또는 **DroidClaw** (ADB 자동화)

### "중국 플랫폼 지원이 필요합니다"
→ **AstrBot** (QQ, WeChat, WeCom, DingTalk, Feishu), **QwenPaw** (채널 플러그인 18개, Apache-2.0) 또는 **nanobot** (채널 18개, MIT)

### "대기업이나 재단이 뒷받침하는 프로젝트를 원합니다"
→ **goose** (Linux Foundation), **OpenShell** (CNCF), **DeerFlow** (ByteDance), **QwenPaw** (Alibaba)

### "채팅 봇이 아니라 데스크톱 앱을 원합니다"
→ **goose** (크로스 플랫폼), **LobsterAI** (Office 작업과 휴대폰 제어), **Osaurus** (Mac, 오프라인)

### "이미 에이전트가 있고, 안전하게 실행할 곳이 필요합니다"
→ **OpenShell** (샌드박스와 이그레스 정책), **NemoClaw** (같은 샌드박스를 YAML로 배포) 또는 **moltworker** (Cloudflare에서 OpenClaw 실행, 실험 단계)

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
