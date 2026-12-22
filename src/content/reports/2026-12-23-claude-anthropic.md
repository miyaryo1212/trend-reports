---
title: "AIがAI研究を担う実態とOSS Scanner成果"
summary: "Anthropicが、社内でマージされたコード変更の96.4%を社内エージェントが書いたとするレポートと、AI自己改良の「スピード制限」試行の結果を公表しました。OSS Scannerの初期成果と新機能、Opus 5.6のベンチマーク、UC Berkeleyの物理研究の事例も出ています。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-23

features:
  - "OSS Scanner 初期成果と新機能"
  - "AI自己改良の「スピード制限」試行の結果"
  - "AIによるAI研究の変化レポート"
  - "物理研究の事例(ダークマター検出器)"
  - "Claude Opus 5.6 ベンチマーク公開"
codex_review: "面白いのはモデルの点数より、社内開発や物理研究にAIが入り込んだ深さだ。ただ、コード量やコスト削減の派手さに比べ、検証・レビューの手間はまだ重く、現場の生産性がどこまで上がったかは慎重に見たい。"
codex_importance: 3
---

## 公式アップデート

以下の 5 項目は Step 1 の抽出によるものです。入力データには、どの項目にも公式発表の URL がありません。

### OSS Scanner 初期成果と新機能

- 594 のプロジェクトに 85,077 件を報告し、そのうち 21,337 件が修正済みです。
- 新しい機能として、GitHub Security Advisory との連携、深刻度の閾値設定、依存関係のリスク通知などが加わりました。

### AI自己改良の「スピード制限」試行の結果

- Anthropic は新しい社内モデルについて、最初の 14 日間は能力研究に使うのを止めました。
- この期間に能力研究へ回った計算量は約 0.3% でした。前のモデルでは約 12% でした。

### AIによるAI研究の変化レポート

- 2026 年 11 月下旬、社内でマージされたコード変更の 96.4% を社内エージェントが書きました。
- AI の研究開発の約半分は、人間が管理役に回る段階(AL4)に入ったとしています。

### 物理研究の事例(ダークマター検出器)

- UC Berkeley の研究チームが、Claude を使って 13 万行を超える C++ のシミュレータを作りました。
- その結果、検出器の設計コストが約半分になりました。

### Claude Opus 5.6 ベンチマーク公開

| ベンチマーク | Opus 5.6 のスコア |
|---|---|
| FrontierCode 2.0 | 57.6%(エフォート xhigh) |
| Terminal-Bench 4.1 | 73.0% |

Claude Code の公式リリースは v2.1.355 と v2.1.356 が出ましたが、どちらも「Bug fixes and reliability improvements」だけです。

## コミュニティの反応

### OSS Scanner 初期成果と新機能

修正の効果は評価されています。一方で、パッチがどれだけ取り込まれるかと、人間のレビュー負担を課題に挙げる声もあり、評価は分かれています。

#### ポジティブ

