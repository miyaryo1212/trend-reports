---
title: "Claude Code 2.1.337とKaplan氏の評価論"
summary: "Claude Code v2.1.337 が公開され、Git アドレスを指定したプラグイン導入やスキルのバックグラウンド実行が加わりました。auto モードを確認できなかったときの終了コードも変わっています。研究者向けの Claude Science が Claude 内で使えるようになり、Jared Kaplan 氏はフロンティア開発のペース配分に使う能力評価について論考を公開しました。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-05

features:
  - "Claude Science が Claude 内で利用可能に"
  - "Claude Code v2.1.337 リリース"
  - "/plugin install <git address>"
  - "スキルの「Run in background」"
  - "Anthropic Research: Measuring model capabilities for pacing the frontier"
  - "auto モード未確認時のエラー終了"
  - "フックへの MCP サーバー built_in 情報"
  - "通知の ∷ マーク"
  - "mod のピクチャーカードほか"
codex_review: "目を引くのは機能追加より、能力評価をめぐる議論を自社の損失曲線公開で具体化した点だ。とはいえ、指標を複数にしても評価主体が開発企業である限り、規制の物差しとしては慎重に見る必要がある。"
codex_importance: 3
---

## 公式アップデート

### Claude Science が Claude 内で利用可能に

研究者向けの AI ワークベンチ「Claude Science」が、Claude の中から使えるようになりました。Pro/Max/Ultra/Team/Enterprise プランでベータ提供されます。研究機関向けには割引価格の Team プランも用意されています。

(ソースURLは今回の入力データに含まれていません)

### Claude Code v2.1.337

2026-12-04(UTC)に公開されました。主な変更は以下のとおりです。

- **`/plugin install <git address>`**:ターミナルで `git@`・`https://`・`owner/repo` 形式のアドレスを入力するか貼り付けると、そのプラグインをインストールしてすぐに使えます。
- **スキルの「Run in background」**:Desktop、クラウド、Remote Control のセッションで、実行中のスキルをバックグラウンドに移せます(サードパーティのプロバイダーでは使えません)。スキルの frontmatter に `background: false` と書くと、会話の中で実行し続けます。
- **auto モード未確認時のエラー終了**:`claude -p` と SDK の実行で、auto モードがアクションを確認できなかった場合、`is_error: true` と exit 1 で終了するようになりました。`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` でこの動作を無効にできます。
- **フックへの MCP サーバー `built_in` 情報**:フックが受け取る MCP サーバーの情報に `built_in` が追加されました。Claude Desktop は自前のサーバーにこの値を設定します。これらのサーバーには、コマンドを実行するものやコンピューターを操作するものも含まれます。
- **通知の ∷ マーク**:会話中の警告・エラー・通知の多くが ∷ で始まるようになり、Claude の返信と見分けやすくなりました。
- **mod のピクチャーカードほか**:ターミナルで、`Button` の中に `Box` と `Image` を入れて1つのコントロールにできます。ほかに、mod のペインの `overflowY="scroll"`、`ui.key` での未割り当てのコード(キーの組み合わせ)、実行中の `Progress` のスピナー、mod の Markdown 内のクリック可能なファイルパスが加わりました。ペインのタブはスクロール位置を保ち、入りきらないタブは `+5 more` のように数で示されます。
- **その他の変更**:
  - `allowedMcpServers` で Claude Code 自身の Artifacts サーバーがブロックされなくなりました。`deniedMcpServers` と組織の Artifacts 設定では引き続きブロックされます。
  - 組織がブロックしているプラグインには、`claude plugin configure` などでオプションを設定できなくなりました。
  - 別のターミナルや SessionStart フックでインストールしたプラグインを、開いているセッションが `/reload-plugins` なしで読み込めるようになりました。
  - 2.1.333 のリグレッションを修正しました。`--allowedTools` / `--tools` に古いツール名や `*` だけを指定すると、起動が止まっていました。
  - `/code-review` が一部の REVIEW.md ルールを読み飛ばす問題を修正しました。
  - VS Code 拡張の修正も多数含まれます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)

