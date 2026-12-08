# NonnaSansJPEO

落ち着いたオールド系丸ゴシックをベースに、**エスペラントの字上符付き文字（12文字）への完全対応**と**上下余白（行間）の調整**を行った日本語＋エスペラントWeb/デスクトップ用フォントです。

![NonnaSansJPEO Preview](./preview.png)

## 特徴

1. **エスペラント12文字をすべて収録**
   * `Ĉ, ĉ, Ĝ, ĝ, Ĥ, ĥ, Ĵ, ĵ, Ŝ, ŝ, Ŭ, ŭ` を収録しています。
   * もとから収録されていた `Ŭ, ŭ` に加え、不足していた10文字を元の丸ゴシックと同じ字形・アクセント記号から合成しているため、他の英字と太さや丸み・文字幅が自然に揃います。
3. **紛らわしい英数字を判別しやすく装飾（v1.2〜）**
   * `0` と `O` の区別のため、半角 `0` および全角 `０` に斜線（スラッシュゼロ）を入れました。
   * `1` と `I` と `l` の区別のため、半角 `I` に上下の丸み付きセリフを付け、半角 `l` の右下のカーブ（ハネ）を大きく伸ばしています（`1` は元のまま。全角 `１`・`Ｉ`・`ｌ` はもとから同じテイストで区別がつく形になっています）。
4. **上下の余白をスッキリ調整**
   * 元フォントの広い行間設定（`1.50 em`）を、WebやUI・ボタン内で扱いやすい `1.23 em`（`ascent: 980`, `descent: -250`, `lineGap: 0`, `USE_TYPO_METRICS` 有効）に調整しています。
5. **Webフォント（`.woff2`）・デスクトップ用（`.ttf` / `.otf`）を同梱**
   * ホームページ用の軽量な `NonnaSansJPEO.woff2`、Windows / Microsoft Word 等と相性の良い `NonnaSansJPEO.ttf`（埋め込み制限なし `fsType=0`）、汎用向けの `NonnaSansJPEO.otf` を同梱しています。

---

## 同梱ファイル

| ファイル名 | 用途 |
| --- | --- |
| `NonnaSansJPEO.woff2` | Webフォント用（推奨・約2.5MB） |
| `NonnaSansJPEO.ttf` | Windows・Word・文書埋め込み／PDF書き出し推奨（約4.1MB） |
| `NonnaSansJPEO.otf` | OpenType (CFF) 版・DTP／汎用（約3.6MB） |
| `NonnaSansJPEO.css` | `@font-face` 読み込み用CSS |
| `OFL.txt` | SIL Open Font License 1.1 ライセンス全文 |
| `FONTLOG.txt` | 改変履歴・クレジット情報 |
| `preview.html` / `preview.png` | 表示確認用プレビュー |

---

## ホームページでの使い方

### 1. セルフホストする場合
`NonnaSansJPEO.woff2`（必要なら `NonnaSansJPEO.otf` も）と `NonnaSansJPEO.css`、`OFL.txt` をサーバーに配置して読み込みます。

```css
@font-face {
  font-family: "NonnaSansJPEO";
  src: url("./NonnaSansJPEO.woff2") format("woff2"),
       url("./NonnaSansJPEO.otf") format("opentype");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "NonnaSansJPEO", sans-serif;
}
```

### 2. GitHub + jsDelivr CDN で読み込む場合
jsDelivr経由でCSSを直接読み込むことができます。

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Negxkuniklo/NonnaSansJPEO@v1.2.0/NonnaSansJPEO.css">
```

ダウンロードは [Releases ページ](https://github.com/Negxkuniklo/NonnaSansJPEO/releases) からも行えます。

---

## Word 等デスクトップアプリで使う場合

* Windows や Microsoft Word で使用する場合は、**`NonnaSansJPEO.ttf` のインストールを推奨**します（Wordへのフォント埋め込み保存やPDF書き出し時の文字データ保持にも対応しています）。
* フォント内部の `OS/2` テーブルで「基本ラテン文字」「ラテン-1補助」「ラテン文字拡張A（`U+0100–U+017F`）」のフラグを有効にしています。
* もしWordのテーマ設定の影響で英字だけ初期フォント（Calibri / Aptos 等）に戻る場合は、Wordのフォント設定（`Ctrl + D`）で日本語用・英数字用の両方に `NonnaSansJPEO` を指定してください。

---

## ライセンス・謝辞

本フォントは **[SIL Open Font License 1.1 (OFL-1.1)](./OFL.txt)** のもとで公開・利用できます（商用利用・Webサイトでの利用・再配布・改変可／フォント単体での販売不可）。

* **Original Kana & Derivative Base**: [ほのか新丸ゴシック (ver.2.110)](https://font.gloomy.jp/honoka-maru-gothic-dl.html) by HONOKA Project
* **Source Han Sans**: Copyright 2014-2020 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.
