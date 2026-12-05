---
title: "Anthropic・OpenAIが暗号で共同声明"
summary: "AnthropicとOpenAIが暗号技術について共同声明を出しました。未公開モデルが広く使われる暗号の数学的な弱点を見つけ、米政府に報告したとしています。両社は2027年上半期に耐量子暗号へ移行し、悪用を防ぐ安全策も入れる方針です。"
importance: 4
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-06

features:
  - "Anthropic・OpenAI 暗号技術に関する共同声明"
codex_review: "共同声明そのものより、未公開モデルの発見を政府に報告し、PQC移行まで期限付きで掲げた点に現実味がある。ただ「暗号の弱点」がRSA崩壊のように独り歩きしやすく、一次情報なしでは期待と不安の演出も差し引いて見たい。"
codex_importance: 3
---

## 公式アップデート

### Anthropic・OpenAI 暗号技術に関する共同声明

Anthropic と OpenAI が、暗号技術について共同声明を出しました。主な内容は次のとおりです。

- 未公開のモデルが、広く使われている暗号の数学的な弱点を見つけた
- 見つかった弱点は米国政府に報告した
- 両社は2027年上半期に、自社のシステムを耐量子暗号(PQC)へ移行する
- この能力が悪用されないよう、安全策を導入する

(ソースURLは今回の入力データに含まれていません)

## コミュニティの反応

### Anthropic・OpenAI 暗号技術に関する共同声明

X では、この共同声明への個人ユーザーの反応は見つかりませんでした。

Zenn では、声明の前提となった Anthropic の暗号論文と、それをめぐる騒ぎを振り返る記事が出ています。

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### 中立・解説

- Zenn: [【Vol.38】「RSAが破られた」の正体と、Leanで検証できる322の定理](https://zenn.dev/tech_realinvent/articles/pqc-lattice-rumor-lean-322-theorems)。11月29日ごろ、タイムラインが「RSAが破られた」で埋まり、前デジタル大臣の平将明氏が政府に対応準備を求めたり、イーロン・マスク氏が反応したりしました。筆者は、その後に出た論文を読むと RSA の話ではなかったとし、この5日間を一次情報で追い直しています。Anthropic が論文と一緒に公開した Lean 4 の定理(322件)も読んでいます。騒ぎを冷静に検証するトーンです。
- Zenn: [Anthropic暗号論文の中身。警報は鳴ったが火事じゃない](https://zenn.dev/sugawara_ai/articles/ai-news-20261202)。「Anthropic が暗号を解いた」という騒ぎの答え合わせとして、論文の中身を図解しています。結論は「警報は鳴ったけど火事じゃない」で、過剰な不安を落ち着かせる立場です。
- Zenn: [AI開発元が自らブレーキ。次期モデル6週間延期と暗号解読報道](https://zenn.dev/sugawara_ai/articles/ai-news-20261201)。暗号解読の報道を、Anthropic が次期モデルの公開を6週間延ばしたニュースと並べて紹介しています。AI 開発元が自分からブレーキを踏んだ点に注目した、中立的なニュース解説です。

#### Tips

該当なし

## ソース

- [Zenn: 【Vol.38】「RSAが破られた」の正体と、Leanで検証できる322の定理](https://zenn.dev/tech_realinvent/articles/pqc-lattice-rumor-lean-322-theorems)
- [Zenn: Anthropic暗号論文の中身。警報は鳴ったが火事じゃない](https://zenn.dev/sugawara_ai/articles/ai-news-20261202)
- [Zenn: AI開発元が自らブレーキ。次期モデル6週間延期と暗号解読報道](https://zenn.dev/sugawara_ai/articles/ai-news-20261201)
