---
title: "実機スマホ操作とAIニュースレーダーが急上昇"
summary: "AIエージェントで実機のiPhoneやAndroidのアプリを操作するLusorと、LLMで日次ニュースブリーフィングを作るHorizonがTrendingに入った。テキストから2Dゲームのアートやブラウザゲームを作るエージェントスキル、Agent Sprite Forgeも上位に並んだ。"
importance: 3
channel: "GitHub急成長リポ"
channelId: "github-trending"
date: 2026-12-28

features:
  - "lusor-ai/lusor"
  - "Thysrael/Horizon"
  - "0x0funky/agent-sprite-forge"
codex_review: "実機アプリ操作はエージェントを画面の外へ出す一歩で、業務自動化にも不正利用にも直結しうる点が面白い。とはいえ自己申告ベンチマークとTrendingの勢いが先行しており、現時点では基盤を塗り替えるというより、周辺ツールの実用化競争と見るのが妥当だ。"
codex_importance: 3
---

## 公式アップデート

### lusor-ai/lusor

AIエージェントから実機のiPhoneやAndroidのアプリを操作し、画面の読み取り、スクレイピング、クロールを行うためのCLI・SDK・MCP一式。TypeScript部門のTrendingに入った。シミュレーターは自分でビルドしたアプリのテストにしか使えないが、LusorはApp Storeから入れた実際のアプリを、ログイン済みの状態で操作できる点を売りにしている。

- **使い方**: ローカルCLIは `npx lusor-ai`、リモートMCPは `https://mcp.lusor.ai/mcp`。Kits と App Skills は `npx skills add lusor-ai/lusor` で入る。対応クライアントはClaude、ChatGPT、Cursor、Codex、Grok、Hermes、Pi。
- **ローカル実行 (アカウント不要)**: Androidは、Wi-Fi経由 (`adb connect` かワイヤレスデバッグ)、USB接続の `adb`、エミュレーターで使える。iPhoneには、Lusor版WebDriverAgentを動かすためのXcode入りのMacが必要。接続方法は、隔離されたトンネル (`--wda-url`)、USB接続の `iproxy`、iOSシミュレーターのいずれか。エージェントの実行には各自のモデルAPIキーを使う。デフォルトのモデルは `deepseek/deepseek-flash`。`devices` / `scrape` / `crawl` / `run` / `interact` / `browser` (AndroidのChromeをCDP経由でPlaywrightから操作) のコマンドがある。`--record` を付けたときだけ、`recording.mp4` と `steps.json` をローカルに保存する。
- **実行モデル**: 決まった手順は `phone.*` のスクリプトで確定的に動かし、画面が想定と変わったらAIエージェントに切り替える。参照には世代番号付きの `{ ref, seq }` を使う。スナップショットを取った後に画面が変わっていると `StaleRefError` でタップが止まる。基盤はPiコーディングエージェントのランタイム (`@earendil-works/pi-coding-agent`) で、`@lusor/sdk` は2.1.0。
- **Kits**: スクリプトと出力のJSON Schemaを組み合わせた実行可能なジョブ。`mobile-qa-checkout`、`amazon-price-compare`、`airbnb-stay-finder`、`tiktok-video-research`、`social-trend-to-mobile-action`、`authenticated-purchase` がある。各Kitには一時停止のゲートが宣言されている。たとえば購入系のKitは、注文の前に人間の承認を待つ (`awaiting_human`)。
- **iPhoneのペアリング**: iOS 27では、TestFlightのベータアプリを使い、パソコンなしにWi-Fiでペアリングできる (Lusorアカウントが必要)。iOS 17〜26ではLusor for Macを経由する。
- **Lusor Cloud**: ホスト型のクラウドAndroid (1台あたり月40ドル) とクラウドiPhoneを提供する。そのほかの機能は次のとおり。
  - Vault / 1Password連携: 認証情報を端末に直接入力し、値はモデルに渡さない。
  - 米国の実SIM番号でのSMS受信と、Agent Mail。
  - 端末ごとの出口IPとGPSの制御。
  - Live View。
  - `maxCredits` による利用額の上限設定。
- **ベンチマーク (自己申告)**: 2026-11-09時点の本番ビルドが、AndroidWorldでMobilerunの採点器では116/116、Google純正の採点器では114/116を出したとしている。1タスクあたりの中央値は48.2秒、モデル費用は合計2.95ドル。このリポジトリにあるOSSのCLIとローカルランナーは、ベンチマークを取っていないと明記されている。
- **ライセンス**: CLI、SDK、Kits、Skillsなどの主要部分はMIT。リポジトリ全体には、MIT、AGPL-3.0、BSD-3-Clauseのコードが含まれる。

