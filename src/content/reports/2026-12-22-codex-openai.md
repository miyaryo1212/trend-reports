---
title: "次世代GPT-Ada先行提供、サイバー特化モデルも"
summary: "OpenAIが次世代モデルGPT-Adaを一部パートナーに先に提供するプログラム「Voyager」を始め、サイバーセキュリティ向けのGPT-6.2 Cyberも出した。GPT-Adaを使ったゲーム開発と物理学研究の成果も公開された。Codex CLIは12/21だけでalphaが7つ出た。"
importance: 4
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-22

features:
  - "OpenAI Voyager / GPT-Ada"
  - "GPT-6.2 Cyber"
  - "GPT-Adaによるゲーム開発"
  - "GPT-Adaの物理学研究成果"
  - "Codex CLI 0.180.0-alpha.13〜alpha.19"
codex_review: "ゲーム制作や物理研究まで広がるデモは目を引くが、成果の独立検証が見えず、現時点では能力の証明というより期待の演出に近い印象だ。むしろ招待制の透明性と、内容のないCLI更新が日々の信頼を左右しそうだ。"
codex_importance: 3
---

## 公式アップデート

※ Codex CLI以外の4項目は、Step 1で抽出された内容をもとにしている。一次ソースのURLは入力データに含まれていなかったため、リンクは付けていない。

### OpenAI Voyager / GPT-Ada

- 次世代モデル「GPT-Ada」を、一部のパートナーに先に提供する新プログラム「OpenAI Voyager」が始まった。
- GPT-AdaはCodexとAPIから使える。
- 事例として、Codex上でGPT-6.3 Astraのスループットを30%以上改善したケースが紹介されている。

### GPT-6.2 Cyber

- 脆弱性の発見、パッチの作成、レッドチーミングに特化したサイバーセキュリティ向けモデル。
- Daybreak Redの顧客に提供される。Amazon Bedrock経由の顧客も対象に含まれる。

### GPT-Adaによるゲーム開発

- Codex上のGPT-Adaを使い、Unreal Engineのゲーム2本を約2週間で開発した。
- そのうちの1本「CRITTERZ」が、リサーチプレビューとして公開された。

### GPT-Adaの物理学研究成果

- 物理学者がGPT-Adaを使って書いたプレプリント2本が公開された。
  - M理論にもとづく、加速膨張する宇宙のモデル
  - 標準模型の格子シミュレーション

### Codex CLI 0.180.0-alpha.13〜alpha.19

- 2026-12-21(UTC)の1日で、alphaが7つ公開された(`alpha.13` 00:42 → `alpha.14` 05:06 → `alpha.15` 06:39 → `alpha.16` 10:31 → `alpha.17` 11:25 → `alpha.18` 18:08 → `alpha.19` 21:06)。
- どのリリースノートも本文は「Release 0.180.0-alpha.N」の1行だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19)

## コミュニティの反応

### OpenAI Voyager / GPT-Ada

#### ポジティブ

> GPT-Adaを使って2週間でゲームを自動生成できた事例を紹介している。プロンプトが公開されているので、同じ世界観を簡単に再現できる点を評価している(好意的)。 — @HoodieFade_ [出典](https://x.com/HoodieFade_/status/2135126269721268244)

#### ネガティブ

> Voyagerで一部にしかGPT-Adaを使わせない方式を「競合だけが使える最強モデル」と批判している。価格、参加の基準、データの扱いが不透明だとも指摘している(批判的)。 — @MDGoncalvex [出典](https://x.com/MDGoncalvex/status/2135125966275887310)

#### Tips

該当なし

### GPT-6.2 Cyber

#### ポジティブ

> Chrome ACE率82.7%を207Kトークンで達成したとして、Gemini Titaniumの5倍以上の効率だと主張している。実務でのコストパフォーマンスが高いと評価している(好意的)。 — @dyp2006dp [出典](https://x.com/dyp2006dp/status/2135126337396568503)

#### ネガティブ

> サイバー分野の性能はすでにDeepseekのほうが上で、Daybreak Blueのモデルはサブエージェント止まりだと不満を述べている(批判的)。 — @jmp_rsp [出典](https://x.com/jmp_rsp/status/2135126315372306768)

> アクセス制限がかかったままでは、競合が有利になる「招待制」になり、一般公開されているモデルとの格差が広がると懸念している(批判的)。 — @MDGoncalvex [出典](https://x.com/MDGoncalvex/status/2135125966275887310)

> Opus 5.6に負けている今、GPT-6.2 Cyberだけでは足りず、GPT-7 Adaを早く出すべきだと主張している(批判的)。 — @IndependentEco [出典](https://x.com/IndependentEco/status/2135125954137923613)

#### Tips

該当なし

### GPT-Adaによるゲーム開発

該当なし。取得した投稿は公式発表の引用やニュースのまとめばかりで、CRITTERZやUnreal Engineの開発を実際に試した個人の感想・Tipsは見つからなかった。

### GPT-Adaの物理学研究成果

該当なし

### Codex CLI 0.180.0-alpha.13〜alpha.19

#### ポジティブ

> alpha.18でMCPのstderrのパース不具合(BrokenPipeError)が直り、UTF-8以外のバイトがstderrに出てもツール呼び出しが安定するようになったと報告している。公式リリースノートにはこの修正の記載がなく、ユーザー自身の検証による報告(好意的)。 — @RichieVsAI [出典](https://x.com/RichieVsAI/status/2135089633285583259)

> Linux環境で0.179.0とalpha.18を比べ、stderrのパースが改善したことを確かめたという(好意的)。 — @RichieVsAI [出典](https://x.com/RichieVsAI/status/2135091540540449146)

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Codex CLI rust-v0.180.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.13)
- [Codex CLI rust-v0.180.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.14)
- [Codex CLI rust-v0.180.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.15)
- [Codex CLI rust-v0.180.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.16)
- [Codex CLI rust-v0.180.0-alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.17)
- [Codex CLI rust-v0.180.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.18)
- [Codex CLI rust-v0.180.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19)
- [@HoodieFade_ の投稿](https://x.com/HoodieFade_/status/2135126269721268244)
- [@MDGoncalvex の投稿](https://x.com/MDGoncalvex/status/2135125966275887310)
- [@dyp2006dp の投稿](https://x.com/dyp2006dp/status/2135126337396568503)
- [@jmp_rsp の投稿](https://x.com/jmp_rsp/status/2135126315372306768)
- [@IndependentEco の投稿](https://x.com/IndependentEco/status/2135125954137923613)
- [@RichieVsAI の投稿 (1)](https://x.com/RichieVsAI/status/2135089633285583259)
- [@RichieVsAI の投稿 (2)](https://x.com/RichieVsAI/status/2135091540540449146)
