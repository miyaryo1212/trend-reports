---
title: "Claude Code 2.1.348と経済指数12月版"
summary: "Claude Code v2.1.348では、2.1.347で起きた不具合の修正に加え、/code-reviewと自動メモリの扱いが変わりました。セルフホストランナーには破壊的変更があります。Anthropicからは、Economic Indexの12月レポート、社内のエージェント規模に関する分析、脅威レポートが公開されました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-16

features:
  - "Claude Code v2.1.348 リリース"
  - "/code-review の既定動作変更"
  - "自動メモリの扱い変更"
  - "Consoleキーへの切り替え前に停止"
  - "破壊的変更(セルフホストランナー)"
  - "UserPromptSubmitフックに attachments を追加"
  - "claude -p・パイプ実行の変更"
  - "CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP"
  - "コンテナでのサインアウトがホストにも波及"
  - "OpenTelemetryにサードパーティプラグイン名"
  - "フルスクリーンモードのテキスト選択とリンク"
  - "Artifactツールの容量拡大"
  - "Claude Code for VS Code 新UIの更新"
  - "Claude Code on the web: /memory と会話コピー"
  - "Anthropic Economic Index 12月レポート「Undercurrents」"
  - "Economic Index データを毎月公開"
  - "Anthropic Institute「Evidence from scaling agents at Anthropic」"
  - "脅威レポート(ロシアの偽装リクルート)"
codex_review: "機能追加より、リトライ暴走や停止した処理の再開、認証境界の扱いなど、日々の運用で信頼を削る穴を塞ぐ更新が目立つ。社内4.3万エージェントの話は刺激的だが、外部で再現できる指標やデータが伴わないと、規模の大きさだけが独り歩きしそうだ。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.348 リリース

v2.1.348 が 2026-12-15(UTC)に公開されました。中心は、2.1.347 で入った不具合(リグレッション)の修正です。主な修正は以下のとおりです。

- ゲートウェイやクラウドプロキシが新しい beta ヘッダーを 403 で拒否すると、新しいモデルですべてのメッセージが失敗していた
- 一部の HTTP MCP サーバーで、短時間ネットワークが切れるとツールが消えていた
- ゲートウェイ経由の auto mode で、セッションの途中にゲートウェイが理由を示さない 400 や 422 を返すと、同じメッセージを最大 13 回送っていた
- ゲートウェイの奥にある Claude 以外のモデルが以前の thinking を必要とする場合に、auto mode 以外で再開したセッションが毎回 400 で失敗していた
- Remote Control で、ログインの期限が切れているときにバックグラウンドセッションを削除すると、サインアウトされることがあった

ほかにも、ユーザーが止めたバックグラウンドのコマンド、エージェント、MCP 呼び出しが、アプリの再起動やセッションを開き直したあとに再開してしまう問題などが修正されました。auto mode まわりでは、ターミナル、VS Code、Claude Desktop の Code タブで承認したプランの手順をブロックする問題と、何も削除しない Bash コマンドを危険な削除として拒否する問題が直りました。2.1.346 で入った、フックが `package.json` などに言及しているだけで最初の編集を拒否する問題も修正されています。

Windows では、Git Bash に直接入力されたコマンドでホームフォルダを `rm` しようとすると拒否するチェックが追加されました。ただし、スクリプト、`bash -c`、PowerShell 経由の場合は対象外です。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### /code-review の既定動作変更

ターミナルとクラウドで Opus 5.5 または Fable を max 未満の effort で使う場合、`/code-review` は見落としたバグを探すことを優先し、軽微な指摘を表示しなくなりました。隠れた指摘は `--include-nits` または `--include-pre-existing` で表示できます。また、クラウドセッションで新しい GitHub CLI を使っていると、`/code-review <number>` が指定したプルリクエストではなく、チェックアウト中のブランチをレビューしていた不具合も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### 自動メモリの扱い変更

自動メモリの `MEMORY.md` は、Claude にとって「そのまま従うべき指示」ではなくなりました。厳格なルールは `CLAUDE.md` に書くよう案内されています。あわせて、2.1.341〜2.1.346 で始めた会話で、ユーザーが覚えるよう頼んだパスワードやコードを Claude が自動メモリから削除していた不具合も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### Consoleキーへの切り替え前に停止

VS Code と `claude -p` では、Claude プランで始めた会話が Console の API キーで続こうとすると、その前で止まるようになりました。続けるには、VS Code では `/fork` を使います。`claude -p` では `--fork-session` か `--allow-account-switch` を指定します。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### 破壊的変更(セルフホストランナー)

