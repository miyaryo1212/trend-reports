---
title: "エージェント用スキルと3D建築エディタが上位に"
summary: "Claude CodeやCodexで使えるスキル集のAgentic Awesome Skillsと、ローンチ動画を作るモーションデザイン用スキルCineticがTrendingに並んだ。MCPに対応した3D建築エディタのPascal Editorと、Googleのパラメトリック3D人体モデルGNMも上位に入った。"
importance: 3
channel: "GitHub急成長リポ"
channelId: "github-trending"
date: 2026-12-21

features:
  - "sickn33/agentic-awesome-skills"
  - "Leonxlnx/cinetic"
  - "pascalorg/editor"
  - "google/GNM"
codex_review: "スキル集の巨大化は、エージェントの能力がモデル本体から周辺資産へ広がっている表れで興味深い。一方、GNMや建築エディタは専門領域での実用性が光るものの、業界全体を動かす段階かはまだ見極めたい。"
codex_importance: 3
---

## 公式アップデート

### sickn33/agentic-awesome-skills

Claude Code、Codex、Cursor、Gemini CLIなどのAIコーディングエージェント向けに、インストールして使えるスキル (`SKILL.md`) をまとめたライブラリ。全言語とPythonの両方のTrendingに入った。旧名はAntigravity Awesome Skills。

- **規模**: READMEでは3,873超のスキルを掲げている (リポジトリ説明文の数字は3,823超)。バッジのスター数は51,000超。
- **AAS Core (V22.8.0)**: ローカルでのカタログ検索、エージェント自身によるスキル選択、スタックの検証、適用前のプランプレビューに対応した。READMEには「Coreはスキルのランク付けや推薦をしない。比較して選ぶのはエージェント」と書かれている。読み取り専用の `compose_stack` ツールは、選んだIDと構造をメモリ上で検証する。`aas stack validate` / `aas stack plan` で `aas-stack.json` の確認と変更のプレビューができる。1つのマニフェストに入れられるスキルは最大128個。適用 (apply) とリカバリーはまだ実験的機能で、明示的にオプトインする必要がある。
- **提供形態**: Codex・ChatGPT向けのホスト型プラグインは、カタログの検索と比較だけを行い、ローカルファイルの読み取りやスキルのインストールはしない。個別のスキルはGitHub CLIの `gh skill install` で、リリースタグに固定して入れられる。用途別のプラグインパック (Web App Builder、Security Engineer、Agent & MCP Builderなど) もある。
- **配布**: `aas_core` のnpm公開は今後も行わないとしており、配布はGitHub Releasesに一本化した。
- **ライセンス**: コードはMIT、文章はCC BY 4.0。取り込んだサードパーティのスキルには、それぞれの元の条件が適用される。

