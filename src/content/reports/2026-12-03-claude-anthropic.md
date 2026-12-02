---
title: "Claude Code v2.1.334、自動コンパクトが約400Kに"
summary: "Claude Code v2.1.334 が公開され、1Mモデルの自動コンパクトの既定値が約400Kに変わりました。REVIEW.md のフォルダ単位対応やクラウドのスケジュールタスク拡充も入りました。Xでは自動コンパクトの変更への戸惑いと、元に戻す設定方法の共有が目立ちます。"
importance: 3
channel: "Claude / Anthropic"
channelId: "claude-anthropic"
date: 2026-12-03

features:
  - "Claude Code v2.1.334 リリース"
  - "自動コンパクト既定値の変更"
  - "スケジュールタスクの One-time/Custom(cron)実行"
  - "Git providers 設定"
  - "/code-review のフォルダ単位 REVIEW.md 対応"
  - "Gateway 設定チェック"
  - "modelPricing のキャッシュ料金キー追加"
  - "Windows Arm 版の /desktop 対応"
  - "/model に検索ボックス"
  - "mod の全画面ペイン"
  - "Claude Code for VS Code 新UIの機能追加"
  - "Anthropic Research: Finding logic bugs"
  - "Anthropic Research: Wellbeing and AI use"
codex_review: "機能追加の数より、自動コンパクトの既定値を変えた判断が気になる。長いコンテキストを売りにする流れの中で、実際の作業継続性とコストをどう両立するかは、他社のエージェントにも突きつけられる地味に重要な論点だ。"
codex_importance: 3
---

## 公式アップデート

### Claude Code v2.1.334

2026-12-01 に公開されました。前回レポートで扱った v2.1.333 の次のリリースで、新機能と多数の修正が入っています。主な項目は以下のとおりです。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### 自動コンパクト既定値の変更

現行の多くの1Mモデルで、自動コンパクトのモデル別の既定値がおよそ400Kに変わりました。`-p` と SDK の実行も対象です。段階的に展開中で、サードパーティのプロバイダー利用時とテレメトリーをオフにしている場合はすでに有効です。詳細は `/autocompact` で確認できます。また `/config` に「Auto-compact window」の行が追加され、`/autocompact` が設定するサイズを確認・変更できるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### /code-review のフォルダ単位 REVIEW.md 対応

ローカルのレビューが、コミットされた変更より上位のフォルダにある REVIEW.md にも従うようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### Gateway 設定チェック

`claude gateway --config <file> --check config` で、起動せずに設定ファイルを検証できるようになりました。起動時には、Postgres に接続する前に管理ポリシーの誤りを報告します。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### modelPricing のキャッシュ料金キー追加

`modelPricing` に `cacheWrite5m` と `cacheWrite1h`、Haiku 5.5 向けに `longPrompt` が追加されました。gateway の `pricing.overrides` にも `cache_write_5m`、`cache_write_1h`、`long_prompt` が追加されています。従来のキーも引き続き使えます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### Windows Arm 版の /desktop 対応

Arm 搭載の Windows で `/desktop` と `claude --desktop` が使えるようになりました。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### /model に検索ボックス

モデルが25件を超えると `/model` に検索ボックスが表示され、モデル名とモデルIDで絞り込めます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### mod の全画面ペイン

`placement: "full"` と `Client` の `autoFocus` が追加されました。全画面モードでは、Esc を押すまで mod のペインが端末全体に表示され、その `Client` が最初からキー入力を受け取ります。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### Claude Code for VS Code 新UIの機能追加

VS Code 拡張の新しい見た目(new look)に、主に次の機能が追加されました。

- Claude の返信内の Mermaid 図の表示(ソース表示、エディタタブで開くボタン付き)
- チャットヘッダーへの変更行数の表示と、セッションで編集されたファイルを1つの diff タブで開く「Review Session Changes」コマンド
- キュー中のメッセージに対する Remove / Edit / Send now
- サーバーエラー、過負荷、接続断で失敗した返信の下に Try again ボタン
- 返信中の選択テキストに対する Quote と Side question

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### スケジュールタスクの One-time/Custom(cron)実行

Claude Code on the web の新規スケジュールタスクの頻度メニューに One-time と Custom が追加されました。クラウドの Claude Code タスクを1回だけ実行することも、cron スケジュールで実行することもできます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### Git providers 設定

Claude Code on the web に Git providers 設定が追加されました(既定はオフ)。Team と Enterprise の Owner は、組織に連携できる GitHub の組織と個人アカウントを制限できます。

