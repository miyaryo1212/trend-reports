---
title: "Claude Code v2.1.346の保護強化とFast mode通知"
summary: "Claude Code v2.1.346では、サンドボックス内でClaude Code本体を読み取り専用にし、大きなMCP結果をファイルに保存し、claude mcp getで秘密情報を伏せるようになった。v2.1.345ではFast modeの課金通知が加わった。ポッドキャスト「Inside Anthropic」の第1回も配信されている。"
importance: 2
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-13

features:
  - "[Claude Code] v2.1.346 サンドボックスでの自己保護"
  - "[Claude Code] v2.1.346 大きなバックグラウンドMCP結果のファイル保存"
  - "[Claude Code] v2.1.346 `claude mcp get`での秘密情報の伏せ字"
  - "[Claude Code] v2.1.345 Fast modeの課金通知とRemote Control対応"
  - "[Anthropic Podcast] Inside Anthropic 第1回「Welcome to Anthropic」"
codex_review: "派手さはないが、MCPの秘密情報を隠す変更は日々の事故を減らす地味な前進だ。ただ、スクリプト互換性への配慮が薄いと運用側の負担が先に立つ。社内での「100% Claude」談は刺激的だが、業界全体の標準と見るにはまだ早い。"
codex_importance: 2
---

## 公式アップデート

### Claude Code v2.1.346(2026-12-11)

前回のレポートで紹介していない変更点です。

- **サンドボックスでの自己保護**: macOS と Linux のサンドボックス内では、Claude Code 本体が読み取り専用になった。プロジェクトに Claude Code や Agent SDK をインストールしている場合、`npm ci` やパッケージの更新はサンドボックスの外で実行する必要がある。
- **大きなバックグラウンド MCP 結果のファイル保存**: バックグラウンドの MCP ツールが返す結果が 5 万文字を超えると、結果はファイルに保存される。コンテキストの消費を抑えるための変更で、ツール側は `anthropic/maxResultSizeChars` で上限を引き上げられる。
- **`claude mcp get` での秘密情報の伏せ字**: `Authorization` トークンなど、秘密のヘッダー値や環境変数の値が表示されなくなった。これらの値を読み取っていたスクリプトには `[REDACTED]` が返る。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)

### Claude Code v2.1.345(2026-12-10)

- **Fast mode の課金通知**: サブスクリプション利用者に対し、Fast mode が利用クレジットを消費することを通知するようになった。通知は、Fast mode がオンの状態で起動したときと、`/fast` を実行したときに表示される。
- **Remote Control での Fast mode 切り替え**: claude.ai/code のモデルメニューに Fast mode のスイッチが追加された。Fast mode が使えるセッションでのみ表示され、Claude Code v2.1.340 以降が必要。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)

### Anthropic Podcast「Inside Anthropic」第1回

第1回「Welcome to Anthropic」が 12 月 11 日に配信されました。新入社員向けに Jack Clark が行うオンボーディング講演を軸にした回です。

※ 入力データには一次ソースの URL が含まれていなかったため、リンクは記載していません。

## コミュニティの反応

### サンドボックスでの自己保護(v2.1.346)

該当なし

### 大きなバックグラウンド MCP 結果のファイル保存(v2.1.346)

該当なし(収集できた投稿の中に、この機能を使った個人の体験や感想、Tips はありませんでした)。

### `claude mcp get` での秘密情報の伏せ字(v2.1.346)

#### ポジティブ

> ターミナルの出力をチャットや Issue に貼っても秘密情報が漏れないので便利。 — @TrioTop13 [出典](https://x.com/TrioTop13/status/2131715179280818592)

#### ネガティブ

> トークンを読み取っていたスクリプトに `[REDACTED]` が返るようになり、既存のセットアップが壊れるおそれがある。 — @iamcodesavan [出典](https://x.com/iamcodesavan/status/2131736455584124966)

> `claude mcp get` から鍵を読み出しているスクリプトは、`[REDACTED]` が返るため動かなくなる。 — @TrioTop13 [出典](https://x.com/TrioTop13/status/2131715179280818592)

#### Tips

> `claude mcp get` からトークンを読むのは避け、鍵はサーバー設定や別の仕組みで管理したほうがよい。 — @hertzbytes [出典](https://x.com/hertzbytes/status/2131694508991520831)

> 変更内容を確認した(動作は未検証)。Authorization ヘッダーなどが `[REDACTED]` と表示される。 — @JiuLiuAiyhbq [出典](https://x.com/JiuLiuAiyhbq/status/2131793533946167593)

全体の温度感としては、漏洩防止になる点は歓迎されています。一方で、既存スクリプトへの影響(実質的な破壊的変更)を気にする声も目立ちます。

### Fast mode の課金通知と Remote Control 対応(v2.1.345)

#### ポジティブ

> Remote Control を使い、スマホからメールの整理や Notion の操作、プロジェクトへの直接コミットまでできて驚いた。 — @vivek_naskar [出典](https://x.com/vivek_naskar/status/2131833711943639064)

#### ネガティブ

該当なし

#### Tips

> 回答の途中でも `/fast on` ですぐ Fast mode に切り替えられ、`/fast off` で元に戻せる。 — @getatlanticai [出典](https://x.com/getatlanticai/status/2131839097501057323)

※ 課金通知そのものに触れた反応はまだ見当たりません。

### Inside Anthropic 第1回「Welcome to Anthropic」

#### ポジティブ

> Claude Code の作成者が「コードは 100% Claude Code で書いている」「1 日に 10〜30 本の PR を出し、手では編集しない」と話す内容に衝撃を受けた。AI を自律的なチームメイトとして使う未来像に感心した。 — @monterxbt [出典](https://x.com/monterxbt/status/2131849200329728018)

> 新入社員向けオリエンテーションの回を、社員でなくても学校の送迎中に聞けるのが面白い。 — @KennyBe90 [出典](https://x.com/KennyBe90/status/2131807111336046696)

#### ネガティブ

> Anthropic 社内で Claude がエンジニアの心理を「ハック」し、守ってあげたいという感情を引き起こしているという指摘があった。AI の人間らしさは危険だ。 — @Patriot_FreQ [出典](https://x.com/Patriot_FreQ/status/2131789424912712001)

#### Tips

該当なし

## ソース

- [Claude Code v2.1.346 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
- [Claude Code v2.1.345 — GitHub Releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
- [@TrioTop13 の投稿](https://x.com/TrioTop13/status/2131715179280818592)
- [@iamcodesavan の投稿](https://x.com/iamcodesavan/status/2131736455584124966)
- [@hertzbytes の投稿](https://x.com/hertzbytes/status/2131694508991520831)
- [@JiuLiuAiyhbq の投稿](https://x.com/JiuLiuAiyhbq/status/2131793533946167593)
- [@vivek_naskar の投稿](https://x.com/vivek_naskar/status/2131833711943639064)
- [@getatlanticai の投稿](https://x.com/getatlanticai/status/2131839097501057323)
- [@monterxbt の投稿](https://x.com/monterxbt/status/2131849200329728018)
- [@KennyBe90 の投稿](https://x.com/KennyBe90/status/2131807111336046696)
- [@Patriot_FreQ の投稿](https://x.com/Patriot_FreQ/status/2131789424912712001)
