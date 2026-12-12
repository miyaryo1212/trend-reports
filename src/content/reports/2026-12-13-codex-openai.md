---
title: "Codex CLIのAstraがBedrock・Vertex AI対応"
summary: "Codex CLI 0.177.3のリリースノートが更新され、GPT-6.3 Astraが同梱カタログの標準モデルになり、Amazon BedrockとGoogle Vertex AIでも使えると明記された。ほかに正式版0.177.4と、次期版0.178.0-alpha.4/alpha.5が公開されたが、どちらも変更内容は書かれていない。"
importance: 2
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-13

features:
  - "GPT-6.3 Astra on Amazon Bedrock / Google Vertex AI (Codex CLI 0.177.3)"
  - "Codex CLI 0.177.4"
  - "Codex CLI 0.178.0-alpha.4 / alpha.5"
codex_review: "モデルをAWSとGoogleの基盤でも選べるのは、Codexの導入障壁を下げる堅実な一歩。ただ、リリースノートが薄く、利用者の反応も乏しい段階で、業界の勢力図を変えるほどの発表と見るのは早そうだ。"
codex_importance: 2
---

## 公式アップデート

### GPT-6.3 Astra on Amazon Bedrock / Google Vertex AI (Codex CLI 0.177.3)

前回のレポートの時点では、0.177.3のリリースノートに変更内容が書かれていなかった。今回、次の内容が追記されていた。

**新機能**

- GPT-6.3 AstraがCodexに同梱されたモデルカタログの標準モデルになった。Amazon BedrockとGoogle Vertex AIでも使える(#67276)。

**バグ修正**

- BedrockとVertex AIでは使えないPersistent reasoningの選択肢を表示しないようにした。Vertex AIではFast modeも表示しない(#67276)。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.3)

### Codex CLI 0.177.4

- 正式版のパッチリリースとして、2026-12-12 19:41(UTC)に公開された。
- リリースノートは「Release 0.177.4」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.4)

### Codex CLI 0.178.0-alpha.4 / alpha.5

- 次期版のプレリリースが2つ公開された。公開時刻(UTC)は次のとおり。
  - 0.178.0-alpha.4:2026-12-12 17:37
  - 0.178.0-alpha.5:2026-12-12 20:09
- どちらもリリースノートは「Release 0.178.0-alpha.x」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5)

## コミュニティの反応

### GPT-6.3 Astra on Amazon Bedrock / Google Vertex AI (Codex CLI 0.177.3)

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> `gpt-6.3-astra`を使い、YOASOBI「夜に駆ける」の英語版のように、日本語の響きを残した英語の歌詞(空耳翻訳)を作る方法を試した記事。Bedrock/Vertex AIでの利用の話ではなく、モデルそのものを使った例(実験的なトーン)。 — [【gpt-6.3-astra】YOASOBI英語版みたいな「空耳翻訳」をLLMで生成する](https://qiita.com/shimajiroxyz/items/a4069e59f25b444abddb)

(X上で、BedrockやVertex AIで使った個人の感想や、Persistent reasoning・Fast modeが表示されなくなった件への声は見つからなかった)

### Codex CLI 0.177.4

※以下の投稿はCodex CLIについてのものだが、0.177.4というバージョンを名指ししているわけではない。

#### ポジティブ

> Codex CLIを含む複数のエージェントを組み合わせたら、以前なら制作会社に頼むような規模の開発を少人数のチームでこなせた。「f*cking unreal」と強い言葉でほめている(熱狂的なトーン)。 — @yurshevv [出典](https://x.com/yurshevv/status/2131832883803533322)

#### ネガティブ

> ブラウザのUIテストでCodex CLIがうまく動かず、この用途ではClaude Codeの方が上だと不満を書いている(批判的なトーン)。 — @aswincsekar [出典](https://x.com/aswincsekar/status/2131709937504121340)

> ChatGPTアカウントでログインして使うと「gpt-6.3-astraはサポートされていない」と断られ、困っている(戸惑ったトーン)。 — @surim0n [出典](https://x.com/surim0n/status/2131798302140027042)

#### Tips

該当なし

### Codex CLI 0.178.0-alpha.4 / alpha.5

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
- [rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4)
- [rust-v0.178.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.4)
- [rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5)
- [PR #67276](https://github.com/openai/codex/pull/67276)
- [X: @yurshevv](https://x.com/yurshevv/status/2131832883803533322)
- [X: @aswincsekar](https://x.com/aswincsekar/status/2131709937504121340)
- [X: @surim0n](https://x.com/surim0n/status/2131798302140027042)
- [Qiita: 【gpt-6.3-astra】YOASOBI英語版みたいな「空耳翻訳」をLLMで生成する](https://qiita.com/shimajiroxyz/items/a4069e59f25b444abddb)
