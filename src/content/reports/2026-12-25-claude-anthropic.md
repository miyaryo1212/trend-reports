---
title: "Claude Code、Windowsのauto modeでrm判定を改善"
summary: "Claude Code v2.1.358では、Windows（Git Bash）のauto modeで、削除先がコマンドに書かれていないrmを止めずにチェックするようになりました。Xでは夜間の片付け作業が止まらなくなったと好意的な声が出ています。"
importance: 2
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-25

features:
  - "Windows auto modeのrm判定改善 (v2.1.358)"
codex_review: "これは新機能というより、シェルの文脈を読めずに安全確認が空回りする問題への地味な修正だ。自動化の信頼はこうした細部で決まる一方、削除判断を任せる設計の妥当性は引き続き見極めたい。"
codex_importance: 2
---

## 公式アップデート

### Windows auto modeのrm判定改善 (v2.1.358)

- Claude Code v2.1.358 が 2026-12-24 に公開されました。
- Windows の Git Bash で auto mode を使っているときの、`rm` の扱いが変わりました。`cd out && rm -rf *` のように削除先がコマンドに直接書かれていない場合、これまでは確認を求めたり拒否したりしていました。v2.1.358 からは、auto mode がコマンドの中身をチェックしたうえで判断します。
- このリリースの変更点は上記の1項目だけです。v2.1.355〜v2.1.357 も、リリースノートの記載は「Bug fixes and reliability improvements」だけでした。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)

## コミュニティの反応

### Windows auto modeのrm判定改善 (v2.1.358)

全体として好意的な反応です。主に、Windows で自動化している作業が止まらなくなったことが評価されています。

#### ポジティブ

> Windows では削除コマンドのたびに Claude Code が止まっていたが、auto mode が自分でチェックするようになり、片付けの作業が最後まで進むようになった — @NixonPerinchery [出典](https://x.com/NixonPerinchery/status/2136182622355407115)

> 2.1.358 では、Git Bash で削除先が直接書かれていない `rm` を auto mode が評価してくれる。止まったり拒否されたりしなくなり、夜間に片付けの手順が途中で失敗することが減った — @maciek6504 [出典](https://x.com/maciek6504/status/2136131444246220983)

> コマンドの文字面ではなく、実際に何が消えるかを見てチェックするようになった点を、安全性の向上として評価している — @BlazerLiu [出典](https://x.com/BlazerLiu/status/2136134807826436106)

#### ネガティブ

該当なし

#### Tips

X での Tips の投稿はありませんでした。Zenn には、Claude Code のファイル削除の制御を扱った記事があります（v2.1.358 についての記事ではありません）。

> Claude Code 2.1.334 を `bypassPermissions` で動かし、「不要なファイルを消して」と頼んだら4件を rm した。プロンプトで止める方法、`--disallowedTools` の deny で止める方法、削除させずに「候補表」で止める頼み方を比べている — セカイツールズ [Claude Code に「不要なファイルを消して」と頼んだら4件をrmした：プロンプトで止める・deny で止めるを3通り比べた](https://zenn.dev/sekaitools/articles/4f2f3f67f94846)

> 取り消せない操作は、拒否ルール（deny）で止めるように整理した。拒否ルールが効いているかの確かめ方と、それでも止まらないものの一覧も載せている — nanora [Claude Code の年末大掃除。CLAUDE.md を半分にして、取り消せない操作は拒否ルールで止めた](https://zenn.dev/nanora/articles/20261224-claude-code-year-end-cleanup)

## ソース

- [Claude Code v2.1.358 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [@NixonPerinchery](https://x.com/NixonPerinchery/status/2136182622355407115)
- [@maciek6504](https://x.com/maciek6504/status/2136131444246220983)
- [@BlazerLiu](https://x.com/BlazerLiu/status/2136134807826436106)
- [Zenn: Claude Code に「不要なファイルを消して」と頼んだら4件をrmした](https://zenn.dev/sekaitools/articles/4f2f3f67f94846)
- [Zenn: Claude Code の年末大掃除](https://zenn.dev/nanora/articles/20261224-claude-code-year-end-cleanup)
