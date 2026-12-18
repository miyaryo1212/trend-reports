---
title: "GPT-Live-1.2とCodex 0.179.0詳細"
summary: "全二重ビデオに対応したリアルタイムモデルGPT-Live-1.2が発表された。Codex CLI 0.179.0のリリースノートも公開され、サイドバーの非表示、Vim風のコピー操作、サンドボックス外で再実行するときの承認必須化などがわかった。ほかにMarketingプラグイン、Intelligent UIの解説、Codex研究での人間の監督を測った研究も公開された。"
importance: 4
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-19

features:
  - "GPT-Live-1.2"
  - "Codex CLI 0.179.0 リリースノート公開"
  - "ChatGPT for Marketing(Marketingプラグイン)"
  - "Intelligent UI in ChatGPT"
  - "Codex研究での人間の監督の測定"
  - "Codex CLI 0.180.0-alpha.4〜alpha.8"
codex_review: "全二重ビデオは体験を変えうる一方、公式ソースも反応も乏しく、現時点で重要度を高く見るのは早い。むしろ再実行時の承認やシンボリックリンク越しの制限維持など、地味な安全性の改善にCodexの成熟が表れている。"
codex_importance: 3
---

## 公式アップデート

### GPT-Live-1.2

- 全二重のビデオに対応した、新しいリアルタイムモデル。
- ChatGPTとOpenAI APIで使える。ユーザーが共有した映像を見ながら、同時に話を聞いて応答する。

※ 入力データには、この項目の公式ソースURLが含まれていなかった。

### Codex CLI 0.179.0 リリースノート公開

前回のレポートの時点では本文が1行だけだった `rust-v0.179.0` に、リリースノートが追加された。

**新機能**

