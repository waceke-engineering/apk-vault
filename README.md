<h1 align="center">apk-vault</h1>

<p align="center">A dual pane, Material Design Android file manager focused on APKs, with the goal of being an open source alternative to MT Manager.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/waceke-engineering/apk-vault?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/waceke-engineering/apk-vault" alt="Last commit">
  <img src="https://img.shields.io/github/issues/waceke-engineering/apk-vault" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/waceke-engineering/apk-vault" alt="Top language">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

apk-vault is an Android file manager built around APK files. It is a mirror of the MP Manager project, which is written in Java and described by its upstream author as a free alternative to MT Manager. This repository keeps the same application goals and code base and is maintained under the `waceke-engineering` owner.

The app can browse and manage local, root, and network storage in two panes. Its APK tools cover signing, decompiling, DEX handling, resource editing, patching, and dumping.

## What it does

- Lets you work with files in two side-by-side panes.
- Opens and manages APK files, including installing and signing them.
- Decompiles and inspects APK contents, including DEX and resource files.
- Browses and manages storage beyond the default local file system, as described in the Features table below.

The feature list below reflects what the upstream project documents. Parts of the app that depend on the upstream website or separate plugin packages are not described here.

## Features

| Area | Highlights |
|---|---|
| File manager | Dual pane navigation, search (including inside archives), archives browsed as folders (ZIP, RAR, zst, backups), recycle bin, checksums, root, Shizuku, and Dhizuku access |
| Network | FTP and SFTP servers and clients, FTPS, WebDAV and SMB clients, server discovery, encrypted saved profiles |
| Media | Audio and video player with background mini player, image editor, EXIF editing, PDF viewer, SVG rendering, Lottie preview |
| APK tools | Install and sign APKs, decompile and build, privacy audit and sanitization, protection detection, JADX decompilation, multi-DEX browsing, DEX and ARSC editors, manifest quick edit, AAPT2 optimization, LSPatch integrated mode, IL2CPP dumper, Jiagu unpacker, native library patcher |
| Editors | Text editor with syntax highlighting and AXML decoding, custom syntax import and export, JSON translation mode, code formatter, hex editor, text compare, archive, resource, and DEX editing |
| Tools | Command shell, Smart App Ops, SetEdit, SQLite viewer and editor, partition dumper, boot image tools, ARM64 disassembler, file crypto and decryption, Logcat reader, OCR, tasks panel, theme editor, plugins and tool packs |
| AI and MCP | Built-in MCP server that lets AI tools use the app's file, ZIP, and APK engines under a strict access policy |
| Translations | English plus 16 languages; language packs are downloaded on demand, and the APK ships English resources only |

## Quick start / Installation

### Option 1: Install a prebuilt APK

Download the latest APK from the Releases page of the upstream project, `AbdurazaaqMohammed/MP-Manager`. The minimum supported Android version is 6.0 (API 23).

### Option 2: Build from source

1. Clone this repository:

```bash
git clone https://github.com/waceke-engineering/apk-vault.git
cd apk-vault
```

2. Open the project in Android Studio, or use the Gradle build that the CI workflows in `.github/workflows/` run.

3. Install the resulting APK on an Android device or emulator running Android 6.0 or newer.

The upstream README does not document build commands, so the steps above are a starting point. Check `.github/workflows/android-debug.yml` and `.github/workflows/android.yml` for the exact build tasks used in CI.

## Usage

After installing, open the app and use the two panes to move between locations.

Typical APK workflow:

1. Navigate to an `.apk` file in either pane.
2. Open the file to use the APK tools, such as installing, signing, or decompiling it.
3. Use the editors to inspect or change DEX, resource, or manifest content.

Root, Shizuku, and Dhizuku access depend on your device setup. The app does not grant them for you.

## Configuration

The upstream README does not describe a configuration file or settings format, so none is documented here. Network profiles are stored encrypted by the app, as noted in the Features table.

## Project structure

The tracked-file listing for this repository includes these top-level paths:

```text
apk-vault/
├── .github/workflows/      CI workflows (android.yml, android-debug.yml, ci.yml)
├── apkkit/                 Gradle module with vendored APK and DEX libraries
│   ├── build.gradle
│   └── src/main/java/com/android/
│       ├── apksig/         APK signing and verification
│       ├── tools/smali/    baksmali and smali disassembly tooling
│       └── base64 utilities
├── AGENTS.md               Notes for AI coding agents
├── DATABASE_EDITOR.md      Notes on the database editor
├── LICENSE                 GNU GPL v3 license text
├── README.md               This file
└── .gitattributes, .gitignore
```

The listing above is partial. The app's own source tree and resources are not shown in full here.

## Development

- **Language:** Java, with Gradle as the build system (`apkkit/build.gradle` is one of the Gradle modules).
- **CI:** GitHub Actions workflows in `.github/workflows/` run the Android builds.
- **Agent notes:** `AGENTS.md` at the repository root contains guidance for AI coding tools.
- **Database editor:** `DATABASE_EDITOR.md` documents the database editor.

To explore the bundled APK libraries, start in `apkkit/src/main/java/com/android/apksig/` for signing and verification code, or in `apkkit/src/main/java/com/android/tools/smali/` for disassembly code.

## Contributing

Pull requests are welcome. To contribute:

```bash
git clone https://github.com/waceke-engineering/apk-vault.git
cd apk-vault
git checkout -b my-change
# make your edits
git add -A
git commit -m "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub against the `main` branch. Keep changes focused, and describe what you changed and how you tested it.

Issues are tracked on the repository's Issues page. Check existing issues before opening a new one.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE). See the `LICENSE` file for the full text.

## Provenance and credits

This repository mirrors [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager) by **AbdurazaaqMohammed** (AbdurazaaqMohammed/MP-Manager). The upstream project's README, features, and source code are the basis for this project. Credit for the original design and implementation goes to its author and contributors.

The commit history in this repository has been re-authored under the `waceke-engineering` owner. Upstream history is not preserved as the authorship record here, so refer to the upstream project for the original development history.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/waceke-engineering/apk-vault"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="waceke-engineering/apk-vault star, fork and clone history" src="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/waceke-engineering/apk-vault"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="waceke-engineering/apk-vault sponsor" src="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/waceke-engineering/apk-vault/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
