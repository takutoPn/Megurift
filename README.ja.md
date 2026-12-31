# Megurift

[English](README.md) | **日本語**

画像・音声・動画・PDF・文書・フォントを、パソコンの中だけで変換するツールです。ファイルを外部にアップロードしません。

ファイルをドラッグしながらキー（Windows は Alt、Mac は Command）を短く押すと、カーソルの周りに変換のホイールが出ます。変換したい形式の上で離すだけで変換できます。

![Megurift の画面（ホイールの中身）](images/wheel-items.webp)

## 画面

| 変換 | 画像をクロップ |
|---|---|
| ![変換の画面](images/convert.webp) | ![画像をクロップの画面](images/crop.webp) |
| ファイルを入れて、変換したい形式を選ぶだけです。複数のファイルをまとめて変換できます。 | 縦横比（1:1・16:9・21:9 など）や、出力の大きさ（幅 × 高さ・長辺）を決めて切り抜けます。 |

| ドラッグ中のホイール | 設定 |
|---|---|
| ![ドラッグ中に開く変換のホイール](images/wheel.webp) | ![設定の画面](images/settings.webp) |
| エクスプローラーでファイルをドラッグしながら Alt を短く押すと、その場にホイールが出ます。形式の上で離すと変換します。 | ホイールを開くキー、起動時の自動起動、自動アップデート、表示の言語などを設定できます。 |

| フォントのホイール | フォントのサブセット化 |
|---|---|
| ![フォントをドラッグしたときのホイール](images/wheel-subset.webp) | ![フォントのサブセット化の画面](images/subset.webp) |
| TTF・OTF と WOFF・WOFF2 を相互に変換できます。「SUBSET」を選ぶと、サブセット化の画面が開きます。 | 使う文字だけを残して、Web フォントを小さくします。常用漢字・JIS 第1／第2水準などの範囲に、サイトの HTML やテキストから集めた文字を足せます。範囲ごとの大きさの見込みと、残らない文字をプレビューで確かめてから書き出せます。CSS の `@font-face` もコピーできます。 |

### ファイルの種類ごとのホイール

「ホイールの中身」で、ホイールに出す形式と順番をファイルの種類ごとに変えられます。12 時の位置から時計回りに並び、ドラッグしたファイルに合うものだけが出ます。

| 画像 | 音声 | 動画 |
|---|---|---|
| ![画像のホイールの中身](images/items-image.webp) | ![音声のホイールの中身](images/items-audio.webp) | ![動画のホイールの中身](images/items-video.webp) |

| PDF | 文書・テキスト | フォント |
|---|---|---|
| ![PDF のホイールの中身](images/items-pdf.webp) | ![文書・テキストのホイールの中身](images/items-docs.webp) | ![フォントのホイールの中身](images/items-font.webp) |

## 表示の言語

「設定」の「言語」で選べます。日本語・英語・中国語（簡体字・繁体字）・韓国語、ヨーロッパの 18 言語、インドの 5 言語に対応しています。「自動」にすると OS の言語に合わせます。

## ダウンロード

[Releases](https://github.com/takutoPn/Megurift/releases/latest) から、お使いのパソコンに合うファイルをダウンロードしてください。

| パソコン | ファイル |
|---|---|
| Windows 10 / 11（x64） | `Megurift-<版>-Setup.exe` |
| Windows 11（ARM64） | `Megurift-<版>-arm64-Setup.exe` |
| macOS 15 以降（Apple シリコン） | `Megurift-<版>-mac-arm64.dmg` |

`update.json`・`update.json.sig`・`.zip` は自動更新用のファイルです。ダウンロードする必要はありません。

## 動作環境

| OS | 最低対応バージョン | CPU |
|---|---|---|
| Windows | Windows 10 | x64 |
| Windows | Windows 11 | ARM64 / x64 |
| macOS | macOS 15 Sequoia | Apple シリコンのみ |

32 ビット Windows、Windows 10 の ARM64、Intel Mac、macOS 14 以前は対象外です。

| 項目 | 最低動作要件 | 推奨環境 |
|---|---|---|
| CPU | 1GHz 以上（OS が動くもの） | 2 コア以上 |
| メモリ（搭載量） | 500MB | 2GB 以上（4K 動画は 4GB） |
| ストレージ空き容量 | 500MB | 2GB 以上 ＋ 書き出すファイルの分 |
| GPU | 不要 | 指定なし |
| 画面 | 1280×720 以上 | 1920×1080 以上 |

数値は目安です。変換するファイルや同時に動作するソフトウェアによって必要な容量は変わります。

## はじめて起動するとき

Megurift は Apple・Microsoft の有料の開発者署名をしていないため、初回だけ確認の画面が出ます。

- **Windows**: 「Windows によって PC が保護されました」と出たら、「詳細情報」→「実行」を押してください。
- **Mac**: .dmg を開いて Megurift を「アプリケーション」に入れ、起動してください。開けないと表示されたら、「システム設定」→「プライバシーとセキュリティ」の下にある「このまま開く」を押してください。

## 自動更新

起動時に新しい版があるかを確認し、あれば知らせます。「設定」の「自動アップデート」をオンにすると、確認なしで更新します。更新ファイルは、改ざんされていないことを署名で確かめてから適用します。

## 不具合の報告

[Issues](https://github.com/takutoPn/Megurift/issues) からお知らせください。日本語以外の表示で、言葉がおかしいところや文字が切れているところも教えてください。

## 同梱しているソフトウェアとライセンス

Megurift は次のソフトウェアを同梱し、別のプログラムとして呼び出しています。それぞれのライセンスの全文は、アプリの中（Windows は `resources` フォルダー、Mac は `Megurift.app/Contents/Resources/licenses`）にあります。

| ソフトウェア | 用途 | ライセンス | ソース |
|---|---|---|---|
| FFmpeg（Windows: 9.0.2 essentials build、Mac: 9.1） | 音声・動画 | GPL（x264・x265 などを含む） | https://ffmpeg.org/download.html（Windows x64: https://www.gyan.dev/ffmpeg/builds/、Windows ARM64: https://github.com/tordona/ffmpeg-win-arm64/releases/tag/9.0.2） |
| ImageMagick 7.1.2 | 画像 | ImageMagick License | https://imagemagick.org/ |
| libheif（Mac） | HEIC・AVIF | LGPL | https://github.com/strukturag/libheif |
| JPEG XL（cjxl・djxl、Mac） | JPEG XL | BSD 3-Clause | https://github.com/libjxl/libjxl |
| Noto Sans JP | 画面の文字 | SIL Open Font License 1.1 | https://fonts.google.com/noto/specimen/Noto+Sans+JP |

Megurift は FFmpeg・ImageMagick の開発者とは関係ありません。
