# 口袋软盘 第三方开源组件源码（pocket-floppy-oss-sources）

本仓库收录 iOS App「口袋软盘」（APKNovel）分发的第三方 copyleft 组件（GPL / LGPL / MPL）的对应源码。

- 这里**只有第三方源码**：全部从各项目的官方或原作者站点取得，原样存放，没有改动。口袋软盘自己的代码不在这里。
- 唯一的例外：`gpl-engines/*/pocket-floppy-changes/` 是口袋软盘对旧版三个 GPL 引擎（ONScripter-jh、EasyRPG Player、mkxp-z）做的改动、和引擎一起编译的附加文件及编译脚本，按 GPL 一并公开（见下）。
- 每个包的版本、下载地址、如何确定版本，见 [`VERSIONS.md`](VERSIONS.md)。
- 每个文件的 SHA-256 见 [`SHA256SUMS`](SHA256SUMS)（在仓库根目录运行 `shasum -a 256 -c SHA256SUMS` 校验）。

## 书面要约

对口袋软盘的每一个版本，我们自该版本最后一次分发之日起，至少三年内提供其中所含 GPL / LGPL / MPL 组件的完整对应源码（即本仓库的内容）。如需索取，请通过 App Store 页面上的开发者联系方式联系我们。

## 哪个 App 版本、哪个部件里有什么

| App 部件 | 所含第三方组件（本仓库目录） | 口袋软盘版本 |
|---|---|---|
| **旧 PC 映像**（Alpine Linux 3.21 i386 + Wine；2026-11-11 构建，存档状态 2026-11-22） | `alpine/` 下全部 50 个源码包，**包括** `tar-1.35-r2` 和 `font-wqy-zenhei-0.9.45-r3` | 至少 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；最早从哪个版本开始包含，尚未确认 |
| **新 PC 映像** | `alpine/` 下除 `tar`、`font-wqy-zenhei` 以外的 48 个源码包。中文字体换成思源黑体（Source Han Sans，SIL OFL，非 copyleft，所以不收录） | 3.0.0（build 130）之后的下一个构建起 |
| **PC 模拟器的 BIOS**（v86 使用的 `seabios.bin` 和 SeaVGABIOS `vgabios.bin`） | `emulator/seabios-1.16.2/` | 包含该部件的每个版本；目前在分发的是 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；更早的版本没有逐一核对 |
| **Ren'Py 8.5.3 运行时**（App 主可执行文件，静态链接） | `lgpl/ffmpeg-4.3.1/`、`lgpl/fribidi-1.0.7/`、`lgpl/pygame_sdl2-in-renpy-8.5.3.26051504/`、`lgpl/chardet-5.2.0/` | 包含该部件的每个版本；目前在分发的是 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；更早的版本没有逐一核对 |
| **Ren'Py 7.8.7 运行时**（`PocketRenPy7.framework`，静态链接） | `lgpl/ffmpeg-4.3.1/`、`lgpl/fribidi-1.0.7/`、`lgpl/pygame_sdl2-renpy-7.8.7.25031702/`、`lgpl/chardet-3.0.4/` | 包含该部件的每个版本；目前在分发的是 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；更早的版本没有逐一核对 |
| **`PocketMedia.framework`、`ShioriKrkr.framework`**（静态链接） | `lgpl/ffmpeg-8.0.3/` | 包含该部件的每个版本；目前在分发的是 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；更早的版本没有逐一核对 |
| **`love.wasm`**（LÖVE 11.4 / love.js 11.4.1） | `lgpl/mpg123-1.25.6/` | 包含该部件的每个版本；目前在分发的是 2.0.9（build 115，App Store 在售）和 3.0.0（build 130，审核中）；更早的版本没有逐一核对 |

### 旧版用过的三个 GPL 引擎（3.1.0 起已不包含）

| 引擎 | 用在 | 本仓库目录 | 口袋软盘版本 |
|---|---|---|---|
| **ONScripter-jh**（GPL-2.0-or-later），commit `6b098c77`（2022-07-18） | NScripter 游戏（静态链接进主程序） | `gpl-engines/onscripter-jh/` | 2.0.0 – 3.0.0 |
| **EasyRPG Player 0.8.1.1**（GPL-3.0-or-later） | RPG Maker 2000/2003（`RPG2kCore.framework`） | `gpl-engines/easyrpg-player/` | 2.0.0 – 3.0.0 |
| **mkxp-z**（GPL-2.0-or-later），white-axe/mkxp-z `libretro` 分支 commit `650cb088` | RPG Maker XP/VX/VX Ace（`RGSSCore.framework`） | `gpl-engines/mkxp-z/` | 2.0.0 – 3.0.0；3.0.0 起多一处字体改动（补丁 `03`） |

**3.1.0（build 138）起**，这三类游戏改由开发者自己写的引擎运行，App 里不再有这三个项目的代码。已经发出去的 2.0.0 – 3.0.0 仍按书面要约提供对应源码，至少保留到 **2029 年 12 月**。每个目录里有：上游源码包（原样）、`pocket-floppy-changes/`（口袋软盘的改动和编译脚本）、`deps/` 或 `subprojects/`（一起静态链接的依赖库源码）。详细的 commit、补丁对应关系和核对方法见 `VERSIONS.md` 第 5 节。

`tar` 和 `font-wqy-zenhei` 在新映像里已经去掉，但已分发的旧版本含有它们，所以这两个包的源码按书面要约继续保留至少三年。

## 目录结构

