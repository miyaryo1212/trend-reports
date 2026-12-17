---
title: "Claude Conjectures発表とClaude Code 2.1.352"
summary: "AnthropicがClaude Conjecturesを発表しました。Claudeが生成した生物学の仮説をカタログとして公開し、その検証研究に最大1億ドルを助成します。Claude Code v2.1.352では、スタックされたブランチの一括レビュー、MCPツールのパラメータ単位の権限ルール、Google Cloudでのfast modeなどが追加され、リグレッションも多数修正されました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-18

features:
  - "Claude Conjectures"
  - "Claude Code v2.1.352 リリース"
  - "/code-review --stack"
  - "Google Cloud(Anthropic管理)でのfast mode"
  - "MCPツールのパラメータ単位の権限ルール"
  - "pluginRedirects 管理設定"
  - "/diff のマルチリポジトリ対応"
  - "/code-review の既定挙動変更"
  - "プロキシ経由リクエストのパス変更"
  - "sandbox.network.allowLocalPorts"
  - "/claude-api スキルにRust追加"
  - "OTEL_LOG_TOOL_NAMES"
  - "Claude Tag(Slack)の!effort指定"
  - "Artifactツールの上限拡大"
  - "XAAサインインの削除"
  - "Claude Code v2.1.351 リリース"
codex_review: "Claude Conjecturesは、仮説の提示から検証資金までつなぐ点で、生成AIを科学に持ち込む本気度が見える。一方、Codeの大量修正は派手な新機能より信頼性の課題を浮き彫りにしており、特にデータ消失系は軽く扱えない。"
codex_importance: 4
---

## 公式アップデート

### Claude Conjectures

Anthropic が「Claude Conjectures」を発表しました。Claude のエージェント群が公開されている科学データから生成した数百件の生物学的仮説を、カタログとして公開する取り組みです。あわせて、これらの仮説を検証する研究に総額で最大 1 億ドルを助成します。1 件あたりの助成は、12 万ドルの資金と 10 万ドル分の Claude クレジットです。Qiita の紹介記事によると、2026 年 12 月 17 日に Anthropic の Research ページ(Science カテゴリ)に掲載されました。今回の入力データには、原文の URL が含まれていません。

### Claude Code v2.1.352 リリース

v2.1.352 が 2026-12-17(UTC)に公開されました。新機能と仕様変更は、このあとの各項目で説明します。修正の多くは 2.1.333〜2.1.349 で入った不具合(リグレッション)と、データ消失に関わる問題です。主な修正は次のとおりです。

