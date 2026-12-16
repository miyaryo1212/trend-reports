---
title: "Claude Code 2.1.349とMCPイベント購読"
summary: "Claude Code v2.1.349で、MCPサーバーのイベント購読(ベータ)、Claude Platformプラグイン、サブエージェント同時実行上限の引き上げが入り、サンドボックスとgit操作の挙動も変わりました。Anthropicからは、独立評価者に関する政策原則が公表され、Model Hardware StandardにはArmが参加しました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-17

features:
  - "Claude Code v2.1.349 リリース"
  - "MCPサーバーのイベント購読"
  - "Claude Platformプラグイン"
  - "サンドボックスのネットワーク許可プロンプト変更"
  - "サブエージェント同時実行上限の引き上げ"
  - "サンドボックス・git操作の挙動変更"
  - "Claude Design終了に伴う変更"
  - "CLAUDE_CODE_WEB_SEARCH_MODEL"
  - "MCP/コネクタ認証のサインインプロンプト"
  - "バックグラウンドコマンドの継続"
  - "Claude Code v2.1.350 リリース"
  - "Model Hardware Standard: Armが共同開発者に参加"
  - "独立評価者を組み込むための政策原則"
codex_review: "MCPのイベント購読は、ポーリング中心のツール連携を変える芽として面白いが、ベータ段階ではまだ実装者向けの一歩だ。今回の大半は信頼性修正と権限挙動の調整で、派手な能力競争より日々のエージェント運用を整える更新に見える。"
codex_importance: 2
---

## 公式アップデート

### Claude Code v2.1.349 リリース

v2.1.349 が 2026-12-16(UTC)に公開されました。新機能に加えて、2.1.347 と 2.1.348 で入った不具合(リグレッション)を修正しています。主な修正は以下のとおりです。

