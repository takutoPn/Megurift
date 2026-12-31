# Megurift

**English** | [日本語](README.ja.md)

Megurift converts images, audio, video, PDFs, documents and fonts right on your computer. Your files are never uploaded.

While dragging a file, tap a key (Alt on Windows, Command on Mac) and a conversion wheel appears around the cursor. Release on the format you want, and the file is converted.

![Megurift (Wheel items)](images/en/wheel-items.webp)

## Screens

| Convert | Crop image |
|---|---|
| ![The Convert screen](images/en/convert.webp) | ![The Crop image screen](images/en/crop.webp) |
| Add files and pick the format you want. You can convert many files at once. | Crop with an aspect ratio (1:1, 16:9, 21:9 and more) and an output size (width × height or long side). |

| Wheel while dragging | Settings |
|---|---|
| ![The conversion wheel opened while dragging](images/wheel.webp) | ![The Settings screen](images/en/settings.webp) |
| While dragging a file in File Explorer, tap Alt and the wheel appears right there. Release on a format to convert. | Set the wheel key, open at startup, automatic updates, the display language and more. |

| Font wheel | Font subsetting |
|---|---|
| ![The wheel when dragging a font](images/wheel-subset.webp) | ![The font subsetting screen](images/en/subset.webp) |
| Convert between TTF / OTF and WOFF / WOFF2. Choose SUBSET to open the subsetting screen. | Make web fonts smaller by keeping only the characters you use. Start from a range such as Latin, Jōyō kanji or JIS Level 1 / 2, and add characters collected from your site's HTML or text. Check the estimated size and any characters that won't be kept before exporting. You can also copy the CSS `@font-face`. |

### Wheel items for each file type

In Wheel items, you choose which formats appear in the wheel, and in what order, for each file type. They run clockwise from 12 o'clock, and only the ones that fit the dragged file appear.

| Image | Audio | Video |
|---|---|---|
| ![Wheel items for images](images/en/items-image.webp) | ![Wheel items for audio](images/en/items-audio.webp) | ![Wheel items for video](images/en/items-video.webp) |

| PDF | Docs & text | Font |
|---|---|---|
| ![Wheel items for PDF](images/en/items-pdf.webp) | ![Wheel items for docs and text](images/en/items-docs.webp) | ![Wheel items for fonts](images/en/items-font.webp) |

## Display language

Choose it under Language in Settings. Megurift supports Japanese, English, Chinese (Simplified and Traditional), Korean, 18 European languages and 5 Indian languages. "Auto" follows your OS language.

## Download

From [Releases](https://github.com/takutoPn/Megurift/releases/latest), download the file for your computer.

| Your computer | File |
|---|---|
| Windows 10 / 11 (x64) | `Megurift-<version>-Setup.exe` |
| Windows 11 (ARM64) | `Megurift-<version>-arm64-Setup.exe` |
| macOS 15 or later (Apple silicon) | `Megurift-<version>-mac-arm64.dmg` |

`update.json`, `update.json.sig` and the `.zip` file are used for automatic updates. You don't need to download them.

## System requirements

| OS | Minimum version | CPU |
|---|---|---|
| Windows | Windows 10 | x64 |
| Windows | Windows 11 | ARM64 / x64 |
| macOS | macOS 15 Sequoia | Apple silicon only |

32-bit Windows, Windows 10 on ARM64, Intel Macs and macOS 14 or earlier are not supported.

| Item | Minimum | Recommended |
|---|---|---|
| CPU | 1 GHz or faster (any CPU the OS runs on) | 2 cores or more |
| Memory (installed) | 500 MB | 2 GB or more (4 GB for 4K video) |
| Free storage | 500 MB | 2 GB or more, plus room for the files you export |
| GPU | Not required | No requirement |
| Display | 1280 × 720 or larger | 1920 × 1080 or larger |

These figures are a guide. What you need depends on the files you convert and the other software running at the same time.

## First launch

Megurift isn't signed with a paid Apple or Microsoft developer certificate, so a confirmation appears the first time only.

- **Windows**: If you see "Windows protected your PC", click "More info", then "Run anyway".
- **Mac**: Open the .dmg, move Megurift to Applications and launch it. If macOS says it can't be opened, go to System Settings → Privacy & Security and click "Open Anyway".

## Automatic updates

When it starts, Megurift checks for a new version and lets you know if there is one. Turn on Automatic updates in Settings to update without asking. Update files are applied only after their signature confirms they haven't been tampered with.

## Reporting problems

Please let us know in [Issues](https://github.com/takutoPn/Megurift/issues). Reports of wording that looks wrong or text that gets cut off in any language are welcome too.

## Bundled software and licenses

Megurift bundles the following software and runs it as separate programs. The full license texts are inside the app (the `resources` folder on Windows, `Megurift.app/Contents/Resources/licenses` on Mac).

| Software | Used for | License | Source |
|---|---|---|---|
| FFmpeg (Windows: 9.0.2 essentials build, Mac: 9.1) | Audio and video | GPL (includes x264, x265 and others) | https://ffmpeg.org/download.html (Windows x64: https://www.gyan.dev/ffmpeg/builds/, Windows ARM64: https://github.com/tordona/ffmpeg-win-arm64/releases/tag/9.0.2) |
| ImageMagick 7.1.2 | Images | ImageMagick License | https://imagemagick.org/ |
| libheif (Mac) | HEIC and AVIF | LGPL | https://github.com/strukturag/libheif |
| JPEG XL (cjxl and djxl, Mac) | JPEG XL | BSD 3-Clause | https://github.com/libjxl/libjxl |
| Noto Sans JP | On-screen text | SIL Open Font License 1.1 | https://fonts.google.com/noto/specimen/Noto+Sans+JP |

Megurift is not affiliated with the developers of FFmpeg or ImageMagick.
