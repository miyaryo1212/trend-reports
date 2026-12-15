---
title: "Codex CLI 0.178.0安定版、OpenAIがRSI非追求を表明"
summary: "Codex CLIの安定版0.178.0が公開され、0.179/0.180のalpha版も並行してリリースされた。OpenAIは企業向けベンチマーク機能「Enterprise Signals」とGPT-6 Cyberのエクスプロイト研究を発表した。また、完全な再帰的自己改善(RSI)を追求しない方針も示した。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-16

features:
  - "Enterprise Signals"
  - "Codex CLI 0.178.0"
  - "Dynamic Weird Machine Programming"
  - "完全な再帰的自己改善を追求しない方針"
codex_review: "Codex CLIの版数更新より、エクスプロイト研究と「人が理解できる」自己改善の線引きのほうが気になる。後者は安全性の看板だけで終わらず、研究開発の実際の判断基準として定着するかが見どころだ。"
codex_importance: 3
---

## 公式アップデート

### Codex CLI 0.178.0

- 安定版 `rust-v0.178.0` が2026-12-15に公開された。
- 次期バージョンのalpha版も並行して公開されている。
  - 0.179.0: alpha.2、alpha.3、alpha.4
  - 0.180.0: alpha.1
  - 0.178.0系: alpha.5.1、alpha.5.2、alpha.6、alpha.7
- リリースノートの本文は「Release 0.178.0」の1行だけで、具体的な変更点は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### Enterprise Signals

- 「Sign in with ChatGPT」を使っている企業が、自社のAI活用度をフロンティア企業のベンチマークと比べられる新機能。

(入力データには公式発表のURLが含まれていないため、ソースリンクは省略)

### Dynamic Weird Machine Programming

- GPT-6 Cyberが、実行中にヒープ破壊エクスプロイトを動的に調整する手法。
- NGINXのHTTP/2の脆弱性を使って実証された。

(入力データには公式発表のURLが含まれていないため、ソースリンクは省略)

### 完全な再帰的自己改善を追求しない方針

- OpenAIは「RSI」チームを「Research Intelligence」に改称した。
- あわせて、人間が理解できる形でAI研究を進める方針を表明した。

(入力データには公式発表のURLが含まれていないため、ソースリンクは省略)

## コミュニティの反応

### Codex CLI 0.178.0

全体としては好意的で、実用面を評価する声が多い。一方、Windows環境での起動エラーの報告もある。なお、以下の投稿は0.178.0の個別の変更点ではなく、Codex CLI全般の使用感に触れたものになる。

#### ポジティブ

> Rust製ツール「Mars」をCodex CLIと連携させると、スクリーンショット50枚を0.75秒で処理できる。高速・軽量で実用性が高い。(好意的) — @duggalgg [出典](https://x.com/duggalgg/status/2132948402946342934)

> Codex CLIを別のモデルと組み合わせて使っているが、computer useがまだ一度も失敗していない。(好意的) — @Nateduwg [出典](https://x.com/Nateduwg/status/2132943318938198283)

> Astra 6.3でモーション動画を作るとき、Codex CLIをターミナルエージェントとして使うと便利。(好意的) — @0xCodez [出典](https://x.com/0xCodez/status/2132936249409245646)

#### ネガティブ

> Windowsで起動すると「Error: failed to open daemon process: アクセスが拒否されました（os error 5）」が出て、復旧作業が必要になった。(不具合報告) — @mqjeld [出典](https://x.com/mqjeld/status/2132942095203942665)

#### Tips

> Astra 6.3で動画を作るなら、BlenderやRemotionなど20のリポジトリをCodex CLIに渡してスキル化すると効果的。 — @0xCodez [出典](https://x.com/0xCodez/status/2132936249409245646)

### Enterprise Signals

該当なし

### Dynamic Weird Machine Programming

該当なし

### 完全な再帰的自己改善を追求しない方針

該当なし

## ソース

- [Codex CLI rust-v0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
- [Codex Releases](https://github.com/openai/codex/releases)
- [@duggalgg の投稿](https://x.com/duggalgg/status/2132948402946342934)
- [@Nateduwg の投稿](https://x.com/Nateduwg/status/2132943318938198283)
- [@0xCodez の投稿](https://x.com/0xCodez/status/2132936249409245646)
- [@mqjeld の投稿](https://x.com/mqjeld/status/2132942095203942665)