[ソース](https://github.com/lusor-ai/lusor) / [ドキュメント](https://docs.lusor.ai) / [AndroidWorldの結果](https://lusor.ai/benchmarks/androidworld)

### Thysrael/Horizon

RSS、Hacker News、Reddit、X などから記事を集め、LLMで採点、選別、重複排除、要約をして日次ブリーフィングを作る「AIニュースレーダー」。全言語とPythonの両方のTrendingで先頭に入った。

- **v2.0.0: Custom Profiles**: 記事の種類ごとに「プロファイル」を割り当て、採点基準 (0〜10点) と出力の構成を変えられるようになった。組み込みのプロファイルは `tech-news`、`tech-blog`、`finance-news`、`ai-creator`、`flightsim-news` の5種類。独自のプロファイルは、フォルダをコピーしてMarkdownを編集するだけで作れ、Pythonのコードを変える必要はない。プロファイルごとに閾値、トピックの重複排除、件数の上限を設定できる。1.x系からの移行ガイドも用意されている。
- **ソース**: Hacker News、RSS/Atom、Reddit、Telegram、X (ApifyまたはPlaywright)、Bluesky、GitHub (イベント、リリース、Trending)、OpenBB (金融ニュース)、GDELT、Google News。
- **配信**: Markdownでの保存、GitHub Pagesの日次サイト、メール購読 (SMTP/IMAP)、Webhook (Feishu/Lark、DingTalk、Slack、Discord)、WeChat (iLink Bot経由)。
- **補足情報の取得**: 過去のブリーフィングを検索する `history_search`、Web上の背景情報、コミュニティでの議論を記事に添えられる。
- **導入**: Claude Code、Codex、OpenCode、OpenClaw向けのAgent Skill (`npx skills add Thysrael/Horizon --skill horizon -g`、Node.js 22.20以降) を使うか、CLI (Python 3.11.5以降、`uv sync` → `uv run horizon-wizard` → `uv run horizon`) で使う。Dockerにも対応する。各処理ステージはMCP経由でAIアシスタントから個別に呼び出せる。ChatGPTの対象サブスクリプションがあれば、OpenAIのAPIキーがなくても使える。
- **ライセンス**: MIT。

[ソース](https://github.com/Thysrael/Horizon) / [v2.0.0リリース](https://github.com/Thysrael/Horizon/releases/tag/v2.0.0) / [ライブデモ](https://thysrael.github.io/Horizon/)

### 0x0funky/agent-sprite-forge

依頼文から、2Dゲームのキャラクター、モーション、マップ、さらにブラウザで遊べるゲームまで作るエージェントスキル。全言語とPythonの両方のTrendingに入った。対象はClaude Code、Codex、Grok、Antigravity。

- **v1.1**: モーションを文章から作れるようになった。何が起きるかを書くと、動画クリップを使わずに画像モデルが動きを設計する。回転する物体と8方向の表示にも対応した。
- **v1.0**: 1体のキャラクターから、遊べるゲームまで作れるようになった。ゲームは3種類で、HD-2D風のボス戦、奥行きのある横スクロール、歩き回れるマップ。ゲームは描いた絵から作られ、ブラウザで動く。
- **それ以前**: v0.7では、AIが生成した画像から本物のピクセルアートを作る機能が加わった。v0.6では、ピクセル調の見た目と1倍サイズのスプライトに対応した。
- **今後**: セットアップ不要のブラウザ版を検討中で、READMEからアンケートを募っている。
- 入力データのREADMEは途中で切れていたため、導入方法やライセンスなどの詳細は確認できていない。

[ソース](https://github.com/0x0funky/agent-sprite-forge) / [v1.0.0リリース](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0)

## コミュニティの反応

### lusor-ai/lusor

#### ポジティブ

該当なし

#### Tips

> Lusor Localを自分のPCから実機のAndroidやiPhoneにつなぎ、直接操作やスクレイピングをする手順を詳しく紹介している。Node/Bunでのインストール、adbとXcodeの要件、モデルキーの設定、devices/scrape/runのコマンド例、録画機能まで扱った実践的な解説 (中立〜好意的) — @ZionL54543 [出典](https://x.com/ZionL54543/status/2137297469050630486)

#### ネガティブ

該当なし

### Thysrael/Horizon

#### ポジティブ

> GitHub Trendingで1日に1,578スター増と急上昇していると報告し、AIニュースレーダーとしての機能を取り上げている (好意的) — @yaro360 [出典](https://x.com/yaro360/status/2137322838797197593)

> GitHubの急上昇リポジトリのトップ3の1つとしてHorizonを紹介し、日次ブリーフィングを作れる点を強調している (好意的) — @flexitube [出典](https://x.com/flexitube/status/2137283320698331338)

> 急成長しているGitHubリポジトリ5本の1つとして挙げ、スターの増え方を指摘している (中立) — @Shoumya23 [出典](https://x.com/Shoumya23/status/2137205477796966538)

#### Tips

> カスタムの採点プロファイル (match.md / analysis.mdなど) を使い、AI研究とエンジニアリング向けに0〜10点の評価基準を設定した事例。12/23のブリーフィングを実際に確認し、SGLang関連の記事がどう採点されたかを例に実用性を説明している (好意的) — @0xpipimd [出典](https://x.com/0xpipimd/status/2137239588972253253)

#### ネガティブ

該当なし

### 0x0funky/agent-sprite-forge

#### ポジティブ

> GitHubのデイリーランキングで2位、スター数8,800超を記録したと紹介。Claude/Codex向けに、テキストから2Dキャラクター、モーション、ブラウザゲームまで作れる点が注目されているという (好意的) — @yaro360 [出典](https://x.com/yaro360/status/2137322842957971966)

#### Tips

> Codexだけで、走りや飛び蹴りなどの2Dアニメーションを13分で作れたという報告。Claudeと併用したときより大幅に短くなったという (好意的) — @Yudian_Zero [出典](https://x.com/Yudian_Zero/status/2137304668980351375)

> CodexにAgent Sprite Forgeを入れ、キャラクターと動作を文章で書いたうえで、フレームを確認しながら作る手順を紹介している (中立) — @itsamineazizi [出典](https://x.com/itsamineazizi/status/2137288416391770119)

#### ネガティブ

該当なし

## ソース

- [GitHub Trending RSS](https://mshibanami.github.io/GitHubTrendingRSS)
- [lusor-ai/lusor](https://github.com/lusor-ai/lusor)
- [Lusor ドキュメント](https://docs.lusor.ai)
- [Lusor AndroidWorldの結果](https://lusor.ai/benchmarks/androidworld)
- [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- [Horizon v2.0.0リリース](https://github.com/Thysrael/Horizon/releases/tag/v2.0.0)
- [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- [Agent Sprite Forge v1.0.0リリース](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0)