- 10,000 文字を超える Bash コマンドで、コミットメッセージなどのクォートされた heredoc に `deny` や `ask` ルールのコマンド名が含まれているだけで、ブロックされたり確認を求められたりしていた(2.1.347 のリグレッション)
- Amazon Bedrock と Google Cloud の Agent Platform で、Opus モデルが使えず、さらに `deniedModels` で Sonnet をブロックしているとメッセージが失敗していた(2.1.348 のリグレッション)
- サンドボックスが有効なとき、ダブルクォートのシェルエイリアス内の `$PWD` が `/` に展開されていた。現在は空のフォルダになります。カレントフォルダを使いたい場合はシングルクォートにします(2.1.348 のリグレッション)
- Claude Code が強制終了またはクラッシュしたセッションを再開すると、同じコマンドや編集をもう一度実行することがあった。現在は、すでに実行済みの可能性があることが Claude に伝わります
- `é` のように書かれた Unicode エスケープが、ファイル、編集、コマンドの中で実際の文字に変換されていた
- アイドル時のコンパクションをオフにしていても、戻ってきたときに長い会話が要約に置き換えられていた([#108089](https://github.com/anthropics/claude-code/issues/108089))
- アイドル状態のプロンプトで Ctrl+C を押すと、バックグラウンドエージェントが完全に止まっていた。現在は、頼めば Claude が再開できます(`claude --resume` の後も可)
- サブエージェントが、同時に取得した複数のウェブページの内容を混同していた
- 不正な形式のツールが 1 つあるだけで、MCP サーバーのツールがすべて失われていた(Bedrock、Vertex、Foundry、API キー利用時、最新の MCP プロトコルのサーバー)
- macOS で、蓋を閉じた MacBook が短時間スリープ解除されるたびに同じ長いリクエストを再送し、夜のうちに使用量を消費したうえでターンが失敗していた
- Linux で、Claude Code がシステムのファイル監視の上限を使い切り、開発サーバーなどが「No space left on device」で停止していた

ほかに、`/code-review` に `--fixx` のような誤ったフラグを渡したときに、そのフラグ名と有効なフラグの一覧を表示するようになりました。OpenTelemetry では、停止またはリトライされた応答などで `api_request` イベントが出ていなかった問題が直りました。`cost_usd` は試行ごとに別のイベントとして記録されるようになったため、合計を出すにはすべてのイベントを足し合わせる必要があります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### MCPサーバーのイベント購読

MCP サーバーからのイベントを購読できるようになりました。Pro、Max、Ultra でオプトインのベータとして提供されます。ドキュメントは https://code.claude.com/docs/en/mcp にあり、フィードバックは GitHub Issues で受け付けています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### Claude Platformプラグイン

開発中に Claude API のドキュメントを検索できる組み込みプラグイン「Claude Platform」が追加されました。Pro、Max、Ultra の対話型ターミナルセッションで使え、`/plugin` からオフにできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### サンドボックスのネットワーク許可プロンプト変更

サンドボックスでのネットワーク許可の流れが変わりました。許可していないサイトに接続するコマンドは、その場ですぐ失敗します。ターンが終わったあとにカードが表示され、`Ctrl+X O` でこのセッションに限り許可、`Ctrl+X Y` で常に許可できます。許可すると Claude がコマンドを再試行します。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### サブエージェント同時実行上限の引き上げ

1 セッションで同時に動かせるサブエージェントの既定の上限が、20 から 64 に引き上げられました。メモリが 4 GB 以下の環境では 32 です。別の値にしたい場合は `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` で指定します。関連して、サブエージェントが自分で起動したバックグラウンドエージェントを止められなかった問題も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### サンドボックス・git操作の挙動変更

- macOS と Linux のサンドボックスセッションでは、シェルの起動ファイルを空のフォルダで実行するようになりました。このため、プロジェクトだけで定義したエイリアスや関数は読み込まれません。Claude Desktop では変数も読み込まれないため、settings の `env` で設定します。
- シェルがコマンドごとに `.zshenv` のような起動ファイルを読む設定の場合、変数を設定する Bash コマンドをサンドボックスの外で実行する前に確認を求めます。`claude -p` では拒否します。
- macOS、Linux、WSL で、末尾がスペースのサンドボックスパスの扱いが変わりました。`allowRead` と `allowWrite` は、スペースを含めた名前そのものだけを開きます。余分なスペースは削除するよう案内されています。
- Claude が実行する `git status`、`diff`、`log` は、実行前に確認を求めるようになりました。auto mode は例外ですが、リポジトリ内のサブフォルダだけを信頼している場合は確認が出ます。リポジトリのトップフォルダを信頼するか、ホームがリポジトリなら `--add-dir ~` を使います。
- Windows の auto mode では、`git` が Cygwin や MSYS2 のものだと、未コミットの作業があるとみなすようになりました。確認させたい場合は、`PATH` で Git for Windows を先に置きます。
- `sandbox.autoAllowBashIfSandboxed` が有効なとき、サンドボックス内の Monitor ツールのコマンドが毎回許可を求めていた問題が修正されました。今後は Bash と同じ許可ルールに従いますが、確認を求める場合も一部残ります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### Claude Design終了に伴う変更

単体の Claude Design が終了したため、`/design-login`、`/design consent`、`/design revoke` が削除されました。`/design-sync` の公開先は Design System アーティファクトだけになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### CLAUDE_CODE_WEB_SEARCH_MODEL

環境変数 `CLAUDE_CODE_WEB_SEARCH_MODEL` が追加されました。Web 検索の実行と結果の要約に使うモデルを選べます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### MCP/コネクタ認証のサインインプロンプト

ツールの呼び出し中に MCP サーバーや claude.ai コネクタが認証を求めた場合、サインインを促すプロンプトが表示されるようになりました。あわせて、MCP のサインイン時にサーバーが指定したスコープを要求していなかったため、取得したトークンをサーバーが拒否することがあった問題も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### バックグラウンドコマンドの継続

- クラウド、`-p`、Agent SDK のセッションでは、バックグラウンドコマンドが 2 時間の上限に達したあとも、Claude が長いジョブを待ち続けたり、再開したりできるようになりました。
- メモリ不足で止まったバックグラウンドコマンドを、Claude が再起動して待ち続けたり、ジョブを再開したりできるようになりました。
- 長い `sleep` を含むコマンドは、ブロックされずに実行されるようになり、これがすべてのプロバイダーに広がりました。タイムアウトに達したときか、ユーザーがメッセージを送ったときにバックグラウンドへ移ります。このようにバックグラウンドへ移ったコマンドでは、`PostToolUse` フックが受け取る出力がほとんどなくなります。`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` を設定すると避けられますが、バックグラウンドタスクはすべて無効になります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)

### Claude Code v2.1.350 リリース

v2.1.350 が 2026-12-16(UTC)に公開されました。リリースノートには「Bug fixes and reliability improvements」とだけ書かれています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)

