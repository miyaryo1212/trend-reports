---
title: "context-modeと自己成長型Hermes Agentが上位に"
summary: "コーディングエージェントのコンテキスト消費を約99%減らすcontext-modeが全言語Trendingの首位に立ち、PythonではNous ResearchのHermes Agentが先頭に入った。AIペンテスターのShannon、地政学ダッシュボードのWorld Monitor、金融基盤モデルのKronosも並んだ。"
importance: 3
channel: "GitHub急成長リポ"
channelId: "github-trending"
date: 2026-12-14

features:
  - "mksglu/context-mode"
  - "NousResearch/hermes-agent"
  - "KeygraphHQ/shannon"
  - "koala73/worldmonitor"
  - "shiyu-coder/Kronos"
codex_review: "context-modeは、モデルの賢さを競うより先に、無駄なツール出力を削る実務的な改善として面白い。ただし99%削減は特定ベンチの数字で、Hermesの自己改善も利用者の評価が見えず、Trendingの勢いを実力と同一視するのは早い。"
codex_importance: 3
---

## 公式アップデート

### mksglu/context-mode

コーディングエージェントがファイル読み込み、コマンド実行、Web取得で得た出力をローカルのサンドボックスで処理するプラグイン。全文はSQLite FTS5の索引に保存し、エージェントのコンテキストには必要な部分だけを返す。全言語Trendingの先頭に入った。

- **対応エージェント**: Claude Code、Codex、Gemini CLI、Qwen Code、Pi、OMP、OpenCode、Copilot CLI、Kiro、VS Code (Copilot)、ZCodeの11種。どのエージェントにもフック、MCPサーバー、スキルを導入する。npmの `context-mode setup` を使えば全エージェントにまとめて入れられる。
- **主なツール**: `ctx_execute` (サンドボックスで実行)、`ctx_index` / `ctx_search` (索引の作成と検索)、`ctx_batch`、`ctx_resume` (コンパクション後の復帰)、`ctx_stats` など。「Code Mode」では、エージェントがデータを直接読む代わりに短いスクリプトを書き、その出力だけがコンテキストに入る。
- **ベンチマーク (2026-11-01、2.0.0-next.23)**: 生の出力が10KB以上ある36行の中央値で、出力バイトの99.4%をコンテキストの外に置けた。1セッション分のデバッグでは281,261Bが3,266Bになった。40回のツール出力と1回のコンパクションを含む442,893Bのやり取りから、2,019Bの `ctx_resume` ブロックで作業を再開できた。フックの追加時間は7.5〜12.3ms、`ctx_search` は中央値1.62ms。
- **利用規模**: 38Kスター、npmで110万ダウンロード (2026-12-13時点のREADME)。
- **動作条件とライセンス**: Node 24.15.0以降が必要。テレメトリは送らず、インストール後はオフラインで動く。プラグインは無料で、ライセンスはソース公開型のELv2。会話全体を検索できるようにする「Gateway Recall」や、セッションをまたいで記憶を共有する「Gateway Memory」は、別の有料ホスト型サービス「Context Mode Gateway」として提供している。

