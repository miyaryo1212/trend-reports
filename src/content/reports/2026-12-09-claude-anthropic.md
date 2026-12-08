---
title: "Claude Code 2.1.339と準惑星候補の発見"
summary: "Claude Code v2.1.339が公開されました。Bedrock / Vertex / FoundryでHaiku 5.5を選べるようになり、auto modeの内蔵安全チェックが終わることの予告、Code Modeの機能追加、VS Code拡張の新UIの標準化などが入っています。Self-hosted runnerには破壊的変更があります。Anthropicからは、Claude Fable 5.2が新しい準惑星候補の発見に使われたという研究成果と、利用規約の改定も出ました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-09

features:
  - "[Claude Code] v2.1.339 Haiku 5.5対応"
  - "[Claude Code] auto modeの内蔵安全チェック終了の予告"
  - "[Claude Code] Code Mode拡張"
  - "[Claude Code] VS Code拡張の新UIを標準化"
  - "[Claude Code] Remote Controlの既定動作変更"
  - "[Claude Code] アカウント切替時の確認"
  - "[Claude Code] Self-hosted runnerの破壊的変更"
  - "[Claude Code] バイナリをAOTコンパイルに移行"
  - "[Anthropic Research] Claudeが新しい準惑星候補を発見"
  - "[Anthropic] 利用規約(Usage Policy)改定"
codex_review: "準惑星候補の発見は目を引くが、単発の成功例だけではAIが科学者を置き換える証拠にはならない。むしろ地味に重要なのは、無人実行の安全確認とrunner設定が変わる点で、便利さの拡張に運用側が追いつけるかが問われる。"
codex_importance: 3
---

## 公式アップデート

### [Claude Code] v2.1.339 Haiku 5.5対応

Amazon Bedrock、Google Vertex、Microsoft Foundryの `/model` で、Haiku 5.5を選べるようになりました。あわせて、VertexとFoundryでサーバーエラーによって応答が途中で切れたとき、`claude -p` とサブエージェントは間隔を空けて、上限の回数まで再試行するようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] auto modeの内蔵安全チェック終了の予告

- Anthropicに直接つなぐセッションやゲートウェイ経由のセッションのうち、代わりとなるサーバー側のチェックを受けないものに、auto modeの内蔵安全チェックが終わることを知らせる警告が出るようになりました。
- 内蔵チェックが終わったあと、ツールの入力を書き換えるhookの動きがどう変わるかについても、警告が出ます。
- 安全チェックを実行できないとき、auto modeは拒否する代わりに、ユーザーに確認する場面が増えました。対象は操作の実行と、サンドボックス内のコマンドが新しいホストにアクセスしようとする場合です。
- auto modeで作業ディレクトリの外を初めて読むときに一度だけ出ていた確認はなくなりました。そうした読み取りは、引き続き `permissions.blockReadsOutsideWorkingDirectories` で禁止できます。
- Anthropicに直接つないでいる場合、返答の途中でauto modeに切り替えると、残りの編集やコマンドで承認を求められることが少なくなりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] Code Mode拡張

- Code Modeで、Remote Control、`/background`、`/fork` が使えるようになりました。
- Code Modeが無効な環境でCode Modeのセッションを再開した場合、拒否されずに、ほとんどのケースで通常のツールに切り替わって続行します。この切り替えは元に戻りません。
- Mods: `$.model.complete` と `$.model.stream` に、messages、tools、`from` オプションが追加されました。`from` を使うと、キャッシュ済みのプレフィックスから会話を続けられます。Mod自体のコードはJITなしで動くようになったため、重い計算には時間がかかるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] VS Code拡張の新UIを標準化

- 新しくインストールした場合、パネルは新UIで起動します。元に戻すには、設定で `claudeCode.newLook` をオフにします。
- 新UIに次の機能が追加されました。
  - フォローアップタスクの提案(1クリックで新しいセッションとして開始)
  - チャット内検索(Ctrl+F / macOSはCmd+F)
  - Claudeによるセッション名の変更(ユーザーが頼んだとき、または話題が明らかに変わったとき)
  - MCPサーバーから入力を求められたときに答えるフォーム
  - 前後のセッションや前後のプロンプトに移動するコマンド
