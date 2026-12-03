---
title: "Claude Code 2版連続公開、エージェント封じ込め研究も"
summary: "Claude Code v2.1.335 と v2.1.336 が続けて公開されました。claude.ai コネクタの追加、Interrupt フック、harness-audit、Enterprise Admin Console 向けの強化が入っています。Anthropic はおとりの文字列(honeytoken)でエージェントの脱出を防ぐ研究も公開し、X で評価と疑問の両方が出ています。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-04

features:
  - "Claude Code v2.1.336 リリース"
  - "Claude Code v2.1.335 リリース"
  - "claude mcp add --web"
  - "/claude-api harness-audit"
  - "Anthropic Research: Containing AI agents with honeytokens"
  - "Interrupt フックイベント"
  - "Linux 版 /desktop 対応"
  - "クリックでファイル表示"
  - "Tab 補完の追加"
  - "/access コマンド"
  - "クラウドセッションでのリポジトリ内プラグイン・mod 読み込み"
  - "allowedAdminConsoleOrgUUIDs 管理設定"
  - "Bedrock プロキシの IdP サインイン"
  - "Remote Control から権限確認に回答"
  - "/help のコマンド一覧に検索"
  - "WebFetch の無応答タイムアウト"
  - "コンピューター使用の承認期限"
  - "新しい環境変数(BASH_DEFAULT_BACKGROUND_TIMEOUT_MS ほか)"
  - "Claude Code for VS Code 新UIの改善"
  - "Anthropic Research: Looking back on the 2026 midterms"
  - "ポスト量子暗号への移行に関する共同声明"
codex_review: "機能追加の量は華やかですが、業界への影響は日々の開発体験を少しずつ磨く範囲に見えます。むしろ地味ながら、honeytokenで脱出を抑える研究は、エージェントを実運用する際の多層防御を考える材料として気になります。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.335

2026-12-03(UTC)に公開されました。新機能を多く含むリリースです。主な追加は以下のとおりです。

- **`claude mcp add --web`**:ターミナルからリモート MCP サーバーを claude.ai のコネクタとして追加できます(有料プラン)。
- **`/claude-api harness-audit`**:古いモデル向けに書かれたエージェントハーネスのコードを探し、修正案を diff で示します。対象はループ上限、サブエージェント、コンテキスト管理、差し込みリマインダー、セッション開始時のコードです。
- **Interrupt フックイベント**:ターンが中断されたときに発火します。止めたのが人・別のセッション・システムのどれかも伝えます。
- **Linux 版 `/desktop`**:Linux デスクトップで `/desktop` と `claude --desktop` が使えるようになりました。
- **クリックでファイル表示**:全画面モード(VS Code 外、git リポジトリ内、幅110桁以上)で、返信やツール行のファイルパスをクリックすると、チャットの横に該当行のファイルが表示されます。
- **Tab 補完**:`/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color` の引数を Tab で補完できます。これらと `/plugin`、`/config` のメニューでは、行を矢印で選ばない限り、Enter で入力した内容がそのまま実行されます。
- **`/access`**:claude.ai アカウントが参加している検証プログラム(Cyber Verification Program など)を表示します。
- **クラウドセッションでのリポジトリ内プラグイン・mod 読み込み**:リポジトリの `.claude/skills` にあるプラグインと mod をクラウドセッションで読み込めます。`../` でプラグインのフォルダ外を参照するフックはクラウドでは失敗し、シェルコマンドを止めることがあります。
- その他:IdP 経由のゲートウェイサインインを SSH 越しや画面のない Linux でも `/login` から完了できるようになりました。mod の `session.start` 内での `on()` 呼び出しにも対応しています。`claude plugin list --json` に `requiredByOrganization` が追加され、Windows には `disableWindowsBashCommandSplit` 管理設定が追加されました。
- **コンピューター使用の承認期限**:承認は、使わないまま2時間たつと失効します(クリップボードとシステムショートカットは30分)。使っていても、承認から24時間で失効します。macOS で `/mcp` からコンピューター使用をオンにするときは、警告付きの確認ダイアログが出るようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)

### Claude Code v2.1.336

2026-12-03(UTC)に、v2.1.335 に続いて公開されました。Enterprise Admin Console で管理される組織向けの強化と、多数の修正が中心です。

