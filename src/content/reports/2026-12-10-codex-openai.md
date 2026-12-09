---
title: "Codex 0.175.0公開、AI電力・水使用量も公表"
summary: "Codex CLI 0.175.0正式版で`codex exec --cloud`が加わり、旧`codex cloud`/`codex apply`は削除された。OpenAIはAIの電力・水使用量レポート、ChatGPTの暴力リスク早期介入、脆弱性「NemesIIS」への協調対応、Mazda・Millenniumの事例を公表した。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-10

features:
  - "Codex CLI 0.175.0 正式版"
  - "ChatGPTの暴力関連リスクへの早期介入"
  - "AIの電力・水使用量レポート"
  - "重大脆弱性「NemesIIS」への協調対応"
  - "Mazda×Astra事例"
  - "Codex CLI 0.177.0-alpha.1〜alpha.3"
  - "Codex CLI 0.176.0-alpha.45 / 0.176.0-alpha.10.1"
  - "Millennium、OpenAIとの複数年契約"
codex_review: "個人的には、Codexの細かな操作性改善より、電力・水の数値を出して効率を語る姿勢が気になる。ただし単一クエリの中央値だけでは利用拡大時の総負荷は見えず、透明性の第一歩としては評価しつつ、算定範囲の説明も欲しい。"
codex_importance: 3
---

## 公式アップデート

### Codex CLI 0.175.0 正式版

2026-12-09 01:56(UTC)に正式版として公開された。

**新機能**

