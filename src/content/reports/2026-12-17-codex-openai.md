---
title: "Codex 0.178.0でAstra既定化と/goal追加"
summary: "Codex CLI 0.178.0のリリースノートが公開され、変更内容がわかった。モデル未設定の対象アカウントでは、新規チャットの既定がGPT-6.3 Astraになる。ほかに/goal・/persistentの操作、/statusでの月間支出表示、codex exec --jsonの出力拡充などが入った。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-17

features:
  - "Codex CLI 0.178.0 GPT-6.3 Astra既定化"
  - "Codex CLI /goal・/persistent"
  - "Codex CLI /status 月間支出表示"
  - "Codex CLI Windows向けCloudチャット"
  - "codex exec --json 出力拡充"
  - "Codex CLI /statusline カスタムMCPフッター"
  - "codex exec resume/fork 改善"
codex_review: "モデルの既定化より、/goalの継続実行とexecの入出力改善が、エージェントを日常の開発工程へ組み込む地味だが重要な一歩に見える。一方、長時間自走の成功談は検証条件が限られ、現時点では能力の一般化を示す材料としてはやや先走りだ。"
codex_importance: 3
---

## 公式アップデート

前回の時点では、0.178.0のリリースノートは1行だけだった。今回、変更内容が書き加えられた。以下はその新しく判明した内容になる。alpha版は新たに `0.179.0-alpha.5` (2026-12-16) と `0.180.0-alpha.2` (2026-12-16) が公開された。どちらもリリースノートの本文は1行だけ。

### Codex CLI 0.178.0 GPT-6.3 Astra既定化

