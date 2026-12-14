---
title: "Claude Code 2.1.347で危険なrmを阻止"
summary: "Claude Code v2.1.347が公開され、危険なrmのブロック、/eval-builder(ベータ)、社内IdPでのサインインなどが追加されました。Bash許可ルール、TLS、CLAUDE_CONFIG_DIR、Agent SDKには破壊的変更があります。Claudeアカウントでサードパーティアプリにログインできる機能(ベータ)も新設されました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-15

features:
  - "Claude Code v2.1.347 リリース"
  - "/eval-builder(ベータ)"
  - "Linked Identity: Claudeアカウントでサードパーティアプリにログイン(ベータ)"
  - "危険な rm のブロック"
  - "auto mode でブロックされた操作の許可"
  - "破壊的変更(Bash許可ルール)"
  - "破壊的変更(CLAUDE_CONFIG_DIR/TLS)"
  - "Claude Agent SDK 破壊的変更"
  - "管理設定による社内IdPサインイン"
  - "/code-review の変更"
  - "/desktop・claude --desktop をAPIキー/Consoleユーザーにも開放"
  - "クラウド向けMCP拡張"
  - "Claude Code on the web: 個人クラウド環境を無効化するOwner設定"
  - "プランモードの変更"
  - "/remote-control <message>"
  - "ログアウト時にMCPのログインを失効"
  - "アカウント/組織が切り替わる前の確認"
  - "Claude Code for VS Code 新UIの強化"
  - "Artifactツールの検索"
codex_review: "便利機能の束というより、実行権限と認証の境界を締め直すリリースとして評価したい。危険なrm対策は地味だが、許可ルールや設定の破壊的変更も多く、現場では安全性と移行負荷が同時に問われそうだ。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.347 リリース

2026-12-14(UTC)に v2.1.347 が公開されました。前回レポートで扱った v2.1.346 の次の版で、新機能、破壊的変更、多数の不具合修正を含みます。主な項目は以下のとおりです。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### /eval-builder(ベータ)

`/eval-builder` が追加されました(有料の Claude プランでベータ提供)。過去のプルリクエストで `/code-review` を試し、`REVIEW.md` の変更で結果が良くなるかを確かめられます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### Linked Identity: Claudeアカウントでサードパーティアプリにログイン(ベータ)

「Claudeでサインイン」として、Claude アカウントでサードパーティのアプリにログインできる認証機能(ベータ)と、その利用規約が新設されました。発効日は 12月14日です。今回の入力データには詳しい仕様や原文の URL が含まれていないため、ここでは概要だけを記載します。

### 危険な rm のブロック

macOS、Linux、WSL で、ホームフォルダ、ディスク全体、最上位のシステムフォルダを `rm` で削除しようとすると、スクリプト経由でも拒否するチェックが追加されました。セルフホストランナーと一時的な設定フォルダでは働きません。このチェックに合わせて Claude の `PATH` も変わりました。Bazel 8 以前を使っていて、ユーザーと Claude が交互にビルドすると再ビルドが起きる場合は、`--action_env=PATH=<your PATH>` と `--host_action_env=PATH=<your PATH>` を設定する必要があります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### auto mode でブロックされた操作の許可

auto mode がブロックした操作が原因で Claude が止まったとき、その操作を許可するプロンプトが表示されるようになりました。ターミナルでは、コマンドに対して `ctrl+x y` で常に許可、`ctrl+x o` で 1 回だけ許可できます。また、auto mode が許可を判断するときにユーザーの発言を無視していた不具合も修正されました。対象は、実行中のサブエージェントへの指示、ターミナルでプロンプトやプランを断ったとき、ゲートウェイ経由で Claude の質問に答えたときです。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### 破壊的変更(Bash許可ルール)

`Bash(rm *)` や `Bash(sed *)` などの許可ルールは、`xargs` から実行されるコマンドには効かなくなりました。該当するコマンドは確認を求めるようになり、`claude -p` では拒否されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### 破壊的変更(CLAUDE_CONFIG_DIR/TLS)

- `CLAUDE_CONFIG_DIR` を設定すると、`~/.claude` の指示を読み込まなくなりました。引き続き使うには、そのフォルダの `CLAUDE.md` に `@~/.claude/CLAUDE.md` を追加し、`rules` を `~/.claude/rules` にリンクします。
- TLS では、信頼済みのルート証明書や中間証明書のうち、認証局(CA)として指定されていないものや、別の用途に限定されているものを拒否するようになりました。該当する証明書は再発行し、古いコピーを削除する必要があります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### Claude Agent SDK 破壊的変更