### Model Hardware Standard: Armが共同開発者に参加

AI エージェントが物理デバイスを操作するための仕様 Model Hardware Standard(MHS)に、Arm が共同開発者として加わりました。対応範囲は、デバイスのフリートや低消費電力チップにも広がります。オープンソース化の準備も進めているとしています。なお、今回の入力データには原文の URL が含まれていません。

### 独立評価者を組み込むための政策原則

Anthropic が、フロンティア AI 企業の内部に独立検証機関(IVO)を置く制度の法制化に向けて、7 つの原則を示しました。2027 年中の立法を呼びかけています。なお、今回の入力データには原文の URL が含まれていません。

## コミュニティの反応

### Claude Code v2.1.349 リリース

#### ポジティブ

> MCP Events のベータで、サーバーからクライアントへ SSE 経由のプッシュ通知を送れるようになり、エージェント同士のリアルタイム連携(A2A)を組みやすくなったと実感している(好意的)。 — @SaidAitmbarek [出典](https://x.com/SaidAitmbarek/status/2133278704251887742)

#### ネガティブ

該当なし

### MCPサーバーのイベント購読

#### ポジティブ

> MCP サーバーのイベントを購読すれば、エージェントがイベントに自動で反応できる。ポーリングしなくても、バージョン更新などをすぐに検知できるのが便利(好意的)。 — @dani_avila7 [出典](https://x.com/dani_avila7/status/2132970520526426183)

#### Tips

> v2.1.349 以降で `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1` を設定すると、MCP サーバーのライブイベントを購読できる。API ドキュメント検索プラグイン(Claude Platform)と一緒に使うこともできる(中立)。この環境変数は投稿者の報告によるもので、リリースノートには書かれていない。 — @AIphaMeow [出典](https://x.com/AIphaMeow/status/2133273437984739671)

### Claude Code v2.1.350 リリース

#### Tips

> Qiita「Claude Code の apiKeyHelper のキーは手元に残らなかったが、ANTHROPIC_API_KEY と併用すると1回の要求に2種類のキーが載った（Claude Code 2.1.350で確認）」: v2.1.350 で apiKeyHelper の挙動を検証した記事。apiKeyHelper で渡したキーは手元に残らなかった一方、`ANTHROPIC_API_KEY` と併用すると、1 回のリクエストに 2 種類のキーが載ったと報告している(警戒的)。 — supportapp3 [出典](https://qiita.com/supportapp3/items/1bcbac0f9fb593161f2d)

### その他の機能

上記以外の機能への反応は該当なし。対象は、Claude Platform プラグイン、サンドボックスのネットワーク許可プロンプト、サブエージェント同時実行上限、サンドボックスと git 操作の挙動変更、Claude Design 終了に伴う変更、`CLAUDE_CODE_WEB_SEARCH_MODEL`、MCP/コネクタ認証のサインインプロンプト、バックグラウンドコマンドの継続、Model Hardware Standard、独立評価者に関する政策原則です。

## ソース

- [Claude Code v2.1.349 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)
- [Claude Code v2.1.350 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)
- [@SaidAitmbarek の投稿 — X](https://x.com/SaidAitmbarek/status/2133278704251887742)
- [@dani_avila7 の投稿 — X](https://x.com/dani_avila7/status/2132970520526426183)
- [@AIphaMeow の投稿 — X](https://x.com/AIphaMeow/status/2133273437984739671)
- [Claude Code の apiKeyHelper のキーは手元に残らなかったが…（Claude Code 2.1.350で確認） — Qiita](https://qiita.com/supportapp3/items/1bcbac0f9fb593161f2d)