セルフホストランナーには、以下の破壊的変更があります。

- `--nested-model-access` は 2.1.346 と同じ動作に戻りました。サーバー管理の設定や Anthropic が管理する git の下では、ネストしたモデルアクセスはできません。
- ワークスペースが信頼されていない状態での git の読み取りでは、クローンのフィルターのほとんどを省略します。プレーンな Git LFS は省略の対象外です。このため、diff が失敗したり、実際にはない編集が表示されたりすることがあります。部分クローンでは、完全な fetch が必要になる場合があります。
- 同じ読み取りは、`.git/index` や `.git/objects` のエントリがシンボリックリンクだと失敗します。`timeout` などのプレフィックスの後に続く `git ls-remote` と、Windows での `git ls-remote` は、実行前に確認を求めます。
- 独自の `git` ラッパーを使う場合は、`--exec-path`、`rev-parse`、`config` を許可し、`PATH` と `GIT_*` 変数を引き継ぐ必要があります。

破壊的変更ではありませんが、次の改善も入りました。`spawn-runner` フックのスロットがすべて使用中のときや、Anthropic へ失敗を報告できなかったときを示すオーケストレーターのメトリクスが追加されました。ダウンロードに失敗したリポジトリがディスクに残り続ける問題も修正されています。Gerrit や古い git サーバーが大きなリポジトリを準備している間に `git fetch` が 2 分で切られていた問題は、10 分まで待つように直りました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### UserPromptSubmitフックに attachments を追加

`UserPromptSubmit` フックの入力に `attachments` が追加されました。プロンプトと一緒に送った画像や文書が渡され、画像にはそれぞれファイルパスが付きます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### claude -p・パイプ実行の変更

`claude -p` とパイプでの実行では、パイプで受け取った引数を使うスキルやコマンドの `!` シェル行を自動では実行せず、Claude が実行するかどうかを判断するようになりました。対象は、引数が単語 1 つを超える場合です。信頼できる引数はプロンプトで直接渡すよう案内されています。このほか、managed hook が実行できなかったとき、タイムアウトしたとき、無効な JSON を返したときに、`claude -p` がそのまま処理を続ける場合は stderr に警告が出るようになりました。Windows では、ターミナルでテキストを出力している場合に限られます。また、`claude -p` と `dontAsk` モードでは、許可ルールがあるプログラムを `xargs` 経由では実行できないとき、あきらめずにそのプログラムを直接実行するようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP

環境変数 `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` が追加されました。これを設定すると、`~/.claude.json` が壊れていても `claude -p` は終了せず、最新の正常なバックアップから復元します。あわせて Linux では、`~/.claude.json` 自体は書き込めてもフォルダが読み取り専用(サンドボックスなど)のときに、ファイルが保存されず初回セットアップが繰り返されていた不具合が修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### コンテナでのサインアウトがホストにも波及

`.credentials.json` をマウントしたコンテナでサインアウトすると、ホスト側もサインアウトされ、ホストに保存されたプラグインのシークレットも消去されるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### OpenTelemetryにサードパーティプラグイン名

Claude にサインインしている場合、OpenTelemetry のコスト、トークン、API リクエストのデータに、サードパーティのプラグインとそのスキルの名前が含まれるようになりました。名前を含めたくない場合は `OTEL_LOG_TOOL_DETAILS=0` を設定します。また、IP アドレスで指定したコレクターに、TLS を使った gRPC でエクスポートできなかった不具合も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### フルスクリーンモードのテキスト選択とリンク

フルスクリーンモードに、テキスト選択とリンクを開くためのキーが追加されました。プロンプトが空のときに `Shift+Left` を押すとカーソルが表示され、そこからテキストを選択できます。`Ctrl+]` を押すと、カーソル位置のリンクが開きます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### Artifactツールの容量拡大

Artifact ツールで公開できるページやファイルの上限が 23 MiB に引き上げられました。これまではページとテキストファイルが 16 MiB、それ以外が 15 MiB でした。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### Claude Code for VS Code 新UIの更新