Agent SDK アプリと Claude Code GitHub Actions では、`$` や括弧などのシェル構文を含む読み取り専用の Bash コマンドにも、アプリ側の許可か `Bash` 許可ルールが必要になりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### 管理設定による社内IdPサインイン

デバイス管理を通じた会社のサインインに対応しました。管理設定で `inferenceIdpOidc` と `ANTHROPIC_BASE_URL` を配布すると、`apiKeyHelper` スクリプトを用意しなくても、社内の ID プロバイダー(IdP)でサインインできます。あわせて、Enterprise Admin Console のサインインが切れる 7 日前から警告が出るようになりました。警告は起動時、`claude -p` の stderr、`claude auth status` の日付表示で確認できます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### /code-review の変更

- 対象を指定せずに実行すると、Graphite や git-town のスタックでは現在のブランチだけをレビューするようになりました。スタック全体をレビューするには `/code-review origin/main...HEAD plus uncommitted changes` を使います。
- 指摘のうち、セキュリティに関するものと `REVIEW.md` に関するものにラベルが付くようになりました。ラベルのない指摘はすべて重要という扱いになったため、「Important」ラベルは廃止されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### /desktop・claude --desktop をAPIキー/Consoleユーザーにも開放

API キーまたは Console アカウントでサインインしている場合も、`/desktop` と `claude --desktop` を使えるようになりました。`/desktop` はセッションを Claude Desktop にコピーする前に確認を求めます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### クラウド向けMCP拡張

- Bedrock、Vertex、Foundry などのクラウドでも、MCP サーバー由来のスキル(ベータ)を使えるようになりました。管理者が管理設定で `disableDirectMcpSkills` を `false` にした場合に有効になります。`claude -p` では使えません。
- MCP タスク(時間のかかるツール呼び出し)を、次の場面でも使えるようになりました。フォーク、VS Code と Claude Desktop のサブエージェント、Bedrock・Vertex・Foundry 上の両アプリです。`CLAUDE_CODE_DISABLE_MCP_TASKS=1` で無効にできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### Claude Code on the web: 個人クラウド環境を無効化するOwner設定

Team と Enterprise プランに Owner 用の設定が追加されました。個人のクラウド環境をオフにし、メンバーが組織で共有された環境でしか新しいセッションを始められないようにできます。また、クラウドセッションで Claude が複数のファイルを一度に送ったときに使える「Download all」ボタンも追加されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### プランモードの変更

ユーザーの要望がはっきりしないとき、プランモードは計画を立てる前に確認を求めることが増えました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### /remote-control <message>

`/remote-control <message>` は、Remote Control をオンにしたうえで、そのメッセージを Claude に送るようになりました。セッションに名前を付けるには `/rename` を使います。`/remote-control off` で Remote Control をオフにできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### ログアウト時にMCPのログインを失効

`/logout` と `claude auth logout` は、可能な範囲で、最近使った MCP サーバーのログインを失効させるよう各サーバーに依頼するようになりました。サーバーによっては、ほかのコンピューターでもサインアウトされます。失効できなかった MCP サーバーのログインは、警告で名前が表示されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### アカウント/組織が切り替わる前の確認

VS Code とバックグラウンドセッションで、会話を始めたときとは別のアカウントや組織で続けようとすると、その前に確認のプロンプトが出るようになりました(順次展開中)。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### Claude Code for VS Code 新UIの強化

- `claudeCode.transcriptWidth` 設定(narrow / medium / wide)が追加されました。新しい UI は、既定で広いタブの幅をより多く使うようになりました。
- 圧縮された会話を開き直したときや、非常に長い会話で、以前のメッセージを表示する「Show older messages」ボタンが追加されました。
- 新しい UI のセッション履歴に削除ボタンが付き、プロンプトキャッシュの残り時間(分)も表示されるようになりました。
- 長いセッションの表示と切り替え、検索、`@` 後のファイル一覧が速くなりました。ファイル一覧は入力に合わせて更新されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

### Artifactツールの検索

Claude の Artifact ツールに検索機能が追加され、Claude がタイトルでアーティファクトを探せるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)

## コミュニティの反応

### Claude Code v2.1.347 リリース

#### ネガティブ

