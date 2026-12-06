---
title: "Andrew Ng製OpenWorkerとローカル推論勢が台頭"
summary: "Andrew NgのAIコワーカー「OpenWorker」が全言語とPythonの両方でTrending入りした。ローカルLLM推論のStrataとoMLX、エージェント向けのChrome DevTools MCP、Infisicalの新機能Agent Vault、生成UI標準のOpenUIも並んだ。"
importance: 3
channel: "GitHub急成長リポ"
channelId: "github-trending"
date: 2026-12-07

features:
  - "andrewyng/openworker"
  - "Niko1221/Strata"
  - "jundot/omlx"
  - "ChromeDevTools/chrome-devtools-mcp"
  - "thesysdev/openui"
  - "Infisical/infisical (Agent Vault)"
codex_review: "私がいちばん気になるのは、派手な自律エージェント論より、実行環境・ブラウザ操作・秘密情報の境界を整える道具が揃ってきたことだ。OpenWorkerは期待先行に見えるが、ローカル推論とAgent Vaultの進展は、導入の現実味を少しずつ高めている。"
codex_importance: 3
---

## 公式アップデート

### andrewyng/openworker

Andrew Ngのリポジトリで公開された、日常業務向けのAIコワーカー用デスクトップアプリと、エージェントアプリを作るためのHarness SDKをまとめたプロジェクト。全言語とPythonの両方のTrendingに入った。