```
README.md            本文件
VERSIONS.md          版本表（含 aports commit、许可证、如何确定版本）
SHA256SUMS           所有文件的 SHA-256
alpine/<origin>-<pkgver>-r<rel>/
    aports/          Alpine aports 仓库在所列 commit 下该包目录的全部文件（APKBUILD、补丁、配置）
    distfiles/       上游源码包（来自 distfiles.alpinelinux.org，已按 APKBUILD 的 sha512sums 逐个校验）
emulator/seabios-1.16.2/
gpl-engines/onscripter-jh/      旧版 NScripter 引擎（ONScripter-jh）源码 + 口袋软盘的改动
gpl-engines/easyrpg-player/     旧版 RPG Maker 2000/2003 引擎（EasyRPG Player）源码 + 改动 + 依赖库
gpl-engines/mkxp-z/             旧版 RPG Maker XP/VX/VX Ace 引擎（mkxp-z）源码 + 改动 + 依赖库
lgpl/<name>-<version>/
release-assets/      超过 GitHub 单文件 100 MB 上限的文件（见下）
```

用 `aports/` 里的 APKBUILD 和补丁加上对应的上游源码包，就能按 Alpine 的方法（`abuild`）重建映像里的二进制包。

Ren'Py 用的 FFmpeg 4.3.1 在构建时打了 Ren'Py 官方 renpy-build 仓库里的两个补丁；这两个补丁和 renpy-build 的构建脚本（FFmpeg、FriBidi、pygame_sdl2 的配置参数）原样放在对应目录的 `renpy-build-<tag>/` 子目录里。

love.wasm 里的 mpg123 是从 love.js 所用的 megasource 里那份 mpg123 1.25.6 编译的；除官方源码包外，`lgpl/mpg123-1.25.6/megasource-b1faef45/` 收了 megasource 里的那份（含它为 CMake / Emscripten 加的改动）。所用 megasource commit 是推断的，见 `VERSIONS.md`。

## 大文件：release-assets/

GitHub 仓库不接受超过 100 MB 的单个文件。`release-assets/` 里的文件**不进 git**（已写进 `.gitignore`），推送仓库后必须把它们作为 **GitHub Release 的附件（Release assets）** 上传，并在 Release 说明里写明对应的包：

| 文件 | 属于 |
|---|---|
| `linux-6.12.tar.xz` | `alpine/linux-lts-6.12.115-r0/`（Linux 内核；还需同目录的 `patch-6.12.115.patch.xz`） |

## 不在本仓库的组件

- LGPL 静态链接所需的重新链接材料（App 的目标文件等）不在本仓库，可应要求另行提供。

- PC 映像里以 MIT / BSD / ISC / Apache / zlib / 公有领域等宽松许可发布的包，以及可以选择宽松许可的双许可包（dbus、freetype、hwdata、libcap、zstd）：不强制提供源码，未收录。
- 思源黑体（Source Han Sans，SIL OFL 1.1）：不是 copyleft，未收录。

---

## English

This repository holds the complete corresponding source code for the third-party copyleft (GPL / LGPL / MPL) components distributed in the iOS app 口袋软盘 (Pocket Floppy, APKNovel). It contains third-party source only, obtained unmodified from each project's official or original-author host; none of the app's own code is included. The one exception is `gpl-engines/*/pocket-floppy-changes/`, which holds Pocket Floppy's modifications to the three GPL engines used by older versions, together with the extra files compiled into those engine libraries and the build scripts, published under the engines' GPL licenses.

**Written offer.** For every version of 口袋软盘, the corresponding source code of the GPL / LGPL / MPL components it contains (this repository) is available for at least three years from the last distribution of that version.

- `alpine/` – Alpine Linux 3.21 (i386) source packages in the emulated PC image: upstream distfiles (each verified against the sha512sums in its APKBUILD) plus the aports directory at the listed aports commit. `tar` and `font-wqy-zenhei` are only in the old image (shipped in at least 2.0.9 build 115 and 3.0.0 build 130) and are kept for three years.
- `emulator/` – SeaBIOS 1.16.2 (provides `seabios.bin` and SeaVGABIOS `vgabios.bin` used by the v86 PC emulator).
- `lgpl/` – LGPL libraries statically linked into the app: FFmpeg 4.3.1 (with Ren'Py's two patches), FriBidi 1.0.7, pygame_sdl2 and chardet for the Ren'Py 8.5.3 and 7.8.7 runtimes; FFmpeg 8.0.3 for PocketMedia.framework and ShioriKrkr.framework; mpg123 1.25.6 for love.wasm (love.js 11.4.1).
- `gpl-engines/` – GPL game engines shipped in versions 2.0.0 – 3.0.0 and **no longer included from 3.1.0 (build 138)**, which uses the developer's own engines instead: ONScripter-jh commit `6b098c77` (NScripter games), EasyRPG Player 0.8.1.1 (RPG Maker 2000/2003), and mkxp-z (white-axe/mkxp-z `libretro` branch, commit `650cb088`; RPG Maker XP/VX/VX Ace). Each folder has the unmodified upstream source, `pocket-floppy-changes/` (Pocket Floppy's patches, extra files compiled into the engine library, build scripts) and the source of the statically linked dependencies. Kept until at least December 2029. See section 5 of `VERSIONS.md`.
- `release-assets/` – files over GitHub's 100 MB limit (`linux-6.12.tar.xz`). They are git-ignored and must be uploaded as GitHub Release assets.

Relinking materials for the statically linked LGPL libraries (the app's object files) are not in this repository; they are available on request.

For which app versions contain each component: every version that contains it; the current ones are 2.0.9 (build 115, on sale) and 3.0.0 (build 130, in review); earlier versions were not checked one by one.

See `VERSIONS.md` for exact versions, sources and how each version was determined, and `SHA256SUMS` for checksums.