> Pro/Max でバックグラウンドの事前圧縮が既定でオンになり、5 時間の利用上限に達する前にクォータを無駄に使い、コードの細かい内容も失われると不満を述べている(批判的)。 — @Jiao669 [出典](https://x.com/Jiao669/status/2132581787788320907)

#### Tips

> Sonnet をメインにし、Haiku のサブエージェント 3 体(検索・grep・監査)と Opus のアドバイザーを組み合わせて、トークン消費を抑えるセットアップ手順を共有している(中立〜好意的)。 — @melfoy_work [出典](https://x.com/melfoy_work/status/2132579618548842840)

> Qiita「Claude Code の settings.local.json は git に入る？」: 「don't ask again」で保存されるルールのファイルが git にどう扱われるかを、v2.1.347 で確認した記事。グローバルの除外設定に無視の行が足される一方、別の HOME からは `git add -A` で入ってしまうこと、すでに追跡されているファイルにはルールが保存されないことを報告している。 — @supportapp3 [出典](https://qiita.com/supportapp3/items/9adc2720b3669964a661)

> Zenn「『今後は聞かないで』を押したら、APIキーが配布物に紛れ込んだ ―― Claude Codeの承認保存に潜む罠」: 承認を保存する機能が、配布物に API キーが混ざる原因になりうると注意を促す記事(警戒的)。 — こたこた博 [出典](https://zenn.dev/kotakotahiro/articles/8883721b314816)

### /eval-builder(ベータ)

該当なし

### Linked Identity: Claudeアカウントでサードパーティアプリにログイン(ベータ)

該当なし

### 危険な rm のブロック

#### ポジティブ

> ホームフォルダやディスク全体の `rm` がスクリプト経由でもブロックされるようになり、誰かの「最悪の午後」を防げる安全策だと好意的に紹介している。 — @MaxMiLL [出典](https://x.com/MaxMiLL/status/2132573233731838260)

> 2.1.347 で auto mode の `rm` ブロックが強化され、ブロック時に許可プロンプトが出るようになった点を挙げ、「まずこれを使いたい」と評価している。 — @cryptojezuz [出典](https://x.com/cryptojezuz/status/2132567333248082404)

#### ネガティブ

> 危険な `rm` を許してしまう環境変数の設定について警告し、保護が意図せず回避されうることに注意を促している(慎重)。 — @ericwang42 [出典](https://x.com/ericwang42/status/2130150143181938779)

#### Tips

> Claude Code が実行する前に `rm -rf` をブロックする、35 行の bash フックスクリプトを自作して紹介している。モデルが何を指定しても事前に防げるという。 — @enzovalley9 [出典](https://x.com/enzovalley9/status/2131405757513965635)

### auto mode でブロックされた操作の許可

#### Tips

> 2.1.347 でホームフォルダへの `rm` を auto mode がブロックするチェックが加わり、止められた操作は `ctrl+x y` で常に許可できるようになったと紹介している(中立)。 — @mio_ai_techo [出典](https://x.com/mio_ai_techo/status/2132581975148138943)

### 破壊的変更(Bash許可ルール)

該当なし

### /remote-control <message>

#### Tips

> Zenn「【Claude Code Remote Control】通勤中に働く分身」: 2.1.340 の時点で、iPhone の Claude アプリから Remote Control を使う方法を解説した記事。今回の `/remote-control <message>` の変更より前の版を対象にしている。 — UG-bat [出典](https://zenn.dev/upgradetech/articles/3fc9b899552c25)

### その他の機能

上記以外の機能(破壊的変更(CLAUDE_CONFIG_DIR/TLS)、Agent SDK の破壊的変更、社内 IdP サインイン、/code-review、/desktop、クラウド向け MCP 拡張、web の Owner 設定、プランモード、ログアウト時の MCP ログイン失効、アカウント切り替え前の確認、VS Code 新 UI、Artifact 検索)への反応は、該当なし。

## ソース

- [Claude Code v2.1.347 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
- [Claude Code の settings.local.json は git に入る？ — Qiita](https://qiita.com/supportapp3/items/9adc2720b3669964a661)
- [「今後は聞かないで」を押したら、APIキーが配布物に紛れ込んだ — Zenn](https://zenn.dev/kotakotahiro/articles/8883721b314816)
- [【Claude Code Remote Control】通勤中に働く分身 — Zenn](https://zenn.dev/upgradetech/articles/3fc9b899552c25)
