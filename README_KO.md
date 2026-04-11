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
  - [모바일](#모바일)
  - [기타 언어](#기타-언어)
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

**최신성**: 스타 수와 버전 번호는 특정 시점의 스냅샷입니다. 각 항목 위의 shields.io 배지는 실시간입니다. "인기순" 테이블은 특정 시점 기준입니다.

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
  │                  │                                │
  │  ◄── Rust/Zig/C/Go ──►  │  ◄── TS/Python ──►     │
  │  compile to binary       │  need runtime          │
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

**읽는 법**: 왼쪽은 바이너리 크기 순으로 정렬된 컴파일 기반 단일 바이너리 에이전트입니다. 오른쪽은 런타임이 필요한 에이전트입니다. 하단 축은 학습/자기 개선 기능을 가진 에이전트를 표시합니다.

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

`Rust` · `MIT` · [adolfousier/opencrabs](https://github.com/adolfousier/opencrabs) · ![Stars](https://img.shields.io/github/stars/adolfousier/opencrabs?style=flat-square)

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

## 횡단 비교

### 보안 모델

| 접근 방식 | 프레임워크 | 동작 방식 |
|---|---|---|
| **WASM Sandbox** | IronClaw, OpenFang | 도구가 샌드박스된 WASM에서 실행 — 자격 증명은 호스트/게스트 경계에서 주입 |
| **Kernel Sandbox (Landlock+seccomp)** | NemoClaw (OpenClaw용) | NVIDIA OpenShell을 통한 Landlock LSM + seccomp + 네트워크 네임스페이스. 바이너리별 네트워크 정책 |
| **Container Isolation** | NanoClaw, Moltis | 세션별 Docker/Apple Container. NanoClaw의 OneCLI Agent Vault는 키를 컨테이너 외부에 유지 |
| **Multi-layer (default-on)** | ZeptoClaw, NullClaw | ZeptoClaw: 6가지 샌드박스 옵션 + 9개 보안 계층. NullClaw: 계층적 자동 감지(Landlock → Firejail → Bubblewrap → Docker) |
| **Kernel Enforcement** | Autobot | bubblewrap을 통한 마운트 네임스페이스(애플리케이션 수준이 아닌 OS 수준) |
| **Command Approval** | OpenClaw, Hermes, OpenCrabs | 허용 목록과 사용자 승인 게이트. Hermes는 SSRF 방지 + OSV 악성코드 스캔 추가 |
| **Process Isolation** | TinyClaw | 각 메시징 채널이 포크된 자식 프로세스로 실행 |
| **Hardware Isolation** | MimiClaw | 전용 마이크로컨트롤러의 FreeRTOS — 공유 OS 없음 |

### 채널 지원 범위

| 등급 | 수 | 프레임워크 |
|---|---|---|
| **40+** | OpenFang |
| **22+** | OpenClaw |
| **14-29** | AstrBot, MicroClaw, NullClaw, Hermes Agent, PicoClaw, ZeroClaw (소스 감사 기준 29개) |
| **5-13** | nanobot, ZeptoClaw, Moltis, OpenCrabs, NanoClaw, ClawDroid, DroidClaw, FastClaw |
| **1-4** | SupaClaw, Autobot, TinyClaw, BabyClaw, MimiClaw (Telegram + WebSocket) |

### LLM 프로바이더 전략

| 전략 | 프레임워크 | 방식 |
|---|---|---|
| **프로바이더 무관 (20+)** | Hermes Agent | 20개 이상 프로바이더용 네이티브 SDK, 재시작 없이 `/model`로 실시간 전환 |
| **네이티브 멀티 프로바이더** | ZeroClaw (17개 이상 실제 구현), NullClaw (40-50개 고유 서비스), PicoClaw (30+) | 설정 기반 선택의 직접 프로바이더 통합 |
| **네이티브 + 호환 혼합** | ZeptoClaw (리포지토리 주장 상이: 9-16), OpenFang (26-27), AstrBot (10+) | 핵심 프로바이더는 네이티브, 나머지는 OpenAI 호환 API |
| **폴백 포함 멀티 프로바이더** | OpenCrabs | 우선순위: Anthropic → OpenAI → GitHub → Gemini → OpenRouter → 기타 |
| **Claude 기본 + 호환** | NanoClaw | Claude Agent SDK 기본, Ollama, Together AI, Fireworks 및 Anthropic 호환 엔드포인트도 지원 |
| **LiteLLM 추상화** | TrinityClaw | Python LiteLLM을 통한 멀티 프로바이더 라우팅 |
| **Vercel AI SDK** | SupaClaw | Vercel을 통한 TypeScript 멀티 프로바이더 |

### 메모리 및 학습

| 접근 방식 | 프레임워크 | 설명 |
|---|---|---|
| **폐쇄형 학습 루프** | Hermes Agent | 자동 스킬 생성 → 스킬 자기 개선 → 사용자 모델링 |
| **자기 수정** | OpenCrabs | 에이전트가 자체 소스를 편집, 재빌드, 핫 리스타트 |
| **동적 스킬 생성** | TrinityClaw | 에이전트가 새 도구를 작성, AST로 검증 |
| **성격 진화** | BabyClaw, HermitClaw | Cron이 정체성을 재작성; 계층적 반성 |
| **Dream/통합** | OpenClaw, nanobot | Grounded REM 백필; 2단계 Dream 메모리 |
| **벡터 + FTS 하이브리드** | NullClaw, Moltis, OpenCrabs | SQLite FTS5 + 벡터 임베딩 |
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
| **엔터프라이즈 샌드박스** | NemoClaw (OpenClaw를 NVIDIA OpenShell로 래핑) |
| **HPC 클러스터** | Hermes (Singularity) |
| **데스크톱 네이티브** | OpenClaw (macOS/iOS/Android), OpenFang (Tauri) |
| **서버리스 (Supabase)** | SupaClaw (Edge Functions + pg_cron, 관리용 대시보드) |

---

## 인기순

GitHub 스타 기준 정렬(실시간 배지는 상단 참조, 아래는 참고용 스냅샷).

| # | 프로젝트 | 언어 | 카테고리 | Stars (2026년 4월) |
|---|---------|------|----------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | 풀 플랫폼 | ~354K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 자기 개선형 | ~52K |
| 3 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 경량 | ~39K |
| 4 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust 네이티브 | ~30K |
| 5 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IM 챗봇 | ~30K |
| 6 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 임베디드 | ~28K |
| 7 | [NanoClaw](https://github.com/qwibitai/nanoclaw) | TypeScript | 경량 | ~27K |
| 8 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | TypeScript | 보안 하네스 | ~19K |
| 9 | [OpenFang](https://github.com/RightNow-AI/openfang) | Rust | Agent OS | ~17K |
| 9 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | 프라이버시 최우선 | ~12K |
| 10 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 임베디드 | ~7K |
| 11 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | 베어메탈 | ~5K |
| 12 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | 멀티에이전트 | ~4K |
| 13 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 감사 용이형 | ~3K |
| 14 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | 모바일 | ~1K |
| 15 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 멀티채널 | ~641 |
| 16 | [OpenCrabs](https://github.com/adolfousier/opencrabs) | Rust | 자기 수정형 | ~626 |
| 17 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | 보안 최우선 | ~587 |
| 18 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | 제로 의존성 | ~539 |
| 18 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 자율 생명체 | ~319 |
| 19 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 고효율 | ~70 |
| 20 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | 서버리스 | ~58 |
| 21 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | 미니멀 | ~15 |
| 22 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | ~10 |
| 23 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 동적 스킬 | ~5 |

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
→ **AstrBot** (QQ, WeChat, DingTalk, Feishu) 또는 **MicroClaw** (중국 플랫폼 포함 14개 이상)

---

## 기여하기

이 가이드는 주관적인 아키텍처 가이드이며, 완전한 목록이 아닙니다. 추가를 제안하려면:

1. 오픈소스 프레임워크여야 합니다
2. 기존 항목과 의미 있게 다른 아키텍처를 가져야 합니다
3. 이슈를 열어주세요: 컨셉(1문장), 아키텍처(에이전트 루프 동작 방식), 핵심 트레이드오프

아키텍처 분석 없이 "또 하나의 링크"만 추가하는 PR은 닫힐 것입니다.

---

*최종 업데이트: 2026년 4월 11일*
