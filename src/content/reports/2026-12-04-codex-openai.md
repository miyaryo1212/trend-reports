---
title: "OpenAI、Salesforce提携拡大とPQC共同声明"
summary: "OpenAIはSalesforceとの提携を広げ、営業・マーケ・RevOps向けの更新版プラグインをChatGPTとdotsで使えるようにした。Intuitと共同で作ったセキュリティ基盤NightFalcon、アライメントの測り方の解説、ポスト量子暗号の共同声明も公開した。Codex CLIは0.175.0系のαをさらに10本出した。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-04

features:
  - "OpenAI×Salesforce 提携拡大"
  - "Codex CLI 0.175.0-alpha.18〜alpha.27"
  - "Intuit NightFalcon"
  - "How we measure alignment"
  - "ポスト量子暗号移行の共同声明"
codex_review: "Salesforce連携は日々の手間を減らす現実的な一手だが、独自性は薄く、CRM各社のAI統合競争の延長に見える。むしろPQC移行の共同声明は地味でも長期の基盤に効く話で、一次情報の確認が待たれる。"
codex_importance: 3
---

## 公式アップデート

### OpenAI×Salesforce 提携拡大

- Salesforceとの提携を拡大した。
- 更新版のSalesforceプラグインを使うと、営業・マーケティング・RevOpsのワークフローをChatGPTとdotsから動かせる。

※ 入力データには、この発表の一次ソースURLが含まれていません。

### Codex CLI 0.175.0-alpha.18〜alpha.27

- 0.175.0系のプレリリースを10本公開した。公開時刻はいずれも2026-12-03(UTC)。
  - alpha.18:09:07 / alpha.19:10:32 / alpha.20:11:26 / alpha.21:12:50 / alpha.22:14:15
  - alpha.23:15:57 / alpha.24:17:51 / alpha.25:19:19 / alpha.26:21:06
  - alpha.27:21:23(公開者:imac-oai。他の9本はgithub-actions[bot])
- 10本とも、リリースノートは「Release 0.175.0-alpha.N」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.27)

### Intuit NightFalcon

- IntuitとOpenAIが共同で構築したセキュリティ基盤。
- OpenAIのサイバー能力を使い、調査の自動化と修復を支援する。

※ 入力データには、この発表の一次ソースURLが含まれていません。

### How we measure alignment

- OpenAIが、アライメントの測り方を解説する記事を公開した。
- 取り上げている手法は3つ。
  - 静的評価
  - 学習中・運用中の監視
  - 敵対的監査
- それぞれの手法の限界にも触れている。

※ 入力データには、この発表の一次ソースURLが含まれていません。

### ポスト量子暗号移行の共同声明

- OpenAIは、Amazon・Google・Microsoftなどと共同声明を出し、NIST PQC標準を早く採用するよう呼びかけた。
- Qiitaの記事によると、署名したのはAmazon・Anthropic・Apple・Cloudflare・Google・Microsoft・OpenAI・Oracleの8社で、声明の日付は2026年12月2日。

※ 入力データには、この発表の一次ソースURLが含まれていません。

## コミュニティの反応

### OpenAI×Salesforce 提携拡大

#### ポジティブ

> Salesforceの拡張プラグインでCRMとChatGPTの間のコピペが減れば、1日20分は浮きそうで嬉しい(好意的) — @aksenHQ [出典](https://x.com/aksenHQ/status/2128249477781913731)

#### ネガティブ

該当なし

#### Tips・関連記事

- [ChatGPT Plus全世界でdots提供開始｜Salesforce連携とPQC共同声明まで整理](https://qiita.com/picnic/items/de8a24188691fc746e30)(Qiita)
  - 12月3日前後のOpenAIの発表(dots、Salesforce提携拡大、PQC共同声明)をまとめた記事(中立)。

### Codex CLI 0.175.0-alpha.18〜alpha.27

該当なし

### Intuit NightFalcon

該当なし(X上の投稿はニュースのまとめや公式リンクの共有だけで、実際に使った人の感想は見つからなかった)

### How we measure alignment

該当なし(X上の投稿は公式記事の引用・要約・翻訳ばかりで、利用者自身の体験や意見は見つからなかった)

### ポスト量子暗号移行の共同声明

X上の反応は該当なし。

#### 関連記事

- [【速報】Anthropic・OpenAIら8社が異例の共同声明。SSH・TLS・VPNの耐量子化が「今すぐ」の宿題に](https://qiita.com/emi_ndk/items/dd2710b0617cf8831dfc)(Qiita)
  - 共同声明を受けて、RSAや楕円曲線だけで鍵交換しているサーバーやVPNは今すぐ見直すべきだと促す記事(危機感を強めに打ち出したトーン)。
- [ChatGPT Plus全世界でdots提供開始｜Salesforce連携とPQC共同声明まで整理](https://qiita.com/picnic/items/de8a24188691fc746e30)(Qiita)
  - 共同声明の要点も整理している(中立)。

## ソース

- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.175.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.27)
- [rust-v0.175.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.26)
- [rust-v0.175.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.18)
- [@aksenHQ の投稿(X)](https://x.com/aksenHQ/status/2128249477781913731)
- [ChatGPT Plus全世界でdots提供開始｜Salesforce連携とPQC共同声明まで整理(Qiita)](https://qiita.com/picnic/items/de8a24188691fc746e30)
- [Anthropic・OpenAIら8社が異例の共同声明(Qiita)](https://qiita.com/emi_ndk/items/dd2710b0617cf8831dfc)
