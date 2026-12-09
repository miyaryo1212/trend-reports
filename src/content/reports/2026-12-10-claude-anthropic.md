---
title: "Claude Code、サンドボックスで認証情報を既定保護"
summary: "Claude Code v2.1.340とv2.1.341が続けて公開されました。サンドボックス内のコマンドは、保存済みのSSHやクラウドのログイン情報を既定で読めなくなりました。管理者向け設定とGatewayの強化、macOSでcomputer useをバックグラウンドで動かせる変更、権限モードの厳格化も入っています。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-10

features:
  - "[Claude Code] v2.1.341 サンドボックスの認証情報保護"
  - "[Claude Code] customHeadersHelper"
  - "[Claude Code] v2.1.340 管理者向け設定追加"
  - "[Claude Code] macOSのcomputer useがバックグラウンドで動作"
  - "[Claude Code] Gateway強化"
  - "[Anthropic Research] マルチエージェントの統治に関する政治経済学研究"
  - "[Claude Code] 権限モードの変更"
  - "[Claude Code] claude -p のアカウント切替防止"
  - "[Claude Code on the web] サブエージェントの自動再開"
  - "[Claude Code] Remote Control「Compare against」"
  - "[Claude Code] Self-hosted runnerの変更"
  - "[Claude Tag] GitHub読み取り専用レベル"
  - "[Claude Code] コンパクションの高速化"
  - "[Anthropic] 韓国向け同意告知(Korea Consent Notice)"
codex_review: "認証情報をサンドボックスから既定で隔離する変更は、エージェント開発の足元を固める地味だが重要な一歩です。便利さより権限境界を優先する設計が広がるか注目したい一方、設定の例外や管理者向け挙動の複雑さは導入時の落とし穴になりそうです。"
codex_importance: 3
---

## 公式アップデート

### [Claude Code] v2.1.341 サンドボックスの認証情報保護

- サンドボックス内で実行するコマンドは、保存済みのSSH、クラウドなどのログイン情報を既定で読めなくなりました。個別に許可するには `sandbox.filesystem.allowRead` を、すべて許可するには `sandbox.credentials.preset` を `"none"` にします。
- Claude Desktopでは、ログイン情報を隠す動作がいったん停止されています。例外は、テレメトリがオフの場合と、Claude Code自身の設定でサンドボックスを有効にしているサードパーティのプロバイダーを使う場合です。
- Claude Desktopの管理者がアクセスを維持したい場合は、managed settingsで `sandbox.credentials.preset` を `"none"` にします。`parentSettingsBehavior: "merge"` を指定していないと、そこに書いた設定がひとつでもあればサンドボックスがオフになります。
- 関連する変更として、デモモード(`IS_DEMO`)とバックグラウンドセッションでフォルダの信頼を確認するようになりました。信頼していない別リポジトリのワークツリー(サブモジュールなど)を使う前にも確認が入ります。
- Linux / WSLでサンドボックスを起動できないとき、その理由が表示されるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] customHeadersHelper

モデルへのリクエストにHTTPヘッダーを追加するコマンドを指定する設定 `customHeadersHelper` が追加されました。短時間で失効するトークンを必要とするゲートウェイ向けの機能です。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] v2.1.340 管理者向け設定追加

- managed settingsに `lockedEffortLevel` が追加され、管理者が組織全体のeffortレベルを固定できるようになりました。
- Vertex AIを使い、AnthropicのEnterprise Admin Consoleで管理されている組織では、`/login` でGoogleサインインを使えるようになりました。各自のgcloud認証情報の代わりに使われます。
- 組織が設定したプラグインをインストールできないときと、`claude -p` がトランスクリプトを保存できないときに、警告が出るようになりました。
- managed settingsの `maxEffortLevel` や `forceLoginMethod` の値を打ち間違えても警告が出なかった問題が修正されました。
- v2.1.341では、サーバー設定に有効な値がひとつもないとき、MDMと `managed-settings.json` のルール(`cleanupPeriodDays` を除く)が無視されていた問題が修正されました。これにより `sandbox.failIfUnavailable` で起動を止められるようになっています。組織でauto modeをオフにすると、実行中のセッションにも、次にauto modeに入ったあとすぐ反映されるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)

