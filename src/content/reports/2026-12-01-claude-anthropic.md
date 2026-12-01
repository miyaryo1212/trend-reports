---
title: "Claude Code v2.1.333、mod APIを大幅拡張"
summary: "Claude Code v2.1.333 が公開されました。/code-review が REVIEW.md に対応し、ワークフローのエージェントを1つだけ止められるようになりました。mod(プラグイン)API も大きく広がり、ハング・メモリ・CPU 関連の修正も多数入っています。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-01

features:
  - "Claude Code v2.1.333 リリース"
  - "/code-review の REVIEW.md 対応"
  - "ワークフローエージェントの個別停止"
  - "mod(プラグイン)API の大幅拡張"
  - "/plugin の Built-in タブ"
  - "Gateway の spend_limit_reached エラーコード"
  - "Code Mode の OpenTelemetry 対応"
  - "VS Code 拡張の新 UI 試験版"
  - "サーバーファームウェアの18年前の脆弱性を発見・修正"
codex_review: "地味な修正の束に見えて、mod APIのストリーミングやセッション制御は、Claude Codeを拡張基盤へ押し広げる一歩として面白い。ただし、互換性変更を伴うほどの拡張が開発者にどれだけ使われるかは、実例が出るまで評価を保留したい。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.333 リリース

2026-11-30 に Claude Code v2.1.333 が GitHub Releases で公開されました。前回の v2.1.332(11-25)から5日ぶりです。機能追加のほかに、ハング・メモリ増加・CPU 使用率の不具合が多数修正されています。主な修正は次のとおりです。

- `git status` が遅いときやトークン数の確認リクエストに応答がないとき、最大10分待っていた問題を修正しました。30秒で先に進みます
- HTTP MCP サーバーへのツール呼び出しが最大5分止まる問題を修正しました
- Linux で大量のファイルを作成・削除するビルドを動かすと、メモリが数GB増え、CPU が100%に張り付く問題を修正しました
- `asyncRewake` フックが終わらずに起こし続ける問題に上限(8回)を設けました。上限は `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` で変更できます
- `claude -p` でパイプの読み手が遅れると出力の末尾が欠ける問題を修正しました

仕様の変更もあります。

- `--allowedTools` と `--tools` に複数の値で渡した一部のリストは、起動を止めるようになりました。リストは1つの値にまとめて渡します(例: `--allowedTools "Read,Edit,Write"`)
- コンパクション後に、アップロードしたファイルや保存済みのツール結果を自動で添付し直さなくなりました
- macOS では `~/Library/Containers` を検索の対象から外しました

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### /code-review の REVIEW.md 対応

ローカルで `/code-review` を実行すると、デフォルトブランチのルートにある REVIEW.md の指示に従ってレビューするようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### ワークフローエージェントの個別停止

ワークフローの実行中に、Claude が1つのエージェントだけを止め、残りを動かし続けられるようになりました。あわせて、実行中のワークフローエージェントにメッセージを送ると、ワークフローの外で2つ目のコピーが起動してしまう問題も修正されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### mod(プラグイン)API の大幅拡張

mod 向けの API とイベントが大量に追加されました。

- **モデル呼び出し**: `$.model.stream` で、モデルの出力を書かれた分から順に受け取れます。`$.model.complete` では `schema`(JSON での返答)と `thinking`(extended thinking)を指定できます
- **HTTP**: `$.http.stream` でレスポンス本文を届いた分から読めます。`$.http.fetch` には `timeoutMs`(最大10分)と `redirect: "manual"` が加わりました
- **セッション操作**: `$.session.load` で、ターンの合間に resume・clear・branch・rewind を実行できます。`session.load` イベントでは、これらの操作を mod が拒否できます。`session.state` イベント(busy / waiting / idle)も追加されました
- **キー入力**: `ui.key` イベントで、プロンプトなどで押されたキーを受け取る、見送る、別の編集操作に置き換える、のいずれかができます
- **状態管理**: `$.fs` と `$.store` に compare-and-set が入りました(`version` / `ifVersion`)。`$.state.set` に `lasts: "transcript"` を指定すると、値が resume・fork・rewind・コンパクションを越えて残ります
- **ツール登録**: `$.tool.register` で、read-only、並行実行して安全か、破壊的か、などの性質を宣言できるようになりました
- **計測**: mod が独自のイベントを OpenTelemetry collector に `claude_code.plugin_event` として送れます。`$.session.usage()` は prompt cache の状態(温まっているか、いつ切れるか、直近のミス理由)を返します
- **検証**: `claude plugin validate` が、mod の実行するコマンドやサーバー(`Runs` リスト)と、mod が登録する名前を出力するようになりました