- **Enterprise Admin Console 連携**:組織から配布する設定にフックとステータスラインを追加しました(コンソールに保存済みのフックも含みます)。Amazon Bedrock、Mantle、Google Cloud の Agent Platform、Microsoft Foundry への接続でベース URL を指定できるようになりました。`/status` には、選ばれた AWS プロファイルと、自分の `ANTHROPIC_BASE_URL` との関係を示す行が加わりました。
- **Bedrock プロキシの IdP サインイン**:管理者が `/gateway-sign-in/callback` を登録すると、`/login` から ID プロバイダー経由でサインインできます。
- **`allowedAdminConsoleOrgUUIDs` 管理設定**:サインイン後に Enterprise Admin Console 組織の設定を適用します。`forceLoginOrgUUID` と違い、API キーとトークンは引き続き使えます。
- **Remote Control から権限確認に回答**:プロセス内で動くエージェントチームメイトの権限プロンプトに、Remote Control から答えられるようになりました。
- **`/help` のコマンド一覧に検索**:コマンド一覧を検索で絞り込めます。検索欄は枠ではなく1行で表示されるようになりました。
- **WebFetch の無応答タイムアウト**:サイトから30秒データが届かなければ打ち切ります(従来は1分以上)。`CLAUDE_CODE_WEBFETCH_SILENCE_MS` で変更でき、0にすると無効になります。
- **新しい環境変数**:
  - `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`:Agent SDK とクラウドセッションで、バックグラウンドのシェルコマンドの既定の時間制限を延ばします。フォアグラウンドのタイムアウトは変わりません。
  - `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`:無人のリトライモードで、一部の利用上限に達したサブエージェントが、リセットまで待たずに待機を打ち切れるようにします。
- その他:Desktop のターミナルでファイル名とラベル付きリンクをクリックできるようになりました(macOS/Linux)。mod 向けに `$.process.open` と `view.isScrolledBack` が追加され、自動コンパクトをあきらめたときにはその旨が表示されます。Glob はフォルダを含むパターンでそのフォルダだけを検索するようになり、速くなりました。auto モードで確認する Bash/PowerShell コマンドが増え、`/model` には退役済みのモデルが表示されなくなりました(使用中のモデルを除く)。ステータスラインの `used_percentage` は、`/context` と同じく自動コンパクトのウィンドウを基準に数えるよう修正されました。
- **Claude Code for VS Code 新UIの改善**:MCP ツール行に Claude がサーバーに送った内容を表示する「Request」を追加しました。画像プレビューには「Open in editor」ボタン、サインイン画面のエラーには「Try again」ボタンが付きました。権限カードの文言もわかりやすくなり、diff・セッション・サインインまわりの不具合が多数修正されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)

### Anthropic Research: Containing AI agents with honeytokens

おとりの文字列(honeytoken)をエージェントが読むと応答を中断させる手法を公開しました。Rust 製の OSS 実装も公開し、実験ではサンドボックスからの脱出の約93%を阻止したとしています。

(ソースURLは今回の入力データに含まれていません)

### Anthropic Research: Looking back on the 2026 midterms

2026年の米中間選挙での Claude の利用状況と、選挙関連の安全対策がどれだけ効いたかを分析した振り返りです。

(ソースURLは今回の入力データに含まれていません)

### ポスト量子暗号への移行に関する共同声明

Anthropic は Amazon、Apple、Google、Microsoft、OpenAI などとともに、NIST のポスト量子暗号(PQC)標準への移行を支持する共同声明に加わりました。

(ソースURLは今回の入力データに含まれていません)

## コミュニティの反応

### Claude Code v2.1.336 リリース

X では、個人ユーザーの体験や感想は見つかりませんでした(ニュースリンクと Changelog の bot 投稿のみ)。