- セッション一覧の検索で、メッセージの本文も探せるようになりました。@ファイル一覧には、`@~/` や `@../` のようにワークスペース外のパスも表示されます。
- 動作の変更もあります。巻き戻しは同じタブで続き、それより後のメッセージはアーカイブされたコピーに残ります。Upキーを押しても、書きかけの下書きは保持されます。レベルを付けずに `/effort` を実行すると、モデルピッカーが開きます。
- 編集の取りこぼし、マージエディタ使用中に競合部分が消える問題、キューに入れたメッセージが消える問題など、多くの不具合が修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] Remote Controlの既定動作変更

- Remote Controlを既定でオンにする前に、ターミナルで確認を求めるようになりました。管理者は、引き続きMDMまたは `managed-settings.json` の `remoteControlAtStartup` で有効にできます。
- `disableRemoteControl` の読み方が変わりました。この変更でオフになった環境でRemote Controlを使いたい場合は、設定ファイルから `disableRemoteControl: true` を削除する必要があります。
- Remote Controlのセッションで、実行中のコマンドのライブ出力を表示できるようになりました(View live output)。
- claude.ai/codeで新しいセッションを始めるときにフォルダピッカーが使えるようになり、`claude remote-control` を実行しているフォルダのサブフォルダから始められます(v2.1.334以降が必要)。
- 修正: Changes とCreate PRで、ワークツリーの作成元ブランチではなくデフォルトブランチが使われていた問題、質問カードで選んだ回答が消える問題、`/goal` が claude.ai/code に表示されない問題。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] アカウント切替時の確認

開始したときとは別のアカウントや組織で会話を続けようとすると、その前にターミナルで確認が出るようになりました。選択肢は「終了」「ログインを変更」「コピーで続ける」の3つです。「This session belongs to another account」ダイアログには「今後表示しない」が加わり、`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` でダイアログ自体をオフにできます(#113656)。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] Self-hosted runnerの破壊的変更

- **(破壊的)** `--trust-workspace false` の動作が変わりました。更新する前に、セッションに必要な許可ルール、フォルダ(フルパス)、サンドボックスで許可するホスト、モデルを、ホストの `settings.json` に書いておく必要があります。
- **(破壊的)** KubernetesのConfigMapやSecretから読み取り専用でマウントした設定の読み方が変わりました。更新する前に、settings、rules、hooks、`env` を見直してください。
- Kubernetesでマウントする設定では、hookスクリプトに `defaultMode: 0755` が必要です。設定をセッションにリンクまたはコピーする処理では、存在しないファイルだけを追加するようにします。
- ラッパースクリプトが引き継ぐ変数は固定のリストになり、`SESSION_INGRESS_URL`、`CLAUDE_RUNNER_API_BASE_URL`、`CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN` を渡す必要があります。
- `--proxy-authorization-*` とBashサンドボックスを併用している場合、HTTP hookの送信方法が変わりました。各hookのホストを `sandbox.network.allowedDomains` に書く必要があります。
- ホストの設定をコピーできないとき、起動時に警告が出るようになりました。次に更新する前に原因を解消してください。
- 修正: トークンを数分間更新できないと実行中のセッションが終了する問題と、SHA-256形式のgitリポジトリでセッションが始まらない問題。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Claude Code] バイナリをAOTコンパイルに移行

- すべてのプラットフォームのバイナリが、事前(AOT)コンパイルされるようになりました。`BUN_INSPECT` と、`BUN_OPTIONS` のほとんどのフラグは無視されます。LinuxとmacOSでは、スタックの上限が540KB以上必要です。
- Linuxでは、起動の条件が変わりました。`vm.overcommit_memory=2` の環境、`ulimit -d` が7GB未満の一部の値の環境、キャッシュを有効にしたRosetta上のx64として動かす場合は、起動できないことがあります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

### [Anthropic Research] Claudeが新しい準惑星候補を発見

天文学の博士課程の学生がClaude Fable 5.2を使い、TESSの公開データから、直径が推定700〜900kmの新しい準惑星候補を約5時間で見つけたと、Anthropicが公表しました。

(本ページのURLは入力データから確認できませんでした)

### [Anthropic] 利用規約(Usage Policy)改定

2026年12月8日に発効する利用規約(Usage Policy)の新版が公開されました。何が変わったかの要約は掲載されていません。

