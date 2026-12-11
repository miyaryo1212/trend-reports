---
title: "GPT-6.3 Astra登場、Codexに長時間モード"
summary: "OpenAIが新フラッグシップモデルGPT-6.3 Astraを公開した。音声と動画を直接理解でき、Plus/Pro/Businessの利用上限は価格据え置きで6.2の3倍になる。数時間〜1日以上タスクを続ける「persistent mode」も登場し、Codex CLI 0.177.0正式版も公開された。"
importance: 4
channel: "Codex / OpenAI"
channelId: "codex-openai"
date: 2026-12-12

features:
  - "GPT-6.3 Astra"
  - "Codex / Responses API「persistent mode」"
  - "Codex CLI 0.177.0 正式版"
  - "Codex CLI 0.176.1 / 0.177.1〜0.177.3"
  - "Codex CLI 0.178.0-alpha.3"
  - "Mozilla × GPT-6 Cyber"
codex_review: "数時間から一日続く実行は、エージェントを実験から実務へ近づける点で面白い。ただ、性能や実利用の声がまだ見えず、3倍の上限も品質向上とは別の話なので、現段階では発表の勢いほど業界を変えるかは測れない。"
codex_importance: 4
---

## 公式アップデート

### GPT-6.3 Astra

- OpenAIが新しいフラッグシップモデル「GPT-6.3 Astra」を公開した。
- ChatGPT、Codex、API(モデル名`gpt-6.3-astra`)で使える。
- 音声と動画を、そのまま入力として理解できる。
- Plus/Pro/Businessプランの利用上限は、GPT-6.2の3倍になった。価格は据え置き。
- システムカードも公開された。