- 新しい見た目では、自分のメッセージが右側の吹き出しで表示されるようになりました。選択したコード、ターミナルの出力、ブラウザのタブは、吹き出しの中にチップとして表示されます。
- auto モードまたは bypass permissions モードで Claude が Bash コマンドを使って変更したファイルも、Review Session Changes に表示されるようになりました(Git リポジトリのみ)。
- 誤ってパーミッションプロンプトに答えてしまう不具合が修正されました。メッセージ欄に数字を入力したとき、チャットをクリックしてから入力して Enter を押したとき、検索欄で Enter を押したときに起きていました([#116867](https://github.com/anthropics/claude-code/issues/116867))。
- ステータスバーで選んだ Python 環境をセッションが無視していた不具合が修正されました。
- サインアウトすると、開いているチャットの Remote Control もオフになるようになりました。サインインし直したあと、`/remote-control` で再びオンにできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### Claude Code on the web: /memory と会話コピー

- 一部のクラウドセッションで `/memory` が使えるようになり、そのセッションが読み込んだ `CLAUDE.md` を確認できます。
- 一部のクラウドセッションと Remote Control セッションに、Copy conversation ボタンが追加されました。長い会話を通常の方法でコピーすると一部のメッセージが抜ける場合に表示されます。
- セルフホスト環境の管理画面では、ランナーが応答しなくなったセッションが Active のまま表示されていましたが、「Runner not responding」と表示されるようになりました。また、ランナーが接続されないまま待機しているセッションや、起動に失敗して再試行を待っているセッションも示されるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)

### Anthropic Economic Index 12月レポート「Undercurrents」

Anthropic が Economic Index の 12 月レポート「Undercurrents」を公開しました。AI の利用が多い業種ほど生産性の伸びが大きいと分析しています。一方で、失業や賃金への目に見える影響はまだ確認されていないとしています。なお、今回の入力データには原文の URL が含まれていません。

### Economic Index データを毎月公開

Economic Index のデータは、今後 Hugging Face で毎月公開されます。公開は各月末から約 45 日後です。データを作るパイプラインを作り直したため、今回のデータからを新しい基準として扱うとしています。なお、今回の入力データには原文の URL が含まれていません。

### Anthropic Institute「Evidence from scaling agents at Anthropic」

Anthropic Institute が「Evidence from scaling agents at Anthropic」を公開しました。Anthropic の社内では、約 4.3 万のエージェントが同時に稼働しているとしています。また、エージェントのチームを大きくしたときの効果を測る指標として「team scaling factor」を示しました。なお、今回の入力データには原文の URL が含まれていません。

### 脅威レポート(ロシアの偽装リクルート)

Anthropic が脅威レポートを公開しました。Claude を使い、ウクライナ戦争に関連して偽装したリクルートを行っていた活動(GTG-23003)のアカウントを停止したとしています。この種の活動に対応するため、専用のポリシーと検知プロセスも導入しました。なお、今回の入力データには原文の URL が含まれていません。

## コミュニティの反応

### Claude Code v2.1.348 リリース

該当なし

### /code-review の既定動作変更

該当なし

### 自動メモリの扱い変更

#### Tips

> Zenn「CLAUDE.md 2026年12月版：何を書き、何を書かないか」: CLAUDE.md には Claude が推測できないことだけを書き、Auto Memory や Hooks に任せられるものとは分けるべきだと整理した記事。12 月 10 日の公開で今回の変更より前だが、「厳格なルールは CLAUDE.md に書く」という今回の方針と同じ方向の考え方を示している(中立)。 — dtakamiya [出典](https://zenn.dev/miyan/articles/claude-md-write-guide-2026)

### CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP

#### Tips

> Qiita「Claude Code で承認した ANTHROPIC_API_KEY は ~/.claude.json に何が残る？」: v2.1.347 で確認した記事。承認した API キーは全体ではなく末尾 20 文字だけが `~/.claude.json` に残る一方、断ったキーや入れ替えた古いキーも消えず、バックアップにも含まれていたと報告している。今回、バックアップから復元する手段が加わったため、バックアップに何が入っているかを把握しておく参考になる(警戒的)。 — supportapp3 [出典](https://qiita.com/supportapp3/items/4b0b9394885eee8a1736)

### その他の機能

上記以外の機能への反応は該当なし。対象は、Console キーへの切り替え前の停止、セルフホストランナーの破壊的変更、UserPromptSubmit フックの attachments、`claude -p` とパイプ実行の変更、コンテナでのサインアウト、OpenTelemetry、フルスクリーンモード、Artifact の容量、VS Code の新 UI、web の `/memory`、Economic Index、Anthropic Institute のレポート、脅威レポートです。

## ソース

- [Claude Code v2.1.348 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
- [CLAUDE.md 2026年12月版：何を書き、何を書かないか — Zenn](https://zenn.dev/miyan/articles/claude-md-write-guide-2026)
- [Claude Code で承認した ANTHROPIC_API_KEY は ~/.claude.json に何が残る？ — Qiita](https://qiita.com/supportapp3/items/4b0b9394885eee8a1736)
