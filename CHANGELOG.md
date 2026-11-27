# 変更履歴

版は、v1 が `ver1/_extensions/socsci/_extension.yml`、v2 が `ver2/_extensions/socsci2/_extension.yml` の `version`。
v1 と v2 は別の拡張機能（`socsci-beamer` / `socsci2-beamer`）なので、版の番号もそれぞれで進む。
2026-11-27 までの名前は `koyama-beamer` / `koyama2-beamer`（下の記録は、当時の名前のまま）。

## v1 1.2.0・v2 2.2.0（2026-11-27）：名前を socsci-beamer に

テンプレートの名前を `koyama-beamer` から `socsci-beamer`（Beamer for Social Science）に変えた。見た目と命令の働きは変わらない。

| | 前 | 後 |
| --- | --- | --- |
| リポジトリ | `Kenshi-Koyama/koyama-beamer` | `Kenshi-Koyama/socsci-beamer` |
| format（v1 / v2） | `koyama-beamer` / `koyama2-beamer` | `socsci-beamer` / `socsci2-beamer` |
| 拡張機能のフォルダ | `_extensions/koyama/`・`_extensions/koyama2/` | `_extensions/socsci/`・`_extensions/socsci2/` |
| プラグイン・スキル | `koyama-beamer`・`/koyama-beamer:slides` | `socsci-beamer`・`/socsci-beamer:slides` |
| LaTeX の命令 | `\koyamaBibSize`・`\koyamaVenue` など | `\socsciBibSize`・`\socsciVenue` など（`koyama` → `socsci`） |

- **過去のスライドはそのまま動く**（テンプレートは各スライドのフォルダに複製されていて、`_extensions/koyama2/` などが残っている）
- 作りかけのスライドに新しい版を入れるとき：`quarto add <socsci-beamer のパス>/ver2` で `_extensions/socsci2/` が入る。
  YAML の `format:` を `socsci2-beamer`（v1 は `socsci-beamer`）に変え、デッキで `\koyama…` の命令を使っていれば `\socsci…` に直す。
  古い `_extensions/koyama2/`（v1 は `koyama/`）は消してよい
- プラグインで入れた人は入れ直す：`/plugin marketplace remove koyama-beamer` → `/plugin marketplace add Kenshi-Koyama/socsci-beamer`
  → `/plugin install socsci-beamer@socsci-beamer`
- GitHub の古い URL は、新しい URL に転送される

## v2 2.1.0（2026-11-26）

2026-11-12 の発表のデッキで、デッキの YAML に書いて試した2つの変更をテンプレートに入れた。v1 は変わらない（1.1.0 のまま）。

- **ページ番号を「n / 本体の枚数」に（既定）**：右上が `2 / 27` のように出る。
  分母は `\appendix` の前までの枚数（表紙・目次・References を含む）。
  付録は 1 から数え直すのをやめ、本体から続けて数える（`30 / 27`）。分母は本体の枚数のまま。
  **作りかけのデッキも、テンプレートを更新するとこの形に変わる**
- **ページ番号を小さく**：12pt → 9pt（となりの右上のセクション名と同じ大きさ）。
  セクション名を出すスライドでは、ページ番号をセクション名と同じ行（ベースライン）にそろえた。
  目次と References のスライドでは、高さは前のまま
- **付録へのリンク**：本体のスライドの右下に「▷記述統計 ▷…」を置く `\applinks{\applink{ラベル}{表示}…}` と、
  付録のスライドの右下に「◁ 本体に戻る」を置く `\backlink{ラベル}` を追加（recipes の 9.）。
  飛び先は見出しの `{label="…"}`。TikZ の overlay で置くので、本文の配置は動かない。
  - デッキで使ったものから2つ変えた：先頭の「付録」の語を外した。
    `\applink` のあとに付いていた空き（`\quad`）をリンクの間だけにし、`\applinks` の右端を `\backlink` と同じ位置（右から 5mm）にそろえた
  - `\providecommand` で定義したので、デッキで同じ名前の命令を先に定義していても、ビルドは止まらない（デッキのものが使われる）
  - 「本体に戻る」の語は `\koyamaBackLinkName` で変えられる
- 見本（`template.qmd`）の付録へのボタン（`\beamerbutton`）を、`\applinks`・`\backlink` に置き換えた。前の書き方も使える
- README の v2 の本文の画像を撮り直した（右上のページ番号）

## 公開（2026-10-24）

リポジトリを Public にした。テンプレートの拡張機能は変わらない（v1 1.1.0・v2 2.0.0 のまま）。

- GitHub のアカウント・招待・ログインなしで使える。getting-started の 1. を「GitHub の招待を受ける」から「使い方を選ぶ」
  （Claude Code のプラグイン／clone／GitHub から直接）に変え、Private 用の認証の説明を除いた
- clone せずに `quarto use template Kenshi-Koyama/koyama-beamer/ver2` で使える（テンプレート本体は `_extensions/Kenshi-Koyama/koyama2/` に入る）。
  更新は `quarto add Kenshi-Koyama/koyama-beamer/ver2`

## Claude Code のプラグインとスキル（2026-10-23）