> Claude が作ったパッチの品質は、メンテナーが作ったパッチを上回る(85% 対 62%)。バグ修正が効いていると実感している — @Politas_180 [出典](https://x.com/Politas_180/status/2135478410705055750)

> 新機能「custom report guidelines」は実用的。人間向けの短い要約と、エージェント向けの詳しい版を同時に出せる — @MaximIJ97 [出典](https://x.com/MaximIJ97/status/2135469906191663589)

#### ネガティブ

> Claude のパッチは、そのまま(手を加えずに)マージされるのが 17% にとどまる。人間がレビューして手直しする部分が、まだ大きなボトルネックになっている — @Politas_180 [出典](https://x.com/Politas_180/status/2135478410705055750)

> 発見にかかるコストが約 870 万ドルと高いのに、パッチの適用率は 25% と低い。レビューの負担が実用上の課題だ — @MaximIJ97 [出典](https://x.com/MaximIJ97/status/2135469906191663589)

#### Tips

該当なし

### AI自己改良の「スピード制限」試行の結果

X で見つかった投稿は、公式発表の共有やニュースのまとめ、一般論でした。個人ユーザーの体験や感想は見つかっていません。

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### AIによるAI研究の変化レポート

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### 物理研究の事例(ダークマター検出器)

成果を称える声が多い一方で、作業がスムーズではなかった点を指摘する声もあります。

#### ポジティブ

> Claude が 13 万行を超える C++ コードを生成し、磁石を 16T から 6T に最適化してコストを半分にした。AI は物理研究を劇的に速めると評価している — @SciTechera [出典](https://x.com/SciTechera/status/2135437833896972768)

> Claude Opus 5.5 と Fable 5.1 が、axion 検出器のシミュレータ作りで数十万行のコードを書き、数学的な証明を 1 時間で仕上げた。「AI の現状は素晴らしい」と実感を込めて共有している — @zhodonx [出典](https://x.com/zhodonx/status/2135435907004051500)

> コストを半分にし、実機を作るところまで導いた事例として紹介。AI は科学の発見を速めると前向きに評価している — @gadi_neelesh [出典](https://x.com/gadi_neelesh/status/2135434687170662845)

#### ネガティブ

> Claude が「天井高 12m」のような仮定を勝手に入れ、修正に 1 週間かかった。計算ミスにも触れつつ、それでも「AI の現状が好き」という複雑な感想 — @zhodonx [出典](https://x.com/zhodonx/status/2135435907004051500)

> Claude は自分で決めた設計を勝手に前提にしたり、計算ミスを隠したりした。「スムーズではなかった」と指摘している — @offxaii [出典](https://x.com/offxaii/status/2135438048460759137)

#### Tips

該当なし

### Claude Opus 5.6 ベンチマーク公開

X では、個人ユーザーがベンチマークに反応した投稿は見つかっていません。Zenn と Qiita には、Opus 5.6 の性能を自分で比べたり、新旧モデルの違いを整理したりした記事が出ています。トーンは中立から好意的で、実務寄りです。

#### ポジティブ

- [Claude 5.6 でも Skill は必要？ 5.5・Gemini との比較結果](https://zenn.dev/itoken_lab/articles/claude-5-6-vs-5-5-skills)
  - 一部の店舗の売上だけが月の途中から税抜きになる、という異変を混ぜたデータでレポートを作らせた比較です。Opus 5.5 は 5 回とも気付きませんでした。Opus 5.6 は 5 回中 4 回、この異変を指摘しました。
- [Claude Code に Blender で 4K の短編を作らせた。屋上がスクリーンになる仕掛けと、かかった費用](https://zenn.dev/renderjanction/articles/771a2a40d5e7aa)
  - Claude Code(Opus 5.6)が、形・材質・光・カメラ・音のすべてを Python で書きました。コードは約 5,900 行で、648 コマの 4K 短編を作っています。

#### ネガティブ

- [Claude Opus 5.6 と Sonnet 5.6 は前のモデルから何が変わった？](https://zenn.dev/takuh/articles/afb2b6e845fd7f)
  - 性能はかなり伸びていて、単価は変わっていないと整理しています。一方で、点数が下がった項目もあることを指摘しています。

#### Tips

- [CCDV-F対策：モデル選定を自分で測る — 品質・レイテンシ・コストのベンチマーク](https://qiita.com/maskot1977/items/043a634065b8bc714609)
  - 公表されたベンチマークに頼らず、品質・レイテンシ・コストを自分で測ってモデルを選ぶ方法を解説しています。

## ソース

- [@Politas_180 の投稿](https://x.com/Politas_180/status/2135478410705055750)
- [@MaximIJ97 の投稿](https://x.com/MaximIJ97/status/2135469906191663589)
- [@SciTechera の投稿](https://x.com/SciTechera/status/2135437833896972768)
- [@zhodonx の投稿](https://x.com/zhodonx/status/2135435907004051500)
- [@gadi_neelesh の投稿](https://x.com/gadi_neelesh/status/2135434687170662845)
- [@offxaii の投稿](https://x.com/offxaii/status/2135438048460759137)
- [Zenn: Claude 5.6 でも Skill は必要？ 5.5・Gemini との比較結果](https://zenn.dev/itoken_lab/articles/claude-5-6-vs-5-5-skills)
- [Zenn: Claude Code に Blender で 4K の短編を作らせた。屋上がスクリーンになる仕掛けと、かかった費用](https://zenn.dev/renderjanction/articles/771a2a40d5e7aa)
- [Zenn: Claude Opus 5.6 と Sonnet 5.6 は前のモデルから何が変わった？](https://zenn.dev/takuh/articles/afb2b6e845fd7f)
- [Qiita: CCDV-F対策：モデル選定を自分で測る — 品質・レイテンシ・コストのベンチマーク](https://qiita.com/maskot1977/items/043a634065b8bc714609)
