---
title: "Codex 0.176.0、承認は本人宛てが既定に"
summary: "Codex CLI 0.176.0正式版では、承認リクエストが既定で本人に届くようになり、アーカイブ済みチャットの検索・復元や複数画像の一括貼り付けにも対応した。OpenAIはcryo-EM解析のベンチマーク「CryoAnalysisBench」も公開した。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-11

features:
  - "Codex CLI 0.176.0 正式版"
  - "CryoAnalysisBench"
  - "Codex CLI 0.178.0-alpha.1〜alpha.2 / 0.179.0-alpha.1"
  - "Codex CLI 0.177.0-alpha.4〜alpha.7 / 0.177.0-alpha.2.1"
codex_review: "承認先の既定変更は、エージェントに任せきりにせず人間をループに戻す地味だが大事な改善だ。一方、機能追加の多くは使い勝手の磨き込みで、CryoAnalysisBenchの成果も専門領域の実用性を測る材料としては興味深いが、汎用能力の証明と受け取るのは早い。"
codex_importance: 3
---

## 公式アップデート

### Codex CLI 0.176.0 正式版

2026-12-10 19:55(UTC)に正式版として公開された。

**新機能**

- 承認リクエストが、既定で本人に直接届くようになった。自動レビューを使いたい場合は、引き続き`approvals_reviewer`で指定できる(#66480)。
- Agentsの概要画面で、アーカイブ済みのチャットを検索し、履歴を閲覧できるようになった。`R`キーで復元できる(#65659, #66184, #66360)。
- 複数の画像ファイルをまとめて貼り付けられるようになった。トランスクリプトのページャーでも画像を表示できる(#66122, #66189)。
- `config_tools`を有効にすると、モデルが提案した推論エフォートとサブエージェント数の上限を、編集・承認できる。現在のセッションだけに適用するか、既定値として保存するかを選べる(#65897, #65907, #65909, #66127)。
- 対応ターミナルでは、ペインを復元するときに、保存済みのローカルCodex会話も開き直せるようになった(#66383)。
- `codex exec --json`が、メッセージのフェーズとサブエージェント作成のイベントも出力するようになった(#65606, #66223)。

**バグ修正**

- スレッドを切り替えたときに、ストリーミング中の返答の一部が欠けたり、入力待ちのテキストが別の会話に送られたりしないようにした(#65646, #66239, #66510)。
- Cloudセッションで、再接続後に完了済みの返答とキュー内の入力を復旧できるようにした(#66115)。
- HTTPやstdioでディスカバリーリクエストを拒否するレガシーなMCPサーバーにも、再び接続できるようにした(#65734, #65753, #65754, #65755)。
- Gitがレビュー対象を解決できないとき、`codex exec review`は固まらずにエラーで終了するようにした(#66137)。
- Windowsで、深い階層にあるリポジトリのパスでもプラグインをインストールできるようにした(#65786)。
- TypeScript SDKの利用者が、型宣言を解決するためだけにMCP SDKを別途インストールしなくてもよくなった(#66263)。

**ドキュメント**

- TypeScript SDKガイドに、buildとwatchのワークフロー、およびNode.js 24でサンプルを動かす手順を追記した(#66071)。

**その他**

- 大きなパッチをプレビューするときの、不要なターミナル再描画とシンタックスハイライトを減らした(#66060, #66061)。
- 設定済みプラグインを並行して読み込み、重複するスキル探索を省くことで、起動を速くした(#66256, #66483)。
- 変更履歴には、`codex exec`でOpenAIの認証情報が必要なときに早めにエラーにする変更(#65604)や、`codex exec review`で`--output-schema`を受け付けないようにする変更(#65650)も含まれている。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.176.0)

### CryoAnalysisBench

- OpenAIがベンチマーク「CryoAnalysisBench」を公開した。
- このベンチマークにより、GPT-6.2 Astraがcryo-EMの密度マップから、専門家と同程度に分子構造を再構築できることを示したとしている。

[ソース](https://openai.com/news/)

### Codex CLI 0.178.0-alpha.1〜alpha.2 / 0.179.0-alpha.1

- 次期版のプレリリースが始まった。公開時刻(UTC)は次のとおり。
  - 0.179.0-alpha.1:2026-12-10 15:27
  - 0.178.0-alpha.1:2026-12-10 17:37
  - 0.178.0-alpha.2:2026-12-10 21:23
- リリースノートは「Release 0.17x.0-alpha.N」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.2)

### Codex CLI 0.177.0-alpha.4〜alpha.7 / 0.177.0-alpha.2.1

- 0.177.0系のプレリリースが続いている。公開時刻(UTC)は次のとおり。
  - alpha.4:2026-12-10 02:44
  - alpha.5:2026-12-10 05:22
  - alpha.2.1:2026-12-10 05:34
  - alpha.6:2026-12-10 08:48
  - alpha.7:2026-12-10 11:00
- どのリリースノートも一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.7)

## コミュニティの反応

### Codex CLI 0.176.0 正式版

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> 0.176.0に限った話ではないが、Codex CLIの実務上の注意点を扱った記事。WindowsでPowerShellの`.ps1`フックが標準入力を`[Console]::In.ReadToEnd()`で読むと、作業フォルダ名に日本語が含まれる場合に、`"onFailure": "block"`を指定していてもコマンドを止められずに通してしまうことがあると報告している。危険なコマンドを止めるためのフックが機能しないケースとして注意を促している(中立・実務的なトーン)。 — [Codex CLI のフックを PowerShell で書くと、日本語のフォルダで素通りすることがある（onFailure でも）](https://zenn.dev/kamijo_aoto/articles/codex-cli-hook-ps1-stdin-japanese-folder)

> こちらもバージョンを問わない注意点。CodexはAGENTS.mdを`project_doc_max_bytes`(既定32KiB)までしか読まないため、上限を超えた後半のルールはモデルに届かないと指摘している。同じ40,000バイトのファイルをClaude Codeは全部読んだという比較もあり、両方を使っている人ほど見落としやすいとしている(中立・実務的なトーン)。 — [CodexはAGENTS.mdを既定32KiBまでしか読まない｜後半のルールが届かない理由](https://zenn.dev/agentkiyaku/articles/ce35787ce2a1eb)

(X上で、0.176.0の新機能を実際に使った感想の投稿は見つからなかった)

### CryoAnalysisBench

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.178.0-alpha.1〜alpha.2 / 0.179.0-alpha.1

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.177.0-alpha.4〜alpha.7 / 0.177.0-alpha.2.1

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.176.0](https://github.com/openai/codex/releases/tag/rust-v0.176.0)
- [rust-v0.179.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.1)
- [rust-v0.178.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.2)
- [rust-v0.178.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.1)
- [rust-v0.177.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.7)
- [rust-v0.177.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6)
- [rust-v0.177.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.5)
- [rust-v0.177.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.4)
- [rust-v0.177.0-alpha.2.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2.1)
- [OpenAI News](https://openai.com/news/)
- [Zenn: Codex CLI のフックを PowerShell で書くと、日本語のフォルダで素通りすることがある](https://zenn.dev/kamijo_aoto/articles/codex-cli-hook-ps1-stdin-japanese-folder)
- [Zenn: CodexはAGENTS.mdを既定32KiBまでしか読まない](https://zenn.dev/agentkiyaku/articles/ce35787ce2a1eb)