(本ページのURLは入力データから確認できませんでした)

## コミュニティの反応

### [Claude Code] v2.1.339 Haiku 5.5対応

該当なし

### [Claude Code] auto modeの内蔵安全チェック終了の予告

X上で、個人ユーザーが実際に使った体験を書いた投稿は見つかりませんでした。

#### Tips

> 前のバージョン(2.1.337)で、auto modeが操作を判定できなかったときに `claude -p` がexit 1で終わるようになった変更を、CIやcronへの影響と、`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` で元の動作に戻す方法とあわせて解説した記事です。今回の内蔵チェック終了の予告とあわせて、auto modeを無人で動かしている人は確認しておくとよい内容です(中立)。 — Zenn「[Claude Code 2.1.336〜337：auto mode未判定でclaude -pがexit 1に、status lineも変更](https://zenn.dev/sktt_panda/articles/claude-code-2026-12-auto-mode-exit-statusline)」

### [Claude Code] Code Mode拡張

#### Tips

> v2.1.339でCode ModeからRemote Control、/background、/forkを使えるようになったことについて、実機で確かめる手順、BedrockでHaiku 5.5を指定する方法、破壊的変更の要点を紹介しています(中立・解説)。 — @ishikawa_one [出典](https://x.com/ishikawa_one/status/2130297192728650126)

### [Claude Code] VS Code拡張の新UIを標準化

X上で、新UIを実際に使った体験を書いた個人ユーザーの投稿は見つかりませんでした。

#### Tips

> VS Code拡張のインストールからログイン、最初のタスクを実行するまでの手順と、導入した直後に見直しておきたい5項目(権限モード、CLAUDE.mdなど)をまとめた記事です(中立・入門)。 — Zenn「[Claude Code VS Code 拡張のインストールと初期設定【最初に見直したい 5 項目】](https://zenn.dev/aicoding_guide/articles/acg-claude-code-vscode-setup)」

### [Claude Code] Remote Controlの既定動作変更

#### ポジティブ

> Remote Controlとバックグラウンドのフォークを組み合わせると、1つのターミナルを操作の拠点にできると評価しています。スマホからアーキテクチャを指示しながら、安いモデルでサブエージェントを走らせられる点が便利だとしています(好意的)。 — @ekinciio [出典](https://x.com/ekinciio/status/2130392998634553574)

> Claude Code Remote ControlとTailscaleを使い、外出先のスマホから自宅のMacを操作して、新しいオープンソースモデルの環境構築、UIの作成、リアルタイム字幕の実装までを済ませたという投稿です。帰宅しなくても開発を進められるワークフローが実用的で爽快だとしています(好意的)。 — @As9kg [出典](https://x.com/As9kg/status/2130391951023522133)

#### Tips

> Macの画面ロック中やアイドルスリープ中にもClaude CodeとSSH/tmuxの接続を保ち、`--dangerously-skip-permissions` を使わずに、離れた場所から安全に承認するための設計をまとめた記事です(中立・解説)。 — Zenn「[Macロック中もClaude CodeとSSH/tmuxを維持し安全にリモート承認する設計](https://zenn.dev/kei_macos_cli/articles/602c8a2165d677)」

> 外出先からTailscale経由でMacにSSHで入れなくなった問題を調べた記録です。Macもlocalhost経由のSSHも動いているのに、Tailscale側の22番ポートだけが応答しない状況を、経路ごとに比べています。遠隔で開発する環境を作るときの注意点として参考になります(中立)。 — Zenn「[Macは動いているのにSSHで入れない。見張りを置いたら見張りごと5日止まった話](https://zenn.dev/playpark/articles/mac-remote-ssh-tailscale-routes-compared)」

### [Claude Code] アカウント切替時の確認

該当なし

### [Claude Code] Self-hosted runnerの破壊的変更

該当なし

### [Claude Code] バイナリをAOTコンパイルに移行

該当なし

### [Anthropic Research] Claudeが新しい準惑星候補を発見

該当なし

### [Anthropic] 利用規約(Usage Policy)改定

該当なし

## ソース

- [Claude Code v2.1.339 Release Notes — GitHub](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
- [Claude Code Releases — GitHub](https://github.com/anthropics/claude-code/releases)