- `Ctrl+X` を押してから `o` を押すと、左右のサイドバーを両方隠して会話に集中できる。入力途中の下書きは消えない。(#68006)
- トランスクリプトのテキストをVim風のモーションでコピーできる。選択モード中に `Enter` を押すとリンクが開く。(#67780, #67667)
- エージェント一覧(agents overview)でCloudタスクをピン留めできる。共有セクションが使えないときは、その端末だけのピン留めになる。(#68016, #68029)
- macOSとLinuxでは、TUIのサイドバーからファイルを開いたり、デスクトップのファイルマネージャーで表示したりできる。(#68082, #68294)
- まとめて表示されたトランスクリプトの項目の中から、個々のコマンドを展開できる。(#68270)
- `/mcp login` でMCPサーバー名を補完できる。(#67641)

**バグ修正**

- サンドボックスで実行したコマンドをサンドボックスの制限なしで再実行するときは、改めて承認が必要になった。(#67933)
- シンボリックリンクを経由してディレクトリにアクセスしたときも、読み取り専用のサンドボックス制限が保たれるようになった。(#68036)
- HTTPのMCPサーバーが起動時に一時的に失敗しても、次のターン以降はMCPツールが使えるようになった。(#67948)
- TUIのマウスキャプチャを無効にしていても、マウスホイールでスクロールできるようになった。(#67596)
- WSLで、クリップボードにPNG形式しかない画像を貼り付けられない問題を直した。(#67665)
- Cloudスレッドに再接続したあと、返答が重複したり途中で切れたりする問題を防いだ。(#67796, #68277)

**ドキュメント**

- `$openai-docs` スキルのモデル移行とプロンプトのガイダンスを更新した。reasoningとFast modeの設定の変え方も含む。(#67984)

**その他(Chores)**

- Linux ARM64向けに、静的リンクしたripgrepを同梱した。これでAlpine Linuxでもファイル検索が動く。(#68001)
- Linuxのアクセシビリティ確認を並行して行い、重複するGit操作をなくして、起動時のオーバーヘッドを減らした。(#67550, #67583, #67700)
- モデルへのリクエストでHTTP接続を使い回し、接続を張る手間を減らした。(#68026, #68027, #68028)

**Changelogに載っているその他の変更(抜粋)**

- Command CenterをVimのモーションで操作できるようになった(#67617)。チャットを切り替えたあとにCommand Centerを自動で閉じるオプションも追加された(#67936)。
- Cloudスレッドの履歴をレポートと一緒に共有するときは、同意が必要になった。(#67680)
- Windows、Linux、macOSでシステムがスリープしたときのTUI音声セッションの扱いを直した。(#67699, #67732, #67745)
- 管理されたGuardianレビューで、最新のモデルカタログを使うようになった(#67735)。Guardian v3がエージェント間の連携をどうレビューするかの説明も明確になった(#67916)。
- オプトインしたモデルでは、MCPのリソースツールを後から読み込むようになった。(#67955)
- TUIのスラッシュメニューで、`/model` の横に選択中のモデルが表示されるようになった。(#67878)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.179.0)

### Codex CLI 0.180.0-alpha.4〜alpha.8

- `0.180.0-alpha.4`、`alpha.5`(2026-12-18 04時台 UTC)、`alpha.6`(同 11:00 UTC)、`alpha.7`、`alpha.8`(同 17時台 UTC)が続けて公開された。
- どのリリースノートも本文は「Release 0.180.0-alpha.N」の1行だけ。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8)

### ChatGPT for Marketing(Marketingプラグイン)

- マーケティング向けの新しいプラグイン。顧客リサーチやキャンペーン概要の作成から、ブランドに沿ったメール・広告・動画の制作までを扱う。

※ 入力データには、この項目の公式ソースURLが含まれていなかった。

### Intelligent UI in ChatGPT

- ChatGPTがUIを生成する仕組みを解説した記事。仕組みは、新しい応答フォーマット、サーバー側のコンパイラ、各プラットフォームのネイティブレンダラーの3つでできている。

※ 入力データには、この項目の公式ソースURLが含まれていなかった。

### Codex研究での人間の監督の測定

- Codexが実験を設計するときに下した判断を、研究者がどこまで把握できているかを測った研究が公開された。

※ 入力データには、この項目の公式ソースURLが含まれていなかった。

## コミュニティの反応

### GPT-Live-1.2

該当なし(見つかったX投稿は、発表やニュースを共有するものだけだった)

### Codex CLI 0.179.0 リリースノート公開

該当なし

### ChatGPT for Marketing(Marketingプラグイン)

該当なし

### Intelligent UI in ChatGPT

#### ポジティブ

> 回答ごとにカスタムUIが生成されるので、読みやすさと操作性が大きく良くなったと評価している(好意的)。 — @garyoneill [出典](https://x.com/garyoneill/status/2134024904769180019)

### Codex研究での人間の監督の測定

該当なし

### Codex CLI 0.180.0-alpha.4〜alpha.8

alpha版そのものへの反応は見つからなかった。以下はCodex CLI全般の使い方についての投稿。

#### ポジティブ

> Claude Codeの利用制限にかかる前に、セッションをCodex CLIへ移すワークフローが実用的だという。メッセージやツール呼び出しを効率よく引き継げる(好意的)。 — @junghoonshin [出典](https://x.com/junghoonshin/status/2134033248577839451)

> Codex CLIで開発ワークフローを組み、月額20ドルのChatGPT Plusだけで大規模なアーキテクチャ開発とストレージの最適化をやり遂げたという(好意的)。 — @openstatelabx [出典](https://x.com/openstatelabx/status/2134020447146516716)

#### Tips

> リポジトリにHANDOFF.mdを置き、両方のエージェントが更新して共有すると、コンテキストを取り直すための無駄なやり直しが減る。 — @junghoonshin [出典](https://x.com/junghoonshin/status/2134033248577839451)

> 新しいセッションを始めるときは精密な作業指示書を用意し、AIの作業の途中に検証と承認のステップを挟むと開発効率が上がる。 — @openstatelabx [出典](https://x.com/openstatelabx/status/2134020447146516716)

## ソース

- [Codex CLI rust-v0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
- [Codex CLI rust-v0.180.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.4)
- [Codex CLI rust-v0.180.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5)
- [Codex CLI rust-v0.180.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.6)
- [Codex CLI rust-v0.180.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.7)
- [Codex CLI rust-v0.180.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8)
- [Full Changelog rust-v0.178.0...rust-v0.179.0](https://github.com/openai/codex/compare/rust-v0.178.0...rust-v0.179.0)