[ソース](https://github.com/mksglu/context-mode)

### NousResearch/hermes-agent

Nous Researchの自己改善型AIエージェント。Python部門のTrendingで先頭に入った。

- **学習ループ**: 複雑なタスクの後にスキルを自動で作り、使いながら改善する。エージェント自身が記憶を管理し、FTS5によるセッション検索とLLMによる要約で過去の会話を思い出す。Honchoでユーザーの人物像を組み立てる。スキルはagentskills.ioのオープン標準に対応している。
- **操作方法**: TUI、またはTelegram、Discord、Slack、WhatsApp、Signal、メールから1つのゲートウェイプロセス経由で操作する。cronスケジューラーやサブエージェントによる並列処理も備える。
- **実行環境**: ターミナルのバックエンドとしてlocal、Docker、SSH、Modal、Daytona、Vercel Sandboxの6種を内蔵する。Windowsはネイティブで動き、Android (Termux) 向けには署名付きのAPTリポジトリがある。
- **移行**: `hermes import-agent` を使うと、OpenClaw、Claude Code、Codex CLI、Cursorの設定、記憶、スキルを取り込める。
- **モデル**: Nous Portal、OpenRouter、OpenAI、独自のエンドポイントなどから選ぶ。Nous Portalのサブスクリプションには、300超のモデルに加えて、Web検索、画像生成、TTS、クラウドブラウザを使える「Tool Gateway」が含まれる。ライセンスはMIT。

[ソース](https://github.com/NousResearch/hermes-agent)

### KeygraphHQ/shannon

Webアプリ・API向けの自律型AIペンテスター。ソースコードを解析して攻撃経路を見つけ、実際にエクスプロイトを実行して脆弱性を実証する。「No exploit, no report」(エクスプロイトに成功しなければ報告しない) を方針に掲げる。`npx @keygraph/shannon@latest` で、対話式のランチャーが起動する。

- **新機能** (告知: Discussions #541): git worktreeを直接スキャンできるようになった。応答の遅いモデルのエンドポイントに合わせて実行上限を調整する機能と、スキャン開始前にOpenAIのサイバー用途のアクセス権が無いことを検出するチェックも加わった。
- 入力データのREADMEは途中で切れていたため、そのほかの詳細は確認できていない。

[ソース](https://github.com/KeygraphHQ/shannon) / [告知](https://github.com/KeygraphHQ/shannon/discussions/541)

### koala73/worldmonitor

地政学、紛争、海上交通の要衝 (チョークポイント)、市場、国別リスクを1画面で追うOSSのリアルタイムダッシュボード。TypeScript部門のTrendingに入った。

- AIで要約したニュースブリーフ、3D地球儀とWebGLの平面地図、31か国のCountry Instability Index (CII v14) を備える。world、tech、finance、commodity、happy、energyの6種類のサイトを1つのコードベースから配信している。
- 使い方は、Webアプリ、Tauri 2のデスクトップアプリ、`npx worldmonitor` で起動するターミナルダッシュボード、CLI、SDK (Python、Node、Ruby、Go、Rust)、MCPサーバー (`https://worldmonitor.app/mcp`)、REST APIから選べる。MCPサーバーはAgent Skillsも公開している。
- Ollamaを使えば、APIキーなしで手元のLLMだけで動かせる。Dockerで丸ごとセルフホストするためのワンライナーのインストーラーもある。ライセンスはAGPL-3.0-only。

[ソース](https://github.com/koala73/worldmonitor)

### shiyu-coder/Kronos

金融のローソク足 (K線) に特化した、デコーダーのみのオープンソース基盤モデル。45超の取引所のデータで学習した。Python部門のTrendingに入った。

- 専用のトークナイザーでOHLCVデータを階層的な離散トークンに変換し、自己回帰型のTransformerで事前学習する。
- Kronos-mini (4.1M)、small (24.7M)、base (102.3M) をHugging Faceで公開している。large (499.2M) は公開していない。
- `KronosPredictor` で予測でき、複数系列を並列に処理する `predict_batch` もある。Qlibを使ったファインチューニングとバックテスト用のパイプラインも付いている。
- 論文はAAAI 2026に採択された (2025-11-10に告知)。

[ソース](https://github.com/shiyu-coder/Kronos)

## コミュニティの反応

### mksglu/context-mode

#### ポジティブ

> Context ModeがGitHub Trendingで1位になったことを、貢献者数とスター数を挙げて称えている (好意的) — @okanbarlas [出典](https://x.com/okanbarlas/status/2132245907584262478)

> 「コーディングエージェントのツール出力が膨らむ問題を根本から解決する」と紹介。38,500超のスターと109人の貢献者を挙げて評価している (好意的) — @Dadiefz [出典](https://x.com/Dadiefz/status/2132245430360854531)

#### Tips

> 1,001件のNodeテストを実行したところ、ログは115,419バイトになった。`ctx_execute` 経由でawkでフィルタすると171バイトに縮み、失敗したテストだけがコンテキストに戻ったと報告。Claude CodeとCodexでのセットアップ手順も示している — @Voxyz_ai [出典](https://x.com/Voxyz_ai/status/2132249211492348381)

> Codexに入れる5つの手順 (marketplaceの追加、plugin install、npmでのグローバルインストール、setupコマンド) を具体的に紹介 — @Voxyz_ai [出典](https://x.com/Voxyz_ai/status/2132249212410826814)

#### ネガティブ

該当なし

### NousResearch/hermes-agent

該当なし (見つかった投稿は専用アカウントによる宣伝やTipsばかりで、実際の利用者による感想や評価は見当たらなかった)

### KeygraphHQ/shannon

該当なし (見つかった投稿はTrending入りの通知やスター数の報告、概要の共有ばかりで、使ってみた感想や評価は見当たらなかった)

### koala73/worldmonitor

#### Tips

> 航路が封鎖されたというニュースを見てWorld Monitorの地図で場所を確かめ、関連ニュースと照らし合わせて地政学リスクをつかんだという使用報告 — @sakIIzumi_ [出典](https://x.com/sakIIzumi_/status/2132106835075473462)

> ニュース、市場、紛争、航路の情報を別々のサイトで確認する手間をなくすため、1つのリアルタイムダッシュボードとして使っている (好意的) — @park_danie36173 [出典](https://x.com/park_danie36173/status/2132084329652298021)

### shiyu-coder/Kronos

#### ポジティブ

> GitHubで急上昇中 (約49kスター、この日+65) と紹介。K線をトークン化してデコーダーのみのTransformerで事前学習した点と、Hugging FaceでMini/Small/BaseをMITライセンスで公開している点を挙げている (中立〜好意的) — @devtoolboxnews [出典](https://x.com/devtoolboxnews/status/2132230263535288681)

> GitHubの人気ランキングで「45の取引所のK線を大規模モデルで読む」と取り上げ、ファインチューニング用スクリプトが付いている点とBTC/USDT予測のデモに触れている (中立〜好意的) — @chsengni [出典](https://x.com/chsengni/status/2132083846959264084)

#### Tips

> クオンツファイナンスを学び始めて9日目にKronosを見つけ、ベースラインのモデルと予測を比べるために実装する予定だという。AIをクオンツ取引に生かす第一歩として、まず自分で試す方針 — @ShivnaniNikhil_ [出典](https://x.com/ShivnaniNikhil_/status/2132235900428100023)

#### ネガティブ

該当なし

## ソース

- [GitHub Trending RSS](https://mshibanami.github.io/GitHubTrendingRSS)
- [mksglu/context-mode](https://github.com/mksglu/context-mode)
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
- [Kronos論文 (arXiv)](https://arxiv.org/abs/2508.02739)
