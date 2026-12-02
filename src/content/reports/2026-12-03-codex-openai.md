---
title: "OpenAI、AWSとの提携を拡大しBedrockでGPT-6提供"
summary: "re:Invent 2026でOpenAIとAWSの提携拡大が発表され、Amazon BedrockでGPT-6 Cyber/Sol/Lunaが使えるようになった。ChatGPT dotsは提供地域とプランを広げ、代理購入機能も加えた。Codex CLIは0.175.0系のαを10本公開した。"
importance: 4
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-03

features:
  - "ChatGPT dots 提供拡大・新機能"
  - "OpenAI×AWS re:Invent 2026 提携拡大"
  - "フロンティアモデル需要レポート"
  - "Codex CLI 0.175.0-alpha.2〜alpha.11"
codex_review: "AWS経由で最上位モデルを企業基盤に載せる動きは、導入障壁を下げる点で実利が大きい。一方、発表の一次ソースがなく、CLIの大量α公開も中身が見えないため、華やかな提携の割に評価材料はまだ薄い。"
codex_importance: 4
---

## 公式アップデート

### ChatGPT dots 提供拡大・新機能

- 提供対象を広げた。Plusは全世界、EEA・英国・スイスにも開放し、Businessは全シートで使えるようになった。
- 新機能を2つ追加した。
  - 承認付きの自動ログイン
  - ChatGPT Walletでの代理購入(米国のPlus/Proユーザー限定)

※ 入力データには、この発表の一次ソースURLが含まれていません。

### OpenAI×AWS re:Invent 2026 提携拡大

- Amazon BedrockでGPT-6 Cyber、GPT-6 Sol、GPT-6 Lunaの提供を始めた。
- Bedrock Managed Agentsをプレビュー公開した。
- AWS ContinuumとCodexを連携させた。
- オンプレミスでの実行に対応した。

※ 入力データには、この発表の一次ソースURLが含まれていません。

### フロンティアモデル需要レポート

- OpenAIがフロンティアモデルの需要に関する経済調査を公開した。
- 4月から11月にかけて、ビジネスユーザー1人あたりのフロンティアモデル利用量が3.5倍になったとしている。

※ 入力データには、この発表の一次ソースURLが含まれていません。

### Codex CLI 0.175.0-alpha.2〜alpha.11

- 0.175.0系のプレリリースを10本公開した。公開時刻はいずれも2026-12-02(UTC)。
  - alpha.2:07:51 / alpha.3:09:11 / alpha.4:10:29 / alpha.5:11:51 / alpha.6:12:34
  - alpha.7:13:55 / alpha.8:15:21 / alpha.9:16:51 / alpha.10:18:12
  - alpha.11:19:41(公開者:imac-oai。他の9本はgithub-actions[bot])
- 10本とも、リリースノートは「Release 0.175.0-alpha.N」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.11)

## コミュニティの反応

### ChatGPT dots 提供拡大・新機能

#### ポジティブ

該当なし

#### ネガティブ

> dotsを試したが役に立たなかった。ここ数か月のOpenAIの失速に強く失望しており、Grokへの全面移行を考えている(批判的) — @apex_ether [出典](https://x.com/apex_ether/status/2128239144929509667)

#### Tips・関連記事

- [Meta の Muse、Claude Duet、OpenAI の dot の技術比較](https://qiita.com/hisashi-ito/items/2b11d4f8a4f78777037e)(Qiita)
  - dotとMeta Muse、Claude Duetを各社の公開文書をもとに比べた記事。比較の下書きはdot自身に書かせている(中立)。
- [[イベント実施レポート] AIと働く日常を語る夜「Dots Night」を開催しました！](https://zenn.dev/sboai_tech/articles/a8cf7d5eae54b5)(Zenn)
  - SB OAI Japanが11月25日に東京で開いたイベントの報告。社内エンジニアが、dotを使ったタスク管理や資料作成の実例を紹介している(好意的)。

### OpenAI×AWS re:Invent 2026 提携拡大

X上の反応は該当なし。

#### 関連記事

- [【AWS re:Invent 2026】 Day 2 CEO Keynoteまとめ](https://qiita.com/loriq38161141/items/d73cd4e4344a540cc618)(Qiita)
  - re:Invent 2026 CEO Keynote(現地時間12月1日)の現地参加レポート(中立)。

### フロンティアモデル需要レポート

該当なし

### Codex CLI 0.175.0-alpha.2〜alpha.11

X上の投稿は0.175.0αの個別の変更点ではなく、Codex CLI全般の使い方に関するもの。

#### ポジティブ

> 事前チェックに失敗したら操作を止める設定が、事故防止に効いている(好意的) — @lovelessx0911 [出典](https://x.com/lovelessx0911/status/2128237924936511946)

> 信頼できるマシンで `approval_policy="never"` に設定すると、スムーズに動く(好意的) — @MattG159 [出典](https://x.com/MattG159/status/2128235061401309282)

#### ネガティブ

> 反証となる行を読ませても、誤った修正を続けるケースがほとんどで、前提を明示しないと軌道修正しにくい(批判的) — @plkiouyhh [出典](https://x.com/plkiouyhh/status/2128234680051007720)

#### Tips

> `~/.codex/config.toml` に `approval_policy="never"` を書くか、`--dangerously-bypass-approvals-and-sandbox` を付けて起動すると、承認をスキップできる。投稿者は「信頼できるマシン」での利用を前提にしている — @MattG159 [出典](https://x.com/MattG159/status/2128235061401309282)

> 事前チェックに失敗したときは操作を止める設定にしておくと、安全に運用できる — @lovelessx0911 [出典](https://x.com/lovelessx0911/status/2128237924936511946)

- [Codex CLI を Windows の PowerShell 5.1 で動かすと、日本語が黙って化ける（終了コード 0）](https://zenn.dev/kamijo_aoto/articles/codex-cli-windows-japanese-mojibake)(Zenn)
  - PowerShell 7が入っていない日本語Windows(コードページ932)では、Codex CLIはPowerShell 5.1でコマンドを動かす。この環境では日本語が文字化けし、それでも終了コードは0のまま返るという注意喚起。
- [Codex Subagents の使い方: 並列レビューと Custom agent の設定手順](https://zenn.dev/kmn/articles/2c7a6125c99c3a)(Zenn)
  - `.codex/config.toml` の最小設定、Custom agentのTOML、観点別に並列でPRレビューさせるプロンプト例をまとめた記事。

## ソース

- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.175.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.11)
- [rust-v0.175.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.10)
- [rust-v0.175.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.2)
- [Meta の Muse、Claude Duet、OpenAI の dot の技術比較(Qiita)](https://qiita.com/hisashi-ito/items/2b11d4f8a4f78777037e)
- [Dots Night 開催レポート(Zenn)](https://zenn.dev/sboai_tech/articles/a8cf7d5eae54b5)
- [【AWS re:Invent 2026】 Day 2 CEO Keynoteまとめ(Qiita)](https://qiita.com/loriq38161141/items/d73cd4e4344a540cc618)
- [Codex CLI を Windows の PowerShell 5.1 で動かすと、日本語が黙って化ける(Zenn)](https://zenn.dev/kamijo_aoto/articles/codex-cli-windows-japanese-mojibake)
- [Codex Subagents の使い方(Zenn)](https://zenn.dev/kmn/articles/2c7a6125c99c3a)