- 対象となる個人・ビジネスアカウントで、モデルを設定していない場合は、新規チャットの既定モデルがGPT-6.3 Astraになる。
- 「Try in this thread」を選ぶと、保存済みの既定を変えずに、そのスレッドだけモデルを切り替えられる。(#67276, #67370, #67380)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### Codex CLI /goal・/persistent

- 対応チャットでは、`/goal` を単独で実行したあとにタスクを送る。
- `/persistent` でPersistentモードのオン・オフを切り替えられる。
- `Tab` を押すと実行中のターンに指示を追加できる。ターンがスリープ中でも使える。(#67312〜#67315)
- バグ修正として、`codex exec` はアクティブなゴールの後続ターンが終わるまで待ってから最終回答を返すようになった。(#66928)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### Codex CLI /status 月間支出表示

- 対応するプロバイダやゲートウェイでは、`/status` に月間の支出が表示される。
- 支出上限の70%と85%に達すると警告が出る。(#66752, #66772, #66783)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### Codex CLI Windows向けCloudチャット

- Windowsでも、実験的な `/agents` 連携からCloudチャットを開けるようになった。
- Cloudチャットで `$` を入力すると、スキルを選べる。対象はアップロード済みのスキル、ChatGPT組み込みのスキル、インストール済みプラグインのスキル。(#66826, #66867, #66941, #67294)
- Cloudに再接続したときは、取りこぼした返信が復元され、下書きも編集できる状態のまま残る。送信できたか判断できないメッセージは、確認待ちとして保留される。(#67295, #67361)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### codex exec --json 出力拡充

- これまで出力されていなかったツール呼び出し、フックプロンプト、サブエージェントの活動が出力されるようになった。
- 警告にラベルが付き、スクリプトから警告とエラーを区別できる。(#66906)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### Codex CLI /statusline カスタムMCPフッター

- ローカルチャットでは、`/statusline` からカスタムMCPフッターを選べる。実験的設定の有効化や再起動は不要。(#66774)
- あわせて、カスタムステータスラインのガイドに説明が追加された。クライアントが対応しているUI要素を確認する方法と、古いクライアントへの対処法が書かれている。(#66773)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

### codex exec resume/fork 改善

- `codex exec resume` と `codex exec fork` は、上書き指定がなければ、保存済みのモデル・プロバイダ・推論努力をそのまま使う。
- どちらも、パイプで渡した入力を明示したプロンプトの後ろに追記するようになった。(#66960, #67523)
- チャットの切替・再開・フォークでは、チャットごとの権限とワークスペースフォルダが保持される。再接続後に権限の変更を確認できない場合、キューにあるプロンプトは保留される。(#67507 ほか)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0)

## コミュニティの反応

### Codex CLI 0.178.0 GPT-6.3 Astra既定化

#### ポジティブ

> Astra 6.3とAstra 6.2を、実際の開発シナリオで比べたレポート。入力検証、テストの検証範囲、レビュー指摘が実在するかを、人が書いた修正やレビュー指摘と突き合わせて評価している。筆者は、自分がモデルを選ぶための資料で、参考程度にしてほしいと断っている。(中立) — Zenn「[Codex Astra6.3とAstra6.2の実開発シナリオでの評価レポート](https://zenn.dev/u1/articles/codex-astra63-vs-astra62-eval)」

#### ネガティブ

> 0.178.0では/persistenceモードが6.3 Astra固定になったため、旧バージョンのまま使っている。(批判的) — @0xjohnny [出典](https://x.com/0xjohnny/status/2133270979853861196)

> Codex CLIは使用制限が厳しい。モデルを強制されることやトークン消費の問題で、信頼を失いかねない。(批判的) — @JuanByteLabs [出典](https://x.com/JuanByteLabs/status/2133271212646371433)

### Codex CLI /goal・/persistent

#### ポジティブ

> Codex Persistent Modeを16時間ノンストップで動かした。追加のプロンプトを一度も送らずに、iPhoneアプリ(野球の守備位置を選手の視点で教えるツール)が完成した。(好意的) — @joewilsonai [出典](https://x.com/joewilsonai/status/2133312139792191759)

#### Tips

> 持続モードを選ぶかどうかは2つの軸で判断する。1つは、次の作業が前の結果に左右されるか。もう1つは、結果の良し悪しをCodex自身で確かめられるか。両方に当てはまる作業なら、GPT-6.3 Astraのパーシステントモードが有力な候補になる。(中立) — Zenn「[GPT-6.3のパーシステントモードはいつ使う？Max・Ultraとの違いと使い分け](https://zenn.dev/kai_ai/articles/1eac1e5c242d03)」

### Codex CLI /status 月間支出表示

該当なし

### Codex CLI Windows向けCloudチャット

この項目に分類された投稿は、Windows向けCloudチャットそのものではなく、Codex CLI全般の使用感に触れたもの。

#### ポジティブ

> Codex CLIに1文入力するだけで本物のWebページが生成される。GitHubリポジトリと組み合わせると、Webデザインスタジオとして便利。(好意的) — @skizzyy2 [出典](https://x.com/skizzyy2/status/2133291259385278752)

#### Tips

> Codex CLIは手動承認のまま変わっていない。自動化したい場合はauto_reviewの設定が必要。デスクトップ版の「Approve for me」がデフォルトになった変更とは違うので注意。(中立) — @TekonBurns [出典](https://x.com/TekonBurns/status/2133271927192182852)

### codex exec --json 出力拡充

該当なし

### Codex CLI /statusline カスタムMCPフッター

該当なし

### codex exec resume/fork 改善

該当なし

## ソース

- [Codex CLI rust-v0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
- [Codex CLI rust-v0.179.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5)
- [Codex CLI rust-v0.180.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2)
- [@joewilsonai の投稿](https://x.com/joewilsonai/status/2133312139792191759)
- [@0xjohnny の投稿](https://x.com/0xjohnny/status/2133270979853861196)
- [@JuanByteLabs の投稿](https://x.com/JuanByteLabs/status/2133271212646371433)
- [@skizzyy2 の投稿](https://x.com/skizzyy2/status/2133291259385278752)
- [@TekonBurns の投稿](https://x.com/TekonBurns/status/2133271927192182852)
- [Zenn: GPT-6.3のパーシステントモードはいつ使う？Max・Ultraとの違いと使い分け](https://zenn.dev/kai_ai/articles/1eac1e5c242d03)
- [Zenn: Codex Astra6.3とAstra6.2の実開発シナリオでの評価レポート](https://zenn.dev/u1/articles/codex-astra63-vs-astra62-eval)