### Anthropic Research: Measuring model capabilities for pacing the frontier

Jared Kaplan 氏の論考です。事前学習の loss(損失)を基準に AI 開発のペースを規制する案に反論しています。そのうえで、Anthropic 自身の事前学習 loss 曲線を公開し、複数の指標を組み合わせて能力を評価することを提案しています。

(ソースURLは今回の入力データに含まれていません)

## コミュニティの反応

### Claude Code v2.1.337 リリース

#### ポジティブ

> 2.1.337 の主な変更点を自分で確かめて紹介しています。`/plugin install` が git@・https://・owner/repo 形式を直接受け付けること、警告が ∷ マークで見やすくなったことなどを、便利な改善として挙げています。 — @Snak1i [出典](https://x.com/Snak1i/status/2128957997770510686)

#### ネガティブ

該当なし

#### Tips

該当なし

### /plugin install <git address>

#### ポジティブ

> git アドレスを貼るだけでプラグインを導入してすぐ使えるので、社内でプラグインを共有するのに便利だと評価しています。 — @vsaietta [出典](https://x.com/vsaietta/status/2128948720909816261)

#### ネガティブ / Tips

該当なし

### auto モード未確認時のエラー終了

X では個人ユーザーの体験や感想は見つかりませんでした(Changelog の告知や要約のみ)。

- Qiita: [Claude Code v2.1.337の破壊的変更まとめ:auto modeのexit 1化とMCP許可リスト](https://qiita.com/picnic/items/67485262355b4c1ee7ce)。v2.1.336/337 の互換性に関わる変更4点を、影響を受ける人ごとに整理しています。CI・管理設定・プラグイン開発への影響に注意を促す、中立的な解説です。

### Anthropic Research: Measuring model capabilities for pacing the frontier

#### ポジティブ

> OpenAI と Anthropic が事前学習の loss 曲線を公開した動きを「fun shift」と評価しています。loss はごまかしにくい一方で日常の使い勝手は測れない、と指摘しつつ、Kaplan 氏の見解に関心を示しています。 — @VibeCoderFrank [出典](https://x.com/VibeCoderFrank/status/2128955313462366541)

> Anthropic の内部モデルが公開モデルを大きく上回るチャートに注目し、「2027 is gonna be wild」と、進展の速さに興奮気味に反応しています。 — @SadAlbert10 [出典](https://x.com/SadAlbert10/status/2128953602572247511)

#### ネガティブ / Tips

該当なし

- Qiita: [Anthropicが事前学習の損失曲線を公開:Kaplan氏の新記事を解説](https://qiita.com/picnic/items/40bc2255d3683d6b923f)。2026年12月4日に Anthropic の Research ページに追加された記事を、日本語で紹介する中立的な解説です。

### Claude Science が Claude 内で利用可能に / スキルの「Run in background」 / フックへの MCP サーバー built_in 情報 / 通知の ∷ マーク / mod のピクチャーカードほか

該当なし

## ソース

- [Claude Code v2.1.337 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
- [Qiita: Claude Code v2.1.337の破壊的変更まとめ](https://qiita.com/picnic/items/67485262355b4c1ee7ce)
- [Qiita: Anthropicが事前学習の損失曲線を公開:Kaplan氏の新記事を解説](https://qiita.com/picnic/items/40bc2255d3683d6b923f)
- [X: @Snak1i](https://x.com/Snak1i/status/2128957997770510686)
- [X: @vsaietta](https://x.com/vsaietta/status/2128948720909816261)
- [X: @VibeCoderFrank](https://x.com/VibeCoderFrank/status/2128955313462366541)
- [X: @SadAlbert10](https://x.com/SadAlbert10/status/2128953602572247511)
