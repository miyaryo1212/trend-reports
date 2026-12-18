---
title: "MCPスキルがGA、Claude Code 2.1.353"
summary: "Claude Code v2.1.353で、MCPサーバーが提供するスキルが一般提供になりました。auto modeへのブロックルールの提示、self-hosted runnerのClaude Tag対応、Opus 4.1の提供終了警告などが入り、修正も多数あります。Anthropic ResearchはFlashProveの進展を公表しました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-19

features:
  - "Claude Code v2.1.353 リリース"
  - "MCPサーバー由来のスキルが一般提供(GA)"
  - "FlashProve の進展"
  - "self-hosted runner の Claude Tag 対応"
  - "auto mode に設定のブロックルールを提示"
  - "Claude Opus 4.1 の提供終了警告"
  - "x-api-key 付与条件の変更"
  - "Code Review の指摘範囲の変更とPR単位のコストCSV"
  - "with-network-secrets"
  - "ワークフローの自動継続"
  - "claude -p JSON出力に earlier_results"
  - "ctrl+x d ショートカット"
  - "fullscreen の画像サムネイル・リンクのツールチップ"
  - "Self-hosted runner --hide-token-from-sandbox"
  - "Mods $.mcp.call の { asApp: true }"
  - "claude doctor の診断追加"
  - "[VSCode] /plugin install <plugin>@<marketplace>"
  - "ネイティブ版のバージョン維持(2027年1月6日から)"
  - "DSA・旧来のDiffie-Hellman専用サーバーへの接続を非推奨化"
  - "デスクトップ通知のプレビュー表示"
  - "/claude-api スキルの拡充"
codex_review: "MCPサーバーのスキルがGAになったのは、拡張機能を配る側にも使う側にも地味に効く一歩だ。とはいえ今回は修正と細かな運用改善が中心で、FlashProveも詳細が乏しく、業界全体を動かす材料としては控えめに見える。"
codex_importance: 2
---

## 公式アップデート

### Claude Code v2.1.353 リリース

v2.1.353 が 2026-12-18(UTC)に公開されました。新機能と仕様変更は、このあとの各項目で説明します。修正には、2.1.348〜2.1.352 で入った不具合(リグレッション)と、データの消失や上書きに関わる問題が多く含まれます。主な修正は次のとおりです。

