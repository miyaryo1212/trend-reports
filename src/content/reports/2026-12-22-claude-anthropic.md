---
title: "Opus 5.6・Sonnet 5.6が登場、憲法v2も公開"
summary: "Claude Opus 5.6とSonnet 5.6がリリースされ、Claude Code v2.1.354で既定モデルになりました。どちらも1Mコンテキストです。Claudeの憲法v2、新モデル向けセーフガードの拡充、有料プランの利用上限を期間限定で最大2倍にする施策も発表されています。"
importance: 4
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-22

features:
  - "Claude Opus 5.6・Sonnet 5.6 リリース"
  - "有料プランの利用上限を最大2倍に(期間限定)"
  - "Opus 5.6 の fast mode(Google Cloud)"
  - "5.6移行に伴う既定モデル・挙動変更"
  - "Claudeの憲法(Constitution) v2 公開"
  - "新モデル向けセーフガード拡充"
  - "Claude Managed Agents Server(セルフホスト版)のライセンス公開"
  - "コネクタとのファイル送受信"
  - "Shift+Up/Downでエフォート変更"
  - "sandbox.filesystem.ask 追加"
  - "Code Review: リポジトリ別の月次支出上限"
  - "/goal 強化"
  - "フルスクリーンUI改善(横スクロール・iTerm2画像サムネイル)"
  - "同時オープン中セッション再開時の通知とMEMORY.md上限超過警告"
  - "VS Code: システム通知"
  - "アラインメント手法の技術レポート公開"
codex_review: "モデル更新より、既定値の切り替えで設定やデータ保持、リージョンごとの運用に波及する点が気になります。憲法改訂と研究向け制限も興味深い一方、利用者の実感や性能比較が乏しく、現時点では期待先行です。"
codex_importance: 4
---

## 公式アップデート

Claude Code v2.1.354 が 2026-12-21(UTC)に公開されました。新モデル以外の項目も、このリリースノートの内容です。

### Claude Opus 5.6・Sonnet 5.6 リリース

新しいモデルが 2 つ追加され、Claude Code ではほとんどのプランとプロバイダーで既定のモデルになりました。

| モデル | モデル ID | コンテキスト | 料金(入力/出力、100万トークンあたり) |
|---|---|---|---|
| Claude Opus 5.6 | `claude-opus-5-6` | 1M | $4 / $20 |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | 1M | $2 / $10 |

- アカウントに保存されている Opus 5.5 や Sonnet 5.5 の選択は、5.6 に切り替わります。設定に書いたモデル ID はそのままです。5.5 に戻すには `/model claude-opus-5-5` を使います。
- Step 1 の抽出によると、claude.ai の Free プランでは Sonnet 5.6 が既定になります。
- `/claude-api` スキルが 5.6 向けに更新されました。移行と、プロンプトの書き方のガイダンスが含まれます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### 5.6移行に伴う既定モデル・挙動変更

- **エフォート**: Opus 5.6 と Sonnet 5.6 は medium から始まります。5.5 で保存したエフォートや auto-compact の設定は引き継がれないため、`/effort` や `/autocompact` で設定し直します。
- **Enterprise**: 5.6 は最初は無効で、管理者が有効にします。有効にしたあとも、既定は当面 Opus 5.5 のままです。
- **データ保持**: 既定の Opus は、データ保持が必要なモデルになりました。組織がそのモデルでのゼロデータ保持を確認済みであれば別です。Opus 5.5 を使い続けるには `ANTHROPIC_DEFAULT_OPUS_MODEL` を設定します。
- **Amazon Bedrock**:
  - EU・日本・オーストラリアには 5.6 のプロファイルがないため、古い Opus と Sonnet のままです。`ANTHROPIC_BEDROCK_REGION_PREFIX=global` を設定すると、すべてのモデルが global プロファイルに移ります。
  - Mantle エンドポイント(`bedrock-mantle`)では、5.6 はまだ使えません。
  - ほとんどのリージョンで、`sonnet` と `opusplan` が Sonnet 5.6 になりました(以前は 4.5)。これに伴って to-do リストがオフになります。`CLAUDE_CODE_ENABLE_TODO_TOOLS=1` で残せます。
  - Sonnet 5.6 に移ったターミナルと VS Code のセッションは、モードを指定していなければ auto mode で始まります。止めるには `disableAutoMode` を `"disable"` にします。