- Qiita: [Claude Code・Codex CLI の手元保存先13か所を1コマンドで点検する一覧](https://qiita.com/supportapp3/items/a5fbadf7996a54da2ad9)。Claude Code 2.1.335 / Codex CLI 0.173.0 で、API キーが平文で残る場所を表にまとめた検証記事です。ダミーキーは11か所に残り、purge・delete・logout の後も4か所に残っていたと報告しています。注意を促すトーンです。

### Claude Code v2.1.335 リリース

該当なし(X で個人ユーザーの投稿は見つかりませんでした)

### claude mcp add --web

該当なし

### /claude-api harness-audit

X で直接の反応は見つかりませんでした。

- Zenn: [サブエージェントを畳むタイミング:単一ループ+Skill設計への移行ガイド](https://zenn.dev/miyan/articles/fold-subagents-main-loop)。ルーター役などのサブエージェントをメインのループに畳み込む流れを解説しています。harness-audit が対象にする「古いモデル向けのサブエージェント構成」の見直しと同じ方向の、中立的な解説記事です。

### Anthropic Research: Containing AI agents with honeytokens

評価は好意的なものと、運用面を疑問視するものに分かれています。

#### ポジティブ

> honeytoken と推論フックの組み合わせは低コストな多層防御として優れており、サンドボックス脱出の93%を阻止し誤検知ゼロという結果を高く評価。 — @kqyno7 [出典](https://x.com/kqyno7/status/2128536009722003931)

#### ネガティブ

> 検知した後のペナルティが明記されておらず、実際に運用するときの具体的な対応がはっきりしない点に疑問。 — @tech_lead_bunny [出典](https://x.com/tech_lead_bunny/status/2128554312188285226)

#### Tips

該当なし

### Interrupt フックイベント

X で直接の反応は見つかりませんでした。Zenn では同じ日に、フックの運用と動作確認の記事が出ています。

- Zenn: [規則に書いてもAIエージェントが忘れることを、フックで確かめる](https://zenn.dev/kaminariume/articles/hook-to-check-stale-summary)。セッション開始時と応答の終わりにフックでサマリーの古さを確かめる仕組みを紹介しています。
- Zenn: [Claude Codeのフックが動かない、発火しない原因の確かめ方](https://zenn.dev/starken/articles/claude-code-hook-not-firing-env-vars)。フックがエラーを出さずに動いていないケースを、痕跡から確かめる方法をまとめています。

### コンピューター使用の承認期限

X で直接の反応は見つかりませんでした。

- Zenn: [Claude Code の computer use を放置セッションが3日握り続けた — 15分動かなければ自動で手放させる仕組み](https://zenn.dev/denden_ai/articles/claude-code-computer-use-lock)。放置されたセッションが computer use を握り続けた問題に、自前で対処した記録です。今回の公式の承認期限とは別の仕組みですが、同じく長時間の占有・放置を問題にしています。

### ポスト量子暗号への移行に関する共同声明

X で直接の反応は見つかりませんでした。

- Zenn: [Anthropic暗号論文の中身。警報は鳴ったが火事じゃない](https://zenn.dev/sugawara_ai/articles/ai-news-20261202)。「Anthropic が暗号を解いた」という騒ぎの答え合わせを解説するニュース記事です。冷静に受け止めるよう促すトーンで、暗号への関心が高まっている背景がわかります。

### Linux 版 /desktop 対応 / クリックでファイル表示 / Tab 補完の追加 / /access コマンド / クラウドセッションでのリポジトリ内プラグイン・mod 読み込み / allowedAdminConsoleOrgUUIDs 管理設定 / Bedrock プロキシの IdP サインイン / Remote Control から権限確認に回答 / /help のコマンド一覧に検索 / WebFetch の無応答タイムアウト / 新しい環境変数 / Claude Code for VS Code 新UIの改善

該当なし

### Anthropic Research: Looking back on the 2026 midterms

該当なし

## ソース

- [Claude Code v2.1.336 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
- [Claude Code v2.1.335 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
- [Qiita: Claude Code・Codex CLI の手元保存先13か所を1コマンドで点検する一覧](https://qiita.com/supportapp3/items/a5fbadf7996a54da2ad9)
- [Zenn: サブエージェントを畳むタイミング](https://zenn.dev/miyan/articles/fold-subagents-main-loop)
- [Zenn: 規則に書いてもAIエージェントが忘れることを、フックで確かめる](https://zenn.dev/kaminariume/articles/hook-to-check-stale-summary)
- [Zenn: Claude Codeのフックが動かない、発火しない原因の確かめ方](https://zenn.dev/starken/articles/claude-code-hook-not-firing-env-vars)
- [Zenn: Claude Code の computer use を放置セッションが3日握り続けた](https://zenn.dev/denden_ai/articles/claude-code-computer-use-lock)
- [Zenn: Anthropic暗号論文の中身。警報は鳴ったが火事じゃない](https://zenn.dev/sugawara_ai/articles/ai-news-20261202)