### [Claude Code] macOSのcomputer useがバックグラウンドで動作

macOS 15以降では、computer useがバックグラウンドで動くようになりました。Claudeが操作している間も、ユーザーはMacを使い続けられます。元の動作に戻すには、`/config` の「How Claude uses the apps you allow」を変更します。あわせて、サインイン後にClaude Codeを再起動しないとcomputer useが使えなかった問題も修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)

### [Claude Code] Gateway強化

- `managed.require_loaded_settings` が追加されました。組織の設定を読み込んでいないClaude Codeからのリクエストを拒否できます(v2.1.340)。
- 監査イベントに、サインインと、各リクエストのIPアドレスおよびユーザーエージェントが記録されるようになりました(v2.1.340)。
- Claude Desktopが2026年12月17日に受け付けなくなる4つの設定(`chatTabEnabled` など)について、起動時に警告が出るようになりました(v2.1.340)。
- Claude Desktopで廃止された `desktop` の設定がある場合、ゲートウェイは起動を止めずに、警告を出して起動するようになりました(v2.1.341)。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)

### [Anthropic Research] マルチエージェントの統治に関する政治経済学研究

AIエージェントの集団が起こす5種類の失敗を分析した研究が公開されました。インセンティブを与えるより具体的な指示のほうが効果があったとしており、データも公開されています。

(本研究のURLは入力データから確認できませんでした)

### [Claude Code] 権限モードの変更

- accept edits modeでは、`mv` のたびに確認するようになりました。このモードでヘッドレス、バックグラウンド、スケジュール実行をする場合は、`Bash(mv *)` のような許可ルールが必要です(v2.1.340)。
- auto modeは、安全チェックで問題があると判定されたMCPサーバー経由のブラウザ操作やシミュレータ操作(Playwrightのクリックなど)を、許可ルールがあってもブロックするようになりました(v2.1.340)。
- hookが書き換えた操作の多くをauto modeが拒否していた問題が修正されました(v2.1.340)。
- auto modeは、Claude自身が起動したプログラムだけを止めるようにClaudeへ指示するようになりました。別のプログラムを止めたいときは、ユーザーが頼む必要があります(v2.1.341)。
- Sonnet 5.5やHaiku 5.5などのモデルで、auto modeが一部の操作を拒否していた問題が修正されました。課金対象の安全チェックについての通知は、ユーザーが答えるまで待つようになりました(v2.1.341)。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] claude -p のアカウント切替防止

`claude -p` は、別のアカウントやAPIキーのセッションを続行する前に停止するようになりました(段階的に展開中)。続行させるには、`--allow-account-switch` を付けるか、`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` を設定します。v2.1.340では、TeamやEnterpriseのログインが期限切れになったとき、保存済みのConsoleサインインで続けずに、通常は停止するようになっています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code on the web] サブエージェントの自動再開

クラウドセッションが再起動したあと、サブエージェントが自動的に再開するようになりました。サブエージェントの権限確認にも引き続き回答できます。あわせて、セッションを開始できなかったときに定期スケジュールタスクが飛ばされる問題や、サブエージェントがまだ動いているのに完了と表示される問題が修正されました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] Remote Control「Compare against」

- claude.ai/codeのセッションのChangesペインに「Compare against」が追加されました。プッシュ済みのコミットを、GitHubの別ブランチと比べられます。
- claude.ai/codeで新しいセッションを始めるときは、まずコンピュータを選び、次にそのコンピュータのフォルダを選ぶ流れになりました。
- 修正: 1回リクエストが拒否されると接続が切れる問題、Stop all tasksを押したあとにClaudeが勝手に再開する問題、再接続後にセッション名が変わる問題、セーフガードが別のモデルに切り替えたことがスマホやWebで通知されなかった問題。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] Self-hosted runnerの変更