- **Google Cloud の Agent Platform と Bedrock の主なリージョン**: 既定が 5.6 になりました。クォータがないとリクエストが失敗したり、応答が返らなくなったりします。その場合は `ANTHROPIC_DEFAULT_OPUS_MODEL` と `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定します。
- **Microsoft Foundry**: 既定が Sonnet 5.6 になりました。`claude-sonnet-5-6` をデプロイするか、デプロイ済みのモデルを `ANTHROPIC_DEFAULT_SONNET_MODEL` に指定します。
- **Claude apps gateway**: 5.5 のままです。`auto_include_builtin_models` は 5.6 を含めないため、管理者が `models` に追加するまで 5.6 へのリクエストは拒否されます。
- **互換性のない変更(breaking)**: `CLAUDE_CODE_EXTRA_BODY` で thinking を `disabled` や `between_tools` にしていると、Sonnet 5.6 ではエラーになります。この設定を外すか、`between_tools` を受け付ける Sonnet 5.5 に固定します。
- **セルフホストランナー**: 既定の Opus と Sonnet が変わりました。アクセス権やクォータがないと、セッションが失敗する、応答が返らなくなる、モデルが切り替わる、といったことが起きます。`ANTHROPIC_DEFAULT_OPUS_MODEL` と `ANTHROPIC_DEFAULT_SONNET_MODEL` の両方を設定します。ただし、`claude-opus-5-6` を名前で指定されたセッションにはこの 2 つが効きません。ゲートウェイにこのモデルがなければ追加するか、ランナーの設定に `"fallbackModel": ["claude-opus-5-5"]` を書きます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### Opus 5.6 の fast mode(Google Cloud)

- Google Cloud の Agent Platform(Vertex)と、Claude Models on Google Cloud(Anthropic 管理)で、Opus 5.6 の fast mode が使えるようになりました。料金は通常の 2 倍で、対象リージョンは `global`・`us`・`eu` です。Step 1 の抽出では速度は 2.5 倍です。
- Agent Platform のターミナルでは、`/fast` を実行すると、fast mode を使える場所で Opus 5.6 に切り替わります。
- `--settings` の `"fastMode": true` は、これまで Opus 5.5 では無視されていましたが、Agent Platform では Opus 5.6 を fast mode で動かすようになりました。`-p` ではこの切り替えの通知が出ません。
- ターミナルと VS Code では、fast mode をオンにして始めた新しいセッションは、Opus 5.6 を fast mode で使えない環境なら Opus 5.5 のままです。モデルメニューで Opus 5.6 を選ぶと切り替わります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### 有料プランの利用上限を最大2倍に(期間限定)

Step 1 の抽出によると、claude.ai の有料プランの利用上限が、12 月 21 日から 1 月 3 日まで最大 2 倍になります。入力データに公式発表の URL はありません。

### Claudeの憲法(Constitution) v2 公開

Step 1 の抽出によると、Claude の憲法の v2 が公開されました。内容は大幅に短くなり、マルチエージェントでの自律的な作業についての節が新しく加わっています。構成は「役割」と「性格」を中心に組み直されています。入力データに公式発表の URL はありません。

### 新モデル向けセーフガード拡充

Step 1 の抽出によると、生物・サイバー・LLM の事前学習研究・暗号の分野で、一部のリクエストが旧モデルに振り分けられるようになります。また、Opus 5.6 は Anthropic の責任あるスケーリングポリシー(RSP)の CB-2 閾値に当たるとされています。Zenn の [Tech Watch 2026-12-21](https://zenn.dev/laiken/articles/20261221-tech-watch) にも、Anthropic の発表「Expanding our safeguards on AI research」が紹介されています。

### Claude Managed Agents Server(セルフホスト版)のライセンス公開

Step 1 の抽出によると、Claude Managed Agents Server のライセンスが公開されました。Managed Agents API とハーネスを自社のインフラで運用できます。入力データに公式発表の URL はありません。

### アラインメント手法の技術レポート公開

Step 1 の抽出によると、2026 年 12 月時点の学習と評価の手法をまとめた技術レポートが 2 本公開されました。入力データに公式発表の URL はありません。

### コネクタとのファイル送受信

ターミナル、VS Code、デスクトップアプリで使えます。`-p` では使えません。Team と Enterprise では、オーナーが「File transfers」をオンにする必要があります。

- **送信**: ローカルのファイルを、対応しているコネクタに送れます。コネクタごとに、最初のファイルを送る前に Claude が確認します。
- **受信**: コネクタが提供するファイルを、`~/.claude/projects` の下の `connector-downloads` に保存できます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### Shift+Up/Downでエフォート変更

Shift+Up/Down でエフォートを変えられるようになりました。Apple Terminal では Ctrl+X のあとに `=` か `-` を押します。

- クラウドプロバイダーでは、最新のモデルでだけ使えます。
- Claude apps gateway と、テレメトリをオフにした Claude API では使えません。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### sandbox.filesystem.ask 追加

`sandbox.filesystem.ask` が追加されました。ここに書いたパスは、サンドボックス内のコマンドが開こうとしたときに確認のプロンプトが出て、許可するまで開けません。フルスクリーンのサンドボックス許可プロンプトは、キー操作に加えてクリックでも答えられるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### Code Review: リポジトリ別の月次支出上限

Code Review の管理設定で、リポジトリごとに月の支出上限を設定できるようになりました。全リポジトリ共通の既定値も、特定のリポジトリだけの上限も設定できます。よく使われる 1 つのリポジトリが予算を使い切るのを防ぐためです。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### /goal 強化

- `/goal` に書ける文字数が 4,000 字から 8,000 字に増えました。
- ゴールを満たすと、以前より早く止まります。
- 「20 ターンで止める」のような上限だけでゴールが終わった場合は、そう伝えるようになりました。
- 関連する修正: `/goal` が有効なとき、Esc を押してから 1 分以内に Claude が勝手に作業を再開することがありました。また、auto-continue をオフにしていても、利用上限がリセットされたあとのチェックインで再開することがありました。どちらも修正されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### フルスクリーンUI改善(横スクロール・iTerm2画像サムネイル)

どちらもサードパーティのプロバイダーでは使えません。

- **横スクロール**: 幅の広い表やコードブロックを、マウスで横にスクロールできるようになりました。`CLAUDE_CODE_HORIZONTAL_SCROLL=0` にすると、横スクロールせずに折り返して表示します。
- **画像サムネイル**: iTerm2 3.7.9 以降で、トランスクリプトに画像のサムネイルが表示されます。tmux の中では表示されません。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### 同時オープン中セッション再開時の通知とMEMORY.md上限超過警告

- デスクトップアプリや別のターミナルで開いたままの会話をターミナルで再開すると、通知が出るようになりました。2 つのセッションは互いの作業を見られないためです。
- auto memory の `MEMORY.md` が読み込み上限(200 行または 25KB)を超えていると、起動時に警告が出て、`/status` にもその行が表示されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

### VS Code: システム通知

VS Code 拡張の新しい見た目で、OS のシステム通知を使えるようになりました。別のウィンドウで作業しているときに、Claude の応答が必要になると通知されます。`claudeCode.systemNotifications` をオンにすると有効になります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)

## コミュニティの反応

### Claude Opus 5.6・Sonnet 5.6 リリース

X で見つかった投稿は、リークやリリースの告知、ニュースの拡散が中心でした。個人ユーザーが実際に使った体験や感想は見つかっていません。

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### 有料プランの利用上限を最大2倍に(期間限定)

好意的な反応が中心です。

#### ポジティブ

> 利用量が 2 倍になり、上限も無料でリセットされたので、年末の生産性がかなり上がりそう — @KexhavGupta [出典](https://x.com/KexhavGupta/status/2135118106079195169)

> Opus 5.6 の 2 倍期間を活かして、アプリ開発を一気に進めたい — @isakeng9 [出典](https://x.com/isakeng9/status/2135117467341189566)

#### ネガティブ

該当なし

#### Tips

該当なし

### 新モデル向けセーフガード拡充

批判的な反応が出ています。

#### ポジティブ

該当なし

#### ネガティブ

> Opus 5.6 の新しい制限で、PPTX の作成までブロックされた。物理に関する内容も断られるようになった — @stockdatamarket [出典](https://x.com/stockdatamarket/status/2135118586884800600)

> セーフガードが強化されたことで、守られた領域の用途は 90% の人が避けるようになるだろう — @sultaanvl [出典](https://x.com/sultaanvl/status/2135119092705058882)

#### Tips

該当なし

### /goal 強化

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

今回の更新を直接扱った投稿はありません。関連する記事として、Zenn に次の記事があります。`/goal` は自分の作業だけで終わる仕事には向いているものの、相手の返事を待つ時間がある仕事には向かないとしています。代わりに、デスクトップアプリのスケジュール実行と「承認の範囲」の書き方で回す構成を紹介しています。トーンは中立的な実務向けです。

- [Claude Code の /goal は待ち時間のある仕事に向かない。スケジュール実行と「承認の範囲」で回すようにした](https://zenn.dev/takajack/articles/5aee0d898d58f4)

### その他のアップデート

次の項目には、X の個人ユーザーの反応も、関連する Zenn・Qiita の記事も見つかりませんでした。

- Opus 5.6 の fast mode(Google Cloud)
- 5.6移行に伴う既定モデル・挙動変更
- Claudeの憲法(Constitution) v2 公開
- Claude Managed Agents Server(セルフホスト版)のライセンス公開
- アラインメント手法の技術レポート公開
- コネクタとのファイル送受信
- Shift+Up/Downでエフォート変更
- sandbox.filesystem.ask 追加
- Code Review: リポジトリ別の月次支出上限
- フルスクリーンUI改善
- 同時オープン中セッション再開時の通知とMEMORY.md上限超過警告
- VS Code: システム通知

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Claude Code v2.1.354 リリースノート](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
- [Zenn: Tech Watch 2026-12-21: 研究を任せる境界](https://zenn.dev/laiken/articles/20261221-tech-watch)
- [Zenn: Claude Code の /goal は待ち時間のある仕事に向かない。スケジュール実行と「承認の範囲」で回すようにした](https://zenn.dev/takajack/articles/5aee0d898d58f4)
- [@KexhavGupta の投稿](https://x.com/KexhavGupta/status/2135118106079195169)
- [@isakeng9 の投稿](https://x.com/isakeng9/status/2135117467341189566)
- [@stockdatamarket の投稿](https://x.com/stockdatamarket/status/2135118586884800600)
- [@sultaanvl の投稿](https://x.com/sultaanvl/status/2135119092705058882)
