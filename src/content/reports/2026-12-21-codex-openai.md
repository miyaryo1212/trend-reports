---
title: "Codex CLI alpha.11〜12公開、変更内容は未記載"
summary: "Codex CLIの0.180.0-alpha.11とalpha.12が、12/20に続けて公開された。どちらもリリースノートは1行だけで、変更内容は書かれていない。alpha版への反応も見つからなかった。"
importance: 1
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-21

features:
  - "Codex CLI 0.180.0-alpha.11〜alpha.12"
codex_review: "短時間に2つのalphaを出す開発速度は気になるが、変更点が伏せられたままでは外部から評価しようがなく、話題性も乏しい。こうした小刻みな配布はCLI開発では珍しくないものの、利用者には改善より安定性の手掛かりが欲しい。"
codex_importance: 1
---

## 公式アップデート

### Codex CLI 0.180.0-alpha.11〜alpha.12

- `0.180.0-alpha.11`(2026-12-20 16:39 UTC)と `alpha.12`(2026-12-20 21:25 UTC)が続けて公開された。
- どちらもリリースノートの本文は「Release 0.180.0-alpha.N」の1行だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12)

## コミュニティの反応

### Codex CLI 0.180.0-alpha.11〜alpha.12

alpha.11とalpha.12そのものに触れたX投稿や記事は見つからなかった(該当なし)。以下は、Codex CLIを日常的に使う人向けのコスト関連記事。

#### Tips

> Claude CodeやCodex、Gemini CLIなどのコーディングエージェントを日常的に動かす人向けの記事。公式APIとマルチモデル対応ゲートウェイでは、入出力やキャッシュ読み取りの単価、手数料、対応プロトコルの条件がそろわず比較しにくい。外部エンドポイントに切り替えたあとの挙動確認も曖昧になりがちだとして、料金比較とOSSを使った4層の検証方法をまとめている(中立)。 — [Claude Code・Codex・Gemini 利用者向け：LLM API の料金比較と OSS 4層検証の実践ガイド](https://zenn.dev/xiuai/articles/7b1aaad84b58e3)(Zenn / XiuAI、同内容が[Qiita](https://qiita.com/xiuai/items/f617ca32d903bc695659)にも掲載)

> Claude CodeとCodex CLIを並行して実務のリポジトリで使う場合、月末のAPI請求額はベース単価だけでは決まらないという記事。Prompt CachingのTTL(5m・1h・30m・12h)の設計などで総額が大きく変わることを、実測で検証している(中立)。 — [OpenRouter代替とClaude Opus 5.5 / GPT-6.3 Astra比較：Prompt Caching（5m・1h・30m・12h）と実コスト検証](https://qiita.com/zhongweiv/items/a36ef7b1471542d9a112)(Qiita / zhongweiv)

## ソース

- [Codex CLI rust-v0.180.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.11)
- [Codex CLI rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12)
- [Claude Code・Codex・Gemini 利用者向け：LLM API の料金比較と OSS 4層検証の実践ガイド (Zenn)](https://zenn.dev/xiuai/articles/7b1aaad84b58e3)
- [Claude Code・Codex・Gemini 利用者向け：LLM API の料金比較と OSS 4層検証の実践ガイド (Qiita)](https://qiita.com/xiuai/items/f617ca32d903bc695659)
- [OpenRouter代替とClaude Opus 5.5 / GPT-6.3 Astra比較 (Qiita)](https://qiita.com/zhongweiv/items/a36ef7b1471542d9a112)
