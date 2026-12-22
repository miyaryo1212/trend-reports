---
title: "金融向けChatGPT刷新と安全性ケース義務化"
summary: "OpenAIがGPT-6.3 Astraを使ったChatGPT for Financial Servicesを刷新し、金融データの連携機能を広げた。推論を伴う研究ジョブすべてに安全性ケースを義務付ける方針も出した。Codex CLIは0.181系のalphaが始まった。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-23

features:
  - "ChatGPT for Financial Services刷新 (GPT-6.3 Astra搭載)"
  - "OpenAI安全性ケース方針アップデート"
  - "Codex CLI 0.180.0-alpha.22〜alpha.29 / 0.181.0-alpha.1〜alpha.2"
codex_review: "金融データ連携の拡充は、汎用チャットを実務の端末へ変える堅実な一歩。ただし業界全体を揺らす新機軸というより、既存金融ツールとの統合競争に見える。安全性ケースの実行前義務化は地味だが、研究統制を運用に落とす点で注目したい。"
codex_importance: 3
---

## 公式アップデート

※ Codex CLI以外の2項目は、Step 1で抽出された内容をもとにしている。一次ソースのURLは入力データに含まれていなかったため、リンクは付けていない。

### ChatGPT for Financial Services刷新 (GPT-6.3 Astra搭載)

- 金融業界向けのChatGPT for Financial Servicesが刷新され、GPT-6.3 Astraで動くようになった。
- 追加された機能は次のとおり。
  - 金融情報に特化した検索インデックス
  - Company Screeners(企業スクリーニング)
  - Office・メールとの連携
  - 決算説明会の再生
  - LSEG I/B/E/S と Grata のデータ

### OpenAI安全性ケース方針アップデート

- 推論を伴う研究ジョブはすべて、承認済みの安全性ケース(safety case)がないと実行できなくなった。この義務は「Control Room」で強制される。
- 未公開モデル「IM2」の安全性ケースが公開された。

### Codex CLI 0.180.0-alpha.22〜alpha.29 / 0.181.0-alpha.1〜alpha.2

- 2026-12-22(UTC)の1日で、合わせて10個のリリースが公開された。
  - 0.180系: `alpha.22` 05:18 → `alpha.23` 07:26 → `alpha.24` 08:49 → `alpha.25` 10:42 → `alpha.26` 13:35 → `alpha.27` 15:17 → `alpha.28` 17:54 → `alpha.29` 19:37
  - 0.181系: `alpha.1` 20:55 → `alpha.2` 21:16
- 0.181.0系のalphaが今回初めて出た。`0.181.0-alpha.2` だけは、作成者が `codex-cli-alpha-release[bot]` になっている(ほかは `github-actions[bot]`)。
- どのリリースノートも本文は「Release 0.18x.0-alpha.N」の1行だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.2)

## コミュニティの反応

### ChatGPT for Financial Services刷新 (GPT-6.3 Astra搭載)

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### 中立

> 公式発表を整理し、今回の更新を「試すか様子見か」という観点で解説するQiita記事。ハムスターとインコの2匹が掛け合う形式で書かれている(中立・解説的)。 — kinamocchi_tech「[ChatGPT for Financial Servicesの更新、試すか様子見か｜公式発表を3分で整理](https://qiita.com/kinamocchi_tech/items/eca11b141e157301fc93)」

#### Tips

該当なし

X/Twitterでは、個人ユーザーが実際に使った感想やTipsは見つからなかった。

### OpenAI安全性ケース方針アップデート

該当なし

### Codex CLI 0.180.0-alpha.22〜alpha.29 / 0.181.0-alpha.1〜alpha.2

該当なし

## ソース

- [Codex CLI rust-v0.180.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.22)
- [Codex CLI rust-v0.180.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.23)
- [Codex CLI rust-v0.180.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.24)
- [Codex CLI rust-v0.180.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.25)
- [Codex CLI rust-v0.180.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.26)
- [Codex CLI rust-v0.180.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.27)
- [Codex CLI rust-v0.180.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.28)
- [Codex CLI rust-v0.180.0-alpha.29](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.29)
- [Codex CLI rust-v0.181.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.1)
- [Codex CLI rust-v0.181.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.2)
- [Qiita: ChatGPT for Financial Servicesの更新、試すか様子見か｜公式発表を3分で整理](https://qiita.com/kinamocchi_tech/items/eca11b141e157301fc93)