- **(破壊的)** v2.1.340から、セッションは `managed-settings.json` に書かれたクラウドプロバイダーとサインインコマンドを使い、料金はそのクラウドに請求されます。不要な設定は、更新する前に削除してください。
- v2.1.340で、オーケストレーターは終了時に、`--debug-dir` に書き込んだファイルを削除するようになりました。
- v2.1.341で、`--health-host 127.0.0.1`、オーケストレーターの `/readyz` ページ、拒否されたモデルリクエストやセッション解放についてのメトリクスが追加されました。
- v2.1.341で、セッション開始時に使うgitコマンドが変わりました。gitのラッパーでは、`symbolic-ref`、`for-each-ref`、`version` や、`refs/worktree/` へのfetchを許可する必要があります。
- v2.1.341で、ツール一覧が非常に長いセッションの開始方法が変わりました。ラッパースクリプトは `--session-args-file`、`--sdk-url`、`CLAUDE_CONFIG_DIR` を引き継ぎ、このバージョン以降を起動する必要があります。
- 修正: APIから待機を求められたときにセッションが開始できない問題、開けるファイル数の上限に達するとすべてのセッションが終了する問題、セッションが拒否されたときにワークツリーが削除される問題など。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Tag] GitHub読み取り専用レベル

- 管理者設定で、github.comのリポジトリに読み取り専用のレベルを設定できるようになりました。ClaudeはSlackからリポジトリを読めますが、プッシュやコメントはできません(v2.1.341)。
- Enterpriseプランでは、ClaudeがSlackチャンネルに初めて追加されたときや初めて使われたときに、SlackのIDとともにCompliance APIへ記録が残るようになりました(v2.1.340)。
- 新しいSlackスレッドのたびに環境のセットアップスクリプトが再実行される問題が修正され、Claudeが早く動き始められる場合が増えました(v2.1.340)。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Claude Code] コンパクションの高速化

`/compact`、自動コンパクト、`/rewind` は、下書きを作らずに要約を直接書くようになり、処理が速くなりました。大きな画像が多い会話でコンパクションが失敗する問題と、大きなファイルを多数読むターンが「Autocompact is thrashing」で終わる問題も修正されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

### [Anthropic] 韓国向け同意告知(Korea Consent Notice)

韓国のユーザー向けの同意告知が、12月8日に発効しました。本人確認のための個人情報の収集と保管について定めたものです。

(本告知のURLは入力データから確認できませんでした)

## コミュニティの反応

### [Claude Code] v2.1.341 サンドボックスの認証情報保護

X上で、個人ユーザーが実際に使った体験を書いた投稿は見つかりませんでした。

#### Tips