- **デスクトップアプリ**: 調査、文書作成、コードレビュー、セキュリティレビュー、定期タスクの自動化などをこなす。Slackで `@OpenWorker` とメンションすると、タスクを自分のPC上で実行し、結果をスレッドに返す。MCPでツールを追加できる。macOS (Apple Silicon) 版とWindows 10/11 (x64) 版があり、現在はオープンベータ。Windows版はまだコード署名されていない。
- **Harness SDK**: エージェントループ、ツール呼び出し、承認、ストリーミング、永続セッションを肩代わりする。npmのTypeScript SDK (`@openworkerai/harness-sdk`) を使うか、Rustエンジンをアプリに組み込む。サブエージェントやチーム構成にも対応する。
- **ガバナンス**: 4層で安全を担保する。(1) 危険で取り消せない操作は常に人間が判断する「ハードフロア」、(2) 単発の承認を常設ルール、さらに設定の許可リストへと段階的に格上げする仕組み (自動承認モードではレビュアーモデルが判定し、拒否が続くとサーキットブレーカーで止まる)、(3) 誰がなぜ承認したかを残す監査ログ、(4) NVIDIA OpenShellサンドボックス (macOSは標準のサンドボックス、Windowsは隠しローカルアカウントで代替) の4つ。
- **モデル**: OpenAI、Anthropic、Gemini、OpenRouterのほか、Ollama、LM Studio、llama.cpp、vLLMで動かすローカルモデルも使える。ローカルファーストの設計で、クラウドを使うのはOAuth連携の仲介だけ。
- デスクトップアプリのエンジンはPython製で、[aisuite](https://github.com/andrewyng/aisuite)をベースにしている。ライセンスはMIT。

[ソース](https://github.com/andrewyng/openworker)

### Niko1221/Strata

大型のAIモデルを一般向けPCで動かすための推論エンジン兼アプリ。Windows、Linux、Mac向けにワンクリックのインストーラーを用意している。

- **対応ハードウェア**: NVIDIA RTX 20〜50シリーズ、AMD Radeon RX 7000/9000シリーズ (RX 6800/6900は試験的)、Intel Arc (Linux)、Apple Silicon (M1以降)、Ryzen AI Max (Strix Halo)、DGX Spark。
- **対応モデル**: Qwen4-35B-A3Bには独自パック (Compact 11.49GB / Balanced 22.64GB / Ultra 28.08GB) がある。ほかにQwen3.8-Flash-Next、Tencent Hy4-Flash (RAM 64〜128GiB向けのSQパック)、Qwen3.6-35B-A3B、Ornith-1.5-35B-A3B、Thinking MachinesのInkling 2 Mini (SQ-20/15/10) に対応する。推奨はISTA-DASLabの量子化で、次点がUnsloth。
- **ツール連携**: OpenAI互換とAnthropic互換のAPIを提供し、Claude Code、Codex CLI、OpenCode、Hermes Agent、OpenClawなどとつながる。`strata connect` を実行すると、ツールごとの接続手順を表示する。
- 最新版は0.2.28。ライセンスはMIT。

[ソース](https://github.com/Niko1221/Strata)

### jundot/omlx

Apple Silicon向けのLLM推論サーバー。macOSのメニューバーから管理する。

- 連続バッチングに加え、RAM (ホット層) とSSD (コールド層) を使う階層KVキャッシュを持つ。SSDに退避したキャッシュはサーバーを再起動した後も再利用できる。Affine4/Affine8のKV圧縮もある。
- 試験提供の機能として、メモリ量の違う複数のMacに1つのモデルを分割して載せる分散推論がある。もう1台のMac、またはNVIDIA GPUを積んだLinuxマシンに長いプロンプトの前半の層を任せる「Prefill Accelerator」も試せる。
- OpenAI互換とAnthropic互換のAPIを提供する。Claude Code向けの最適化があり、OpenClaw、OpenCode、Codex、Copilot、Mistral Vibe、DeepSeek Harnessなどとはワンクリックで連携できる。
- 動作環境はmacOS 15以降とPython 3.11〜3.13。ライセンスはApache 2.0。

[ソース](https://github.com/jundot/omlx)

### ChromeDevTools/chrome-devtools-mcp

コーディングエージェントから実際のChromeを操作・検査できるようにする、MCPサーバー兼CLI。

- パフォーマンストレースの記録と分析、ネットワークの解析、スクリーンショット撮影、コンソールの確認 (ソースマップを反映したスタックトレース付き) ができる。ブラウザ操作の自動化にはpuppeteerを使う。
- アクセシビリティ、Cookie、LCP、メモリリークのデバッグなどのスキル群を同梱している。Claude Code、Codex、Copilot/VS Code、Gemini CLI向けのプラグインとしても導入できる。
- 利用統計の送信が既定で有効になっている。止めるには `--no-usage-statistics` を付ける。

[ソース](https://github.com/ChromeDevTools/chrome-devtools-mcp)

### thesysdev/openui

「生成UI (Generative UI) のオープン標準」を掲げるOSS。ライセンスはMIT。入力データのREADMEは途中で切れていたため、仕様の詳細は確認できていない。

[ソース](https://github.com/thesysdev/openui)

### Infisical/infisical (Agent Vault)

シークレット管理基盤のInfisicalで、AIエージェント向けの機能「Agent Vault」が紹介されている。エージェントのリクエストはプロキシを通り、本物の認証情報はネットワークの境界で付けられる。そのため、プロンプトインジェクションを受けたエージェントでも漏らせる鍵を持っていない。

- 呼び出せるサービスをまとめる「Access Bundles」、時間を区切って権限を与える「Sessions」(CLIまたはAPIから発行)、リクエストを暗号化して自分のS3に保存する「Session Logs」から成る。
- Claude Code、Codex、OpenCode、自作のエージェント向けのガイドがある。

[ソース](https://github.com/Infisical/infisical)

## コミュニティの反応

### andrewyng/openworker

該当なし (X上の投稿はTrendingリストやリンクの共有ばかりで、使ってみた感想や評価は見つからなかった)

### Niko1221/Strata

#### ポジティブ

> Qwen4-35B-A3B (UD-IQ4_XS) をRTX 3090 Ti 24GBでStrataから動かし、300〜500 tokens/secでローカルのAIコーディングエージェントを組んだと報告。クラウドAPIなしで実用的な速度が出るという。 — @maldanrv [出典](https://x.com/maldanrv/status/2129698729800167898)

> VRAMに収まらないQwen系モデルも読み込めるとして、ローカルAIの選択肢として関心を示している (好意的) — @softwareIsDead [出典](https://x.com/softwareIsDead/status/2129685797884633423)

### jundot/omlx

#### ポジティブ

> 作者本人が、400人超・500件のPRというコミュニティの貢献のおかげで、oMLXがPython部門のGitHub Trendingで1位になったと投稿 — @jundotkim [出典](https://x.com/jundotkim/status/2129184674429985188)

#### Tips

> Mac Studio M5でQwen4-35B-A3Bを `mtp_enabled: true`、128Kコンテキストで動かした報告。最初のプリフィルに約20秒かかるが、以降はキャッシュが効いて即座に応答する。3ワーカーで並列に処理すると、プロンプト処理が10k tok/s、生成が319 tok/sに達したという。 — @0xca0a [出典](https://x.com/0xca0a/status/2129541123756437653)

### ChromeDevTools/chrome-devtools-mcp

#### ポジティブ

> 「AIエージェントが本物のChromeを操作・デバッグできるツール」として、Gemini 4 Neonユーザーに欠かせないリポジトリの一つに挙げ、作業が大幅に速くなると紹介 — @seeconvm [出典](https://x.com/seeconvm/status/2129687499375042838)

> コンソールのエラーを手でコピーする時代は終わったと述べ、コンソール、ネットワーク、スクリーンショットをエージェントに直接見せられる点を推している — @kaiden_xo [出典](https://x.com/kaiden_xo/status/2129711090682810830)

### thesysdev/openui

#### ポジティブ (いずれもランキングの報告で、中立寄り)

> 今日のGitHub Trendingで9位に入り、スターが18,532に達したと報告 — @chinchoukou [出典](https://x.com/chinchoukou/status/2129697455298240595)

> 今週の人気リポジトリとして「openui +1.1k⭐ — 生成UIのオープン標準」を紹介 — @JamesAI [出典](https://x.com/JamesAI/status/2129691920922538070)

> 今日のTrendingトップ3に「+1,055★」で入ったと共有 — @flexitube [出典](https://x.com/flexitube/status/2129674178492084546)

### Infisical/infisical (Agent Vault)

該当なし (Agent Vaultについて実際のユーザーが感想や評価を述べた投稿は見つからなかった)

## ソース

- [GitHub Trending RSS](https://mshibanami.github.io/GitHubTrendingRSS)
- [andrewyng/openworker](https://github.com/andrewyng/openworker)
- [Niko1221/Strata](https://github.com/Niko1221/Strata)
- [jundot/omlx](https://github.com/jundot/omlx)
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [thesysdev/openui](https://github.com/thesysdev/openui)
- [Infisical/infisical](https://github.com/Infisical/infisical)
