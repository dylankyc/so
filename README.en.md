<p align="center">
  <a href="./README.md">简体中文</a>　·　<strong>English</strong>
</p>

<p align="center">
  <a href="https://dylankyc.github.io/so/en/"><img src="./docs/assets/koala-search.png" width="346" alt="A koala searches a yellow folder with a magnifying glass."></a>
</p>

<h1 align="center">so</h1>
<p align="center">
  <strong>Find files with just a few letters.</strong><br>
  Search local files from your desktop or terminal, even offline.<br>
  <sub>macOS　·　Windows　·　Linux</sub>
</p>

<p align="center">
  <a href="https://dylankyc.github.io/so/en/#try"><strong>Try a search</strong></a>　·　<a href="https://dylankyc.github.io/so/en/#views">Compare interfaces</a>　·　<a href="https://dylankyc.github.io/so/en/#download">Download so</a>　·　<a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">v0.2.0</a>
</p>

## Start with what you remember

Looking for a video with “coast” somewhere in the name? Pick a folder and type `coast`. If the name escapes you, try `*.mp4` and use the folder paths to tell the videos apart.

| Type | Find |
| --- | --- |
| `coast` | Files and folders with “coast” in the name |
| `*.mp4` | MP4 videos in the selected folder and its subfolders |
| `trip ext:pdf !draft` | PDFs with “trip” in the name, excluding drafts |

[![ Tauri finding MP4 videos in Documents and its subfolders ](./docs/assets/tauri.png)](https://dylankyc.github.io/so/en/#views)

**Tauri, GPUI, and Makepad** are three desktop apps you can install separately. They share a local index with the command line and terminal picker.

## Download

| System | Package |
| --- | --- |
| macOS 13+ | [Apple silicon + Intel · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-macos-universal.zip) |
| Windows | [x64 · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-windows-amd64.zip)　[ARM64 · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-windows-arm64.zip) |
| Linux | [x86-64 · tar.gz](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-linux-amd64.tar.gz)　[ARM64 · tar.gz](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-linux-arm64.tar.gz) |
| Debian / Ubuntu | [amd64 · deb](https://github.com/dylankyc/so/releases/download/v0.2.0/so-search_0.2.0_amd64.deb)　[arm64 · deb](https://github.com/dylankyc/so/releases/download/v0.2.0/so-search_0.2.0_arm64.deb) |

Extract the entire ZIP or tarball and read `START_HERE.txt`. The macOS apps are ad-hoc signed and lack Apple notarization. Windows builds are unsigned. <a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">Release notes and SHA-256 checksums ↗</a>

### Homebrew

Install the CLI and terminal picker on macOS or Linux.

```sh
brew install dylankyc/tap/so dylankyc/tap/so-tui
```

On macOS, run the line for the desktop app you want.

```sh
brew install --cask dylankyc/tap/so-gpui
brew install --cask dylankyc/tap/so-tauri
brew install --cask dylankyc/tap/so-makepad
```

<details>
<summary>Install all desktop apps or migrate from the original so-desktop bundle</summary>

This installs all three apps and the compatibility launcher. Run `so-desktop` to open Tauri.

```sh
brew install --cask dylankyc/tap/so-gpui dylankyc/tap/so-tauri dylankyc/tap/so-makepad dylankyc/tap/so-desktop
```

If Homebrew reports a conflict with an older bundle, follow the <a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">migration instructions</a> to keep your index and preferences.

</details>

## Your first search

1. Open a desktop app and choose **Add folder**. Or run `so` in a terminal, press `Tab` and choose **Add folder to index**.
2. Allow time for the initial scan. Select the folder, choose **All types**, and try `*.mp4` in the search box.
3. Try `so search '*.mp4'` on the command line. In the interactive picker, press `F2` to see the full path or `Enter` to print it.

The index stores names, paths, sizes, and timestamps locally. It skips file contents and is unencrypted. Keep one desktop app or `so watch` running to pick up changes.

<p align="center"><a href="https://dylankyc.github.io/so/en/">Visit the so website ↗</a></p>