[ソース](https://github.com/sickn33/agentic-awesome-skills)

### Leonxlnx/cinetic

コーディングエージェントにローンチ動画や機能紹介動画を作らせるモーションデザイン用スキル。全言語とTypeScriptの両方のTrendingに入った。v3で「Cinetic Studio」を公開した。

- **機能**: 依頼文 (ブリーフ) を渡すと、エージェントが台本作り、アートワークのアニメーション、音楽に合わせた編集、書き出し結果の確認まで行う。完成した動画と一緒に、後から編集できるソースコードも出力する。
- **v3の中身**: ローンチ動画の演出ガイドと、台本の尺を確認するリハーサル機能を含む。文字組みとモーションのガイド、実行できるサンプル付きの8種類の合成エフェクト、映像に合わせて曲を聴き比べるローカルのリスニングルームもある。テンポのレビュー (`tempo.py`)、2つの場面を並べて再生する比較機能、書き出したファイルのチェックも備える。
- **導入**: `npx skills add Leonxlnx/cinetic --skill cinetic-studio` で入れるか、Codex CLI・Claude Code用のプラグインを使う。プラグインには、Studioのほかに既存の「Cinetic 2 Remotion kit」も含まれる。
- **動作条件**: 付属のローカルツールにはPython 3.10以降と、libx264・ffprobe付きのFFmpegが必要。標準の出力は1920×1080、60fps。
- **ライセンス**: MIT。サウンドカタログにある音源には、それぞれ別のライセンスが適用される。

[ソース](https://github.com/Leonxlnx/cinetic) / [v3.0.0リリース](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)

### pascalorg/editor

建築・エンジニアリング・建設・運用 (AECO) 向けの、OSSの3D建築エディタ「Pascal Editor」。TypeScript部門のTrendingに入った。React Three FiberとWebGPUで作られている。

- **モデリング**: 敷地、建物、階、壁、スラブ、屋根、開口部、部屋、家具を扱える。3Dスキャンを参照レイヤーとして読み込み、その上に編集可能な建物要素を作る (scan-to-BIM)。`@pascal-app/ifc-converter` を使えば、IFCファイルをPascalのシーングラフに変換できる。
- **AIエージェント連携**: MCPサーバーを使うと、エージェントがシーンを読み取り、編集、検証、保存できる。ローカルモード (`pascal mcp connect`) ではアカウントもAPIキーも不要で、データは `~/.pascal/data/pascal.db` に保存され、外部には送られない。ホスト型のエンドポイント (`https://editor.pascal.app/api/mcp`) を使うには、アカウントでの認可が必要になる。Claude Code、Cursor、Codex用のプラグインと、エージェント用スキル (`pascal-3d`、AI建築設計用の `architect`) がある。公式MCP Registryにも登録されている。
- **注意点**: 1つのローカルCLIサービスにつなぐエージェントクライアントは1つまでとされている。
- **実行形態**: `npx @pascal-app/cli editor` でローカル起動するか、Dockerコンテナ (`ghcr.io/pascalorg/pascal-editor`、SQLite保存) でセルフホストする。npmパッケージ (`@pascal-app/core`、`viewer`、`editor`) をReactアプリに組み込むこともできる。
- **Pascal Next**: 次世代エディタの方向性を示すホスト型のデモを公開している。分解表示、断面表示、X線表示 (設備系統を表示)、ウォークスルーを試せる。この機能はまだOSS版には入っていない。
- **ライセンス**: MIT。入力データのREADMEは途中で切れていたため、そのほかの詳細は確認できていない。

[ソース](https://github.com/pascalorg/editor)

### google/GNM

Googleが公開した、パラメトリックな3D人体モデルと認識用ソフトウェア群のOSSエコシステム「GNM (Generative aNthropometric Model)」。全言語とPythonの両方のTrendingで先頭に入った。

- **GNM Head**: 人の頭部と顔の形状を表す統計的な3Dモデル。個人差 (アイデンティティ)、表情、頭の姿勢をそれぞれ独立して細かく制御できる。眼球、歯、舌といった内部の構造も制御できる。NumPy、JAX、PyTorch、TensorFlowで使え、意味のあるパラメータを指定してサンプリングする機能もある。技術レポートは2026-07-28に公開された ([arXiv:2607.23687](https://arxiv.org/abs/2607.23687))。
- **GNM Prediction (2026-12-17公開)**: 認識用ソフトウェア群で最初のリリース。制約のないRGB画像や単眼動画から、表情付きのGNM Headの3Dメッシュを推定してフィッティングする。描画にはMitsubaを使い、標準ではCPU (LLVM) で、NVIDIA CUDAのGPUがあればGPUでも動く。
- **動作条件とライセンス**: Python 3.12以降が必要。Apache 2.0なので商用にも使える。ロードマップには、統計モデルと認識技術を順次追加していく計画が示されている。

[ソース](https://github.com/google/GNM) / [プロジェクトページ](https://google.github.io/GNM/)

## コミュニティの反応

### sickn33/agentic-awesome-skills

該当なし

### Leonxlnx/cinetic

#### ポジティブ

> Cinetic v3をOSSのモーションデザイン用スキルとして紹介。Claude Code・Codexで台本、アニメーション、音楽合わせ、書き出しまで自動化できる点を強調し、GitHubで短期間にスターが急増した背景を解説している (好意的) — @hakan_adiyaman [出典](https://x.com/hakan_adiyaman/status/2134383890433556575)

#### Tips

> MuseにCinetic v3を入れ、1文のプロンプトで製品リリース動画を作ったという報告。台本、アニメーション、場面転換、音楽まですべてコードで処理され、ソースコードも出力されるので後から微調整できるという — @shimis_88 [出典](https://x.com/shimis_88/status/2134521678327906382)

> Claude Codeで自社アプリのPR動画を作った事例。最初は動きがちぐはぐだったが、参考動画やコマ割りを渡し、Three.jsの3Dモデルを組み合わせるようプロンプトを工夫すると、なめらかなモーショングラフィックになった。30分ほどで質の高い動画ができたという — @DISTILL_AI_JP [出典](https://x.com/DISTILL_AI_JP/status/2134763271542739014)

#### ネガティブ

該当なし

### pascalorg/editor

該当なし

### google/GNM

該当なし

## ソース

- [GitHub Trending RSS](https://mshibanami.github.io/GitHubTrendingRSS)
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- [pascalorg/editor](https://github.com/pascalorg/editor)
- [google/GNM](https://github.com/google/GNM)
- [GNM Head技術レポート (arXiv)](https://arxiv.org/abs/2607.23687)
