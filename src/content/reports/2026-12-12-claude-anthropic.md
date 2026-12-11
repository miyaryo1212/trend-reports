---
title: "リスク評価引き上げとClaude Code大型更新"
summary: "Anthropicは社内モデル「Model 7」を受けて自動AI R&Dリスクを「不確実」に引き上げ、次期フロンティアモデルの事前学習を1月まで延期した。Claude Codeはv2.1.345でワークフロー再開とプランモード刷新、v2.1.346でサンドボックスとOpenTelemetryを拡張した。"
importance: 4
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-12

features:
  - "[Anthropic] リスクレポート更新"
  - "[Anthropic Research] AI能力の加速に関するワーキングペーパー"
  - "[Claude Code] v2.1.345 ワークフロー再開"
  - "[Claude Code] v2.1.345 暗号解析時の自動モデル切替"
  - "[Claude Tag] Slack 版 Claude Tag が GA"
  - "[Claude Code] v2.1.345 プランモード刷新"
  - "[Claude Code] v2.1.345 Workforce Identity / Entra ID ログイン"
  - "[Claude Code] v2.1.345 VS Code 新ツール"
  - "[Claude Code] v2.1.345 /changelog"
  - "[Claude Code] v2.1.345 auto mode 厳格化"
  - "[Claude Code on the web] サブエージェントへのメッセージ送信"
  - "[Claude Code] v2.1.346 sandbox.allowNewRepositories"
  - "[Claude Code] v2.1.346 OpenTelemetry 拡張"
  - "[Anthropic Podcast] Inside Anthropic 第2回「What could AI help us discover?」"
codex_review: "自動AI研究のリスク評価変更は業界が注視すべき動きだが、根拠や延期の因果が見えず、現時点では重みを測りにくい。むしろワークフロー再開や権限・監査の細かな改善に、エージェント運用が実験から実務へ移る手触りを感じる。"
codex_importance: 4
---

## 公式アップデート

### Anthropic リスクレポート更新

Anthropic がリスクレポートを更新しました。社内の最新モデル「Model 7」の評価を受けて、自動 AI R&D(AI 研究開発の自動化)のリスク評価を「低」から「不確実」に引き上げています。あわせて、次期フロンティアモデルの事前学習を 1 月まで延期すると発表しました。

※ 入力データには一次ソースの URL が含まれていなかったため、リンクは記載していません。

### Anthropic Research: AI 能力の加速に関するワーキングペーパー

AI が自分自身の研究を自動化することで、2028 年末までに AI の能力が大きく加速する可能性を試算したワーキングペーパーです。

※ 入力データには一次ソースの URL が含まれていなかったため、リンクは記載していません。

### Anthropic Podcast「Inside Anthropic」第2回

第2回「What could AI help us discover?」が配信されました。テーマは、AI による科学的発見の加速です。

※ 入力データには一次ソースの URL が含まれていなかったため、リンクは記載していません。

### Claude Code v2.1.345(2026-12-10)

- **ワークフロー再開**: 失敗したワークフローや停止したワークフローを、`/workflows` で `p` を押すと再開できるようになった。完了済みのエージェントは再実行されない。
- **暗号解析時の自動モデル切替**: セーフガードが暗号解析と判定したメッセージでは、モデルが自動で切り替わる(Fable 5.2 → Fable 5.1、Opus 5.5 → Opus 5)。
- **プランモード刷新**: Explore / Plan エージェントを使うかどうかを Claude が自分で判断する。プランモードを提案するのは、進め方がはっきりしない場合だけになった。
- **Workforce Identity / Entra ID ログイン**: Anthropic の Enterprise Admin Console で管理している組織向けに、`/login` で Workforce Identity(Vertex AI)と Microsoft Entra ID(Foundry)によるサインインに対応した。gcloud や az を使ったサインインの代わりになる。Workforce Identity の管理者は、ユーザーが更新する前に、`/gateway-sign-in/callback` で終わるリダイレクト先を ID プロバイダーに登録しておく必要がある。
- **VS Code 新ツール**: 最近のターミナルコマンドとその出力、開いているタブの一覧を Claude が参照できるツールを追加した。それぞれ権限ルールで「確認を求める」設定や無効化ができる。
- **/changelog**: `/release-notes` が `/changelog` に名前を変えた。前回の更新以降の変更を表示し、検索もできる。旧名もそのまま使える。
- **auto mode 厳格化**: サンドボックス内の Bash コマンドも、ほかのコマンドと同じように確認の対象になった(`sandbox.autoAllowBashIfSandboxed` で自動承認されなくなった)。スキル・コマンド・エージェントのフックによる承認は無視される。
- **Claude Code on the web**: 実行中のサブエージェントのパネルにメッセージボックスが付いた。新しく作るクラウドセッションと Remote Control セッションのほとんどが対象。Remote Control で使うには v2.1.339 以降が必要。
- **Claude Tag**: Slack 版 Claude Tag がベータを終え、Team / Enterprise プランで一般提供(GA)になった。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)

