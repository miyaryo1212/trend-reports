---
title: "MCP提供SkillsがGA、auto modeも改善"
summary: "Claude Code v2.1.353で、MCPサーバーが提供するSkillsが一般提供(GA)になりました。auto modeは設定のブロックルールをClaudeに伝えるようになり、Code Reviewは実行時のバグの指摘に絞られます。Opus 4.1の退役警告や、ANTHROPIC_AUTH_TOKEN利用時の認証ヘッダーの変更など、運用面で確認が必要な変更も含まれます。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-21

features:
  - "MCPサーバー提供のSkillsが一般提供(GA)"
  - "Code Reviewの指摘対象を変更"
  - "Claude Opus 4.1の退役警告"
  - "auto modeが設定のブロックルールをClaudeに提示"
  - "セルフホストランナーでClaude Tag構成に対応(パブリックベータ、Linux)"
  - "ワークフローの再起動後継続"
  - "with-network-secrets追加(Claude Code on the web)"
  - "ANTHROPIC_AUTH_TOKEN利用時のx-api-key送信を変更"
  - "claude -pのJSON出力にearlier_resultsを追加"
  - "フルスクリーンUIの強化"
  - "Code ReviewのコストCSVにPR単位の出力を追加"
  - "ctrl+x dショートカット追加"
  - "DSA/旧Diffie-Hellmanのみ対応のサーバーへの接続を非推奨化(Claude Code on the web)"
codex_review: "MCP経由のSkills一般提供は拡張の入口として面白い一方、仕様が一行では評価しづらい。むしろ権限ルールの事前提示や認証ヘッダー変更のような地味な運用改善が、日々使う開発者には効きそうです。"
codex_importance: 3
---

## 公式アップデート

Claude Code v2.1.353 が 2026-12-18(UTC)に公開されました。以下はこのリリースノートにある項目です。

### MCPサーバー提供のSkillsが一般提供(GA)

MCP サーバーが提供する Skills が一般提供(GA)になりました。リリースノートの記載はこの 1 行だけで、詳しい仕様は書かれていません。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### auto modeが設定のブロックルールをClaudeに提示

auto mode が、設定にあるブロックルールを Claude に伝えるようになりました。対象は `permissions.deny`、`autoMode.soft_deny`、`autoMode.hard_deny` の 3 つで、どのプロバイダーでも同じです。Claude があらかじめルールを知ることで、ブロックに当たる回数が減るとされています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Code Reviewの指摘対象を変更 / コストCSVにPR単位の出力を追加

- Code Review は、コンパイラや型チェッカーで見つかるエラーを探さなくなりました。指摘は、コードを実行したときに表に出るバグに絞られます。
- Code Review の管理設定にあるコスト CSV に「Pull request」が選べるようになりました。指定した期間に見た PR ごとに 1 行ずつ、レビュー回数とコストが出力されます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Claude Opus 4.1の退役警告

Claude Opus 4.1 の退役警告が追加されました。

- Bedrock: 2027 年 1 月 8 日に退役予定
- Vertex: 2026 年 9 月 14 日に退役済み

モデルの切り替えには `/model` を使うよう案内されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ANTHROPIC_AUTH_TOKEN利用時のx-api-key送信を変更

`ANTHROPIC_AUTH_TOKEN` とカスタムの `ANTHROPIC_BASE_URL` を使っているときの `x-api-key` ヘッダーの扱いが変わりました。このヘッダーは、次のどれかを設定したときにだけ付きます。

- `ANTHROPIC_API_KEY`
- `apiKeyHelper`
- カスタムヘッダー

プロキシが 401 を返すようになった場合は、このどれかを設定するよう案内されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ワークフローの再起動後継続

クラウドと Remote Control のセッションでは、再起動したあとにワークフローが自動で処理を続けるようになりました。また、再開したワークフローは、順不同で完了したエージェントを再実行しなくなりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### セルフホストランナーでClaude Tag構成に対応(パブリックベータ、Linux)

- `claude self-hosted-agent-proxy` を通して、セルフホスト環境で Claude Tag の構成を使えるようになりました(パブリックベータ、Linux のみ)。
- `--hide-token-from-sandbox` オプションが追加されました(Windows を除く)。Bash サンドボックス内のコマンドには、本物のセッショントークンの代わりにダミーの値が渡されます。
- 同じリリースには、セルフホストランナーの互換性のない変更(breaking)もあります。ワークスペースを信頼していない状態での git の読み取りは、split index があると失敗し、サブモジュールの検索も拒否されるようになりました。split index は `git update-index --no-split-index` で解除できます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### claude -pのJSON出力にearlier_resultsを追加

`claude -p --output-format json` の出力に `earlier_results` が追加されました。バックグラウンドの処理が次のターンを始めたときに、それより前のターンの回答がここに入ります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### フルスクリーンUIの強化

次の機能は、いずれもサードパーティのプロバイダーでは使えません。