テンプレートの拡張機能は変わらない（v1 1.1.0・v2 2.0.0 のまま）。

- このリポジトリを Claude Code のプラグインにした（`.claude-plugin/`）。
  `/plugin marketplace add Kenshi-Koyama/koyama-beamer` → `/plugin install koyama-beamer@koyama-beamer` で、テンプレート一式とスキルが入る（clone 不要）
- スキル `/koyama-beamer:slides`（`skills/slides/SKILL.md`）：研究発表のスライドを作るときに、環境の確認、版の選択、
  研究フォルダへの導入（`slides/` プロジェクトなら `slides/YYMMDD_venue/index.qmd`）、workflow の6段階、SlideRules に沿った作成、
  PDF の確認までを案内する。ルールは書き写さず、各版の docs を読みに行く
- プラグインの `version` は書かない（push したコミットがそのまま更新として届く）
- README・getting-started に、Claude Code で使う手順（Private のリポジトリの認証を含む）を追加

## 研究フォルダとの接続（2026-10-23）

テンプレートの拡張機能は変わらない（v1 1.1.0・v2 2.0.0 のまま）。見本と文書だけ。

- 研究フォルダの `slides/` プロジェクト（`slides/_quarto.yml`、発表は `slides/YYMMDD_venue/index.qmd`）に入れる手順を追加
  （v2 の recipes の 11.、v1 の recipes の 9.）。`index.qmd` への名前の変更、共有の `../references.bib`、`.gitignore` の追加
- R のチャンクで図を描くときの設定を追加（v2 の recipes の 12.、v1 の recipes の 10.、各版の SlideRules の 7.）。
  setup チャンクで `knitr::opts_chunk$set(dev = "cairo_pdf", fig.width = …, fig.height = …, out.width = "100%")`。
  研究フォルダの `_quarto.yml` が図を `svg` で出す設定だと、PDF に貼れずビルドが止まるため
- v2 の見本の YAML に `date-format: "YYYY.M.D"` を書いた（研究フォルダの `_quarto.yml` の `date-format: long` などより優先させるため）。
  R の設定の書き方もコメントで添えた

## リポジトリの構成の変更（2026-10-23）

v1 と v2 を、リポジトリの直下のそれぞれのフォルダ（`ver1/`・`ver2/`）に分けた。テンプレートの中身（v1 1.1.0）は変わらない。

- **v1 を使うときのパスが変わった**：`quarto use template <koyama-beamer のパス>` → `<koyama-beamer のパス>/ver1`。
  作りかけの v1 のスライドに更新を入れるときも `quarto add <koyama-beamer のパス>/ver1`。
  直下のパスのままだと、何も配られない（`slide.qmd` ができない）
- 見本の PDF を `template_ver1.pdf`・`template_ver2.pdf` にした。`template.qmd` は名前を変えない
  （`quarto use template` が `slide.qmd` などに自動で名前を変えるのは `template.qmd` だけのため）。
  見本を作り直すときは `quarto render template.qmd -o template_ver2.pdf`
- 共通の文書（getting-started・workflow）はリポジトリ直下の `docs/` に、版ごとの文書（SlideRules・recipes）は各版の `docs/` に置いた
- README を「どちらを使うか」を選ぶ入口にし、両方の版の表紙と本文の画像（`docs/images/`）と特徴の比較を載せた

## v2 2.0.0（2026-10-23）

v1 とは別に、デザインを変えた v2 を `ver2/` に追加（v1 はそのまま）。`format: koyama2-beamer`、
`quarto use template <koyama-beamer のパス>/ver2` で使う。ルールは [ver2/docs/SlideRules.md](ver2/docs/SlideRules.md)。

- 縦横比を 16:9 に。図の実寸の目安を測り直した（幅 5.4 インチ、高さ 1.6〜1.9 インチまで）
- 帯とナビバーをやめ、白地に。左上にセクション番号の四角（影つき）と黒字のタイトル、
  右上にグレーのセクション名・ページ番号と、セクションの中での位置を示す ○●
- 目次を作り直した（「目次」とティールの縦線、番号の四角、今のセクション以外は淡く）。
  目次は2つ目以降のセクションの冒頭にだけ入れる（最初のセクションの前には入れない）
- 表紙を作り直した。YAML に `event:`（学会名）・`venue:`（会場）・`shorttitle:`（目次の左上）と、
  `author:` の `affiliation:`・`presenter: true` を追加。日付は `2026.9.5` の形。
  最下部に、セクションごとの細い淡いティールの線と、本編のセクション名とスライドの数だけの ○（v1 のナビバーの形）を置き、
  全体の構成と枚数の目安を見せる。欄の幅は名前の長さに合わせて変わる（長い名前でも重ならない）
- 色：`primary` をティール、`accent` をコーラル赤、`highlight` を橙に。`textlight`・`textfaint` を追加。
  `highlight` は3つ目の区分として短い語の文字色に使ってよい
