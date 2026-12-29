<p align="center">
  <strong>简体中文</strong>　·　<a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://dylankyc.github.io/so/"><img src="./docs/assets/koala-search.png" width="346" alt="考拉举着放大镜，在黄色文件夹里找文件。"></a>
</p>

<h1 align="center">so</h1>
<p align="center">
  <strong>记得几个字，就能找到文件。</strong><br>
  在桌面和终端搜索本地文件，离线也能用。<br>
  <sub>macOS　·　Windows　·　Linux</sub>
</p>

<p align="center">
  <a href="https://dylankyc.github.io/so/#try"><strong>试试搜索</strong></a>　·　<a href="https://dylankyc.github.io/so/#views">对比界面</a>　·　<a href="https://dylankyc.github.io/so/#download">下载 so</a>　·　<a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">v0.2.0</a>
</p>

## 从一个词开始

想找一段视频，只记得文件名里有“海边”？选好文件夹，输入这两个字就行。连名字也忘了，可以搜 `*.mp4`，再对照路径找到那一段。

| 输入 | 找到 |
| --- | --- |
| `海边` | 名称中带有“海边”的文件和文件夹 |
| `*.mp4` | 当前范围内的 MP4 视频，包括子文件夹里的视频 |
| `旅行 ext:pdf !草稿` | 名称中有“旅行”但没有“草稿”的 PDF |

[![ 在 Documents 及其子文件夹中查找 MP4 视频，Tauri 界面 ](./docs/assets/tauri.png)](https://dylankyc.github.io/so/#views)

**Tauri、GPUI、Makepad** 是三个可分别安装的桌面应用。它们与命令行和终端界面共用一份本地索引。

## 下载

| 系统 | 安装包 |
| --- | --- |
| macOS 13+ | [Apple silicon + Intel · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-macos-universal.zip) |
| Windows | [x64 · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-windows-amd64.zip)　[ARM64 · ZIP](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-windows-arm64.zip) |
| Linux | [x86-64 · tar.gz](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-linux-amd64.tar.gz)　[ARM64 · tar.gz](https://github.com/dylankyc/so/releases/download/v0.2.0/so-0.2.0-linux-arm64.tar.gz) |
| Debian / Ubuntu | [amd64 · deb](https://github.com/dylankyc/so/releases/download/v0.2.0/so-search_0.2.0_amd64.deb)　[arm64 · deb](https://github.com/dylankyc/so/releases/download/v0.2.0/so-search_0.2.0_arm64.deb) |

完整解压 ZIP 或 tar.gz 后，请先读 `START_HERE.txt`。Mac 应用采用临时签名，未经 Apple 公证。Windows 程序尚未签名。 <a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">发行说明和 SHA-256 校验值 ↗</a>

### Homebrew

在 macOS 或 Linux 上安装命令行和终端界面。

```sh
brew install dylankyc/tap/so dylankyc/tap/so-tui
```

在 macOS 上，按喜欢的界面任选一行。

```sh
brew install --cask dylankyc/tap/so-gpui
brew install --cask dylankyc/tap/so-tauri
brew install --cask dylankyc/tap/so-makepad
```

<details>
<summary>安装全部桌面应用，或从旧版 so-desktop 迁移</summary>

这条命令安装三个应用和兼容启动器。运行 `so-desktop` 会打开 Tauri。

```sh
brew install --cask dylankyc/tap/so-gpui dylankyc/tap/so-tauri dylankyc/tap/so-makepad dylankyc/tap/so-desktop
```

如果电脑上已有旧版套装，安装时提示冲突，请先按 <a href="https://github.com/dylankyc/so/releases/tag/v0.2.0">迁移说明</a>操作，保留索引和设置。

</details>

## 第一次搜索

1. 打开任意桌面版，点 **Add folder** 添加一个常用目录。也可以在终端运行 `so`，按 `Tab` 选择 **Add folder to index**。
2. 首次扫描需要一些时间。选择刚刚添加的位置，在搜索框输入 `*.mp4`。如需查看所有类型，请选 **All types**。
3. 在终端试试 `so search '*.mp4'`。在交互界面里，按 `F2` 查看完整路径，按 `Enter` 输出选中的路径。

索引在本机保存文件名、路径、大小和修改时间等信息，不索引正文。索引本身未加密。保持一个桌面应用或 `so watch` 运行即可跟踪变化。

<p align="center"><a href="https://dylankyc.github.io/so/">访问 so 主页 ↗</a></p>