- `/compact` の後に別のサイトを開くよう頼むと、Claude in Chrome が入力途中のページを置き換えてしまうことが増えていた(2.1.349 のリグレッション)
- ホームフォルダが git リポジトリの場合、その配下で git コマンドを実行するたびに確認を求められていた。現在は、確認プロンプトにリポジトリを信頼するためのコマンドが表示され、それを実行すれば確認が止まります(2.1.349 のリグレッション)
- `CLAUDE_CODE_SHELL` が素の `sh` を起動するラッパースクリプトの場合に、Bash の出力に `builtin: not found` が出ていた(2.1.348 のリグレッション)
- `X=1; ls` のようにシェル変数を設定するコマンドで、セッションの序盤に一時的に許可を求められていた。`-p` では拒否されていた(2.1.333 のリグレッション)
- ヘッドレス、SDK、クラウドの各セッションで、再開時にそれまでの会話が失われていた
- Linux と WSL で、worktree を削除すると、その中にマウントしたディスクやフォルダのファイルまで削除されていた
- `claude purge` で `my-app` を対象にすると、`my_app` のようにパスが似た別プロジェクトのセッションまで削除されていた
- npm での更新中にダウンロードが途切れると、動いていた Claude Code が起動しない版に置き換わっていた
- `claude -p` の結果に Claude の回答の最後の部分しか入らなかった。回答が thinking で終わる場合は何も入らなかった([#117290](https://github.com/anthropics/claude-code/issues/117290)、[#117229](https://github.com/anthropics/claude-code/issues/117229))
- 使用量の上限がリセットされたときや、ワークフローを再開したときに、ワークフローのエージェントが最初からやり直していた。現在は中断した位置から続けられます
- 非常に長いセッションで、コンパクションのたびにツール呼び出しの一覧が保存され、トランスクリプトが数 GB に膨らみ、再開も遅くなっていた
- Claude Desktop のセッションが `~/.claude.json` のサインイン中アカウントを上書きし、同じマシンのターミナルや VS Code のセッションが別のアカウントや組織に切り替わることがあった
- `ANTHROPIC_BASE_URL` で指定したゲートウェイが最新モデルを拒否すると、Default、`opus`、`sonnet` が毎ターン失敗していた。現在は 1 つ前のモデルに切り替わります
- 新しいメッセージで割り込んだときに、メール送信などのコネクタの操作を Claude が繰り返すことがあった
- `/` メニューに、日本語、中国語、韓国語、キリル文字、アクセント付きの文字でコマンド名やスキル名を入力すると、メニューが閉じていた

このほかの変更は次のとおりです。

- auto mode は、安全チェックが危険と判定した再帰削除を、ask ルールの対象になっていてもブロックするようになりました
- サブエージェントの数が多いときなどにバックグラウンドへ移るコマンドについて、移ったコマンドでは `PostToolUse` フックが受け取る結果が「出力なしの成功」になります
- Claude Desktop の Claude タブでサードパーティプロバイダーを使う場合、Sonnet 5.5 と Haiku 5.5 の auto-compact のウィンドウが 1M から 500K になりました。管理者は `autoCompactWindow` で変更できます
- self-hosted runner では、破壊的な変更が 2 点あります。ログの文言が変わったため、アラートの条件を更新する必要があります。また、workspace trust が有効なとき、`EnterWorktree` はサブモジュールや、セッション開始時に含まれていなかったリポジトリを拒否するようになりました

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### /code-review --stack

`/code-review --stack` が追加されました。あるブランチと、その下に積まれている(スタックされた)ブランチを 1 回でまとめてレビューし、指摘をブランチごとに分けて表示します。`--comment` を付けると、各指摘はそのブランチのプルリクエストに投稿されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### Google Cloud(Anthropic管理)でのfast mode

Claude Models on Google Cloud(Anthropic 管理)で、fast mode(`/fast`)が使えるようになりました。対象は Opus 5.5 と最新の Fable で、Claude Desktop では使えません。fast mode のリクエストが拒否された場合は、通常の速度に戻ります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### MCPツールのパラメータ単位の権限ルール

settings ファイルの deny ルールと ask ルールで、MCP ツールの特定の 1 パラメータを条件に指定できるようになりました。たとえば `mcp__github__create_pull_request(repo:acme*)` と書けば、`repo` が `acme` で始まる呼び出しだけを対象にできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### pluginRedirects 管理設定

管理設定 `pluginRedirects` が追加されました。組織は、利用者が使っているプラグインを、組織が管理するマーケットプレイスにある検証済みのコピーへ切り替えられます。切り替え後も、有効か無効かの状態と、秘密情報以外のオプションは引き継がれます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### /diff のマルチリポジトリ対応

`/diff` に、セッションで扱うリポジトリごとのタブが追加されました。`/add-dir` で追加したリポジトリもタブとして表示されます。複数のリポジトリを含むフォルダでセッションを始めた場合にも対応しました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### /code-review の既定挙動変更

`claude -p` と VS Code で、モデルが Opus 5.5 または Fable、effort が max 未満の場合の `/code-review` の既定の動作が変わりました。見落としているバグを探すことを重視し、軽微な指摘は表示しません。軽微な指摘を表示するには `--include-nits` を、既存コードの指摘を表示するには `--include-pre-existing` を付けます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### プロキシ経由リクエストのパス変更

カスタム証明書や TLS 設定を使っている Pro、Max、Ultra のセッションでは、一部のモデルリクエストが `/v1/messages/` 配下のパスに送られるようになりました。2027 年 1 月 5 日以降は、プロキシやカスタム CA を経由するすべての有料サブスクリプションで、同様に一部のリクエストが `/v1/messages/` 配下に送られます。プロキシのルールは、`/v1/messages` を前方一致で許可するよう更新する必要があります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### sandbox.network.allowLocalPorts

`sandbox.network.allowLocalPorts` が追加されました。macOS のサンドボックス内で実行するコマンドから、指定した localhost のポートに接続できるようになります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### /claude-api スキルにRust追加

`/claude-api` スキルが Rust に対応しました。Rust のプロジェクトでは、Claude が cURL を提案する代わりに、Anthropic SDK for Rust を使います。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### OTEL_LOG_TOOL_NAMES

環境変数 `OTEL_LOG_TOOL_NAMES` が追加されました。設定すると、OpenTelemetry の tool、`skill_activated`、`plugin_loaded` の各イベントに、MCP、スキル、プラグインの名前が記録されます。ツールへの入力は記録されません。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### Claude Tag(Slack)の!effort指定

Slack の Claude Tag で、Claude をメンションするときに `!effort` とレベルを書くと、そのスレッドでの effort を指定できるようになりました(例: `!effort xhigh`)。また、アクセスバンドルの許可ドメインにパスのパターンを指定できるようになり、管理者はドメイン内の一部のパスだけを許可できます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### Artifactツールの上限拡大

Artifact ツールで公開できるページとファイルのサイズの上限が、23 MiB から 32 MiB に引き上げられました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### XAAサインインの削除

MCP サーバー向けの実験的なサインイン方式 `CLAUDE_CODE_ENABLE_XAA` が削除されました。関連する `claude mcp xaa`、`--xaa`、`oauth.xaa`、`xaaIdp` もなくなります。これらのサーバーには、今後は `/mcp` から通常の OAuth でサインインします。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

### Claude Code v2.1.351 リリース

v2.1.351 が 2026-12-16(UTC)に公開されました。リリースノートには「Bug fixes and reliability improvements」とだけ書かれています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)

## コミュニティの反応

### Claude Conjectures

#### Tips

> Qiita「Claude Conjectures発表：生物学の発見候補を公開、最大1億ドル助成」: 2026 年 12 月 17 日に Anthropic の Research ページに掲載された発表の要点を、日本語で整理した紹介記事(中立)。 — picnic [出典](https://qiita.com/picnic/items/d167eef827b6ea98335f)

X での個人ユーザーの反応は該当なし。

### Claude Code v2.1.352 リリース

#### Tips

> Qiita「Claude Code はリポの .claude/settings.json に書かれた apiKeyHelper を、対話では信頼の Yes まで動かさなかったが、claude -p では確認なしに動かし、自分の helper の代わりに使った（Claude Code 2.1.352で確認）」: v2.1.352 で、リポジトリの `.claude/settings.json` に書かれた apiKeyHelper がどう扱われるかを検証した記事。対話モードでは、フォルダを信頼すると答えるまで実行されなかった。一方 `claude -p` では確認なしに実行され、自分で設定した helper の代わりに使われたと報告している(警戒的)。 — supportapp3 [出典](https://qiita.com/supportapp3/items/4d3bed0954d9a7f58b70)

### MCPツールのパラメータ単位の権限ルール

#### ポジティブ

> v2.1.352 で、MCP ツールの 1 つのパラメータ単位で deny や ask のルールを設定できるようになり、対象のリポジトリをパターンで絞り込めるのが便利(好意的)。 — @youngbishkekio [出典](https://x.com/youngbishkekio/status/2133646826850955309)

> MCP のパラメータごとの deny と ask を settings ファイルで扱えるようになった。プルリクエストを作るツール全体をオフにしなくても、特定のリポジトリだけを制御できるのが良い変更(好意的)。 — @SlavaOPs [出典](https://x.com/SlavaOPs/status/2133651491449680019)

#### ネガティブ

該当なし

#### Tips

> CLAUDE.md に書いた「never」系のルールは、settings.json の `permissions.deny` に移すと確実に守らせられる(例: `Bash(git push *)` やファイルパスの指定)(中立)。 — @arijitghosh02 [出典](https://x.com/arijitghosh02/status/2131411551479341319)

> deny の設定を使うと、許可プロンプトを自動で拒否させられる。ヘッドレス実行で allow ルールと組み合わせると、バックグラウンドの作業が安定する(中立)。 — @AverageAiBro [出典](https://x.com/AverageAiBro/status/2131503541999276059)

### その他の機能

上記以外の機能への反応は該当なし。対象は、`/code-review --stack`、Google Cloud での fast mode、`pluginRedirects`、`/diff` のマルチリポジトリ対応、`/code-review` の既定挙動の変更、プロキシ経由リクエストのパス変更、`sandbox.network.allowLocalPorts`、`/claude-api` の Rust 対応、`OTEL_LOG_TOOL_NAMES`、Claude Tag の `!effort`、Artifact の上限拡大、XAA の削除、v2.1.351 です。

## ソース

- [Claude Code v2.1.352 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
- [Claude Code v2.1.351 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
- [Claude Conjectures発表：生物学の発見候補を公開、最大1億ドル助成 — Qiita](https://qiita.com/picnic/items/d167eef827b6ea98335f)
- [Claude Code はリポの .claude/settings.json に書かれた apiKeyHelper を…（Claude Code 2.1.352で確認） — Qiita](https://qiita.com/supportapp3/items/4d3bed0954d9a7f58b70)
- [@youngbishkekio の投稿 — X](https://x.com/youngbishkekio/status/2133646826850955309)
- [@SlavaOPs の投稿 — X](https://x.com/SlavaOPs/status/2133651491449680019)
- [@arijitghosh02 の投稿 — X](https://x.com/arijitghosh02/status/2131411551479341319)
- [@AverageAiBro の投稿 — X](https://x.com/AverageAiBro/status/2131503541999276059)
