---
title: "Codex CLI 0.180.0正式版と3D動画モデルGPT-Ada"
summary: "Codex CLI 0.180.0の正式版が出た。exec/reviewで推論設定を指定できるようになり、長時間かかるMCPタスクの進捗も表示される。OpenAI Voyagerでは、編集できる3Dアニメーションを作るGPT-Adaの事例が公開され、Xで好意的に受け止められている。"
importance: 3
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-24

features:
  - "Codex CLI 0.180.0 正式版"
  - "GPT-Ada (Animating worlds)"
  - "Codex CLI 0.181.0-alpha.4〜alpha.12"
codex_review: "Codexの進捗表示やサンドボックス修正は、派手さはないが日々の信頼性を底上げする堅実な更新だ。一方、GPT-Adaは編集可能な3D生成が魅力的でも、現状はデモの熱気が先行しており、実制作での再現性が見えるまでは評価を留保したい。"
codex_importance: 3
---

## 公式アップデート

### Codex CLI 0.180.0 正式版

2026-12-23 01:49(UTC)に公開された。

**新機能**

- `codex exec` と `codex review` に `--effort` が加わり、推論の強さ(reasoning effort)を指定できるようになった。ローカル実行ではさらに `--verbosity` と `--reasoning-summary` も使える。(#68370, #68374, #68378)
- ローカルの `codex exec` コマンドから、次の4つを直接指定できるようになった。(#68914, #68935, #68944, #68947)
  - サービスティア
  - 承認レビュアー
  - Web検索
  - メモリ読み取り
- 条件を満たす `workspace-write` セッションでは、自動承認レビューが既定でオンになった。ユーザーが明示的に選んだレビュアーや、管理ポリシーの設定はそのまま優先される。(#68884)
- 時間のかかるMCPタスクを最後まで追いかけ、TUIと `codex exec` に進捗をリアルタイムで表示するようになった。MCPのツール呼び出しが「タスク」を返す形式にも対応した。(#68372, #68972)
- ターンの実行中でも、次の操作ができるようになった。(#68939)
  - 新しいセッションを始める
  - 名前かIDを指定してスレッドを再開する
  - 設定を開く
- 分割ビューでは、どちらのチャットからでもファイルリンクを開けるようになった。ローカルのドキュメントやメディアはデスクトップアプリで開き、ソースコードの該当箇所はサイドバーに表示される。(#68566, #68986, #68987)

**バグ修正**

- 会話履歴が途中までしか読み込まれていないとき、`/export` が一部のメッセージを黙って落としていた問題を直した。(#68976)
- 切断されたCloudスレッドを開き直したとき、送信済みのメッセージを再送しないようにした。中断された入力は残り、あとで確認できる。(#68767)
- 自動のコンテキスト圧縮(コンパクション)が、ターンを始める前にこれから送るプロンプトの分も計算に入れるようになった。これでコンテキストのあふれが減る。(#68618)
- Windowsの外部エディタで、EnterとBackspaceが正しく効かなかった問題を直した。(#68642)
- 右から左に書く言語の表示で、Markdownの表と、インラインの16進カラーコードを含む文章の崩れを直した。(#68760, #68908)
- Linuxサンドボックスについて、2点を直した。(#68890, #68907)
  - シンボリックリンクやバインドマウントをまたぐと、権限の制限が正しくかからなかった
  - 複数のサンドボックスを同時に動かすと、まだ使っているマウントポイントが消されることがあった

**ドキュメント・その他**

- ドキュメントに2つの説明が加わった。
  - OpenTelemetryの共通リソース属性を、ログ・トレース・メトリクスに付ける設定例 (#68881)
  - 時間のかかるMCPタスクの進捗を、app-serverのクライアントが受け取る方法 (#68972)
- 動作の改善が2つある。
  - Gitチェックアウトの検索結果を使い回し、設定ディレクトリを並列で調べることで、プロジェクト設定の探索を軽くした (#68969, #68970)
  - TUIの診断ログを既定で取るようにした。ログは古いものから入れ替わる(ローテーション)。診断レポートには直近のセッションログも入る (#68619, #68620)

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.180.0)

### GPT-Ada (Animating worlds)

- 3Dツールを操作してアニメーションを作るモデル「GPT-Ada」の事例が紹介された。OpenAI Voyagerの早期アクセスで提供されている。
- 作ったアニメーションは、要素ごとに個別に編集できる。

※ 入力データに一次ソースのURLが含まれていなかったため、リンクは付けていない。

### Codex CLI 0.181.0-alpha.4〜alpha.12

- 2026-12-23(UTC)の1日で、0.181.0系のalphaが9個公開された。
  - `alpha.4` 03:14 → `alpha.5` 04:54 → `alpha.6` 06:32 → `alpha.7` 09:22 → `alpha.8` 11:16 → `alpha.9` 13:08 → `alpha.10` 16:25 → `alpha.11` 19:37 → `alpha.12` 21:22
- どのリリースノートも本文は「Release 0.181.0-alpha.N」の1行だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.12)

## コミュニティの反応

### Codex CLI 0.180.0 正式版

該当なし

X/Twitterで、この機能を実際に使った個人ユーザーの投稿は見つからなかった。

### GPT-Ada (Animating worlds)

Xでは全体に好意的で、特に物理シミュレーションの細かさと、あとから編集できる点が評価されている。

#### ポジティブ

> デモでは、スカーフがヤギの角に絡まる様子が1回の布シミュレーションで表現されていた。カメラ・布・照明をそれぞれ別に編集できる点を挙げている。 — @a_lungeanu [出典](https://x.com/a_lungeanu/status/2135846659091529905)

> 恐竜の角や天候をプロンプトで変えられること、雨粒が0.14mmの解像度でシミュレーションされていることを紹介し、編集のしやすさを評価している。 — @Axylusion [出典](https://x.com/Axylusion/status/2135846227380183377)

> 短編映画を2週間でプレイできる3Dゲームにした事例を挙げ、AIがレベルや物理を短時間で組み立てられる点を強調している。 — @NotInYourFeed [出典](https://x.com/NotInYourFeed/status/2135839109197578388)

> スカーフの7,488点が風に反応する様子など、物理シミュレーションの細かさを絶賛している。従来のアニメーションスタジオにも影響しそうだと指摘している。 — @b1rkh0ff [出典](https://x.com/b1rkh0ff/status/2135838005508059422)

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.181.0-alpha.4〜alpha.12

該当なし

## ソース

- [Codex CLI rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- [Codex CLI rust-v0.181.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.4)
- [Codex CLI rust-v0.181.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.5)
- [Codex CLI rust-v0.181.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.6)
- [Codex CLI rust-v0.181.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.7)
- [Codex CLI rust-v0.181.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.8)
- [Codex CLI rust-v0.181.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.9)
- [Codex CLI rust-v0.181.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.10)
- [Codex CLI rust-v0.181.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.11)
- [Codex CLI rust-v0.181.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.12)
- [X: @a_lungeanu](https://x.com/a_lungeanu/status/2135846659091529905)
- [X: @Axylusion](https://x.com/Axylusion/status/2135846227380183377)
- [X: @NotInYourFeed](https://x.com/NotInYourFeed/status/2135839109197578388)
- [X: @b1rkh0ff](https://x.com/b1rkh0ff/status/2135838005508059422)