[ソース](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

### Anthropic Research: Finding logic bugs

12/2 に公開された Frontier Red Team の研究です。エージェント型のコードレビューはファジングより論理バグの発見に有効だと報告しています。Caliptra、macOS、rustc、eBPF で 0-day を発見したとしています。

(ソースURLは今回の入力データに含まれていません)

### Anthropic Research: Wellbeing and AI use

12/2 に公開された、Claude ユーザー2,000人の調査です。利用量よりも「意図的に使っているか」のほうが、ウェルビーイングと強く相関すると報告しています。

(ソースURLは今回の入力データに含まれていません)

## コミュニティの反応

### Claude Code v2.1.334 リリース

#### ポジティブ

> monorepo でモジュールごとに REVIEW.md のルールを適用できて便利だという声。 — @dievokke [出典](https://x.com/dievokke/status/2128203017539231989)

#### ネガティブ

> 自動コンパクトが早くなった。返信の38%が400K超えの状態から始まるため、読み込み量が大幅に増えると指摘。 — @0xarcos [出典](https://x.com/0xarcos/status/2128212502840582530)

> 1Mコンテキストでも圧縮のタイミングが早まり、どのファイルが記憶に残りにくくなるのか心配だという声。 — @iuranus88 [出典](https://x.com/iuranus88/status/2128227202101887027)

#### Tips

> 自動コンパクトが400K前後で動くようになった場合の設定方法(`/autocompact 1m` や `/config` など)を詳しく解説。 — @Awanioz [出典](https://x.com/Awanioz/status/2128224746609500473)

- Qiita: [Claude Code v2.1.334 解説：1M自動コンパクト約400K化とPostToolUseフック変更](https://qiita.com/picnic/items/bf0f69171f1d5d5aff7d)。運用に影響する4点の変更(自動コンパクトの閾値、管理 PostToolUse フックの挙動変更など)を表にまとめ、それぞれの対応を整理しています。中立的な解説記事です。
- Qiita: [Claude Code の /heapdump が書き出す .heapsnapshot には、貼った API キーも環境変数のキーも MCP のヘッダーも平文で入る](https://qiita.com/supportapp3/items/e13d1dff5a2dabd09ef8)。v2.1.334 で確認した検証記事です。`/heapdump` の出力に API キーなどが平文で入り、`/exit` 後も残って `claude purge` でも消えなかったと報告しています。注意を促すトーンです。

### 自動コンパクト既定値の変更

全体としては、変更への戸惑いと、元に戻す手順の共有が中心です。

#### ポジティブ

該当なし

#### ネガティブ

該当なし(v2.1.334 の項に記載した @0xarcos、@iuranus88 の懸念を参照)

#### Tips

> 1Mモデルの自動コンパクトが400K前後に変わった理由と、`/autocompact 1m` や環境設定で元に戻す方法を説明。 — @Awanioz [出典](https://x.com/Awanioz/status/2128224746609500473)

> 自分の79セッションの実データで、既定値の変更後に読み込みトークンがどう変わったかを分析し、400K設定の影響を指摘。 — @0xarcos [出典](https://x.com/0xarcos/status/2128212502840582530)

> 逆に `/autocompact 200k` を指定してトークンを節約できると紹介。 — @Voxyz_ai [出典](https://x.com/Voxyz_ai/status/2128232759021674605)

> 2.1.334 での変更を指摘し、`/config` や `/autocompact` で調整できると案内。 — @cw_ships [出典](https://x.com/cw_ships/status/2128212965417705553)

### スケジュールタスクの One-time/Custom(cron)実行

#### ポジティブ / ネガティブ

該当なし

#### Tips

> `/schedule` でクラウドの定期タスク(例: 毎日9時にAIニュースを要約)を設定でき、ノートPCを閉じても実行されると紹介。 — @Voxyz_ai [出典](https://x.com/Voxyz_ai/status/2128232759021674605)

### Git providers 設定

該当なし

### /code-review のフォルダ単位 REVIEW.md 対応

評価は好意的で、実際に使い始めた報告が中心です。

#### ポジティブ

> 指摘が113件出た自分のアプリのレビューで、REVIEW.md に一度ルールを書くだけで毎回反映されるようになったのが便利。 — @noobiethe13 [出典](https://x.com/noobiethe13/status/2127832604573376755)

> 毎回繰り返す指摘を REVIEW.md にまとめ、ローカルレビューに反映させ始めている。 — @vsaietta [出典](https://x.com/vsaietta/status/2127545030273388570)

#### ネガティブ

該当なし

#### Tips

> REVIEW.md をデフォルトブランチのルートに置くと、feature ブランチでの編集は無視され、マージ後に適用される点が重要。 — @eyoussef [出典](https://x.com/eyoussef/status/2127616701176897953)

> 上位フォルダの REVIEW.md も参照されるので、payments/ フォルダ専用のルールも設定できる。わざと違反させてテストするのがおすすめ。 — @nobrainer_tech [出典](https://x.com/nobrainer_tech/status/2127890873027285426)

> REVIEW.md 対応(v2.1.333で追加)により、PR の前にローカルでレビュー専用のルールを実行できる。 — @emil_zaman [出典](https://x.com/emil_zaman/status/2127686653603205405)

- Zenn: [Claude Code の指示はどこに書くか — 「いつ読み込まれるか」で選ぶ設定と、反復・レビューの進め方](https://zenn.dev/cvl/articles/claude-code-instruction-placement)。CLAUDE.md、rules、スキル、REVIEW.md などの置き場所を「いつ読み込まれるか」の軸で整理し、自動レビューの設計にも触れています。

### Gateway 設定チェック

該当なし

### modelPricing のキャッシュ料金キー追加 / Windows Arm 版の /desktop 対応 / /model に検索ボックス / mod の全画面ペイン / Claude Code for VS Code 新UIの機能追加

該当なし

### Anthropic Research(Finding logic bugs / Wellbeing and AI use)

該当なし

## ソース

- [Claude Code v2.1.334 Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
- [Qiita: Claude Code v2.1.334 解説](https://qiita.com/picnic/items/bf0f69171f1d5d5aff7d)
- [Qiita: /heapdump の .heapsnapshot に API キーが平文で入る](https://qiita.com/supportapp3/items/e13d1dff5a2dabd09ef8)
- [Zenn: Claude Code の指示はどこに書くか](https://zenn.dev/cvl/articles/claude-code-instruction-placement)
