[English](README.md) | [中文](README_CN.md) | **日本語** | [한국어](README_KO.md)

# Awesome Agent Frameworks

オープンソースの個人向けAIエージェントエコシステム（通称「Claw」ファミリー）に関する、アーキテクチャ重視のガイド。

単なるリンク集ではない。各エントリについて、**どの課題を解決するのか、どう解決するのか、そのアプローチがなぜ重要なのか**を解説する。

---

## 目次

- [本ガイドの読み方](#本ガイドの読み方)
- [誕生の経緯](#誕生の経緯)
- [アーキテクチャマップ](#アーキテクチャマップ)
- [カテゴリ別](#カテゴリ別)
  - [フルプラットフォーム](#フルプラットフォーム)
  - [軽量](#軽量)
  - [Rust ネイティブ](#rust-ネイティブ)
  - [組み込み / エッジ](#組み込み--エッジ)
  - [独自パラダイム](#独自パラダイム)
  - [Python エコシステム](#python-エコシステム)
  - [デスクトップ](#デスクトップ)
  - [モバイル](#モバイル)
  - [その他の言語](#その他の言語)
  - [ランタイムとホスティング](#ランタイムとホスティング)
- [横断比較](#横断比較)
  - [セキュリティモデル](#セキュリティモデル)
  - [チャネル対応状況](#チャネル対応状況)
  - [LLM プロバイダー戦略](#llm-プロバイダー戦略)
  - [メモリと学習](#メモリと学習)
  - [デプロイ先](#デプロイ先)
- [選定ガイド](#選定ガイド)
- [コントリビューション](#コントリビューション)

---

## 免責事項

本ガイドは**アーキテクチャと設計意図**を解説するものであり、動作保証をするものではない。

**検証範囲**: すべてのリポジトリをクローンし、ソースコードを読み、リポジトリの存在、ライセンスファイル、主要言語、構造に関する記述（ファイル数、モジュール構成、トレイト定義）を確認した。ただし、バイナリのビルド、テストの実行、ランタイムの動作検証は**行っていない**。パフォーマンス数値（バイナリサイズ、RAM使用量、起動時間）は各プロジェクトのREADMEから引用しており、独自に計測したものではない。チャネル数やツール数はコード上の定義に基づくもので、実際の統合動作を確認したものではない。

**LOCおよび数値の主張について**: 多くのプロジェクトは選択的な指標でマーケティングを行っている。「約4K LOC」と謳われていても、それはコアのサブセットのみを指し、コードベース全体はその10〜50倍に及ぶ場合がある。「unsafeコードゼロ」もワークスペースレベルの`deny`にクレート単位の例外が存在するケースがある。発見した範囲でこうしたニュアンスを記載しているが、見落としもあり得る。

**意見と最上級表現**: 「最も監査しやすい」や「最大限のセキュリティを目指した設計」といった表現は、設計意図とこのエコシステム内での相対的な位置づけを示すものであり、絶対的なベンチマークではない。正式なセキュリティ監査やパフォーマンス比較は実施していない。

**ライセンスに関する警告**: 調査時点で2つのプロジェクト（HermitClaw、DroidClaw）にLICENSEファイルが存在しなかった。ライセンスファイルがない場合、口頭での主張にかかわらず、法的には「全権利留保」となる。依存する前にリポジトリを確認されたい。FastClawは他者向けのホスティングを制限する独自のCommunity Licenseを採用しているため、オープンソースではなくソースアベイラブルである。

**鮮度**: スター数やバージョン番号はスナップショットである。各エントリ上部のshields.ioバッジはリアルタイムのものである。「人気順」テーブルは特定時点のリファレンスである。全40エントリを、2026年12月24日時点の各リポジトリのデフォルトブランチと最新リリースで確認した。アーキテクチャマップのバイナリサイズは、それらのリリースファイルから取得した。

**非関連**: 本ガイドは掲載プロジェクトのいずれからも推薦・提携を受けていない。メンテナの方で不正確な情報を発見された場合は、Issueを開いていただきたい。

---

## 本ガイドの読み方

各フレームワークのエントリは以下の構成に従う:

> **コンセプト** — コアとなるアイデアを一文で。
>
> **アーキテクチャ** — エージェントループ、ツール、状態管理の仕組み。
>
> **主要なトレードオフ** — 何を最適化し、何を犠牲にしているか。
>
> **選定の指針** — このフレームワークが最適となるシナリオ。

---

## 誕生の経緯

2025年11月、Peter Steinbergerが**Clawdbot**をリリースした。複数のメッセージングチャネルを横断して動作する個人向けAIアシスタントである。2026年1月に**OpenClaw**と改名され、GitHub上で最も急速に成長するオープンソースプロジェクトの一つとなった。

コミュニティの反応は二分された。歓迎する声がある一方で、個人用アシスタントに数十万行のTypeScriptは過剰だと考える人も少なくなかった。3ヶ月のうちに、異なるトレードオフを選択した数十の代替プロジェクトが誕生した:

- 「小さく監査可能なコアに絞り込んだらどうか?」 → NanoClaw
- 「5ドルのマイコンで動かせたら?」 → MimiClaw
- 「エージェント自身が成長したら?」 → Hermes Agent
- 「データベースそのものがエージェントだったら?」 → SupaClaw
- 「ツールではなく、生き物だったら?」 → HermitClaw

2026年には大手企業も続いた。Alibaba（QwenPaw）、Tencent Cloud（Octop）、NetEase Youdao（LobsterAI）、Huawei（JiuwenSwarm）は独自のアシスタントを公開し、NVIDIA（OpenShell、NemoClaw）とCloudflare（moltworker、Cloudflare OS）は、エージェントをどこで動かし、何へのアクセスを許すかに注力した。

本ガイドは、その設計空間を俯瞰する。

---

## アーキテクチャマップ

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

**読み方**: 左側はサイズ順に並べた小型のコンパイル済みエージェント。右側はサーバー級のエージェントで、ランタイムが必要なものと、規模の大きいRust製のものを含む。サイズは各プロジェクトの最新リリースのバイナリを展開した値で、幅はプラットフォームによる違いを示す。下部の軸は、学習または自己改善するエージェントを示す。下段の帯には、デスクトップアプリと、他のエージェントをホストするレイヤーを並べた。

---

## カテゴリ別

### フルプラットフォーム

#### OpenClaw

> **コンセプト**: オリジナル。1つのGatewayプロセスが、アシスタントを25以上のメッセージングチャネルと、デスクトップ・モバイルのネイティブアプリにつなぐ。

**アーキテクチャ**: 非常に大きなTypeScriptモノレポ。テストを除く`src/`と`extensions/`のTypeScriptだけで約410万行を数えた。Gatewayはポート18789で待ち受け、セッション、ツール、イベント、チャネルを管理する。チャネルとモデルプロバイダーに加え、エージェントハーネス（Claude、Codex、ローカルモデル）もプラグインである。スキル名が重複した場合は、ワークスペースのものが個人用、管理対象、バンドルのものより優先される。メモリはワークスペース内の通常のMarkdown。記憶を統合する「Dreaming」ジョブは2026年12月に削除された。

**主要なトレードオフ**: 機能の網羅性を最大化する代わりに、複雑性という代償を払う。コードベース全体を一人でレビューすることはできない。サンドボックスはデフォルトで無効のため、バックエンド（Docker、Podman、SSH、OpenShell）を有効にするまで、メインセッションのツールはホスト上で実行される。

**選定の指針**: macOS、iOS、Android、Windows、Linuxのネイティブアプリと最大のコミュニティを備えた、最も守備範囲の広いアシスタントが必要な場合。開発は独立した非営利団体OpenClaw Foundationが担う。

`TypeScript` · `MIT` · [openclaw/openclaw](https://github.com/openclaw/openclaw) · ![Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square)

---

#### NemoClaw

> **コンセプト**: エージェントではなくデプロイツール。1つのYAMLファイルにエージェントを記述すると、NemoClawがそれぞれをNVIDIA OpenShellのサンドボックスで実行する。

**アーキテクチャ**: v0.1でRustに書き直された。OpenClaw専用だった以前のTypeScript版は`v0`ブランチに残っている。`nemoclaw plan`で変更をプレビューし、`nemoclaw apply`で適用する。内部ではOpenTofuプロバイダーを使う。ドキュメントはOpenClawとHermesから始めるよう案内しており、LangChain Deep Agents、Claude、Codex、OpenCode、Piなどのハーネスにも対応する。OpenShellはLandlockとプロセス制限に加え、宛先ごと・バイナリごとのネットワークルールを適用する。モデルはホスト型エンドポイントか、NemoClawが管理するvLLM、Ollama、llama.cppのサービスを使う。

**主要なトレードオフ**: 構成要素が増える代わりに、再現可能でレビューできるデプロイが得られる。OpenShellと、コンテナランタイムまたはKubernetesが必要。分離プリセットはLandlockを`best_effort`モードで使うため、適用できないホストでもそのまま起動する。

**選定の指針**: OpenClawやHermes、あるいは複数のエージェントを並行して運用し、サンドボックス、外向き通信ルール、モデルルーティングをバージョン管理したい場合。まだアルファ版で、リリース間でスキーマが変わることがあり、状態の移行手段はない。

`Rust` · `Apache-2.0` · [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · ![Stars](https://img.shields.io/github/stars/NVIDIA/NemoClaw?style=flat-square)

---

#### DeerFlow

> **コンセプト**: ByteDanceの「スーパーエージェントハーネス」。リードエージェントが長時間の作業を計画し、一部をサブエージェントに任せ、差し替え可能なサンドボックスで実行する。

**アーキテクチャ**: 2.0はLangChain/LangGraph上でゼロから書き直されたもので、v1とコードを共有しない。`create_agent()`グラフを、ループ検出、トークン予算、要約、サブエージェント制限、ツール結果のサニタイズなど多数のミドルウェアで包む。組み込みのサンドボックスプロバイダーは8種（`local`、`aio`、`vefaas`、`opensandbox`、`e2b`、`boxlite`、`boxd`、`tenki`）。ローカルプロバイダーはファイルツール向けで、Bashが必要な作業には分離されたプロバイダーを使う。チャットチャネルは9種で、GitHub Webhookで起動するエージェントにも対応する。

**主要なトレードオフ**: 長いタスクを深く処理できる代わりに、運用の負担（ゲートウェイ、フロントエンド、nginx、サンドボックスイメージ）が大きい。実行時のツール承認はデフォルトで無効であり、プロジェクトのドキュメントはGateway管理者アカウントをホスト上のコード実行権限と同等に扱っている。

**選定の指針**: 長時間かかる調査、コーディング、コンテンツ制作をサブエージェントに分割したく、信頼できるネットワーク内で複数サービスを運用できる場合。

`Python` · `MIT` · [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · ![Stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square)

---

#### JiuwenSwarm

> **コンセプト**: Huaweiがプラットフォームを支えるopenJiuwenコミュニティのスウォームエージェント。Leaderがタスクを分解し、別プロセスや別マシンでも動くTeammateを集めてチームを組む。

**アーキテクチャ**: Python製で、JiuwenClawの後継である。チームの通信はインプロセスまたはZeroMQ（`pyzmq`）で、リーダーとチームメイトを別々のホストに置ける。Swarmflowは決定論的な多段ワークフローをPythonスクリプトで記述する。スキルは実タスクで集めた根拠をもとに進化し、Auto Harnessはハーネス自体をベンチマークして修正する。同梱の`jiuwenbox`サンドボックスはbubblewrap、Landlock、seccompを重ねて使う。

**主要なトレードオフ**: 複数マシンでの協調を実現する代わりに、設定には注意が必要である。READMEはツールがデフォルトで承認を求めると説明しているが、確認したパッケージ同梱の`config.yaml`では`permissions.enabled`と`sandbox.enabled`がどちらも`false`になっている。実際に適用されている設定を確認されたい。分散モードでは、チャネルごとのアクティブセッションは1つに限られる。

**選定の指針**: 複数マシンにまたがって協調するエージェントが必要な場合、またはHuaweiのエコシステム（Xiaoyiチャネル、HarmonyOS PC版、Huawei Cloud MaaS）で作業する場合。

`Python` · `Apache-2.0` · [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) · ![Stars](https://img.shields.io/github/stars/openJiuwen-ai/jiuwenswarm?style=flat-square)

---

#### Cloudflare OS

> **コンセプト**: Cloudflareが社内で使っていたAIワークスペースをオープンソース化したもの。エージェントと、エージェントが書いた小さなアプリ（「gadget」）は、ケイパビリティベースのGatekeeperを通じてのみ外部サービスにアクセスする。

**アーキテクチャ**: Workers、Durable Objects、Dynamic Workers上に構築されており、オープンソースの`workerd`を使えば自前のサーバーでも動く。エージェントはCode Modeを採用し、短いプログラムを書いて実行することで作業する。リポジトリには`gatekeeper-*`パッケージが22個ある（GitHub、Google、Slack、Notion、Home Assistant、MCPなど）。Gatekeeperは選択したリソースだけにアクセスを限定し、すべての操作を記録し、副作用を*シミュレート*する。そのため、承認待ちが溜まっている間もエージェントは作業を続けられる。

**主要なトレードオフ**: 非同期の承認とユーザー単位のアプリ分離を得る代わりに、Workersのプログラミングモデルを受け入れる必要がある。個人ではなく企業向けの設計で、アーリーアクセス段階とされている。

**選定の指針**: エージェントに広範な資格情報を渡さずに、非エンジニアの同僚がAI製の小さなアプリを作って共有できるようにしたい場合。

`TypeScript` · `Apache-2.0` · [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os) · ![Stars](https://img.shields.io/github/stars/cloudflare/cloudflare-os?style=flat-square)

---

### 軽量

#### NanoClaw

> **コンセプト**: エージェントのセッションごとに専用コンテナで実行する。設定はほとんどなく、ソースをフォークしてコーディングエージェントに変更させる。

**アーキテクチャ**: Node.jsのホストプロセス1つで動作し、テストを除く`src/`はTypeScriptファイル約245個（約4万行）。ホストとコンテナはセッションごとのSQLiteファイル2つだけで通信し、各ファイルに書き込む側は1つに限られる。チャネルや別のランタイムはコアに含まれず、`/add-slack`や`/add-codex`などのスキルがフォークにコピーする。デフォルトのランタイムはClaude Agent SDKで、Codex、Cursor、OpenCodeも選べる。OllamaはAnthropic互換エンドポイント経由で使える。資格情報ゲートウェイ（デフォルトはOneCLI Agent Vault）がコンテナの外でAPIキーを注入する。

**主要なトレードオフ**: 強力な分離と自分向けのコードベースが得られる代わりに、アップグレードが難しくなる。フォークは意図的に分岐していく。コアも初期の「約20ファイル」から大きく成長した。それ以外の外向き通信をすべて遮断する機能は、明示的な有効化が必要。

**選定の指針**: デフォルトでのコンテナ分離が必要で、設定ファイルを書くよりも、コーディングエージェントの助けを借りてコードを変更したい場合。

`TypeScript` · `MIT` · [nanocoai/nanoclaw](https://github.com/nanocoai/nanoclaw) · ![Stars](https://img.shields.io/github/stars/nanocoai/nanoclaw?style=flat-square)

---

#### nanobot

> **コンセプト**: HKU Data Intelligence Labによるセルフホスト型のPythonエージェントワークスペース。約4,000行のエージェントとして始まり、今ではWeb、ターミナル、チャットのインターフェースを備えた製品になった。

**アーキテクチャ**: 1つのPythonゲートウェイがWebUI、ターミナルUI、18のチャネルパッケージを受け持つ。テストを除く`nanobot/`パッケージはPythonファイル約520個（約14.1万行）で、以前の「コア4K行」を数えるスクリプトはなくなった。「Dream」は要約済みの会話を定期的に見直し、長期記憶を更新するジョブ。execツールはLinuxではbubblewrap、macOSではSeatbeltでサンドボックス化できる。

**主要なトレードオフ**: 洗練されたインターフェースと幅広いチャネル対応を得た代わりに、有名になった理由である小さく読みやすいコアは失われた。execのサンドボックスは明示的な有効化が必要。

**選定の指針**: 優れたブラウザUIと、欧米・中国両方のチャネル（DingTalk、Feishu、QQ、WeChat、WeCom）を備えたPythonエージェントが欲しく、全コードを読む必要はない場合。

`Python` · `MIT` · [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · ![Stars](https://img.shields.io/github/stars/HKUDS/nanobot?style=flat-square)

---

#### BabyClaw

> **コンセプト**: Claude Agent SDK上の単一JavaScriptファイル。エージェントのパーソナリティが進化する — 3日ごとにcronジョブがコミュニケーションパターンを分析し、エージェントのアイデンティティを書き換える。

**アーキテクチャ**: すべてが`index.js`に集約。3層の永続化: `state.json`（現在の状態）、日付付きMarkdownファイル（履歴）、ローリング50エントリの`recent.md`。4つの組み込みcronがパーソナリティ進化、パターン検出、スキル提案、デイリーダイジェストを処理する。

**主要なトレードオフ**: 極限のシンプルさの代わりに、その他すべてを犠牲にする。単一チャネル（Telegram）、単一プロバイダー（Claude）、データベースなし。

**選定の指針**: 可能な限りシンプルなエージェントで、興味深いパーソナリティ進化メカニズムを備えたものが欲しい場合。

`JavaScript` · `MIT` · [yogesharc/babyclaw](https://github.com/yogesharc/babyclaw) · ![Stars](https://img.shields.io/github/stars/yogesharc/babyclaw?style=flat-square)

---

### Rust ネイティブ

#### ZeroClaw

> **コンセプト**: プロバイダー、チャネル、ツール、メモリ、ハードウェアをすべてトレイトとして定義した、単一のRustバイナリ。何をコンパイルするかはCargo feature、何を使うかはTOMLで決める。

**アーキテクチャ**: 小さなカーネルを中心に約30のクレートがあり、共通のトレイトは`zeroclaw-api`にまとまっている。READMEによればチャネルは30以上、モデルプロバイダーは約20で、フォールバックとルーティングに対応する。SOPエンジンは、承認ゲート付きの手順をイベントに応じて実行する。ESP32、STM32、Arduinoなどのボードは周辺機器として扱う。ボード上では小さなファームウェアだけが動き、ホストがシリアル経由で制御する。エージェント自体はホストで動く。デフォルトの自律性は`supervised`で、中リスクの操作は承認が必要、高リスクの操作はブロックされる。

**主要なトレードオフ**: 幅広い機能と安全なデフォルトの代わりに、サイズが大きくなった。v0.9.1のバイナリはApple Siliconで46MB、x86-64 Linuxで82MBあり、初期の8.8MBとは大きく異なる。利用できるOSサンドボックスがない場合、`auto`モードはサンドボックスなしで動作する。

**選定の指針**: 多数のチャネル、ハードウェア制御、承認ルールを備えた1つのRustサービスが欲しく、サイズが重要なら自分で絞り込んでビルドできる場合。

`Rust` · `MIT/Apache-2.0` · [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) · ![Stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat-square)

---

#### IronClaw

> **コンセプト**: プライバシー最優先。信頼できないツールはWebAssembly内で実行され、資格情報を見ることはない。リクエストとレスポンスは漏洩がないかスキャンされる。

**アーキテクチャ**: OpenClawに着想を得たRustによる再実装。旧エンジンは削除され、「Reborn」に置き換えられた。Rebornは10系統のクレートからなり、すべての副作用は、権限と復旧を担うカーネル境界を通らなければならない。WASMツールの呼び出しは、許可リスト、漏洩スキャン、資格情報の注入、実行、2回目の漏洩スキャンの順に処理される。シークレットはAES-256-GCMで暗号化される。長いジョブは、ジョブごとのトークンを持つDockerワーカーで実行できる。

**主要なトレードオフ**: 厳格な分離の代わりに、オーバーヘッドがあり、接続先も限られる。パッケージ化されたチャットチャネルはTelegramとSlackで、ほかにWeb UI、ターミナル、Webhookがある。

**選定の指針**: 機密データを扱い、ツールが資格情報に触れられない設計を求める場合。NEAR AIが支援。

`Rust` · `MIT/Apache-2.0` · [nearai/ironclaw](https://github.com/nearai/ironclaw) · ![Stars](https://img.shields.io/github/stars/nearai/ironclaw?style=flat-square)

---

#### OpenFang

> **コンセプト**: **上流リポジトリはアーカイブ済み。** 同梱の「Hands」が、指示なしでスケジュールに従って動く「Agent OS」。

**アーキテクチャ**: 14のRustクレートで構成される。ソースには9つのHandsが同梱されている（READMEの表記は7つのまま）: Clip、Lead、Collector、Predictor、Researcher、Twitter、Browser、Trading、Infisical Sync。相互認証付きのP2Pプロトコル、使用量を制限するWASMサンドボックス、ハッシュチェーン監査ログ、テイント追跡も文書化されている。

**主要なトレードオフ**: 範囲は広い（プロジェクトの主張では137K行、40のチャネルアダプター、27のプロバイダー）が、メンテナンスは終了している。最終リリースは2026年5月のv0.6.9で、リポジトリは読み取り専用のため、セキュリティ修正も止まっている。

**選定の指針**: スケジュール駆動で自ら動く設計を研究したい場合や、フォークを自分で保守するつもりの場合。新規導入には勧めない。

`Rust` · `MIT/Apache-2.0` · [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) · ![Stars](https://img.shields.io/github/stars/RightNow-AI/openfang?style=flat-square)

---

#### Moltis

> **コンセプト**: 単一のRustバイナリで動く常駐型の個人エージェントサーバー。部分ごとに監査できるよう、多数のクレートに分割されている。

**アーキテクチャ**: リポジトリには現在76のクレートがある（READMEでは59）。READMEによれば、エージェントランナーとモデルインターフェースは約7,500行に収まる。コマンドはDocker、Podman、Apple Containerのサンドボックスで、セッションごとに分離して実行される。メモリはSQLiteの全文検索とベクトルを組み合わせ、保管庫はXChaCha20-Poly1305とArgon2idを使う。音声（TTS 8種、STT 7種）と、デスクトップ、iOS、Androidのクライアントを備え、ACPで外部エージェントも動かせる。`unsafe`コードはワークスペース全体で禁止されているが、Swiftブリッジ、ツール、ローカルモデルのラッパーなど一部のクレートは例外である。

**主要なトレードオフ**: セキュリティと監査のしやすさの代わりに、サイズが大きい。2026年10月リリースのLinux x86-64バイナリは、展開すると186MBになる。

**選定の指針**: Rustの安全性保証とともに、音声、ネイティブクライアント、レビュー可能なエージェントループが欲しい場合。

`Rust` · `MIT` · [moltis-org/moltis](https://github.com/moltis-org/moltis) · ![Stars](https://img.shields.io/github/stars/moltis-org/moltis?style=flat-square)

---

#### ZeptoClaw

> **コンセプト**: 9つのセキュリティレイヤーが、設定なしですべてデフォルトで有効。READMEによればバイナリは約6MB、テナントあたりのRAMは約6MB。

**アーキテクチャ**: MessageBusがChannels → Agent Loop → Provider Stackへルーティング。9つのセキュリティレイヤーがすべてデフォルトで有効: (1) サンドボックス（6種のランタイムオプション）、(2) プロンプトインジェクション検出、(3) シークレット漏洩スキャナー、(4) ポリシーエンジン、(5) 入力バリデーター、(6) シェルブロックリスト、(7) SSRF防止、(8) チェーンアラート（書き込み→実行のような危険なシーケンスを検知）、(9) ツール承認ゲート。

**主要なトレードオフ**: デフォルトで安全な代わりに、柔軟性は低い。1台のVPSで数百テナントを運用できる設計だが、許可範囲は厳しく決められている。v0.9.2のリリースバイナリはプラットフォームにより7-11MB。18のプロバイダーと10の内蔵チャネルに対応する。

**選定の指針**: 複数ユーザー向けにエージェントをホスティングし、テナントごとの設定なしでデフォルトの強固なセキュリティが必要な場合。

`Rust` · `Apache-2.0` · [qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw) · ![Stars](https://img.shields.io/github/stars/qhkm/zeptoclaw?style=flat-square)

---

#### OpenCrabs

> **コンセプト**: 自己書き換え型エージェント。自身のソースを編集し、ビルドとテストを経て、`exec()`でホットリスタートできる。

**アーキテクチャ**: 1つのRustコードベースから、ターミナルアプリと（v0.6以降は）デスクトップアプリが作られる。Brainファイル（SOUL、IDENTITY、USER、AGENTS、TOOLS、MEMORY）は実行中に編集できる。実験的な自己改善ループは、ツールの結果とユーザーの訂正を記録し、確認なしでBrainファイルを書き換える。`/evolve`は検証済みのリリースバイナリを導入し、自動更新はデフォルトで有効。検索はFTS5とローカルのembeddinggemma-300Mベクトルを組み合わせる。`zeroize`でRAM上のAPIキーを消去し、エージェント同士はA2Aプロトコルで通信できる。

**主要なトレードオフ**: 真の自己書き換えの代わりに、安定性と監督が犠牲になる。デフォルトではツールが確認なしで実行される（`approval_policy = "auto-always"`）ため、主なアクセス境界はチャネルの許可リストになる。リリースバイナリは100MBを超える。

**選定の指針**: 自身のコードやツールを書き換えることで学習するエージェントと、並列セッション用のtmuxスタイルTUIが欲しい場合。

`Rust` · `MIT` · [opencrabs/opencrabs](https://github.com/opencrabs/opencrabs) · ![Stars](https://img.shields.io/github/stars/opencrabs/opencrabs?style=flat-square)

---

#### MicroClaw

> **コンセプト**: 1つのRustエージェントエンジンを、常駐サーバーと組み込み用SDKクレートの2つの形で提供する。

**アーキテクチャ**: セッション、ツールの実行段階、送信メッセージをSQLiteに保存するため、再起動後も作業を再開できる。書き込みが中断された場合は、繰り返さずに停止して確認を求める。シェルコマンドはデフォルトでサンドボックス化される（Seatbelt、bubblewrap/Landlock、Docker）。メモリにはSQLiteか、pgvectorを使うPostgresを選べる。スキル、プラグイン、フック、MCP、A2A、ACPにも対応する。

**主要なトレードオフ**: 耐久性と組み込みやすさの代わりに、チャネルの幅は狭い。初期には16のアダプターがあったが、v1.0以降、ネイティブチャネルはTelegram、Discord、Slackに絞られ、ほかはWeb UIと汎用Webhookのみとなった。Feishu、WeChat、IRCなどは自前のブリッジが必要。

**選定の指針**: Rustアプリケーションにエージェントを組み込みたい場合や、再起動をまたぐ長時間の作業が必要な場合。本番環境では`stable`ブランチを使うこと。

`Rust` · `MIT` · [microclaw/microclaw](https://github.com/microclaw/microclaw) · ![Stars](https://img.shields.io/github/stars/microclaw/microclaw?style=flat-square)

---

### 組み込み / エッジ

#### NullClaw

> **コンセプト**: Zigで書かれた極小のエージェント。1つの静的バイナリに50以上のプロバイダー、19のチャネル、35以上のツールを収める。

**アーキテクチャ**: Zig、手動vtableインターフェース（関数ポインタテーブル — コンパイラ生成のトレイトオブジェクトオーバーヘッドなし）。`comptime`メタプログラミングでprocマクロ/コード生成の肥大化を回避。SQLiteハイブリッド: ベクトルBLOB + FTS5 + BM25。単一の`build.zig`からARM、x86、RISC-Vへクロスコンパイル。階層型サンドボックス自動検出: Landlock → Firejail → Bubblewrap → Docker。

**主要なトレードオフ**: 極限のミニマリズムの代わりに、エコシステムの成熟度は低い。READMEの678KB、RAM約1MBという数値は、サイズ最適化ビルドを2026年2月に計測したもの。v2026.5.29のリリースバイナリは4-6MBである。

**選定の指針**: Raspberry PiのGPIO制御からVPSデプロイメントまで対応する、極めて小さなエージェントバイナリが欲しい場合。

`Zig` · `MIT` · [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) · ![Stars](https://img.shields.io/github/stars/nullclaw/nullclaw?style=flat-square)

---

#### PicoClaw

> **コンセプト**: ハードウェアメーカーSipeedによるGoの単一バイナリで、$10のボードを対象とする。RISC-V、ARM、MIPS、x86にクロスコンパイルできる。

**アーキテクチャ**: プロバイダー（30以上）とチャネル（19）をGoのインターフェースで抽象化し、MCPにネイティブ対応する。単純な問い合わせは、ルールに基づいて安価なモデルに振り分ける。新しい2つの機能は明示的な有効化が必要で、子プロセスの分離（Linuxはbubblewrap、Windowsは制限付きトークン）と、過去のターンからスキルの下書きを作る自己進化がある。基準ボードはLicheeRV-Nano。プロジェクトによれば、コアコードの95%はエージェントが書いた。

**主要なトレードオフ**: ハードウェアの選択肢が広い代わりに、成熟度は低い。READMEは、最近のビルドのRAM使用量が10MB未満ではなく10-20MBになり得ると認めており、v0.3.1のバイナリは約35MBある。v1.0より前の本番利用も勧めていない。

**選定の指針**: 安価なハードウェア（Termux経由の旧Androidスマホ、RISC-Vボード、RPi）でエージェントを動かしたく、Goが得意な言語である場合。

`Go` · `MIT` · [sipeed/picoclaw](https://github.com/sipeed/picoclaw) · ![Stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat-square)

---

#### MimiClaw

> **コンセプト**: ESP32-S3上のC、FreeRTOS。Linux不要、Node.js不要、シェル不要。USB給電で動作。

**アーキテクチャ**: Core 0がI/O（Wi-Fi、Telegram、Feishu、シリアル）を処理し、Core 1が`xTaskCreatePinnedToCore`で固定されたエージェントループを実行する。対象は16MBフラッシュと8MB PSRAMを備えたESP32-S3。1ターンあたり最大24回のツール反復、1レスポンスあたり4つのツール呼び出しが可能。スキルには、チップ上で動くLuaスクリプトを含められる。メモリは問い合わせとの関連度で順位付けし、小さなバイト予算に収める。モデルはリモート（Anthropic、OpenAI、Gemini）を使う。

**主要なトレードオフ**: 最低限の消費電力とコスト（5〜10ドルのボード、約0.5W）の代わりに、計算能力とチャネルが限定される。

**選定の指針**: デスクに置いてUSB給電で常時稼働する物理的なAIデバイスが欲しい場合 — コンピューター上のソフトウェアエージェントではなく。

`C` · `MIT` · [memovai/mimiclaw](https://github.com/memovai/mimiclaw) · ![Stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat-square)

---

### 独自パラダイム

#### Hermes Agent

> **コンセプト**: 閉じた学習ループを中心に設計されたエージェント。複雑なタスクが再利用可能なスキルになり、使うほど改善される。

**アーキテクチャ**: `AIAgent`ループは、プロンプトの構築、モデルの呼び出し、ツールの実行を繰り返し、デフォルトでは反復回数に上限がない。複雑なタスクの後にagentskills.io形式でスキルを書き、以後の利用時に改訂する。過去のセッションはFTS5で検索でき、ユーザーモデリングはHonchoプラグインで利用できる。メッセージングプラットフォームのプラグインは21、モデルプロバイダーは30以上。ターミナルバックエンドはローカル、Docker、SSH、Modal、Daytona、Vercel Sandboxの6つを内蔵し、Singularityはプラグインとして提供される。

**主要なトレードオフ**: 学習と柔軟性の代わりに、封じ込めは弱い。コマンドはデフォルトでホスト上で実行され、プロジェクト自身のセキュリティポリシーも、境界と見なせるのは承認プロンプトではなくOSレベルの分離だけだとしている。

**選定の指針**: 使うほど良くなり、ノートPC、サーバー、スマートフォンで使い続けられるエージェントが欲しい場合。現在はデスクトップアプリとモバイルアプリがあり、自前モデルの学習用に軌跡も書き出せる。

`Python` · `MIT` · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · ![Stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square)

---

#### HermitClaw

> **コンセプト**: ツールではなく、自律的なデジタル生命体。自ら研究テーマを選び、レポートを書き、日々・週単位で信念を発展させる。

**アーキテクチャ**: 5秒間隔の連続ループ: コンテキスト → LLM → ツール → 保存 → 省察。SHA-512パーソナリティゲノム（キーボードエントロピーから生成）が3つの好奇心ドメイン（50候補）、2つの思考スタイル（16候補）、1つの気質（8候補）を決定論的に選択。Park et al. 2023のGenerative Agents論文に着想を得たメモリ: 近時性（指数減衰）＋重要度（LLMが1-10で評価）＋関連性（コサイン類似度）。階層的省察: depth-0（思考）→ depth-1（パターン）→ depth-2+（信念）。

**主要なトレードオフ**: 哲学的な新規性の代わりに、実用性を犠牲にする。エンジニアリングというよりアートに近い。

**選定の指針**: 生産性ツールを構築するのではなく、自律的なAI生命体がどのようなものかを探求したい場合。「調べものをするたまごっち」。

`Python` · `No LICENSE file` · [brendanhogan/hermitclaw](https://github.com/brendanhogan/hermitclaw) · ![Stars](https://img.shields.io/github/stars/brendanhogan/hermitclaw?style=flat-square)

---

#### SupaClaw

> **コンセプト**: デーモンゼロ。PostgreSQL「が」アプリケーション — メッセージブローカー、状態ストア、スケジューラー、監査ログのすべてを兼ねる。コンピュートにはEdge Functionsを使用。

**アーキテクチャ**: Supabase Edge Functions（Deno）によるステートレスコンピュート。pg_cronによる耐久性のあるスケジューリング（カスタムスケジューラーではなくSQLが保証する）。Row Level Securityがエージェントへの資格情報漏洩を防止。Vercel AI SDKによるマルチプロバイダー対応。データベースバックアップ＝完全なシステムスナップショット。すべての実行状態がSQLで問い合わせ可能。

**主要なトレードオフ**: インフラ管理ゼロの代わりに、Supabaseへのロックインとコンピュートの制約（Edge Function制限）を受け入れる。

**選定の指針**: すでにSupabaseを利用していて、サーバー管理ゼロのエージェントが欲しい場合。`SELECT * FROM jobs WHERE status = 'failed'`がデバッグツールになる。

`TypeScript` · `MIT` · [vincenzodomina/supaclaw](https://github.com/vincenzodomina/supaclaw) · ![Stars](https://img.shields.io/github/stars/vincenzodomina/supaclaw?style=flat-square)

---

#### TinyClaw (TinyAGI)

> **コンセプト**: チャネルごとのプロセス分離。各メッセージングチャネル（Discord、Telegram、WhatsApp）がフォークされた子プロセスとして実行される。SQLite WALがメッセージブローカー — Redis不要、RabbitMQ不要。

**アーキテクチャ**: デュアルランタイム: TypeScript（キュー管理）、Node.js `fork()`（チャネルプロセス）。エージェント間はWALモードの共有SQLiteキューでアトミックなトランザクションを介して通信。チェーン実行（Agent Aの出力 → Agent Bの入力）とファンアウト並列処理。デッドレターキュー（5回リトライ）。

**主要なトレードオフ**: 強力なチャネル分離の代わりに、オーバーヘッド（チャネルごとにフォークプロセスを生成）が発生する。

**選定の指針**: SQLiteベースの耐久的キューイングを備えた「一人会社」向けマルチエージェントチームオーケストレーターが欲しい場合。

`TypeScript` · `MIT` · [TinyAGI/tinyagi](https://github.com/TinyAGI/tinyagi) · ![Stars](https://img.shields.io/github/stars/TinyAGI/tinyagi?style=flat-square)

---

### Python エコシステム

#### AstrBot

> **コンセプト**: 18のプラットフォームアダプターと大規模なプラグインマーケットを持つ、IM向けチャットボットプラットフォーム。Clawエコシステムより前に始まった（2022年12月にQQChannelChatGPTとして開始）。

**アーキテクチャ**: イベントバスがメッセージパイプラインにつながる。プロジェクトは3,000以上のプラグインがあるとしている。エージェントはシェルとPythonコードを、ローカルまたはサードパーティのサンドボックスで実行できる。ローカルではSeatbeltなどのOS分離の適用を試みるが、プラグインやMCPサーバーは対象外。デスクトップ版とランチャーは別リポジトリにある。

**主要なトレードオフ**: 幅広いプラットフォーム対応と豊富なプラグインの代わりに、ライセンスはAGPL-3.0となる。改変版をネットワーク経由で提供する場合は、ソースの公開が必要。

**選定の指針**: 幅広いIM対応、特に中国系プラットフォーム（QQ、WeChat、WeCom、Feishu、DingTalk）が必要な場合。WhatsAppはまだ「Coming Soon」とされている。

`Python` · `AGPL-3.0` · [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · ![Stars](https://img.shields.io/github/stars/AstrBotDevs/AstrBot?style=flat-square)

---

#### TrinityClaw

> **コンセプト**: 動的スキル生成機能を備えた「神経系」アーキテクチャ — エージェントが自身で新しいツールを作成し、AST解析でバリデーションする。

**アーキテクチャ**: 中央の`app.py`（約6,900行）が、読み取り専用の37のコアスキルと、エージェントが自らスキルを追加するフォルダを統括する。追加されたスキルは、ASTパースとモジュール禁止リストで検査される。CDP経由でログイン済みのChromeに接続するため、APIキーなしでユーザーのアカウントを操作できる。Google Calendar、Gmail、Drive、Mapsと連携し、MCPサーバーにも接続でき、15分ごとのハートビートで自分から連絡することもある。モデルはLiteLLMでルーティングする。メモリはChromaDBとJSONLログを使う。

**主要なトレードオフ**: 最大限のケイパビリティ（エージェントが自身のツールを作成＋ブラウザセッションを利用）の代わりに、セキュリティ上の攻撃面が大きい。READMEには「ローカル環境限定」との警告がある。

**選定の指針**: Googleサービスと深く統合し、既存のブラウザセッションを自動化できるローカル専用エージェントが欲しい場合。

`Python` · `MIT` · [TrinityClaw/trinity-claw](https://github.com/TrinityClaw/trinity-claw) · ![Stars](https://img.shields.io/github/stars/TrinityClaw/trinity-claw?style=flat-square)

---

#### QwenPaw

> **コンセプト**: AlibabaのAgentScopeチームによる個人アシスタントで、旧称はCoPaw。ローカルでもクラウドでも動き、自身のエージェントタスク向けに訓練した小型モデルを提供する。

**アーキテクチャ**: AgentScope 2.x上のPythonプロジェクト。メモリはReMeが担い、逐語的な履歴と、相互にリンクされたMarkdownのナレッジベースを併せ持つ。チャネルはプラグインで、リポジトリには18個ある（DingTalk、Feishu、WeChat、QQ、Telegram、iMessage、Matrix、SIPなど）。シェルコマンドはプラットフォームごとのサンドボックスで実行される。macOSはSeatbelt、LinuxはBubblewrapまたはLandlock、WindowsはAppContainerである。その上にTool Guard、File Guard、Skill Scanner、Access Policyが重なる。

**主要なトレードオフ**: 幅広い機能の代わりに規模が大きい。Pythonファイルだけで3,300を超え、Webコンソールもある。読み解くコードベースというより、設定して使うプラットフォームである。

**選定の指針**: 中国系と欧米系のチャネルを1つのアシスタントにまとめつつ寛容なライセンスが必要な場合（AstrBotはAGPL）、または小型のローカルモデルで完全にオフライン運用したい場合。

`Python` · `Apache-2.0` · [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) · ![Stars](https://img.shields.io/github/stars/agentscope-ai/QwenPaw?style=flat-square)

---

#### Octop

> **コンセプト**: 家庭や小規模チーム向けの、Tencent Cloudによるセルフホスト型アシスタント。1台のサーバーを複数ユーザーで使い、それぞれが専門エージェント（「expert」）を持つ。

**アーキテクチャ**: 単一のFastAPIプロセスがダッシュボード、CLI、チャットチャネル、cronを提供し、外部ブローカーなしで1つのインプロセスのメッセージプロセッサーに集約する。状態は起動時にSQLite（WAL）またはPostgreSQLから復元される。エージェントループ、チャットゲートウェイ、メモリ、ブラウザは別パッケージ（`octop-harness`、`octop-gateway`、`octop-memory`、`octop-browser`）である。チャネルカタログには12種が定義されている。エージェントのファイルはローカルディスク、Docker、PostgreSQL、オブジェクトストレージに置ける。

**主要なトレードオフ**: マルチユーザー分離とシンプルな運用を得る代わりに、構造が間接的になる。エージェントループはこのリポジトリにないため、監査するには`octop-harness`も読む必要がある。Dockerサンドボックスは明示的に有効化する。

**選定の指針**: 複数人が、エージェント、資格情報、ワークスペースを分けたまま1つのデプロイを共有したい場合。

`Python` · `MIT` · [TencentCloud/Octop](https://github.com/TencentCloud/Octop) · ![Stars](https://img.shields.io/github/stars/TencentCloud/Octop?style=flat-square)

---

#### CowAgent

> **コンセプト**: 2022年のWeChatチャットボット（chatgpt-on-wechat）から本格的な個人エージェントに成長したプロジェクト。アイドル状態の会話を自らレビューし、メモリとスキルを改善する。

**アーキテクチャ**: Python製で、チャネル、エージェントコア、モデルが分離されている。1回の実行はデフォルトで100ステップまでに制限される。バックグラウンドスレッドが、新しい内容が十分に溜まったアイドルセッションを探し、ツールを制限した隔離レビューエージェントを起動する。レビューエージェントは編集前にメモリとスキルのスナップショットを取るため元に戻すことができ、ほとんどのレビューは何も変更しないよう設計されている。メモリは3層（コンテキスト、日次、コア）で、キーワード検索とベクトル検索を併用する。

**主要なトレードオフ**: 成熟したチャネル層と慎重な自己改善を得る代わりに、デフォルトの境界は緩い。プロジェクト自身のSECURITY.mdが、権限モードはOSサンドボックスではなく引数レベルのチェックだと明記している。Seatbelt/bubblewrapサンドボックスは明示的に有効化する必要があり、対象はシェルコマンドのみである。

**選定の指針**: WeChat、Feishu、DingTalk、WeComを日常的に使い、使うほど改善しつつ変更を元に戻せるMITライセンスのエージェントが欲しい場合。

`Python` · `MIT` · [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) · ![Stars](https://img.shields.io/github/stars/zhayujie/CowAgent?style=flat-square)

---

#### Agent Zero

> **コンセプト**: エージェントにLinuxコンピューターを丸ごと1台与える。ターミナル、ブラウザ、デスクトップがDockerコンテナ内で動き、ユーザーはそれを見守り、途中で操作を引き継げる。

**アーキテクチャ**: Python製。`Agent.monologue()`は、モデルが`response`ツールを呼ぶまでループする。ほぼすべてのステップで拡張フック（`message_loop_start`、`tool_execute_before`、`response_stream_chunk`など）が呼ばれるため、動作の大半はコアではなく`extensions/`、`plugins/`、`prompts/`にある。`call_subordinate`は独自のプロファイルを持つ子エージェントを起動する。モデルはLiteLLM経由で利用する。

**主要なトレードオフ**: 開放性を得る代わりにガードレールは少ない。主な境界はコンテナであり、オプションのA0 CLIコネクターは意図的にその境界を越えてホストまでアクセスを広げる。

**選定の指針**: プロンプトやループの挙動を深くカスタマイズしたい場合、またはLibreOfficeやBlenderのような実際のデスクトップソフトを操作するエージェントが必要な場合。

`Python` · `MIT` · [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero) · ![Stars](https://img.shields.io/github/stars/agent0ai/agent-zero?style=flat-square)

---

### デスクトップ

#### goose

> **コンセプト**: Blockで生まれ、現在はAgentic AI Foundation（Linux Foundation）が管理する汎用エージェント。リポジトリには、gooseを構成するRustコンポーネント群oi-kitも含まれる。

**アーキテクチャ**: ループは、保存された会話の上で動く、順序付きで再入可能なステートマシンである。LLM呼び出し、ツール呼び出し、承認、圧縮、サブエージェントがそれぞれ1つのオペレーションなので、保存した状態からセッションを再開できる。ツールはMCPで接続する。デスクトップアプリはACPでバックエンドと通信し、他のクライアントも同じ方法で接続できる。対応するローカルモデルは、別の推論サーバーなしでプロセス内で動く。

**主要なトレードオフ**: 組み込みやすさとベンダー中立のガバナンスを得る代わりに、チャットへの対応は狭い。ソースにあるメッセージングゲートウェイはTelegramのみである。デフォルトモードはツール呼び出しを自動承認し（`GooseMode::Auto`）、`approve`と`smart_approve`は明示的に選ぶ必要がある。

**選定の指針**: 財団が管理するデスクトップまたはCLIエージェントが欲しい場合、または自社製品に組み込むエージェントバックエンドが必要な場合。

`Rust` · `Apache-2.0` · [aaif-goose/goose](https://github.com/aaif-goose/goose) · ![Stars](https://img.shields.io/github/stars/aaif-goose/goose?style=flat-square)

---

#### LobsterAI

> **コンセプト**: NetEase Youdaoのデスクトップエージェント。作業はコンピューターが行い、iOS、Android、HarmonyOSのネイティブアプリから監督する。

**アーキテクチャ**: 同梱のDeepSeek Harness（DSH）ランタイム上に、ElectronとReactで構築されている。DSHは以前のOpenClawエンジンを置き換えたもので、初回起動時に旧OpenClawのデータを移行する。DSHを拡張する自社製バンドルは2つあり、1つはホストツールと承認ガード、もう1つはチャットチャネルドライバーである。タスクはSQLiteスケジューラー上で、3つの権限プリセット（`read-only`、`workspace-write`、`danger-full-access`）のいずれかで実行される。Word、Excel、PowerPointのファイルをエージェントと並んでライブ編集できる。

**主要なトレードオフ**: 完成度の高いデバイス横断体験を得る代わりに、外部のエージェントランタイムに依存する。デスクトップアプリの対象はmacOSとWindowsで、Linuxビルドは案内されていない。

**選定の指針**: 仕事の中心がOffice文書とローカルファイルで、スマートフォンからタスクの指示と承認をしたい場合。

`TypeScript` · `MIT` · [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) · ![Stars](https://img.shields.io/github/stars/netease-youdao/LobsterAI?style=flat-square)

---

#### MagenticLite (Magentic-UI)

> **コンセプト**: Microsoft AI Frontiersによる小型モデル向けエージェント。1つのモデルが計画し、別のブラウザ操作専用モデルがクリックする。

**アーキテクチャ**: Python製。オーケストレーター（MagenticBrain）がファイルとシェルコマンドを扱い、ブラウザ作業はFaraに渡す。どちらの役割もOpenAI互換エンドポイントであれば何でも使える。コードとブラウザセッションは、軽量なQEMU仮想マシンであるQuicksand内で動く。デフォルトの承認ポリシーは、信頼できないと判断したツール呼び出しの前にユーザーへ確認する。

**主要なトレードオフ**: 少ない計算資源とVM分離を得る代わりに、能力は限られる。プロジェクト自身の制限事項のページは、要約の弱さ、長い会話での品質低下、画像入力の非対応を挙げている。Web UIのみでチャットチャネルを持たない研究プロトタイプである。

**選定の指針**: 自分でホストするモデルでブラウザとファイルの作業を自動化し、リスクのある手順は人間が承認したい場合。

`Python` · `MIT` · [microsoft/magentic-ui](https://github.com/microsoft/magentic-ui) · ![Stars](https://img.shields.io/github/stars/microsoft/magentic-ui?style=flat-square)

---

#### nod

> **コンセプト**: 実際のWebサイトで用事を片付ける、n8nの個人エージェント。エージェントに何を許すかは、プロンプトではなくサーバーが決める。

**アーキテクチャ**: 1つのNodeプロセスに、LinuxワークスペースとChromium用のDockerコンテナ、状態保存用のPostgreSQLを組み合わせ、Piエージェントランタイム上に構築している。用事ごとに独立したセッションが保存される。操作を許可するには、チェッカーモデルがそれを認めるユーザー自身の言葉を引用しなければならず、サーバーはその引用が実在することを確認する。Vaultがパスワードやカード番号をページに直接入力するため、モデルがそれらを見ることはない。

**主要なトレードオフ**: 強力な認可を得る代わりに、構成は重く成熟度は低い。コンテナとPostgreSQLが必要で、v0.1.0の研究プレビューである。アプリ接続はデフォルトでn8nがホストするサービスを経由し、利用データの共有もデフォルトで有効になっている。

**選定の指針**: ログイン、フォーム入力、支払いを代行するエージェントが欲しく、チャネル数よりも承認の記録を重視する場合。

`TypeScript` · `Apache-2.0` · [n8n-io/nod](https://github.com/n8n-io/nod) · ![Stars](https://img.shields.io/github/stars/n8n-io/nod?style=flat-square)

---

#### OpenHuman

> **コンセプト**: デスクトップアプリであり、組み込み可能なライブラリでもあるRust製ハーネス。1プロセスで多数のエージェントを動かすために作られている。

**アーキテクチャ**: クレートは厳密に階層化されている: `openhuman-core` → `embed` → `tinyhumans` → `rpc` → アプリ、CLI、TUI。機能は内部バス上のモジュールで、必要に応じて読み込まれる。1つの`Runtime`が任意の数のエージェントをホストし、それぞれが独自のモデル、ツール、サンドボックスモードを持つ。大きなツール結果は圧縮されるか、検索可能なハンドルに置き換えられる。コマンドはLandlock/bubblewrapのジェイルまたはDockerで実行できる。

**主要なトレードオフ**: 高い集積度を得る代わりに、デフォルトは慎重とは言えない。プロジェクトは$10のVPSで500以上のエージェントが動くと主張している（自社ベンチマーク）。承認ゲートの大部分を含む自律性ポリシーはデフォルトで無効であり、これはエージェントがすでにコンテナ内で動いているとドキュメントが想定しているためである。GPL-3.0のため、クローズドソース製品への組み込みにも制約がある。

**選定の指針**: 顧客ごとに1つのエージェントを置く製品を作る場合、または高速なデスクトップエージェントが欲しく、承認ポリシーを自分で有効化できる場合。

`Rust` · `GPL-3.0` · [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) · ![Stars](https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat-square)

---

#### Osaurus

> **コンセプト**: Apple Silicon Mac向けのネイティブSwift製エージェント。メモリ、ツール、アイデンティティはMacに残り、モデルは交換できる。

**アーキテクチャ**: ローカル推論はMLXで動き、クラウドプロバイダーは任意である。Orchestratorはリクエストを振り分けるだけで、ファイル、ブラウザ、サンドボックスのツールを自らは持たない。カスタムエージェントは、明示的な`todo`、`clarify`、`complete`ツールを使ってループを回す。コードはAppleのContainerizationフレームワークによるLinux VM内で、エージェントごとに別のコンテナで動く。クラウドへ送信する前に、オンデバイスのフィルターが名前やキーなどの機密情報をプレースホルダーに置き換え、漏れがあればリクエストを遮断する。

**主要なトレードオフ**: macOSとの深い統合を得る代わりに、移植性はない。Apple SiliconとmacOS 15.5以降が必要で、サンドボックスにはmacOS 26以降が必要である。

**選定の指針**: Macを使い、ローカルモデルでオフライン作業をしたく、カレンダー、メール、メモをネイティブツールとして使いたい場合。

`Swift` · `MIT` · [osaurus-ai/osaurus](https://github.com/osaurus-ai/osaurus) · ![Stars](https://img.shields.io/github/stars/osaurus-ai/osaurus?style=flat-square)

---

### モバイル

#### ClawDroid

> **コンセプト**: Goバックエンドを内蔵したネイティブAndroid APKで、PicoClawからフォークされた。エージェント全体がデバイス上で動作し、サーバーは不要。

**アーキテクチャ**: Kotlin/Jetpack Composeフロントエンド＋GoバックエンドがAPK内にネイティブライブラリとしてコンパイル。ローカルWebSocket `ws://127.0.0.1:18793`。カテゴリ別に整理された40以上のツール（アラーム、カレンダー、連絡先、コミュニケーション、メディア、ナビゲーション、デバイス制御、設定、Web）。デバイス自動化用のAccessibilityサービス。

**主要なトレードオフ**: 真のオンデバイス実行の代わりに、計算能力が制限される。端末のCPUがエージェントループを実行する。

**選定の指針**: サーバー不要で動作するネイティブAndroidアプリとしてのAIアシスタントが欲しく、デフォルトのデジタルアシスタントとして設定したい場合。

`Go/Kotlin` · `MIT` · [KarakuriAgent/clawdroid](https://github.com/KarakuriAgent/clawdroid) · ![Stars](https://img.shields.io/github/stars/KarakuriAgent/clawdroid?style=flat-square)

---

#### DroidClaw

> **コンセプト**: 古いスマホをAIエージェントに転用。目標を与えると、ADBアクセシビリティツリーで画面を読み取り、思考し、タップする。

**アーキテクチャ**: 知覚-推論-行動ループ。ADBアクセシビリティツリーを解析（WebView/Flutter/ゲームではスクリーンショットビジョンにフォールバック）。3つの実行モード: Interactive（ステップごとにLLM推論）、Workflows（JSONテンプレート、AI駆動）、Flows（YAML、決定論的、LLM不要）。スタックループ検出＋ドリフト検出で耐障害性を確保。

**主要なトレードオフ**: API統合なしであらゆるアプリで動作する代わりに、速度と信頼性を犠牲にする。画面読み取りは本質的に脆い。

**選定の指針**: APIのないAndroidアプリ（メッセージング、ソーシャルメディア、レガシーアプリ）を、30ドルの旧スマホで自動化したい場合。

`TypeScript` · `No LICENSE file` · [unitedbyai/droidclaw](https://github.com/unitedbyai/droidclaw) · ![Stars](https://img.shields.io/github/stars/unitedbyai/droidclaw?style=flat-square)

---

### その他の言語

#### Autobot

> **コンセプト**: Ruby風の構文とコンパイル言語の速度を併せ持つCrystalで書かれている。READMEによればバイナリ3MB、RAM約5MB、起動20ms未満。コマンドはカーネルが強制するサンドボックスで実行される。

**アーキテクチャ**: コマンドはDockerまたはbubblewrapのマウント名前空間内で実行されるため、ワークスペース外のファイルはエージェントにとって存在しない。cronジョブは`channel: "system"`でイベントバスに`InboundMessage`を発行し、完全なエージェントターンをトリガーする。セッションはJSONLで、50メッセージの範囲を超えるとメモリを統合する。チャネルはTelegram、Slack、WhatsApp、Zulip。

**主要なトレードオフ**: リソース使用量が少ない代わりに、Crystalのコミュニティが小さく、コントリビューターを見つけにくい。v0.9.1のバイナリはmacOSで約3MBだが、Linuxでは9-10MBある。

**選定の指針**: 単一マシン上で数十の分離されたボットインスタンスを実行したく、Ruby風の構文とC並みのパフォーマンスを評価する場合。

`Crystal` · `MIT` · [crystal-autobot/autobot](https://github.com/crystal-autobot/autobot) · ![Stars](https://img.shields.io/github/stars/crystal-autobot/autobot?style=flat-square)

---

#### FastClaw

> **コンセプト**: 1つのGoバイナリに収まった「エージェントファクトリー」。多数のユーザー向けに多数のエージェントをホストし、それぞれが独自の人格、メモリ、スキル、チャネルを持つ。

**アーキテクチャ**: `internal/agent/loop.go`のエージェントループは約4,500行に成長した。スキルフォルダ以外はすべてデータベースに保存される。デフォルトはSQLiteで、複数レプリカではPostgresとRedisを使う。Telegram、Slack、WhatsApp、WeChat、Feishuなど9つのチャットサービスにボットを接続できる。コードはDocker、E2B、BoxLiteのサンドボックスで実行できる。複数のツール呼び出しを伴うタスクからスキルを抽出し、プラグインはJSON-RPCサブプロセスとして動く。OpenAI互換APIを公開しており、バックエンドとしても使える。

**主要なトレードオフ**: マルチユーザーのホスティングが容易な代わりに、ライセンスの自由度は低い。FastClawは独自のCommunity Licenseを採用しており、Apache-2.0に、他組織向けのホスティングやブランド表示の削除には商用ライセンスを求める条件を加えたものである。セルフホスト環境では、サンドボックスを強制しない限りコマンドはホスト上で実行される。

**選定の指針**: 1つのバイナリで自社のチームや製品のユーザーにエージェントを提供したく、ライセンス条件が用途に合う場合。

`Go` · `FastClaw Community License` · [fastclaw-ai/fastclaw](https://github.com/fastclaw-ai/fastclaw) · ![Stars](https://img.shields.io/github/stars/fastclaw-ai/fastclaw?style=flat-square)

---

### ランタイムとホスティング

#### OpenShell

> **コンセプト**: エージェントではなく、その下に置く層である。NVIDIAで始まり、現在はCNCFプロジェクト。NemoClawの土台となるサンドボックスでもある。

**アーキテクチャ**: Rust製。ゲートウェイがポリシーとサンドボックスのライフサイクルを管理する。各エージェントはLandlockとseccompの下で動き、外部への唯一の経路は信頼されたsupervisorへの接続である。supervisorはすべてのリクエストをポリシーと照合し、承認済みエンドポイント宛てにのみ本物の資格情報を付与する。エージェントに見えるのはプレースホルダーだけである。ポリシー変更の承認前には、Z3ベースの証明器がアクセス範囲の拡大を検査し、拡大する場合は自動承認を止める。Docker、Podman、Kubernetes、MicroVMで動作する。

**主要なトレードオフ**: どのエージェントにも適用できる強制力を得る代わりに、運用すべきコントロールプレーンが1つ増える。独自のエージェントループ、メモリ、チャネルは持たず、Windows対応は実験的である。

**選定の指針**: すでに使っているエージェントがあり、アクセスできるファイル、ホスト、資格情報を監査可能な形で制御したい場合。

`Rust` · `Apache-2.0` · [ai-openshell/openshell](https://github.com/ai-openshell/openshell) · ![Stars](https://img.shields.io/github/stars/ai-openshell/openshell?style=flat-square)

---

#### moltworker

> **コンセプト**: 自分のマシンなしでOpenClawを動かすための、Cloudflareによる概念実証。ゲートウェイは、Workerの背後にあるCloudflare Sandboxコンテナで動く。

**アーキテクチャ**: Workerがトラフィックを1つのコンテナ（½ vCPU、4 GiB）に中継する。状態はスナップショットとしてR2に保存され、起動時に復元される。毎分発火するcronトリガーがOpenClawのジョブ一覧を読み、予定されたジョブに合わせてコンテナを起こす。管理UIはCloudflare Accessが保護し、ブラウザはBrowser Renderingが提供する。

**主要なトレードオフ**: サーバーなしでホストできる代わりに、サポートと鮮度を犠牲にする。READMEは実験的かつ公式サポート対象外としており、最後のプッシュは2026年5月で、OpenClawは2026.3.23-2に固定されている。READMEの試算では、コンテナを24時間365日動かすと月額約$34.50である。

**選定の指針**: Cloudflare上で常時稼働するOpenClawを試したい場合、またはWorkersとContainersにエージェントをホストする参考実装が必要な場合。

`TypeScript` · `Apache-2.0` · [cloudflare/moltworker](https://github.com/cloudflare/moltworker) · ![Stars](https://img.shields.io/github/stars/cloudflare/moltworker?style=flat-square)

---

## 横断比較

### セキュリティモデル

| アプローチ | フレームワーク | 仕組み |
|---|---|---|
| **WASM サンドボックス** | IronClaw, OpenFang | ツールがサンドボックス化されたWASM内で実行 — 資格情報はホスト/ゲスト境界で注入 |
| **カーネルサンドボックス (Landlock+seccomp)** | NemoClaw (OpenClaw、Hermesなど), OpenShell (任意のエージェント) | NVIDIA OpenShellによるLandlock LSM + seccomp + ネットワーク名前空間。バイナリ単位のネットワークポリシー |
| **コンテナ分離** | NanoClaw, Moltis, Agent Zero, nod, moltworker | NanoClaw（Docker）とMoltis（Docker、Podman、Apple Container）はセッションごとのコンテナを使用。NanoClawの資格情報ゲートウェイはキーをコンテナ外に保持。Agent Zero、nod、moltworkerはセッションごとではなく、共有ワークスペース1つを分離 |
| **多層防御（デフォルト有効）** | ZeptoClaw, NullClaw | ZeptoClaw: 6種のサンドボックスオプション＋9セキュリティレイヤー。NullClaw: 階層型自動検出（Landlock → Firejail → Bubblewrap → Docker） |
| **カーネルレベル強制** | Autobot | bubblewrapによるマウント名前空間（アプリケーションレベルではなくOSレベル） |
| **コマンド承認** | OpenClaw, Hermes, ZeroClaw, OpenCrabs, goose, LobsterAI | 許可リストとユーザー承認ゲート。ZeroClawは中リスクの操作で確認を求め、高リスクの操作はブロック。HermesはSSRF保護＋OSVマルウェアスキャンも搭載。gooseとOpenCrabsはデフォルトで自動承認 |
| **プロセス分離** | TinyClaw | 各メッセージングチャネルがフォークされた子プロセスとして実行 |
| **ハードウェア分離** | MimiClaw | 専用マイコン上のFreeRTOS — 共有OSなし |
| **プラットフォームサンドボックス (Seatbelt / bubblewrap / Landlock)** | MicroClaw, ZeroClaw, QwenPaw, OpenHuman, AstrBot, nanobot, PicoClaw, CowAgent, JiuwenSwarm | シェルコマンドをOSレベルで制限。MicroClawではデフォルトで有効。ZeroClawとAstrBotはホストが提供する方式を使い、なければ分離されないこともある。nanobot、PicoClaw、CowAgentは明示的な有効化が必要で、JiuwenSwarmは確認した設定テンプレートでは無効 |
| **仮想マシン** | MagenticLite, Osaurus | コードを別のLinux VMで実行: QEMU（Quicksand）またはApple Containerization |
| **サーバー側の認可** | Cloudflare OS, nod | すべての外部操作がモデルの外にあるポリシー層を通る。Cloudflare OSは結果をシミュレートして承認をキューに溜め、nodは操作をユーザー自身の言葉と照合する |

### チャネル対応状況

| チャネル数 | フレームワーク |
|---|---|
| **40+** | OpenFang (アーカイブ済み) |
| **25+** | OpenClaw, ZeroClaw (READMEによれば30以上) |
| **14-29** | Hermes Agent (21), PicoClaw (19), NanoClaw (19), NullClaw (19), AstrBot (18), nanobot (18), QwenPaw (18), OpenHuman (14) |
| **5-13** | Octop (12), ZeptoClaw (10), FastClaw (9), DeerFlow (9), JiuwenSwarm (9), LobsterAI (8), Moltis (8), Osaurus (7), ClawDroid (6), OpenCrabs (5), MicroClaw (5), CowAgent |
| **1-4** | Autobot (4), SupaClaw (4), TinyClaw (3), MimiClaw (Telegram, Feishu, WebSocket), IronClaw (Telegram, Slack), nod (Telegram, WhatsApp), BabyClaw, TrinityClaw, goose (Telegram) |

### LLM プロバイダー戦略

| 戦略 | フレームワーク | 方式 |
|---|---|---|
| **プロバイダー非依存 (30+)** | Hermes Agent | 30以上のプロバイダープラグイン、ライブ`/model`スワップ、再起動不要 |
| **ネイティブマルチプロバイダー** | ZeroClaw (約20), NullClaw (50+), PicoClaw (30+) | 設定駆動の直接プロバイダー統合 |
| **ネイティブ＋互換混合** | ZeptoClaw (18), OpenFang (27), AstrBot (10+), MicroClaw | コアプロバイダーはネイティブ、残りはOpenAI互換API経由 |
| **フォールバック付きマルチプロバイダー** | OpenCrabs | 設定で定義するフォールバックチェーン。設定済みのプロバイダーならどれでも含められる |
| **Claude主体＋互換** | NanoClaw | デフォルトはClaude Agent SDK。Codex、Cursor、OpenCodeをランタイムとして選択でき、OllamaはAnthropic互換エンドポイント経由で利用可能 |
| **LiteLLM 抽象化** | TrinityClaw, Agent Zero | Python LiteLLMによるマルチプロバイダールーティング |
| **Vercel AI SDK** | SupaClaw | Vercel経由のTypeScriptマルチプロバイダー |
| **組み込みのローカルモデル** | Osaurus (MLX), goose (プロセス内), QwenPaw (独自のQwenPaw-Flashモデル) | 推論はアプリ内またはそのすぐ隣で実行され、クラウドプロバイダーは任意 |
| **OpenAI互換エンドポイント** | MagenticLite | 計画用モデルとブラウザ用モデルに別々のエンドポイントを指定 |

### メモリと学習

| アプローチ | フレームワーク | 説明 |
|---|---|---|
| **閉じた学習ループ** | Hermes Agent | スキル自動生成 → スキル自己改善 → ユーザーモデリング |
| **自己書き換え** | OpenCrabs | エージェントが自身のソースを編集、リビルド、ホットリスタート |
| **動的スキル生成** | TrinityClaw | エージェントが新しいツールを作成、ASTでバリデーション |
| **パーソナリティ進化** | BabyClaw, HermitClaw | cronがアイデンティティを書き換え、階層的省察 |
| **Dream/統合** | nanobot | 要約済みの会話を定期的に見直し、長期記憶を更新。OpenClawは同様の機能を2026年12月に削除 |
| **ベクトル＋FTSハイブリッド** | NullClaw, Moltis, OpenCrabs | SQLite FTS5＋ベクトルエンベディング |
| **根拠に基づくスキル更新** | CowAgent, JiuwenSwarm, nod, PicoClaw (要有効化) | 実タスクの結果をもとにスキルや保存済みの手順を改訂。CowAgentは先にスナップショットを取るため元に戻せる |
| **Markdownナレッジベース** | QwenPaw, CowAgent | 会話を、相互リンクされ人が編集できるMarkdownに整理 |
| **静的スキル** | その他すべて | 人間が作成、エージェントが実行 |

### デプロイ先

| ターゲット | フレームワーク |
|---|---|
| **ベアメタル ($5-10)** | MimiClaw (ESP32-S3 ~$5), PicoClaw ($10), NullClaw |
| **$10ハードウェア** | PicoClaw (LicheeRV-Nano) |
| **Androidデバイス** | ClawDroid, DroidClaw, PicoClaw (Termux) |
| **$5 VPS** | Hermes (Modalハイバネーション), NullClaw, Autobot |
| **Docker** | ほぼ全て (OpenClaw, NanoClaw, Moltis, ZeptoClaw...) |
| **サーバーレス / クラウドワークスペース** | Hermes (Modalサーバーレス, Daytonaワークスペース), SupaClaw (Supabase Edge) |
| **エンタープライズサンドボックス** | NemoClaw (複数のエージェントをNVIDIA OpenShellにデプロイ), OpenShell (任意のエージェントをラップ) |
| **HPCクラスター** | Hermes (Singularityプラグイン) |
| **デスクトップネイティブ** | OpenClaw (macOS, Windows, Linux, iOS, Android), Hermes (デスクトップとモバイル), Moltis (デスクトップとモバイル), OpenCrabs, OpenHuman (Tauri), goose, LobsterAI, nod, Osaurus (macOS専用) |
| **サーバーレス (Supabase)** | SupaClaw (Edge Functions + pg_cron, 管理用ダッシュボード) |
| **Cloudflare Workers** | moltworker (SandboxコンテナでOpenClawを実行), Cloudflare OS |
| **Kubernetes** | DeerFlow (サンドボックスPod), OpenShell (Helm), NemoClaw, Octop (Helm), FastClaw (Helm) |
| **スマートフォンから遠隔操作** | LobsterAI (iOS, Android, HarmonyOS), CowAgent (同じプラットフォーム、公開ベータ) |

---

## 人気順

GitHubスター順（各エントリ上部のバッジはリアルタイム、以下のテーブルはリファレンス用スナップショット）。

| # | プロジェクト | 言語 | カテゴリ | 最新リリース | スター数 (2026年12月) |
|---|---------|------|----------|----------------|-------------------|
| 1 | [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript | フルプラットフォーム | v2026.12.20 (2026-12) | ~397K |
| 2 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | 自己改善型 | v1.1.0 (2026-12) | ~276K |
| 3 | [DeerFlow](https://github.com/bytedance/deer-flow) | Python | スーパーエージェントハーネス | v2.2.0 (2026-11) | ~87K |
| 4 | [goose](https://github.com/aaif-goose/goose) | Rust | デスクトップ / 組み込み可能 | v1.64.0 (2026-12) | ~58K |
| 5 | [nanobot](https://github.com/HKUDS/nanobot) | Python | 軽量 | v0.5.1 (2026-12) | ~51K |
| 6 | [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Python | IMチャットボット | v4.30.5 (2026-12) | ~49K |
| 7 | [CowAgent](https://github.com/zhayujie/CowAgent) | Python | 自己改善型 | 2.3.1 (2026-12) | ~48K |
| 8 | [OpenHuman](https://github.com/tinyhumansai/openhuman) | Rust | 組み込み用ハーネス | v0.64.15 (2026-10) | ~43K |
| 9 | [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | マルチチャネルアシスタント | v2.3.1 (2026-12) | ~39K |
| 10 | [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Rust | Rust ネイティブ | v0.9.1 (2026-12) | ~34K |
| 11 | [NanoClaw](https://github.com/nanocoai/nanoclaw) | TypeScript | 軽量 | v2026.11.0 (2026-11) | ~31K |
| 12 | [PicoClaw](https://github.com/sipeed/picoclaw) | Go | 組み込み | v0.3.1 (2026-07) | ~30K |
| 13 | [NemoClaw](https://github.com/NVIDIA/NemoClaw) | Rust | セキュリティハーネス | v0.1.2 (2026-12) | ~23K |
| 14 | [OpenShell](https://github.com/ai-openshell/openshell) | Rust | エージェント用サンドボックス | v0.1.14 (2026-12) | ~23K |
| 15 | [Agent Zero](https://github.com/agent0ai/agent-zero) | Python | Linuxコンピューター提供 | v2.16 (2026-11) | ~20K |
| 16 | [OpenFang](https://github.com/RightNow-AI/openfang) (アーカイブ済み) | Rust | Agent OS | v0.6.9 (2026-05) | ~18K |
| 17 | [Octop](https://github.com/TencentCloud/Octop) | Python | マルチユーザー | v1.0.3b14 (2026-12) | ~14K |
| 18 | [IronClaw](https://github.com/nearai/ironclaw) | Rust | プライバシー最優先 | v1.4.1 (2026-09) | ~13K |
| 19 | [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) | TypeScript | ケイパビリティ型セキュリティ | — (2026-12) | ~12K |
| 20 | [MagenticLite (Magentic-UI)](https://github.com/microsoft/magentic-ui) | Python | 小型モデル | v0.2.1 (2026-05) | ~10K |
| 21 | [moltworker](https://github.com/cloudflare/moltworker) | TypeScript | OpenClawホスティング | — (2026-03) | ~9.9K |
| 22 | [Osaurus](https://github.com/osaurus-ai/osaurus) | Swift | macOSネイティブ | 1.0.25 (2026-12) | ~8.3K |
| 23 | [NullClaw](https://github.com/nullclaw/nullclaw) | Zig | 組み込み | v2026.5.29 (2026-05) | ~8.3K |
| 24 | [nod](https://github.com/n8n-io/nod) | TypeScript | 用事代行 | v0.11.3 (2026-12) | ~8.0K |
| 25 | [LobsterAI](https://github.com/netease-youdao/LobsterAI) | TypeScript | デスクトップ + モバイル | 2026.12.22 (2026-12) | ~6.9K |
| 26 | [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) | Python | 分散スウォーム | v0.2.10 (2026-12) | ~6.5K |
| 27 | [MimiClaw](https://github.com/memovai/mimiclaw) | C | ベアメタル | v0.1.1 (2026-03) | ~5.9K |
| 28 | [TinyAGI](https://github.com/TinyAGI/tinyagi) | TypeScript | マルチエージェント | v0.0.20 (2026-03) | ~3.6K |
| 29 | [Moltis](https://github.com/moltis-org/moltis) | Rust | 監査重視 | 20261023.01 (2026-10) | ~3.0K |
| 30 | [DroidClaw](https://github.com/unitedbyai/droidclaw) | TypeScript | モバイル | v0.5.3 (2026-02) | ~1.6K |
| 31 | [FastClaw](https://github.com/fastclaw-ai/fastclaw) | Go | ゼロ依存 | v1.7.8 (2026-12) | ~1.4K |
| 32 | [OpenCrabs](https://github.com/opencrabs/opencrabs) | Rust | 自己書き換え型 | v0.6.2 (2026-12) | ~1.1K |
| 33 | [MicroClaw](https://github.com/microclaw/microclaw) | Rust | 耐久型サーバー + SDK | v1.8.7 (2026-12) | ~761 |
| 34 | [ZeptoClaw](https://github.com/qhkm/zeptoclaw) | Rust | セキュリティ最優先 | v0.9.2 (2026-04) | ~657 |
| 35 | [HermitClaw](https://github.com/brendanhogan/hermitclaw) | Python | 自律型生命体 | — (2026-02) | ~328 |
| 36 | [SupaClaw](https://github.com/vincenzodomina/supaclaw) | TypeScript | サーバーレス | — (2026-03) | ~62 |
| 37 | [Autobot](https://github.com/crystal-autobot/autobot) | Crystal | 高効率 | v0.9.1 (2026-10) | ~47 |
| 38 | [ClawDroid](https://github.com/KarakuriAgent/clawdroid) | Go/Kotlin | Android | 0.4.1 (2026-03) | ~33 |
| 39 | [BabyClaw](https://github.com/yogesharc/babyclaw) | JavaScript | ミニマル | — (2026-02) | ~16 |
| 40 | [TrinityClaw](https://github.com/TrinityClaw/trinity-claw) | Python | 動的スキル | — (2026-11) | ~12 |

「—」は公開リリースがないことを示し、その場合の年月は最終コミットの時点である。

---

## 選定ガイド

### 「最も人気で、最も完成度の高いエージェントが欲しい」
→ **OpenClaw** — ネイティブアプリ、最大のコミュニティとプラグインエコシステム

### 「自ら学習し成長するエージェントが欲しい」
→ **Hermes Agent** — 閉じた学習ループ、30以上のプロバイダー、サーバーレスデプロイ

### 「セキュリティを最大限に重視したい」
→ **IronClaw**（WASMサンドボックス）または **ZeptoClaw**（9層のデフォルトセキュリティ）

### 「できるだけ小さなバイナリが欲しい」
→ **NullClaw**（4-6MB、Zig）または **Autobot**（macOSで3MB、Linuxで9-10MB、Crystal）

### 「安価なハードウェア ($5-10) で動かしたい」
→ **MimiClaw**（ESP32-S3、約$5）または **PicoClaw**（$10 Goバイナリ）

### 「すべてのコードを理解したい」
→ **BabyClaw**（628行の単一ファイル）または **NanoClaw**（ホストプロセス1つ、約4万行）

### 「24時間365日自律稼働するエージェントが欲しい」
→ **MicroClaw**（再起動をまたいで続く定期作業）または **HermitClaw**（自律型生命体）

### 「インフラ管理ゼロがいい」
→ **SupaClaw**（Supabaseネイティブ）または **BabyClaw**（単一ファイル）

### 「Androidスマホで動かしたい」
→ **ClawDroid**（ネイティブAPK）または **DroidClaw**（ADB自動化）

### 「中国系プラットフォームのサポートが必要」
→ **AstrBot**（QQ、WeChat、WeCom、DingTalk、Feishu）、**QwenPaw**（チャネルプラグイン18個、Apache-2.0）、または **nanobot**（18チャネル、MIT）

### 「大手企業や財団が支えるプロジェクトがいい」
→ **goose**（Linux Foundation）、**OpenShell**（CNCF）、**DeerFlow**（ByteDance）、**QwenPaw**（Alibaba）

### 「チャットボットではなくデスクトップアプリが欲しい」
→ **goose**（クロスプラットフォーム）、**LobsterAI**（Office作業とスマートフォン操作）、**Osaurus**（Mac、オフライン）

### 「すでにエージェントがあり、安全に動かす場所が必要」
→ **OpenShell**（サンドボックスと外向き通信ポリシー）、**NemoClaw**（同じサンドボックスをYAMLでデプロイ）、または **moltworker**（Cloudflare上のOpenClaw、実験的）

### 「複数人で共有したい」
→ **Octop**（家庭や小規模チーム）または **Cloudflare OS**（会社全体）

---

## コントリビューション

本ガイドは独自の見解を伴うアーキテクチャガイドであり、網羅的なリストではない。追加を提案する場合:

1. オープンソースであること
2. 既存エントリと明確に異なるアーキテクチャを持つこと
3. Issueにて、コンセプト（1文）、アーキテクチャ（エージェントループの仕組み）、主要なトレードオフを記載すること

アーキテクチャ分析のない「単なるリンク追加」のPRはクローズされる。

---

*最終更新: 2026年12月24日*