- 管理設定の `sandbox` に `false` などの無効な値があると、macOS でサンドボックスが有効になり、すべてのサイトがブロックされていた(2.1.352 のリグレッション)
- 古いマーケットプレイスがプラグインを掲載しなくなり、`forceRemoveDeletedPlugins` が有効な場合、管理設定の `pluginRedirects` がプラグインを移す前に、そのプラグインの設定・シークレット・データが削除されていた
- Claude Code を起動したフォルダの名前を変えたり削除したりすると、サブエージェントが空のフォルダで起動していた(2.1.348 のリグレッション)
- GitHub の「Update branch」など、別の場所から push されると、`--teleport` がクラウドセッションのブランチに切り替えられなかった。現在はセッション自身の最後のコミットを使います(2.1.348 のリグレッション)
- macOS と Linux で、Bash ツールの `find` に `-prune` と `-delete` を両方指定すると、除外したはずのフォルダ内のファイルまで削除されていた。現在、このようなコマンドは拒否されます
- チェックポイントのない会話に `/resume` で戻ったあと、`/rewind` が以前の会話だけが編集したファイルを上書きまたは削除していた
- 小さなファイルの別の行を @ で指定したあとや、Claude が読んでいる最中に Jupyter notebook を保存したときに、ユーザーが保存した編集を Claude が上書きしていた
- `claude purge` が、名前の似たプロジェクトと共有しているメモリなどのファイルを削除していた。現在は削除せずに一覧で示します
- サーバーが先に接続を閉じると(Python の `urllib` など)、サンドボックス内の HTTPS ダウンロードで末尾が欠けていた([#99650](https://github.com/anthropics/claude-code/issues/99650))
- 返答の途中でフォールバックモデルに切り替わると、`claude -p` と SDK の結果が空になっていた
- `--tools ""` ですべてのツールを無効にすると、Claude が架空のツール呼び出しやテスト結果を書いていた
- auto mode を Opus 5 で使うと、安全チェックが失敗して一部の操作が拒否されていた
- HTTP の MCP サーバーで通知ストリームだけが切れたときに、ツール呼び出しが「transport dropped mid-call」などで失敗していた。HTTP サーバーが別のリクエストの認証情報を拒否したあと、MCP ツール呼び出しが 2 回実行されることもあった
- `http://localhost:3000` のようなリンクのポート番号の直後に日本語・中国語・韓国語が続くと、リンクが壊れていた。vim モードでは、ラテン文字の単語と隣の日本語・中国語・韓国語が 1 つの単語として扱われていた([#103206](https://github.com/anthropics/claude-code/issues/103206))

このほかの変更は次のとおりです。

- 起動時のフォルダ信頼ダイアログには、信頼する対象のフォルダまたはリポジトリ、警告 1 つ、ドキュメントへのリンクだけが表示されるようになりました。ルール・フック・設定ファイルの一覧は表示されません
- `mcp_tool` フックは、サーバーとの接続やセッションが失われた場合に、保護している操作をブロックすることがあります。操作を続行させるには、フックに `"onFailure": "continue"` を設定します
- ユーザー設定の `disableAllHooks`、`disableSkillShellExecution`、`"skipWebFetchPreflight": false` が、プロジェクトの `.claude/settings.json` より優先されるようになりました。`settings.local.json` よりは優先されません
- self-hosted runner の破壊的変更: workspace trust がない状態の git の読み取りは、split index があると失敗するようになりました(`git update-index --no-split-index` で解消できます)。サブモジュールの検索も拒否されます。また、ゲートウェイが安全チェックに 403 を返すと、auto mode のセッションが古いモデルに切り替わっていた問題が修正されました(2.1.352 のリグレッション)

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### MCPサーバー由来のスキルが一般提供(GA)

MCP サーバーが提供するスキルが一般提供(GA)になりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### FlashProve の進展

Anthropic Research が FlashProve の進展を公表しました。次の 3 点が追加され、スループットは最大 30 倍になったとされています。

- モデルの構成を明かさずに行う証明(architecture hiding)
- セーフガードが実行されたことの証明
- 新しい記述言語 FlashCard

今回の入力データには、原文の URL と詳しい内容が含まれていません。

### self-hosted runner の Claude Tag 対応

`claude self-hosted-agent-proxy` を使って、セルフホスト環境で Claude Tag の設定を使えるようになりました。パブリックベータで、Linux が対象です。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### auto mode に設定のブロックルールを提示

auto mode では、設定にあるブロックルール(`permissions.deny`、`autoMode.soft_deny`、`autoMode.hard_deny`)が Claude に示されるようになりました。どのプロバイダーでも同じで、Claude がこれらのルールに引っかかる頻度が下がります。auto mode まわりでは、ほかに次の変更があります。

- auto mode がコマンドをブロックしたあとのプロンプトに、Claude によるコマンドの説明が表示されるようになりました。このプロンプトは、auto mode がブロックの理由を示した場合にだけ表示されます
- 初めて auto mode に切り替えたときにターミナルに表示されていた長い案内が削除されました

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Claude Opus 4.1 の提供終了警告

Claude Opus 4.1 の提供終了の警告が追加されました。Opus 4.1 は、Bedrock では 2027 年 1 月 8 日に提供を終了します。Vertex では 2026 年 9 月 14 日に終了しています。別のモデルには `/model` で切り替えます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### x-api-key 付与条件の変更

`ANTHROPIC_AUTH_TOKEN` とカスタムの `ANTHROPIC_BASE_URL` を組み合わせた場合、リクエストに `x-api-key` が付くのは、`ANTHROPIC_API_KEY`、`apiKeyHelper`、カスタムヘッダーのいずれかで設定したときだけになりました。プロキシが 401 を返すようになった場合は、このどれかを設定してください。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Code Review の指摘範囲の変更とPR単位のコストCSV

Code Review は、コンパイラや型チェッカーで見つかるエラーを探さなくなりました。指摘は、実行時に現れるバグに絞られます。また、Code Review の管理設定で出力できるコストの CSV に「Pull request」の選択肢が追加されました。指定した期間にレビューしたプルリクエストごとに 1 行ずつ、レビュー回数とコストが出力されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### with-network-secrets

Claude Code on the web のクラウド環境のセットアップスクリプトで、`with-network-secrets` が使えるようになりました。コマンドの前に付けると、そのコマンドで環境のネットワークシークレットを使えます。社内のパッケージレジストリなどに接続する用途を想定しています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ワークフローの自動継続

クラウドと Remote Control のセッションでは、再起動後にワークフローが自動で続行するようになりました。また、再開したワークフローは、順不同で完了していたエージェントを再実行しなくなりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### claude -p JSON出力に earlier_results

`claude -p --output-format json` の出力に `earlier_results` が追加されました。バックグラウンドの作業によって次のターンが始まったときに、それより前のターンの回答が入ります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ctrl+x d ショートカット

`ctrl+x d` が追加されました。ブロックされたサイトやコマンドを拒否して、次のプロンプトに進みます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### fullscreen の画像サムネイル・リンクのツールチップ

fullscreen 表示に、次の機能が追加されました。いずれもサードパーティプロバイダーでは使えません。

- Ghostty と kitty で、トランスクリプトに画像のサムネイルが表示されます。クリックすると拡大します。表示しない場合は `CLAUDE_CODE_IMAGE_THUMBNAILS=0` を設定します
- リンクにカーソルを合わせると、ツールチップでリンク先のアドレスが表示されます
- Ghostty、kitty、foot では、ボタンやリンクの上でカーソルが指の形になります

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Self-hosted runner --hide-token-from-sandbox

self-hosted runner に `--hide-token-from-sandbox` が追加されました(Windows は対象外)。Bash サンドボックス内のコマンドには、本物のセッショントークンの代わりにダミーが渡されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Mods $.mcp.call の { asApp: true }

Mods の `$.mcp.call` に `{ asApp: true }` オプションが追加されました。app 専用(`_meta.ui.visibility: ["app"]`)とされた MCP ツールを呼び出せます。これらのツールはモデルからは見えません。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### claude doctor の診断追加

`claude doctor` に、次の診断が追加されました。

- Claude in Chrome の項目: 組織のポリシーで無効になっている場合に表示し、該当するポリシーキーを示します
- macOS と Linux で、ユーザー自身の設定に Windows 形式のサンドボックスのパスがある場合の警告
- 管理設定の `sandbox.enabled: false` によって、ユーザー自身のサンドボックス設定が無効になっている場合の警告

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### [VSCode] /plugin install <plugin>@<marketplace>

VS Code 拡張に、`/plugin install <plugin>@<marketplace>` と `/plugin install <plugin> --marketplace <source>` が追加されました。指定したプラグインのインストール画面が開きます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ネイティブ版のバージョン維持(2027年1月6日から)

2027 年 1 月 6 日から、リリースチャネルが 2.1.353 より前のリリースに戻された場合でも、ネイティブインストールは現在のバージョンのまま更新されません。`claude install <version>` を使えば、そのバージョンをインストールできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### DSA・旧来のDiffie-Hellman専用サーバーへの接続を非推奨化

Claude Code on the web で、DSA または旧来の Diffie-Hellman だけに対応するサーバーへのクラウドセッションからの接続が非推奨になりました。2027 年 1 月 4 日以降に接続できなくなるため、それまでにサーバーを更新する必要があります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### デスクトップ通知のプレビュー表示

ほとんどの claude.ai アカウントで、デスクトップ通知にセッション名と Claude の返答の冒頭が表示されるようになりました。表示しない場合は、`/config` で「Show previews in local notifications」をオフにします。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### /claude-api スキルの拡充

`/claude-api` スキルに、C# の Managed Agents のガイドと、Ruby と Rust の batches と files のガイドが追加されました。生成するコードも、現行の Anthropic SDK に合わせ、SDK に組み込まれたヘルパーを使うようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

## コミュニティの反応

### Claude Code v2.1.353 リリース

#### ポジティブ

> Claude Code と MCP for Blender を使い、サンタのカエルのケープが風になびくアニメーションを 3 分以内に作った。Blender のクロスシミュレーションやボーンの設定まで Claude に任せたという(好意的)。 — @Solenxp [出典](https://x.com/Solenxp/status/2134030082935009385)

#### ネガティブ

該当なし

#### Tips

> Qiita「Claude Code で一度信頼したリポジトリの .claude/settings.json があとから変わっても再確認は出ない：apiKeyHelper と SessionStart hook を実機確認（Claude Code 2.1.352）」: 一度信頼したリポジトリでは、`git pull` などで `.claude/settings.json` が追加・変更されても、次回の起動時に信頼ダイアログが再表示されないことを確認した記事。v2.1.353 では信頼ダイアログが簡素化され、ルールやフックの一覧が表示されなくなったため、あわせて確認しておきたい(警戒的)。 — supportapp3 [出典](https://qiita.com/supportapp3/items/ac7af4515cb6de7ffc01)

> Zenn「Claude Codeのサンドボックスでgitやcurlが失敗する2つの原因」: Bash サンドボックスで通信が「after 0 ms」で失敗する場合や、`git checkout -b` が途中までしか成功しない場合に、コードの不具合と取り違えずに原因を切り分ける方法を解説した記事。検証環境は Claude Code 2.1.270 と macOS(中立)。サンドボックスまわりは v2.1.353 でも、HTTPS ダウンロードの末尾が欠ける問題などが修正されています。 — starken [出典](https://zenn.dev/starken/articles/claude-code-sandbox-git-curl-fails)

### self-hosted runner の Claude Tag 対応

#### Tips

> Zenn「Claude Tagでアラートの一次トリアージを自動化する」: Slack の Claude Tag にアラートの最初の調査を任せるまでの手順をまとめた記事。コードは書かず、数十行の Terraform と管理画面の設定だけで動かしている(好意的)。セルフホスト環境の話ではなく、Claude Tag 自体の活用例です。 — katamotokosuke [出典](https://zenn.dev/katamotokosuke/articles/92a1a30aca1917)

X での個人ユーザーの反応は該当なし。

### Mods $.mcp.call の { asApp: true }

#### Tips

> Zenn「Claude Code Mods入門：JS/TSで画面とツール呼び出しを書き換える拡張」: フック、スキル、MCP サーバーとの違いを整理し、Mods でコンテキストの残量のグラフ化や、危険なコマンドの事前確認などを実装する方法を紹介した入門記事(好意的)。 — dtakamiya [出典](https://zenn.dev/miyan/articles/claude-code-mods-guide)

### その他の機能

上記以外の機能への反応は該当なし。MCP サーバー由来のスキルの GA、FlashProve、auto mode のブロックルールの提示、Opus 4.1 の提供終了警告などについて、X の個人ユーザーによる実体験の投稿は見つかりませんでした。

## ソース

- [Claude Code v2.1.353 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
- [@Solenxp の投稿 — X](https://x.com/Solenxp/status/2134030082935009385)
- [Claude Code で一度信頼したリポジトリの .claude/settings.json があとから変わっても再確認は出ない（Claude Code 2.1.352） — Qiita](https://qiita.com/supportapp3/items/ac7af4515cb6de7ffc01)
- [Claude Codeのサンドボックスでgitやcurlが失敗する2つの原因 — Zenn](https://zenn.dev/starken/articles/claude-code-sandbox-git-curl-fails)
- [Claude Tagでアラートの一次トリアージを自動化する — Zenn](https://zenn.dev/katamotokosuke/articles/92a1a30aca1917)
- [Claude Code Mods入門：JS/TSで画面とツール呼び出しを書き換える拡張 — Zenn](https://zenn.dev/miyan/articles/claude-code-mods-guide)