### Claude Code v2.1.346(2026-12-11)

- **sandbox.allowNewRepositories**(macOS): この設定をオンにすると、サンドボックス内のコマンドでプロジェクト内に git リポジトリを clone・作成できる。
- **OpenTelemetry 拡張**: `OTEL_LOG_SYSTEM_PROMPTS` を追加した(初期設定はオフ)。オンにすると、カスタムのシステムプロンプトと追記したシステムプロンプトがトレーススパンに記録される。スパンには `error.type`、リクエスト設定、ツール名も追加された。失敗したターンのステータスが error になるため、これを数えているダッシュボードやアラートは見直しが必要になる。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)

## コミュニティの反応

### Anthropic リスクレポート更新

該当なし(収集できた投稿はニュースのまとめや意見表明だけで、個人の利用体験に当たるものはありませんでした)。

### AI 能力の加速に関するワーキングペーパー

該当なし

### ワークフロー再開(v2.1.345)

#### ポジティブ

> 長時間動くマルチエージェントの作業で、1 ステップが失敗したときの立て直しが安く済む。細かいエージェントに大量に分けるワークフローほど実用的な価値が高い。 — @Josephyala [出典](https://x.com/Josephyala/status/2131461518059303035)

#### ネガティブ

> ワークフローを止めている間にファイルが変わった場合、完了済みのステップは今はもう無いコードを前提にしている。それでも再開すべきか、最初からやり直すべきか。 — @aguardientico [出典](https://x.com/aguardientico/status/2131480481174610379)

温度感としては、機能自体は歓迎されているものの、再開時に状態の整合性が取れるかを懸念する声もあります。

### 暗号解析時の自動モデル切替

該当なし

### Slack 版 Claude Tag の GA

該当なし(公式寄りの投稿やニュースまとめだけで、個人の実体験に当たる投稿はありませんでした)。

### プランモード刷新(v2.1.345)

#### Tips

> Plan mode を有効にすると、コードに手を入れる前にリポジトリを読んで変更計画を立ててくれるので、取引ボットのような危険な編集を防げる。Shift+Tab で plan mode に切り替えてプロンプトを貼り、承認する前にフィードバックして計画を直せる。 — @cryptojezuz [出典](https://x.com/cryptojezuz/status/2131441416505315662)

※ 今回の刷新内容(Claude が Explore / Plan エージェントの使用を判断する点)に直接触れた反応はまだ見当たりません。

### Workforce Identity / Entra ID ログイン、VS Code 新ツール、/changelog、auto mode 厳格化、サブエージェントへのメッセージ送信、sandbox.allowNewRepositories、OpenTelemetry 拡張、Inside Anthropic 第2回

該当なし

## ソース

- [Claude Code v2.1.346 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
- [Claude Code v2.1.345 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
- [@Josephyala の投稿](https://x.com/Josephyala/status/2131461518059303035)
- [@aguardientico の投稿](https://x.com/aguardientico/status/2131480481174610379)
- [@cryptojezuz の投稿](https://x.com/cryptojezuz/status/2131441416505315662)
