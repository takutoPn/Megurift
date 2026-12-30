# Megurift

画像・音声・動画・PDF・文書を、パソコンの中だけで変換するツールです。ファイルを外部にアップロードしません。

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
| エクスプローラーでファイルをドラッグしながら Alt を短く押すと、その場にホイールが出ます。形式の上で離すと変換します。 | ホイールを開くキー、起動時の自動起動、自動アップデートなどを設定できます。ホイールに出す形式と順番は「ホイールの中身」で、ファイルの種類ごとに変えられます。 |

## ダウンロード

[Releases](https://github.com/takutoPn/Megurift/releases/latest) から、お使いのパソコンに合うファイルをダウンロードしてください。

| パソコン | ファイル |
|---|---|
| Windows 10 / 11（64 ビット） | `Megurift-<版>-Setup.exe` |
| Mac（Apple Silicon） | `Megurift-<版>-mac-arm64.dmg` |

`update.json`・`update.json.sig`・`.zip` は自動更新用のファイルです。ダウンロードする必要はありません。

## はじめて起動するとき

Megurift は Apple・Microsoft の有料の開発者署名をしていないため、初回だけ確認の画面が出ます。

- **Windows**: 「Windows によって PC が保護されました」と出たら、「詳細情報」→「実行」を押してください。
- **Mac**: .dmg を開いて Megurift を「アプリケーション」に入れ、起動してください。開けないと表示されたら、「システム設定」→「プライバシーとセキュリティ」の下にある「このまま開く」を押してください。

## 自動更新

起動時に新しい版があるかを確認し、あれば知らせます。「設定」の「自動アップデート」をオンにすると、確認なしで更新します。更新ファイルは、改ざんされていないことを署名で確かめてから適用します。

## 不具合の報告

[Issues](https://github.com/takutoPn/Megurift/issues) からお知らせください。

## 同梱しているソフトウェアとライセンス

Megurift は次のソフトウェアを同梱し、別のプログラムとして呼び出しています。それぞれのライセンスの全文は、アプリの中（Windows は `resources` フォルダー、Mac は `Megurift.app/Contents/Resources/licenses`）にあります。

| ソフトウェア | 用途 | ライセンス | ソース |
|---|---|---|---|
| FFmpeg（Windows: 9.0.2 essentials build、Mac: 9.1） | 音声・動画 | GPL（x264・x265 などを含む） | https://ffmpeg.org/download.html（Windows のビルド: https://www.gyan.dev/ffmpeg/builds/） |
| ImageMagick 7.1.2 | 画像 | ImageMagick License | https://imagemagick.org/ |
| libheif（Mac） | HEIC・AVIF | LGPL | https://github.com/strukturag/libheif |
| JPEG XL（cjxl・djxl、Mac） | JPEG XL | BSD 3-Clause | https://github.com/libjxl/libjxl |
| Noto Sans JP | 画面の文字 | SIL Open Font License 1.1 | https://fonts.google.com/noto/specimen/Noto+Sans+JP |

Megurift は FFmpeg・ImageMagick の開発者とは関係ありません。