[ソース](https://openai.com/news/)

### Codex / Responses API「persistent mode」

- GPT-6.3 Astraが1つの依頼に、数時間から1日以上かけて取り組み続けられる新モード「persistent mode」が追加された。
- CodexとResponses APIで使える。

[ソース](https://openai.com/news/)

### Codex CLI 0.177.0 正式版

2026-12-11 00:33(UTC)に正式版として公開された。

**新機能**

- Cloudで`/plugins`を使い、インストール済みのChatGPTプラグインを検索できるようになった。プロンプト内ではオートコンプリートでプラグインを指定(メンション)できる(#66558, #66567, #66589)。
- 会話、サイドチャット、Command Centerのタスクを切り替えても、実行中の出力とエディタの状態が保たれるようになった(#66555, #66565, #66586, #66599)。
- Vimモードで`3w`や`2dd`のような回数指定が使えるようになった。`P`、`X`、`S`のキー操作も追加された(#66562, #66588)。
- Dotの会話で、オートメーションのレビューカードとタスクの状態を表示できるようになった(#66536)。
- OpenTelemetryのデータを、既存の認証情報を使ってマネージドゲートウェイ経由でエクスポートできるようになった(#66513)。

**バグ修正**

- 自動コンパクション中に送ったステアリングメッセージが、次のモデルリクエストに確実に含まれるようにした(#66531)。
- プロンプトを呼び出し直して編集・再送信しても、プラグインのメンションが消えないようにした(#66559)。
- プロジェクトの指示ファイルの読み込みに最大5分かかっても待つようにし、遅い環境で途中でタイムアウトしないようにした(#66604)。
- フックで制御されるシェルやパッチの引数が、モデルのメタデータに漏れないようにした(#66517)。
- ワーカーを再開したときも、ワークスペースのメタデータに対するサンドボックスの保護が保たれるようにした(#66576)。
- OpenBSDで、コピーしたクリップボードの内容が消える問題を修正した(#66545)。

**その他(変更履歴より)**

- ホスト側で、モデルのステップごとに使えるツールを制限できるようにした(#66530)。
- ネットワークアクセスが制限されているときも、承認モード`never`の警告を表示するようにした(#66514)。
- ページ分割された履歴で、MCPツール呼び出しの引数とエラーの長さに上限を設けた(#66519)。
- MCPに依存しないスキルでは、MCPサーバーを探さないようにした(#66550)。
- ターンのメタデータに、ステアリング入力と添付ファイルを含めるようにした(#66597)。
- TUIのUI Treeレンダラーに、ビジュアルリグレッションテストを追加した(#66521〜#66529)。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.0)

### Codex CLI 0.176.1 / 0.177.1〜0.177.3

- 正式版のパッチリリースが続けて公開された。公開時刻(UTC)は次のとおり。
  - 0.176.1:2026-12-11 04:48
  - 0.177.1:2026-12-11 05:55
  - 0.177.2:2026-12-11 19:32
  - 0.177.3:2026-12-11 21:28
- リリースノートには比較リンクか一文しかなく、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.177.3)

### Codex CLI 0.178.0-alpha.3

- 次期版のプレリリースとして、0.178.0-alpha.3が2026-12-11 03:26(UTC)に公開された。
- リリースノートは「Release 0.178.0-alpha.3」の一文だけで、変更内容は書かれていない。

[ソース](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3)

### Mozilla × GPT-6 Cyber

- OpenAIが、MozillaがGPT-6 Cyberを使い、約3週間でFirefoxのバグを146件見つけた事例を公開した。

[ソース](https://openai.com/news/)

## コミュニティの反応

### GPT-6.3 Astra

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> 公式発表の表では、Terminal-Bench 4.1のスコアが6.3 Astraは67.3%でタスク当たり$4.40、同じ行のFable 5.2は65.8%で$49.98だった。スコアの差は小さく、費用の差は大きいとしたうえで、導入するかどうかは表の数字ではなく自分のテストデータで決めたいと主張している。導入前に手元で何を測るかを整理した記事(冷静・実務的なトーン)。 — [GPT-6.3 Astraを入れる前に、手元で何を測るか](https://qiita.com/akira_papa_AI/items/8b3e3e0161342c0ac272)

> Codex CLIの5時間ローリング枠を節約する方法や、サードパーティの中継設定を初期化する手順と並べて、SNSで出回っていたGPT-6.3(Astra / saffron / marigoldなど)の噂と、当時のモデルとの境界を一次情報から整理している。噂と事実を分けようとする立場の記事(中立的なトーン)。 — [OpenAI Codex CLIの5時間クォータ節約と中継ぎ設定初期化（codex-clean）・GPT-6.3噂の一次情報整理【2026】](https://zenn.dev/ayai_dev/articles/8a844e9caa7d9f)

(X上で、個人ユーザーが実際に使った感想の投稿は見つからなかった)

### Codex / Responses API「persistent mode」

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.177.0 正式版

#### ポジティブ

> 会話、サイドチャット、Command Centerを切り替えてもエディタの状態が失われず、実行中の出力も保たれるので便利だという感想(好意的なトーン)。 — @RuntimeSignal [出典](https://x.com/RuntimeSignal/status/2131471760587727322)

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.176.1 / 0.177.1〜0.177.3

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Codex CLI 0.178.0-alpha.3

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

該当なし

### Mozilla × GPT-6 Cyber

#### ポジティブ

該当なし

#### ネガティブ

該当なし

#### Tips

> Mozillaの公式事例を3分で読める形に要約し、自分も使うか、様子を見るかを判断する材料として整理した解説記事。キャラクター2匹の掛け合いで説明している(中立・入門的なトーン)。 — [MozillaがGPT-6 CyberでFirefoxのバグ146件を発見、使うか様子見か｜公式事例を3分で整理](https://qiita.com/kinamocchi_tech/items/e662fbb244a5aed2f44d)

(X上で、個人ユーザーの実体験や感想の投稿は見つからなかった)

## ソース

- [OpenAI News](https://openai.com/news/)
- [Codex Releases](https://github.com/openai/codex/releases)
- [rust-v0.177.0](https://github.com/openai/codex/releases/tag/rust-v0.177.0)
- [rust-v0.177.1](https://github.com/openai/codex/releases/tag/rust-v0.177.1)
- [rust-v0.177.2](https://github.com/openai/codex/releases/tag/rust-v0.177.2)
- [rust-v0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
- [rust-v0.176.1](https://github.com/openai/codex/releases/tag/rust-v0.176.1)
- [rust-v0.178.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3)
- [X: @RuntimeSignal](https://x.com/RuntimeSignal/status/2131471760587727322)
- [Qiita: GPT-6.3 Astraを入れる前に、手元で何を測るか](https://qiita.com/akira_papa_AI/items/8b3e3e0161342c0ac272)
- [Qiita: MozillaがGPT-6 CyberでFirefoxのバグ146件を発見、使うか様子見か](https://qiita.com/kinamocchi_tech/items/e662fbb244a5aed2f44d)
- [Zenn: OpenAI Codex CLIの5時間クォータ節約と中継ぎ設定初期化（codex-clean）・GPT-6.3噂の一次情報整理](https://zenn.dev/ayai_dev/articles/8a844e9caa7d9f)
