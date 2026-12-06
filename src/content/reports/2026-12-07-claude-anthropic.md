---
title: "Claude Code 2.1.337、git指定でプラグイン導入"
summary: "Claude Code v2.1.337で、gitアドレスを貼るだけでプラグインを入れられる /plugin install と、スキルのバックグラウンド実行が加わりました。一方、auto modeがチェックできない場合に headless 実行をエラーで終える変更には、CIが止まるという声が出ています。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-07

features:
  - "/plugin install <git address>"
  - "スキルの「Run in background」"
  - "auto modeの非チェック時エラー化"
  - "MCPフックに built_in フィールド"
  - "Mod向けUI拡張"
codex_review: "Git指定での導入やバックグラウンド実行は、開発者の手間を着実に減らす改善で好感。ただ、CIを止めうる安全策の変更は影響範囲の説明が薄く、利便性より移行時の混乱が目立つ。派手さはないが、運用者には見過ごせない更新だ。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.337 (2026-12-04)

v2.1.337 の主な追加・変更点です。

#### /plugin install <git address>

- ターミナルで `/plugin install` に、`git@` 形式、`https://` 形式、`owner/repo` 形式のアドレスを入力するか貼り付けると、プラグインを入れてすぐに使えます。
- 関連する改善として、別のターミナルで `claude plugin install` を実行した場合や、SessionStart フックで入れたプラグインも、開いているセッションに `/reload-plugins` なしで読み込まれるようになりました。

#### スキルの「Run in background」

- Desktop、クラウド、Remote Control の各セッションで、実行中のスキルに「Run in background」が付き、バックグラウンドへ移せるようになりました。
- サードパーティのプロバイダーでは使えません。
- スキルの frontmatter に `background: false` と書くと、そのスキルは会話の中で実行されたままになります。

#### auto modeの非チェック時エラー化

- `claude -p` や SDK で実行していて、auto mode が操作の安全チェックをできなかった場合、`is_error: true` と exit 1 で終わるようになりました。
- 元の挙動に戻すには、環境変数 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` を設定します。
- 関連する修正として、VS Code、デスクトップアプリの Code タブ、バックグラウンドエージェントでは、安全チェックを実行できないときに操作を拒否していましたが、ほとんどの操作でユーザーに承認を求めるようになりました。
- 関連する改善として、ゲートウェイ、クラウドプロバイダー、セルフホストランナーで安全チェックが拒否された場合やブロックされそうな場合に、Claude またはセッションのエラーが、そのことと誰が対処できるかを伝えるようになりました。

#### MCPフックに built_in フィールド

- フックが受け取る MCP サーバーの情報に、`built_in` フィールドが加わりました。
- Claude Desktop は、自分が用意した MCP サーバーにこのフィールドを付けます。その中には、コマンドを実行するサーバーや、コンピュータを操作するサーバーも含まれます。

#### Mod向けUI拡張

- Mod のペインで `overflowY="scroll"` を使ってスクロールできるようになりました。
- `ui.key` で、割り当てのないキーの組み合わせ(コード)を扱えるようになりました。
- 実行中の `Progress` にスピナーが表示されるようになりました。
- Mod の Markdown 内のファイルパスをクリックできるようになりました。
- 画像付きのカードを作れるようになりました。ターミナルで、`Button` の中に `Box` と `Image` を入れて、ひとつの操作部品にできます。
- 関連する改善として、Mod のペインのタブがスクロール位置を覚えるようになりました。表示しきれないタブは件数(例: `+5 more`)で示され、テキスト入力欄にフォーカスがあるときも PgUp・PgDn でスクロールできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)

## コミュニティの反応

### /plugin install <git address>

全体的に好意的な反応です。不満の声は見つかりませんでした。

#### ポジティブ

> v2.1.337 の新しい `/plugin install` は、`owner/repo`、`https://`、`git@` のどの形式でも受け付け、入れたプラグインをすぐ使えると紹介 — @gldgab [出典](https://x.com/gldgab/status/2129678263845048628)