互換性に影響する変更が2つあります。`/compact` の出力は door `compaction` から `session.append` に届くようになり、door `command` で照合していた mod は動かなくなります。また、`next.origin` に `pluginId` が追加されたため、origin を完全一致で比べているテストは修正が必要です。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### /plugin の Built-in タブ

`/plugin` に Built-in タブが追加され、組み込みプラグインがグループ別に表示されます。組織の設定で強制的にオン・オフされているものも確認できます。端末の進捗バー、`/radio`、スピナーのヒント、スピナーとターン終了時の文言、タブタイトルの busy マークは組み込みプラグインに切り出され、個別にオフにできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### Gateway の spend_limit_reached エラーコード

ユーザーが利用上限に達したときの 429 応答に `error.details.error_code: spend_limit_reached` が含まれるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### Code Mode の OpenTelemetry 対応

OpenTelemetry のトレースを有効にしたセッションでも Code Mode を使えるようになりました。Code Mode のコードが行うツール呼び出しには、それぞれスパンが出力されます。Code Mode で大きな MCP 結果を何度も扱うとメモリ使用量が高くなる問題も修正されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### VS Code 拡張の新 UI 試験版

`claudeCode.newLook` 設定を有効にすると、パネルの新デザインを試せます(ウィンドウの再読み込み後に反映)。他のセッションから保留されたメッセージ用に、Deny・Deliver・Always deliver の各ボタンも追加されました。このほか、フォールバックモデルが応答したことを示す表示が加わり、スクリーンリーダー対応の改善や多数の不具合修正も含まれています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

### サーバーファームウェアの18年前の脆弱性を発見・修正(Anthropic Research)

Anthropic の社内にある未公開の研究モデルが、TianoCore EDK II の PXE ドライバにリモートコード実行(RCE)の脆弱性を見つけました(CVE-2026-97631、CVSS 9.5)。18年前から存在していたもので、Claude が下書きした修正パッチはすでにマージされています。

(入力データにソース URL が含まれていないため、リンクは省略しています)

## コミュニティの反応

### Claude Code v2.1.333 リリース

#### Tips

> CLAUDE.md に書いた「やるな」、settings.json の permissions.deny、PreToolUse フックの3つで、同じ6種類の依頼をどこまで止められるかを比べた検証記事です。Claude Code 2.1.333 の `claude -p` で計90回試しています。公式ドキュメントの「CLAUDE.md は文脈で、強制する設定ではない」という説明を、実際の挙動で確かめています。トーンは中立的・検証寄りです。 — kosuke [CLAUDE.mdの「やるな」は止まるか。deny・hookと同じ操作で90回比べた](https://zenn.dev/kosukeozawa/articles/claude-md-deny-hook-compare)

X/Twitter では、該当する投稿は見つかりませんでした。

### /code-review の REVIEW.md 対応

該当なし

### ワークフローエージェントの個別停止

該当なし

### mod(プラグイン)API の大幅拡張

該当なし

### /plugin の Built-in タブ

該当なし

### Gateway の spend_limit_reached エラーコード

該当なし

### Code Mode の OpenTelemetry 対応

#### Tips

> Claude Code のテレメトリログを ClickHouse に集め、SQL で集計しながら OpenTelemetry や Grafana と組み合わせて可視化する構成を紹介しています。Docker Compose で環境を組む手順付きです。今回の Code Mode 対応に直接触れた記事ではありませんが、テレメトリを活用したい人向けの参考になります。トーンは実践的・好意的です。 — iehohs0716 [ClickHouseにClaude Codeのテレメトリログを集約して可視化した話](https://zenn.dev/syamashita/articles/6229d366dc4908)

### VS Code 拡張の新 UI 試験版

該当なし

### サーバーファームウェアの18年前の脆弱性を発見・修正

該当なし

## ソース

- [Claude Code Releases v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)
- [CLAUDE.mdの「やるな」は止まるか。deny・hookと同じ操作で90回比べた (Zenn)](https://zenn.dev/kosukeozawa/articles/claude-md-deny-hook-compare)
- [ClickHouseにClaude Codeのテレメトリログを集約して可視化した話 (Zenn)](https://zenn.dev/syamashita/articles/6229d366dc4908)