- 箇条書き：1段目はティールの小さい ●、2・3段目はティールの短い横線
- 部品を追加：`\hatch`（語句の下の斜線）、`tagbox`（Research Question / Research Gap などのラベル付きの枠）、
  `\flowdown`（▼）、`\cardbox`（値のカード）、`\leadline`（中央ぞろえの1行）。
  `keytakeaway` は赤い枠・太字・中央ぞろえに、`defbox` は淡いティールの地に
- `::: defbox … :::` で、変数定義ボックスの中を Markdown で書けるようにした（`- **見出し**` は ● なしの見出しに）
- References のスライドは、四角に番号を書かず、右上のセクション名と ○● も出さない（自動）
- 付録：`\appendix` のあとのセクションは四角が `A1, A2 …`、右上は付録のセクションの中での ○●、目次には載らない
- フォントは v1 と同じ（欧文の本文だけ Regular → Medium にして、和文の Medium とそろえた）。
  タイトル・表紙・目次・右上の表示・見出し・囲みの中身は太字

## 1.1.0（2026-10-11）

- 見本（`template.qmd`）を具体的な架空の研究例から、どこに何を置くかを示す概念的な内容に変更
  （タイトル「タイトル」、先行研究は「論点A」など）。文献も例とわかる書誌（実在しない）に。発表者の見解のスライドは削除

- 太字の見出し語を左端から書き、子の箇条書きを1段上げる形に変更（比較の C 案）。見出しの直下の空きを詰める `\koyamaListHead`
- `bluebox`（補足の囲み）を本体に追加。使うかはスライドごとに判断する（ふだんは使わない）。囲みは `defbox`・`bluebox`・`keytakeaway` の3種類

- ルール追加：スライドのタイトルは黒字だけ（意見スライドの見出しを `accent` にする旧ルールは廃止）
- ルール追加：文中の一部分を枠（`\ybox`）で囲わない。`\ybox` は表の中の値だけに使う
- ルール追加：矢印で始まる項目には ● を付けない（`- $\to$ …` / `- → …` で自動的に ● の位置に矢印を置く）

- 拡張機能の名前を `econ` から `koyama` に変更（`format: koyama-beamer`）
- 色を役割の名前に変更（パレットを差し替えても名前と色が食い違わないように）：
  `mainblue`→`primary`、`subblue`→`primarylight`、`midblue`→`primarymid`、`mainred`→`accent`、
  `subred`→`accentlight`、`mainorange`→`highlight`、`textblack`→`textmain`、`textgray`→`textmuted`、`bgwhite`→`background`
- 図のルールを「なるべく大きく見せる」方針と、スライドごとに選ぶ手段の一覧に変更（型は決め打ちしない）。
  2カラムの幅も決め打ちをやめた。縦横比は 4:3 のまま

- 基本方針を「1枚 = 1メッセージ」だけにし、リード文・箇条書き・`⇒` の結論は必要なときだけ使う型に変更（図表だけのスライドも可）
- `Table X:` / `Figure X:` のラベルを blue から黒の太字に変更
- 太字だけの見出し項目（下に子の箇条書きがあるもの）は自動で ● を付けない
- YAML の `palette:` で研究ごとに色を差し替えられるようにした。workflow に「パレットを決める」段階を追加
- 参考文献リストを 7pt・行送り 8.4pt にし、1枚に多く載せる（以前は biblatex と metropolis の既定で `\normalsize` になっていた）。
  続きのページのタイトル番号（i, ii …）を付けない
- recipes の誤りを修正：`deck-preamble.tex` はテンプレートのプリアンブルより前に入る

## 1.0.0（2026-10-10）

各研究に散らばっていたプリアンブルとルールを、このリポジトリに一本化した最初の版。

- Quarto の拡張機能にした（`format: koyama-beamer`）。`quarto use template` / `quarto add` で各デッキに入れる
- YAML の切り替えオプションを追加
  - `section-outline: false`：各セクション冒頭の Outline を入れない（短い発表用）
  - `bib-file:`：文献ファイルの指定（既定 `ref.bib`）
- 部品を追加：`\srcite{key}`（箇条書き項目の出典）、`\tinynote{...}`（`\slidenote` より小さい注）
- 見本（`template.qmd`）を公開できる架空の例に差し替え、廃止した `\alert` を使わない書き方にそろえた
- 文書を `docs/` に整理：SlideRules（デザイン）、workflow（進め方）、recipes（応用）、setup（環境構築）
- 図をスライドの実寸で作るルールを SlideRules の 7. に追加（幅 4.25 インチ・300dpi・軸 8.5pt など）

## 1.0.0 より前の経緯

- 2026-07：Overleaf の Beamer 手書きから Quarto → Beamer に移行。色を teal / yellow から blue / red / orange に変更
  （orange は文字色に使わず、枠・セル背景だけに限定）
- 2026-08：日本語フォントを Yu Gothic から Noto Sans JP（Medium / SemiBold）に変更（通常ウェイトが細く投影で読みにくかったため）。
  blue の文中単独強調を解禁し、文中強調を `\alert` から `\textcolor{mainred|mainblue}{...}`（当時の色名） に統一。
  Outline の現在セクションが blue にならない不具合（`\hypersetup` の `linkcolor` が優先される）を修正