> GitHub から Claude Code の設定やプラグインのリポジトリをいくつか取ってきて、営業向けプラグインを読み込んだところ、見込み客の調査が2時間から15分に短くなったと報告 — @mojeskoqq [出典](https://x.com/mojeskoqq/status/2129679306854990096)

#### ネガティブ

該当なし

#### Tips

該当なし

### スキルの「Run in background」

作業を止めずに済む点を評価する、好意的な声が中心です。

#### ポジティブ

> Claude Code がバックグラウンドで作業を進めてくれるので、子どもの送迎中も iOS アプリなどの開発が止まらず快適だという声 — @JCOMBuilds [出典](https://x.com/JCOMBuilds/status/2129676217452277902)

> Claude Code をバックグラウンドで使える柔軟さが気に入っており、ローカルとクラウドのあいだで作業をシームレスに移せる点が便利だという声 — @josh_andrews [出典](https://x.com/josh_andrews/status/2129669388429037763)

#### ネガティブ

該当なし

#### Tips

> v2.1.337 では、Desktop、クラウド、Remote Control セッションのスキルをバックグラウンドへ移せる。frontmatter に `background: false` を書けば会話の中で動かし続けられる。サードパーティのプロバイダーでは使えない、と整理 — @gldgab [出典](https://x.com/gldgab/status/2129678263845048628)

### auto modeの非チェック時エラー化

CI や定期実行への影響を心配する、批判的・警戒的な声が目立ちます。回避方法を共有する投稿もあります。

#### ポジティブ

該当なし

#### ネガティブ

> auto mode が操作をチェックできないと、`claude -p` と SDK の実行が `is_error: true`・exit 1 で終わるようになったことを、CI やスクリプトへの影響として指摘 — @akfullstack [出典](https://x.com/akfullstack/status/2129320201091182660)

> headless 実行(`claude -p`/SDK)がエラーで終わるため、cron や CI の処理が途中で止まってしまう問題を報告(投稿では「2.1.336 以降」としていますが、リリースノート上の変更は v2.1.337 です) — @pradyum1916 [出典](https://x.com/pradyum1916/status/2129108517445357821)

> この変更で CI パイプラインが壊れるおそれがあると指摘 — @Tuminha_dds [出典](https://x.com/Tuminha_dds/status/2129486105040896075)

> 2.1.337 からパイプラインが赤く(失敗に)なる点を懸念 — @AjmalSalim [出典](https://x.com/AjmalSalim/status/2129199348177055836)

#### Tips

> 回避策として `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` を設定する方法を紹介し、exit code を確かめることが大事だと注意 — @jdmedders [出典](https://x.com/jdmedders/status/2129572064176599262)

> CHANGELOG を引用して、新しい挙動と環境変数で元に戻す方法を共有 — @ssilistredev [出典](https://x.com/ssilistredev/status/2129139804428538273)

### MCPフックに built_in フィールド

該当なし(個人ユーザーが実際に使った感想は見つかりませんでした)

### Mod向けUI拡張

該当なし(個人ユーザーが実際に使った感想は見つかりませんでした)

## ソース

- [Claude Code v2.1.337 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
- [@gldgab の投稿](https://x.com/gldgab/status/2129678263845048628)
- [@mojeskoqq の投稿](https://x.com/mojeskoqq/status/2129679306854990096)
- [@JCOMBuilds の投稿](https://x.com/JCOMBuilds/status/2129676217452277902)
- [@josh_andrews の投稿](https://x.com/josh_andrews/status/2129669388429037763)
- [@akfullstack の投稿](https://x.com/akfullstack/status/2129320201091182660)
- [@pradyum1916 の投稿](https://x.com/pradyum1916/status/2129108517445357821)
- [@Tuminha_dds の投稿](https://x.com/Tuminha_dds/status/2129486105040896075)
- [@AjmalSalim の投稿](https://x.com/AjmalSalim/status/2129199348177055836)
- [@jdmedders の投稿](https://x.com/jdmedders/status/2129572064176599262)
- [@ssilistredev の投稿](https://x.com/ssilistredev/status/2129139804428538273)