- `codex exec --cloud`で、スクリプトからCloudタスクを実行できるようになった。既存のCloudスレッドの再開や、結果のJSONストリーミングにも対応する(#65586)。
- `/diff`は、サブディレクトリから実行してもワークツリー全体の変更を表示する。staged・unstaged・untrackedのすべてが対象(#65094, #65211)。
- `config.toml`の`tui.max_conversation_width`で、ワイドターミナルでの会話とプロンプト欄の幅を制限できる(#65216)。
- Unicodeのキーボードショートカットを設定できる。ショートカットガイドでは修飾キーの組み合わせとアクション名を確認できる(#65112, #65176)。
- カスタムモデルプロバイダーが返すレート制限を`/status`で表示できる(#65091)。
- Agent Pluginsが`plugin.json`でhooksを宣言できるようになった。承認には既存のhook承認フローを使う(#65316)。

**バグ修正**

- 画像プレビューの読み込み中や、WSLでWindowsクリップボードから画像を貼り付けるときも、TUIが固まらないようにした(#65079, #65083, #65362)。
- 非ASCIIキーボード配列でも、対応ターミナルならCtrl+C/Ctrl+Dが効くように戻した(#65162)。
- ローカル会話の開始時に`--add-dir`で指定したディレクトリが保持されるようにした。他のクライアントによるワークスペース変更も反映される(#65084, #65087)。
- `--approve-for-me`が、`/new`や`/resume`で開いた後続の会話に引き継がれないようにした(#65563)。
- Unixでは、出力パイプが詰まっていてもローカルの`codex exec`を中断できるようにした(#65099)。
- テーマ切り替え時、フォーカス復帰時、外部エディタから戻ったときに、ターミナルの色を再取得するようにした(#65221, #65238)。

**ドキュメント**

- app-server APIでのアシスタントテキストのストリーミングと、プロバイダー別の支出上限の読み取り方を追記した(#65167, #65193)。
- HTTP `CONNECT`を遮断するネットワークで、SSHトンネルにWebSocketトランスポートを選ぶ方法を追記した(#65212)。

**破壊的変更・非推奨**

- `-c`/`--config`を非推奨にし、レガシーな設定キーにしか使えないようにした。それ以外の設定は、専用フラグか`config.toml`で指定する(#65357)。
- 旧`codex cloud`と`codex apply`コマンドを削除した。非対話でCloudを実行するときは`codex exec --cloud`を使う(#65173, #65586)。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

### Codex CLI 0.177.0-alpha.1〜alpha.3

- 0.177.0系のプレリリースが始まった。公開時刻(UTC)は次のとおり。
  - alpha.1:2026-12-09 01:24
  - alpha.2:2026-12-09 12:09
  - alpha.3:2026-12-09 20:19
- リリースノートは「Release 0.177.0-alpha.N」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3)

### Codex CLI 0.176.0-alpha.45 / 0.176.0-alpha.10.1

- 0.176.0-alpha.45を2026-12-09 01:13(UTC)に公開した。
- パッチ版の0.176.0-alpha.10.1を2026-12-09 20:35(UTC)に公開した。
- どちらもリリースノートは一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.45)

### ChatGPTの暴力関連リスクへの早期介入

- Moonshotと協力し、暴力に関わるリスクが見られる会話に早い段階で介入する仕組みを入れた。
- 介入の内容は、警告の表示、会話の終了、24時間のアカウント停止、保護者への通知。
- これにより、リスクを示すメッセージが43%減ったとしている。

[ソース](https://openai.com/news/)

### AIの電力・水使用量レポート

- ChatGPTとCodexの1クエリあたりの使用量は、中央値で電力0.33Wh、水0.002mLと公表した。
- 3月から7月にかけて、電力は27%、水は49%減ったとしている。

[ソース](https://openai.com/news/)

### 重大脆弱性「NemesIIS」への協調対応

- CodexとDaybreakを使い、Windows上の.NETで見つかった脆弱性の連鎖について影響範囲を分析し、MicrosoftとCISAに報告した。
- 防御側の組織向けにDaybreakの提供を広げる方針にも触れた。

[ソース](https://openai.com/news/)

### Mazda×Astra事例

- MazdaはCodex上のGPT-6 Astraを使い、車両設計とシミュレーションを自律的に実行した。
- CX-5では、空気抵抗を推定9.3%減らしたとしている。

[ソース](https://openai.com/news/)

### Millennium、OpenAIとの複数年契約

- MillenniumはOpenAIと複数年の契約を結び、ChatGPT・Codex・応用AIエンジニアを利用できる範囲を広げる。

[ソース](https://openai.com/news/)

## コミュニティの反応

### Codex CLI 0.175.0 正式版

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> Windows版CodexはフックをPowerShellの1行として実行する。そのため、Git Bash前提で書いたClaude Code向けのフック設定をそのまま移すと、危険なコマンドを止めるはずのPreToolUseフックが働かず、コマンドがそのまま実行されてしまうと注意を促している。今回プラグインでhooksを宣言できるようになったので、Windowsで使うときは特に気をつけたい点(中立・実務的なトーン)。 — [Codex CLI のフックは Windows では PowerShell で動く：Claude Code 向けの書き方を写すと素通りする](https://zenn.dev/kamijo_aoto/articles/codex-cli-hooks-windows-powershell)

(X上の反応は見つからなかった)

### Codex CLI 0.177.0-alpha.1〜alpha.3

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> 0.177.0-alpha.2のソースを取得して`/dot`コマンドの実装を調べた投稿。36ファイル・554KBの規模で、IRC風のレンダラー、画像添付、リアクション機能まで入っており、OpenAIがCLIの中にSlackのようなチャットルームを作っているようだと指摘している(リリースノートには書かれていない、ソースを読んだうえでの観察。興味津々のトーン)。 — @MaoCaiJiang [出典](https://x.com/MaoCaiJiang/status/2130718189675794619)

### Codex CLI 0.176.0-alpha.45 / 0.176.0-alpha.10.1

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### ChatGPTの暴力関連リスクへの早期介入

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### AIの電力・水使用量レポート

#### ポジティブ

> 効率が上がり、クエリあたりの電力・水使用量が大きく減ったことを好意的に評価している。 — @DeaaJobran [出典](https://x.com/DeaaJobran/status/2130777348979204202)

> 1クエリあたり約0.002mLという水使用量の少なさに驚きつつ、好意的に解説している。 — @Harshit_io777 [出典](https://x.com/Harshit_io777/status/2130771861269287041)

> 水使用量をめぐる誤情報をOpenAIが正そうとしている点を「面白い」と評価している。 — @cheatyyyy [出典](https://x.com/cheatyyyy/status/2130770130548482101)

> 0.33Wh・0.002mLという数値と、27%/49%の削減を事実として共有し、効率の向上を伝えている(中立〜好意的)。 — @vepsi__ [出典](https://x.com/vepsi__/status/2130776574219673686)

#### ネガティブ

該当なし

#### Tips

該当なし

### 重大脆弱性「NemesIIS」への協調対応

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Mazda×Astra事例

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Millennium、OpenAIとの複数年契約

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

## ソース

- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)
- [rust-v0.177.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3)
- [rust-v0.177.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2)
- [rust-v0.177.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.1)
- [rust-v0.176.0-alpha.45](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.45)
- [rust-v0.176.0-alpha.10.1](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.10.1)
- [OpenAI News](https://openai.com/news/)
- [Zenn: Codex CLI のフックは Windows では PowerShell で動く](https://zenn.dev/kamijo_aoto/articles/codex-cli-hooks-windows-powershell)