- **画像サムネイル**: Ghostty と kitty では、フルスクリーンのトランスクリプトに画像のサムネイルが表示されます。クリックすると拡大します。`CLAUDE_CODE_IMAGE_THUMBNAILS=0` で無効にできます。
- **リンクのツールチップ**: リンクにマウスを乗せると、リンク先のアドレスが表示されます。
- **ポインター**: Ghostty、kitty、foot では、ボタンやリンクの上でカーソルが手の形になります。
- **背景の減光**: `/model` などのダイアログを開くと、背後のトランスクリプトが暗くなります。`CLAUDE_CODE_DIM_BEHIND_DIALOGS=0` で無効にできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### ctrl+x dショートカット追加

`ctrl+x d` で、ブロックされたサイトやコマンドを拒否し、そのまま次のプロンプトに進めるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

### Claude Code on the web: with-network-secrets追加 / DSA・旧Diffie-Hellman接続の非推奨化

- クラウド環境のセットアップスクリプトで `with-network-secrets` が使えるようになりました。コマンドの前に付けると、そのコマンドで環境のネットワークシークレットを使えます。社内のパッケージレジストリなどへの接続が想定されています。
- DSA か旧来の Diffie-Hellman にしか対応していないサーバーへの、クラウドセッションからの接続が非推奨になりました。2027 年 1 月 4 日以降に接続できなくなるため、それまでに該当するサーバーを更新するよう案内されています。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

## コミュニティの反応

### ワークフローの再起動後継続

全体としては好意的な反応です。ただし、Remote Control の再接続については不満の声もあります。

#### ポジティブ

> 失敗したり止まったりしたワークフローを、続きから再開できるようになった。完了済みのエージェントは再実行されない — @coltonaidean [出典](https://x.com/coltonaidean/status/2133956035127742478)

> ワークフローが失敗・停止しても最初からやり直さずに済み、完了済みのエージェントはスキップされる — @TSerbaneci [出典](https://x.com/TSerbaneci/status/2132717353611800883)

#### ネガティブ

> ノート PC を再起動したあと、Remote Control のセッションが自動で再接続されない。新しいセッションしか使えず、元のセッションに戻れない — @Carlami25552231 [出典](https://x.com/Carlami25552231/status/2133632569636003840)

#### Tips

> `/workflows` を開いて「p」キーを押すと、失敗・停止したワークフローを再開できる。完了済みのエージェントは再実行されない — @justinrcose [出典](https://x.com/justinrcose/status/2133726438104940780)

> エージェントのバックグラウンドジョブを止めてからアプリを再起動しても、Claude Code が勝手に処理を再開しなくなった(2.1.348 での修正とのこと) — @henryaiagents [出典](https://x.com/henryaiagents/status/2133187759166910974)

### auto modeが設定のブロックルールをClaudeに提示

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

X の個人ユーザーの投稿は見つかりませんでした。関連する記事として、Qiita に次の記事があります。新しいリポジトリや PC で使い始めるときに、settings.json の deny と sandbox が実際に効いているかを確かめるチェックリストで、v2.1.353 で動作を確かめたとしています。トーンは中立的な実務向けです。

- [Claude Code 新リポ・新端末導入時のセキュリティ設定チェックリストと環境分離ラッパー（コピペ用・2.1.353実機確認）](https://qiita.com/supportapp3/items/f8b92ff4c2c3125b3dfa)

### ANTHROPIC_AUTH_TOKEN利用時のx-api-key送信を変更

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

今回の変更を直接扱った投稿や記事は見つかりませんでした。認証情報の優先順位に関係する記事として、Zenn に次の記事があります。定額プランでログインしていても、環境に `ANTHROPIC_API_KEY` があると `claude -p` がそちらを使い、API 料金がかかることがあるという注意喚起です。

- [Claude Codeの定額プランでもclaude -pにAPI料金がかかることがある](https://zenn.dev/kuma_reborn_dev/articles/f703362856e3ce)

### その他のアップデート

次の項目には、X の個人ユーザーの反応も、関連する Zenn・Qiita の記事も見つかりませんでした。

- MCPサーバー提供のSkillsが一般提供(GA)
- Code Reviewの指摘対象を変更 / コストCSVにPR単位の出力を追加
- Claude Opus 4.1の退役警告
- セルフホストランナーでClaude Tag構成に対応
- with-network-secrets追加 / DSA・旧Diffie-Hellman接続の非推奨化
- claude -pのJSON出力にearlier_resultsを追加
- フルスクリーンUIの強化
- ctrl+x dショートカット追加

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Claude Code v2.1.353 リリースノート](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
- [@coltonaidean の投稿](https://x.com/coltonaidean/status/2133956035127742478)
- [@TSerbaneci の投稿](https://x.com/TSerbaneci/status/2132717353611800883)
- [@Carlami25552231 の投稿](https://x.com/Carlami25552231/status/2133632569636003840)
- [@justinrcose の投稿](https://x.com/justinrcose/status/2133726438104940780)
- [@henryaiagents の投稿](https://x.com/henryaiagents/status/2133187759166910974)
- [Qiita: Claude Code 新リポ・新端末導入時のセキュリティ設定チェックリストと環境分離ラッパー](https://qiita.com/supportapp3/items/f8b92ff4c2c3125b3dfa)
- [Zenn: Claude Codeの定額プランでもclaude -pにAPI料金がかかることがある](https://zenn.dev/kuma_reborn_dev/articles/f703362856e3ce)