> WSL2で、認証情報を守るために入れていた `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` が原因で、`permissions.defaultMode: "auto"` にしていてもセッションが毎回手動モードで始まっていたという記録です。ENV_SCRUBを外すと子プロセスに何が渡るかを、値は見ずに名前と有無だけで確かめたうえで、`sandbox.credentials` に置き換えた経緯を説明しています(中立・実践)。 — Zenn「[WSLのClaude CodeでENV_SCRUBを有効にすると「手動」で始まるのでsandbox.credentialsへ置き換えた](https://zenn.dev/yakborg/articles/claude-code-env-scrub-auto-mode)」

> `permissions.deny` に `Read(.env)` と書くと、Readツール、`cat`、`Get-Content` は止まりますが、Bashから `python -c` を使うと中身を読めたという検証記事です。denyルールだけに頼る危うさを示しています(批判的・検証)。 — Zenn「[Windows の Claude Code で .env を deny しても、python -c で中身が読めた](https://zenn.dev/kamijo_aoto/articles/claude-code-deny-env-python-bypass)」

> v2.1.337で1項目ずつ確かめて作った、APIキーを読ませない・残さないための `settings.json` テンプレートです。denyだけでは `grep -r` で `.env` を読めてしまうことと、値の型をひとつ間違えるとdenyごと無効になることを報告しています(中立・テンプレート)。 — Qiita「[Claude Code でキーを残さない settings.json テンプレート（コピペ用）](https://qiita.com/supportapp3/items/e69ee3567d8e3d5afc8b)」

### [Claude Code] customHeadersHelper

該当なし

### [Claude Code] v2.1.340 管理者向け設定追加

該当なし

### [Claude Code] macOSのcomputer useがバックグラウンドで動作

#### ポジティブ

> macOS 15以降でcomputer useがバックグラウンドで動くようになり、Claudeがアプリを操作している間も別のアプリを使い続けられる点が便利だと評価しています(好意的)。 — @isaiahb92649 [出典](https://x.com/isaiahb92649/status/2130697838073917493)

> 最新のアップデートでMacのcomputer useをバックグラウンドで実行できるようになり、AIエージェントの操作が作業の邪魔にならなくなったとしています(好意的)。 — @darkgaro [出典](https://x.com/darkgaro/status/2130682253105934672)

#### ネガティブ

該当なし

#### Tips

> Claude Code 2.1.340では、macOS 15以降でcomputer useが裏で動くので、画面操作を任せて自分は別の作業を続けられると紹介しています。元に戻すには `/config` の設定を変更すると補足しています(中立・解説)。 — @purple_para1030 [出典](https://x.com/purple_para1030/status/2130660741334335664)

### [Claude Code] Gateway強化

該当なし

### [Anthropic Research] マルチエージェントの統治に関する政治経済学研究

該当なし

### [Claude Code] 権限モードの変更

該当なし

### [Claude Code] claude -p のアカウント切替防止

該当なし

### [Claude Code on the web] サブエージェントの自動再開

該当なし

### [Claude Code] Remote Control「Compare against」

「Compare against」そのものへの反応は見つかりませんでした。

#### Tips

> Claude Codeにテストを任せて席を離れたときに、Remote Controlで進捗を確かめる方法を整理した記事です。v2.1.339で入った、自動接続の確認の変更と、View live outputで実行中のコマンドを見る方法を扱っています(中立・解説)。 — Zenn「[Claude CodeのRemote Controlでテストの進捗を見る](https://zenn.dev/chimao222/articles/ai-dev-claude-rc-20261209)」

### [Claude Code] Self-hosted runnerの変更

該当なし

### [Claude Tag] GitHub読み取り専用レベル

該当なし

### [Claude Code] コンパクションの高速化

今回の高速化への直接の反応は見つかりませんでした。

#### Tips

> v2.1.334から、1Mトークンのモデルでも既定では約40万トークンで自動コンパクトが始まるようになったことを解説した記事です。コンパクトの挙動を理解するのに役立ちます(中立・解説)。 — Zenn「[Claude Code の自動コンパクト、1Mモデルでも約40万トークンで発動する既定に変わった](https://zenn.dev/mochiai/articles/e2122cb44c2da1)」

> 案件ごとに長い会話を続けると途中で圧縮がかかり、そのたびに細かい事情が失われていたため、案件ごとにAIのリーダー役を置いて作業用の会話を分ける運用に切り替えたという事例です(中立・実践)。 — Zenn「[AI の作業を案件の完了に向け続ける仕組み：案件ごとに AI のリーダー役を置く](https://zenn.dev/activecore/articles/ai-project-leader-per-project)」

### [Anthropic] 韓国向け同意告知(Korea Consent Notice)

該当なし

## ソース

- [Claude Code v2.1.341 Release Notes — GitHub](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)
- [Claude Code v2.1.340 Release Notes — GitHub](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
- [Claude Code Releases — GitHub](https://github.com/anthropics/claude-code/releases)
