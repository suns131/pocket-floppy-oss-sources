# 版本表 / VERSIONS

所有第三方源码都从官方或原作者站点原样取得，没有改动；唯一的例外是第 5 节 `gpl-engines/*/pocket-floppy-changes/`，那里是口袋软盘对旧版 GPL 引擎做的改动。每个文件的 SHA-256 见 `SHA256SUMS`。

## 1. PC 映像：Alpine Linux 3.21（i386）源码包

- 来源：上游源码包来自 `https://distfiles.alpinelinux.org/distfiles/v3.21/`；`aports/` 是 `https://gitlab.alpinelinux.org/alpine/aports` 在所列 commit 下 `<仓库>/<origin>/` 目录的全部文件。
- 校验：每个上游源码包和 aports 里的本地文件都按 APKBUILD 里的 `sha512sums` 核对过，**全部一致，没有不符**。另外核对了每个 APKBUILD 的 `pkgver`/`pkgrel` 与目录名一致。
- `linux-6.12.tar.xz` 超过 100 MB，放在 `release-assets/`，需作为 GitHub Release 附件上传。
- “旧映像”：2026-11-11 构建、2026-11-22 存档状态的 PC 映像；“新映像”：3.0.0（build 130）之后的下一个构建起使用的映像。
- 许可证一栏照抄 APKBUILD 的 `license=`（“／”分隔不同子包的许可证）。

| 类别 | 源码包 (origin) | 版本 | 仓库 | aports commit | 映像里的二进制包 | 许可证 | 上游源码文件 | aports 文件数 | 所在映像 |
|---|---|---|---|---|---|---|---|---|---|
| GPL | `acl` | 2.3.2-r1 | main | [`0824e5bc4c0d`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/0824e5bc4c0d1fb9aac2f133a4c0a92f1f0bb5b4/main/acl) | acl-libs | LGPL-2.1-or-later AND GPL-2.0-or-later | `acl-2.3.2.tar.gz` (0.53 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| GPL | `alpine-baselayout` | 3.6.8-r0 | main | [`82d6c06a6d6e`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/82d6c06a6d6e8de20a4db05994da6046f0623af3/main/alpine-baselayout) | alpine-baselayout, alpine-baselayout-data | GPL-2.0-only | `protocols-6.4` (0.00 MiB, sha512 OK)<br>`services-6.4` (0.01 MiB, sha512 OK) | 16 | 旧映像 + 新映像 / old + new image |
| GPL | `alsa-utils` | 1.2.12-r2 | main | [`1d7836e0b019`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/1d7836e0b019296da05be9a05285dd26128e9c12/main/alsa-utils) | alsa-utils, alsa-utils-openrc | GPL-2.0-or-later | `alsa-utils-1.2.12.tar.bz2` (1.56 MiB, sha512 OK) | 6 | 旧映像 + 新映像 / old + new image |
| GPL | `apk-tools` | 2.14.6-r2 | main | [`85fce5ac38cd`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/85fce5ac38cd9990b8910637d750591e3ef55a6c/main/apk-tools) | apk-tools | GPL-2.0-only | `apk-tools-v2.14.6.tar.gz` (0.19 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |
| GPL | `busybox` | 1.37.0-r14 | main | [`284d827a2793`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/284d827a2793963e6dcf88324bd1eb81adff579c/main/busybox) | busybox, busybox-binsh, busybox-mdev-openrc, busybox-openrc, busybox-suid, ssl_client | GPL-2.0-only | `busybox-1.37.0.tar.bz2` (2.45 MiB, sha512 OK) | 76 | 旧映像 + 新映像 / old + new image |
| GPL | `cryptsetup` | 2.7.5-r1 | main | [`d63289c555dc`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/d63289c555dc047e5c39fcff691770ce9743b464/main/cryptsetup) | cryptsetup-libs | GPL-2.0-or-later WITH cryptsetup-OpenSSL-exception | `cryptsetup-2.7.5.tar.gz` (12.41 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |
| GPL | `elfutils` | 0.191-r0 | main | [`73946d678930`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/73946d6789300358ecf5ef75975de57cef4df125/main/elfutils) | libelf | GPL-3.0-or-later AND ( GPL-2.0-or-later OR LGPL-3.0-or-later ) | `elfutils-0.191.tar.bz2` (8.88 MiB, sha512 OK) | 5 | 旧映像 + 新映像 / old + new image |
| GPL | `eudev` | 3.2.14-r5 | main | [`7ce7590c3a49`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/7ce7590c3a49bb6ea5996296c51250178e1c4e2f/main/eudev) | eudev, eudev-libs, eudev-openrc | GPL-2.0-or-later | `eudev-3.2.14.tar.gz` (2.09 MiB, sha512 OK) | 8 | 旧映像 + 新映像 / old + new image |
| GPL | `fftw` | 3.3.10-r6 | main | [`56e0498ff5f3`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/56e0498ff5f34dbf1424922275e3fe93ee14f174/main/fftw) | fftw-single-libs | GPL-2.0-or-later | `fftw-3.3.10.tar.gz` (3.95 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| GPL | `flac` | 1.4.3-r1 | main | [`ca5c575ac798`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/ca5c575ac798af1b323e54aa63a8a42b4b68a43d/main/flac) | libflac | BSD-3-Clause AND GPL-2.0-or-later | `flac-1.4.3.tar.xz` (0.96 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| GPL | `font-wqy-zenhei` | 0.9.45-r3 | community | [`40ea6c48d709`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/40ea6c48d709733051b824abfc3d0ed2309ae339/community/font-wqy-zenhei) | font-wqy-zenhei | GPL-2.0 | `wqy-zenhei-0.9.45.tar.gz` (8.82 MiB, sha512 OK) | 3 | 仅旧映像 / only in the old image |
| GPL | `gcc` | 14.2.0-r4 | main | [`1a03a2a9c9e7`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/1a03a2a9c9e77f1a07d48b6f6805e72c8c63c03f/main/gcc) | libgcc, libgomp, libstdc++ | GPL-2.0-or-later AND LGPL-2.1-or-later | `gcc-14.2.0.tar.xz` (88.03 MiB, sha512 OK) | 41 | 旧映像 + 新映像 / old + new image |
| GPL | `gst-plugins-base` | 1.24.11-r0 | main | [`2fd234b29444`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/2fd234b29444b82bf9ea5cd2dde691e68c0b4c0e/main/gst-plugins-base) | gst-plugins-base | GPL-2.0-or-later AND LGPL-2.0-or-later | `gst-plugins-base-1.24.11.tar.xz` (2.34 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| GPL | `kmod` | 33-r2 | main | [`d6a1fd6e1321`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/d6a1fd6e13210167b3f0b6c49788ecaca992f571/main/kmod) | kmod, kmod-libs | GPL-2.0-or-later ／ LGPL-2.1-or-later | `kmod-33.tar.xz` (0.49 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |
| GPL | `lddtree` | 1.27-r0 | main | [`007305e7880a`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/007305e7880a70d5c804019aa3da115da732776b/main/lddtree) | lddtree | GPL-2.0-only | `lddtree-1.27.tar.gz` (2.08 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| GPL | `libtool` | 2.4.7-r3 | main | [`33283848034c`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/33283848034c9885d984c8e8697c645c57324938/main/libtool) | libltdl | LGPL-2.0-or-later AND GPL-2.0-or-later | `libtool-2.4.7.tar.gz` (1.85 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| GPL | `linux-lts` | 6.12.115-r0 | main | [`7b58d3c9957c`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/7b58d3c9957ce2c95ee19af6f89241b818af5b3a/main/linux-lts) | linux-lts | GPL-2.0-only | `patch-6.12.115.patch.xz` (6.78 MiB, sha512 OK)<br>`linux-6.12.tar.xz` (141.06 MiB, sha512 OK) → release-assets/ | 21 | 旧映像 + 新映像 / old + new image |
| GPL | `lvm2` | 2.03.29-r1 | main | [`c555cc256cd8`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c555cc256cd8f742491d4733687b50cebd1dd1d8/main/lvm2) | device-mapper-libs | GPL-2.0-or-later AND LGPL-2.1-or-later AND BSD-2-Clause | `LVM2.2.03.29.tgz` (2.73 MiB, sha512 OK) | 13 | 旧映像 + 新映像 / old + new image |
| GPL | `mkinitfs` | 3.11.1-r0 | main | [`985cd121903f`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/985cd121903f44ee0b360450999d5979eb1b5ec8/main/mkinitfs) | mkinitfs | GPL-2.0-only | `mkinitfs-3.11.1.tar.gz` (0.04 MiB, sha512 OK) | 5 | 旧映像 + 新映像 / old + new image |
| GPL | `musl` | 1.2.5-r8 | main | [`c1ab9dfcb367`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c1ab9dfcb36751c3e9097f0f67e01ad12b2e1f5f/main/musl) | musl, musl-utils | MIT ／ MIT AND BSD-2-Clause AND GPL-2.0-or-later | `musl-1.2.5.tar.gz` (1.03 MiB, sha512 OK) | 13 | 旧映像 + 新映像 / old + new image |
| GPL | `pax-utils` | 1.3.8-r1 | main | [`398a5aee3025`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/398a5aee3025ec8a4d0d761e448dc86ac777fa09/main/pax-utils) | scanelf | GPL-2.0-only | `pax-utils-1.3.8.tar.xz` (0.12 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| GPL | `sane` | 1.3.1-r0 | community | [`03c53287ca74`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/03c53287ca74382798b0247ce8980e688533896b/community/sane) | sane, sane-udev | GPL-2.0-or-later GPL-2.0-or-later-with-sane-exception Public-Domain | `sane-backends-1.3.1.tar.gz` (7.09 MiB, sha512 OK) | 7 | 旧映像 + 新映像 / old + new image |
| GPL | `tar` | 1.35-r2 | main | [`847ff38eb449`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/847ff38eb449c4700ec5f6b32f5c2a08933f3027/main/tar) | tar | GPL-3.0-or-later | `tar-1.35.tar.xz` (2.21 MiB, sha512 OK) | 2 | 仅旧映像 / only in the old image |
| GPL | `udev-init-scripts` | 35-r1 | main | [`7501172a3124`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/7501172a312403cb494042f8aa8f9faf7b354790/main/udev-init-scripts) | udev-init-scripts, udev-init-scripts-openrc | GPL-2.0-only | `udev-gentoo-scripts-35.tar.gz` (0.00 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| GPL | `xz` | 5.8.4-r0 | main | [`703710896c49`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/703710896c49375655df7c22d0a523aa02544f2c/main/xz) | xz-libs | GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later | `xz-5.8.4.tar.gz` (1.59 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `alsa-lib` | 1.2.12-r0 | main | [`09eeac3d9774`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/09eeac3d97742a5f78ed6911d81014571977e47e/main/alsa-lib) | alsa-lib | LGPL-2.1-or-later | `alsa-lib-1.2.12.tar.bz2` (1.06 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |
| LGPL | `cairo` | 1.18.4-r0 | main | [`f977546c70b5`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/f977546c70b5f1ad69739a45d4810040ddaa571b/main/cairo) | cairo | LGPL-2.1-or-later OR MPL-1.1 | `cairo-1.18.4.tar.bz2` (40.91 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| LGPL | `cdparanoia` | 10.2-r14 | main | [`c87834187316`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c878341873168fef6b5c91c8f5c924a1af67c7c3/main/cdparanoia) | cdparanoia-libs | LGPL-2.1-or-later | `cdparanoia-III-10.2.src.tgz` (0.17 MiB, sha512 OK) | 4 | 旧映像 + 新映像 / old + new image |
| LGPL | `dialog` | 1.3.20240619-r0 | main | [`d2fd8d71adc9`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/d2fd8d71adc9c19e1f56824a3297de9fbd7f951e/main/dialog) | dialog | LGPL-2.1-only | `dialog-1.3-20240619.tgz` (0.54 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `fribidi` | 1.0.16-r0 | main | [`cc5de81d984f`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/cc5de81d984f8ce3d5b45680a3996742333a5a64/main/fribidi) | fribidi | LGPL-2.1-or-later | `fribidi-1.0.16.tar.xz` (1.05 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `gettext` | 0.22.5-r0 | main | [`c49ded5d54b7`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c49ded5d54b708768165f7a99589464cd5c5eeee/main/gettext) | libintl | LGPL-2.1-or-later | `gettext-0.22.5.tar.xz` (9.79 MiB, sha512 OK) | 4 | 旧映像 + 新映像 / old + new image |
| LGPL | `glib` | 2.82.5-r0 | main | [`28bee7ac7354`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/28bee7ac73548857499358beb6685e2d4a934eb3/main/glib) | glib | LGPL-2.1-or-later | `glib-2.82.5.tar.xz` (5.30 MiB, sha512 OK)<br>`gobject-introspection-1.82.0.tar.xz` (1.00 MiB, sha512 OK) | 4 | 旧映像 + 新映像 / old + new image |
| LGPL | `gmp` | 6.3.0-r2 | main | [`b324434270c0`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b324434270c040f53644c8698889c6e07206e790/main/gmp) | gmp | LGPL-3.0-or-later OR GPL-2.0-or-later | `gmp-6.3.0.tar.xz` (2.00 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `graphite2` | 1.3.14-r6 | main | [`33283848034c`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/33283848034c9885d984c8e8697c645c57324938/main/graphite2) | graphite2 | LGPL-2.1-or-later OR MPL-1.1 | `graphite2-1.3.14.tar.gz` (6.32 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| LGPL | `gstreamer` | 1.24.11-r0 | main | [`708da8728911`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/708da8728911e9e7914fb1e25826f3a0c69efc59/main/gstreamer) | gstreamer, gstreamer-ptp-helper | LGPL-2.0-or-later | `gstreamer-1.24.11.tar.xz` (1.78 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `lame` | 3.100-r5 | main | [`ffd76e0bae99`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/ffd76e0bae9921b604c4d3fab6e236e6c7b4039a/main/lame) | lame-libs | LGPL-2.0-or-later | `lame-3.100.tar.gz` (1.45 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |
| LGPL | `libasyncns` | 0.8-r4 | community | [`40ea6c48d709`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/40ea6c48d709733051b824abfc3d0ed2309ae339/community/libasyncns) | libasyncns | LGPL-2.0-or-later | `libasyncns-0.8.tar.gz` (0.33 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `libexif` | 0.6.24-r2 | community | [`4f8157b2e125`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/4f8157b2e125ac222cade929bb25bda16305fefc/community/libexif) | libexif | LGPL-2.0-or-later | `libexif-0.6.24.tar.bz2` (1.90 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `libgphoto2` | 2.5.31-r2 | community | [`91a0abd3b7a2`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/91a0abd3b7a247d3ecdf0f99ee5a812cfe5517a3/community/libgphoto2) | libgphoto2 | LGPL-2.1-or-later | `libgphoto2-2.5.31.tar.bz2` (7.52 MiB, sha512 OK) | 4 | 旧映像 + 新映像 / old + new image |
| LGPL | `libsndfile` | 1.2.2-r2 | main | [`8b4181c2fe93`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/8b4181c2fe9388718a54e1149afdf0834a777012/main/libsndfile) | libsndfile | LGPL-2.1-or-later | `libsndfile-1.2.2.tar.xz` (0.70 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| LGPL | `libusb` | 1.0.27-r0 | main | [`b85a927aedbf`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b85a927aedbf4ac06ccf3a5120031ed03bdefc30/main/libusb) | libusb | LGPL-2.1-or-later | `libusb-1.0.27.tar.bz2` (0.61 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `mpg123` | 1.32.9-r0 | main | [`4bdd1b69c7fc`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/4bdd1b69c7fc06acbc0f138c9d2f66ec1f4d5e30/main/mpg123) | mpg123-libs | LGPL-2.1-only | `mpg123-1.32.9.tar.bz2` (1.07 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `nettle` | 3.10.2-r0 | main | [`5c788a330a95`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/5c788a330a95fceb974e98d46399284338e9f5f7/main/nettle) | nettle | GPL-2.0-or-later OR LGPL-3.0-or-later | `nettle-3.10.2.tar.gz` (2.52 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `pango` | 1.54.0-r1 | main | [`398a5aee3025`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/398a5aee3025ec8a4d0d761e448dc86ac777fa09/main/pango) | pango | LGPL-2.1-or-later | `pango-1.54.0.tar.xz` (1.87 MiB, sha512 OK) | 4 | 旧映像 + 新映像 / old + new image |
| LGPL | `pulseaudio` | 17.0-r4 | community | [`b86a9d300721`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b86a9d3007211ec15c0959fe42065110d1004386/community/pulseaudio) | libpulse | LGPL-2.1-or-later | `pulseaudio-17.0.tar.xz` (1.49 MiB, sha512 OK) | 10 | 旧映像 + 新映像 / old + new image |
| LGPL | `soxr` | 0.1.3-r7 | community | [`46765a0eade2`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/46765a0eade20ce05a3b3483d7df3dab282af6fd/community/soxr) | soxr | LGPL-2.1-or-later | `soxr-0.1.3.tar.xz` (0.09 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `tdb` | 1.4.12-r0 | main | [`b425c2fd3687`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b425c2fd36875d7491c901ee3ec8529a794c0d41/main/tdb) | tdb-libs | LGPL-3.0-or-later | `tdb-1.4.12.tar.gz` (0.71 MiB, sha512 OK) | 1 | 旧映像 + 新映像 / old + new image |
| LGPL | `util-linux` | 2.40.4-r1 | main | [`67123673d959`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/67123673d9594a0de26838c585ce77ac2e75e7de/main/util-linux) | agetty, libblkid, libmount, libuuid, mcookie | Public-Domain ／ LGPL-2.1-or-later ／ BSD-3-Clause | `util-linux-2.40.4.tar.xz` (8.44 MiB, sha512 OK) | 7 | 旧映像 + 新映像 / old + new image |
| LGPL | `wine` | 9.17-r1 | community | [`13dcdd9ab525`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/13dcdd9ab525bd9336852aa746cc0b1eb7e633f6/community/wine) | wine | LGPL-2.0-or-later | `wine-9.17.tar.xz` (29.26 MiB, sha512 OK) | 2 | 旧映像 + 新映像 / old + new image |
| MPL | `ca-certificates` | 20241010-r0 | main | [`537f890454d2`](https://gitlab.alpinelinux.org/alpine/aports/-/tree/537f890454d2213fd05cde5e458dfa9c8ef1977f/main/ca-certificates) | ca-certificates-bundle | MPL-2.0 AND MIT | `ca-certificates-20241010.tar.bz2` (0.23 MiB, sha512 OK) | 3 | 旧映像 + 新映像 / old + new image |

共 50 个源码包：GPL 类 25 个、LGPL 类 24 个、MPL 类 1 个。其中 `tar`、`font-wqy-zenhei` **仅在旧映像里**（新映像已去掉，字体换成思源黑体 / Source Han Sans，SIL OFL，非 copyleft，不收录）；因为已分发的版本含有它们，源码保留至少三年。

## 2. PC 模拟器 BIOS

| 组件 | 版本 | 许可证 | 文件 | 来源 | 说明 |
|---|---|---|---|---|---|
| SeaBIOS（含 SeaVGABIOS） | rel-1.16.2 | LGPL-3.0 | `emulator/seabios-1.16.2/seabios-1.16.2.tar.gz` | https://www.seabios.org/downloads/seabios-1.16.2.tar.gz | 同一份源码生成 v86 用的 `seabios.bin` 和 `vgabios.bin`。上游不发布校验值。 |

## 3. 静态链接进 App 的 LGPL 库

| 目录 | 组件 / 版本 | 许可证 | 文件与来源 | 用在 | 如何确定版本 |
|---|---|---|---|---|---|
| `lgpl/ffmpeg-4.3.1/` | FFmpeg 4.3.1 | LGPL-2.1-or-later（未启用 GPL 选项） | `ffmpeg-4.3.1.tar.gz` + `.asc`，https://ffmpeg.org/releases/ ；`renpy-build-renpy-8.5.3.26051504/`、`renpy-build-renpy-7.8.7.25031702/`：Ren'Py 官方 renpy-build 仓库（https://github.com/renpy/renpy-build ）对应 tag 下的 `tasks/ffmpeg.py`（configure 参数）和构建时打的两个补丁 `patches/ffmpeg-4.3.1-sse.diff`、`patches/ffmpeg-4.3.1-ff_seek_frame_binary.diff`（两个 tag 的补丁内容相同） | Ren'Py 8.5.3 运行时（主可执行文件）、Ren'Py 7.8.7（PocketRenPy7.framework） | App 内置的 Ren'Py 构建号：8.5.3 是 `8.5.3.26051504`（官方 SDK 的 `renpy/vc_version.py`），7.8.7 是 `7.8.7.25031702`（7.8.7 SDK 的同一文件）。renpy-build 的 tag `renpy-8.5.3.26051504` 和 `renpy-7.8.7.25031702` 里 `tasks/ffmpeg.py` 都写 `version = "4.3.1"`，配置里没有 `--enable-gpl` / `--enable-nonfree` / `--enable-version3`。 |
| `lgpl/ffmpeg-8.0.3/` | FFmpeg 8.0.3 | LGPL-2.1-or-later | `ffmpeg-8.0.3.tar.xz` + `.asc`，https://ffmpeg.org/releases/ | PocketMedia.framework、ShioriKrkr.framework | 版本由开发者提供（App 自己的构建配置）；本仓库只收官方源码包，不含 App 自己的构建脚本。 |
| `lgpl/fribidi-1.0.7/` | GNU FriBidi 1.0.7 | LGPL-2.1-or-later | `fribidi-1.0.7.tar.bz2`，https://github.com/fribidi/fribidi/releases/tag/v1.0.7 ；`renpy-build-<tag>/fribidi.py` 是 renpy-build 的构建配方 | Ren'Py 8.5.3、Ren'Py 7.8.7 | renpy-build 两个 tag 的 `tasks/fribidi.py` 都写 `version = "1.0.7"`。上游不发布校验值。 |
| `lgpl/pygame_sdl2-in-renpy-8.5.3.26051504/` | pygame_sdl2（Ren'Py 8.5 起并入 Ren'Py，模块名 `renpy.pygame`） | zlib，部分文件 LGPL-2.1（`src/pygame/SDL_gfxPrimitives*`） | `renpy-8.5.3.26051504.tar.gz`：https://github.com/renpy/renpy 的 tag `8.5.3.26051504` 的官方归档（pygame 代码在 `renpy/pygame/` 和 `src/pygame/`）；`renpy-build-renpy-8.5.3.26051504/librenpy.py` 是构建配方 | Ren'Py 8.5.3 | 8.5.3 的 renpy-build 不再单独克隆 pygame_sdl2（没有 `tasks/pygame_sdl2.py`），而是编译 Ren'Py 仓库里的 `renpy/pygame`；Ren'Py 的 license 文档也写明 8.5 起 pygame_sdl2 并入 Ren'Py。所以这里给 Ren'Py 同一构建号的完整源码归档。 |
| `lgpl/pygame_sdl2-renpy-7.8.7.25031702/` | pygame_sdl2，tag `renpy-7.8.7.25031702` | zlib，部分文件 LGPL-2.1 | `pygame_sdl2-renpy-7.8.7.25031702.tar.gz`：https://github.com/renpy/pygame_sdl2 该 tag 的官方归档；`renpy-build-renpy-7.8.7.25031702/` 里是 `tasks/pygame_sdl2.py`、`tasks/librenpy.py` | Ren'Py 7.8.7 | renpy-build（tag `renpy-7.8.7.25031702`）克隆与 Ren'Py 构建号同名 tag 的 pygame_sdl2 并编译（`tasks/pygame_sdl2.py`）。 |
| `lgpl/chardet-5.2.0/` | chardet 5.2.0 | LGPL-2.1-or-later | `chardet-5.2.0.tar.gz`，PyPI（sha256 与 PyPI 公布值一致） | Ren'Py 8.5.3（以 .pyc 形式） | App 里 `lib/python3.12/chardet/version.pyc` 中的 `__version__` 字符串。 |
| `lgpl/chardet-3.0.4/` | chardet 3.0.4 | LGPL-2.1-or-later | `chardet-3.0.4.tar.gz`，PyPI（sha256 与 PyPI 公布值一致） | Ren'Py 7.8.7（以 .pyo 形式） | App 里 `lib/python2.7/chardet/version.pyo` 中的 `__version__` 字符串。 |
| `lgpl/mpg123-1.25.6/` | mpg123 1.25.6 | LGPL-2.1-only | `mpg123-1.25.6.tar.bz2` + `.sig`，https://www.mpg123.de/download/ ；`megasource-b1faef45/`：love.js 构建所用的 megasource（https://github.com/Davidobot/megasource ，emscripten 分支）在 commit `b1faef45bd5ec10b9b5a78ffea57401188790283` 下的 `libs/mpg123-1.25.6/`（含 megasource 为 CMake/Emscripten 加的改动）和顶层 `CMakeLists.txt`、`readme.md`，逐个文件按 git blob SHA-1 核对过 | love.wasm（LÖVE 11.4 / love.js 11.4.1） | `love.wasm` 里的字符串含源码路径 `megasource/libs/mpg123-1.25.6/...`；love.js 的 readme 指明用 Davidobot/megasource 的 emscripten 分支构建，该分支 `CMakeLists.txt` 写 `MEGA_MPG123_VER "1.25.6"`。**megasource commit `b1faef45` 是“最可能，未确认”**：它是 emscripten 分支上 love.js 11.4.1 在 npm 发布（2022-08-25 14:59 UTC）之前的最后一个提交（14:34 UTC，合并 “emscripten-11.4”）；该分支上 mpg123 目录从 2022-08-25 那次合并之后到 2024-05 都没有改动，所以这段时间内任一 commit 的 mpg123 内容都相同。 |

## 4. 无法确定 / 未核实的事项

- love.js 11.4.1 实际使用的 megasource commit：最可能是 `b1faef45`，未确认（见上）。mpg123 版本 1.25.6 本身已确认。
- FFmpeg、FriBidi、mpg123、SeaBIOS 的上游不发布 sha 校验值；FFmpeg 和 mpg123 的 GPG 签名文件已一并收录，但本次没有验签（机器上没有 gpg）。
- FFmpeg 8.0.3 的版本号由开发者提供，本仓库未独立核对。
- 第 5 节三个 GPL 引擎：开始包含它们的版本按商店提交记录定为 2.0.0；1.0.x 主程序的符号表里没有 ONScripter，但 1.0.x 是否带 RGSSCore / RPG2kCore 没有逐一核对。
- 第 5 节的上游包是当年构建时下载并留在开发机上的那份，这次没有重新从上游下载比对；ONScripter-jh 的 zip 注释里记着 commit `6b098c77…`，EasyRPG 和各依赖包的 SHA-256 见 `SHA256SUMS`。
- ONScripter-jh 和 EasyRPG 的库只编过一次（构建目录时间：2026-11-15、2026-11-16），之后没有重编；mkxp-z（RGSSCore）在 2026-11-15 首次编译，2026-12-07 改了字体后重编一次。这是按构建目录和源文件的修改时间推断的，没有从 App 二进制反查。

## 5. 旧版用过的三个 GPL 引擎（3.1.0 起已不包含）

口袋软盘 2.0.0 到 3.0.0 的版本（含 TestFlight 测试版）带有下面三个 GPL 引擎。**3.1.0（build 138，2026-12-10 送审）起换成开发者自己写的引擎，不再包含这三个项目的任何代码。** 已经发出去的旧版本仍按书面要约提供对应源码，保留到至少 **2029 年 12 月**（最后一个含这些引擎的版本停止分发后三年）。

目录：`gpl-engines/<引擎>/`。上游源码原样存放；`pocket-floppy-changes/` 是口袋软盘对该引擎做的改动、加进引擎库里一起编译的文件和编译脚本，按该引擎的许可证（GPL）提供。App 自己的代码（例如 App 里调用引擎的宿主代码）不在这里。

### 5.1 哪个 App 版本用的是哪一份

| App 版本 | ONScripter-jh（NScripter 游戏） | EasyRPG Player（RPG Maker 2000/2003） | mkxp-z（RPG Maker XP/VX/VX Ace） |
|---|---|---|---|
| 2.0.0 – 2.0.9（含 2.0.7 build 95、2.0.8 build 111、2.0.9 build 115）以及 3.0.0 在 2026-12-07 之前的构建 | `6b098c77` + `onscripter-pocket.patch` 等 | 0.8.1.1 + `easyrpg-save-path.patch` 等 | `650cb088` + `01` + `02` |
| 3.0.0（build 130 在售版、2026-12-07 及以后的构建） | 同上 | 同上 | `650cb088` + `01` + `02` + `03`（= `all-changes-as-of-3.0.0.diff`） |
| 3.1.0（build 138）起 | 不含 | 不含 | 不含 |

### 5.2 ONScripter-jh — `gpl-engines/onscripter-jh/`

| 文件 | 内容 | 许可证 | 来源 / 如何确定 |
|---|---|---|---|
| `ONScripter-Jh-6b098c77.zip` | ONScripter-jh 源码，commit `6b098c77962f102cd43b15b50047faf8cce0a163`（2022-07-18，master） | GPL-2.0-or-later | https://github.com/jh10001/ONScripter-jh 的 GitHub 源码存档（zip 注释就是这个 commit）。构建时解开的源码目录和这个 zip 逐个文件比对，完全相同。 |
| `pocket-floppy-changes/onscripter-pocket.patch` | 对 ONScripter-jh 源码的改动 | 同上 | 用机器把「原始源码目录」和「实际编译的源码目录」重新 diff，结果与这份补丁的内容完全一致。 |
| `pocket-floppy-changes/pocket_ons.cpp`、`pocket_ons.h`、`pocket_prefix.h`、`pocket_image.c`、`SDL_image.h`、`gles_stub.cpp` | 一起编进引擎静态库 `libpocketons.a` 的附加文件 | 同上 | 2026-11-15 构建时的副本 |
| `pocket-floppy-changes/build.sh`、`说明.txt` | 编译脚本和说明 | — | 同上。`说明.txt` 提到的 `ons_host.h / .m` 是 App 这边调用引擎的宿主代码，不在引擎库里，所以没有收录。 |
| `deps/SDL2_ttf-2.24.0.tar.gz`、`deps/SDL2_mixer-2.8.2.tar.gz` | 和引擎一起编进 `libpocketons.a` 的 SDL2_ttf、SDL2_mixer 源码 | zlib | https://github.com/libsdl-org 官方发布包；构建时用的源码目录和这两个包逐个文件比对，没有改动。 |

SDL2 本体（App 里的 `PocketSDL2.framework`，zlib）、FreeType（FTL）、stb / minimp3 / dr_flac（公有领域或 MIT）是宽松许可，没有收录。

### 5.3 EasyRPG Player — `gpl-engines/easyrpg-player/`

| 文件 | 内容 | 许可证 | 来源 / 如何确定 |
|---|---|---|---|
| `easyrpg-player-0.8.1.1.tar.xz` | EasyRPG Player 0.8.1.1 官方源码包 | GPL-3.0-or-later | https://easyrpg.org/player/ 的官方发布包。构建时解开的源码目录和这个包比对：只有 `src/platform/libretro/ui.cpp` 一个文件不同，正是下面的补丁。 |
| `pocket-floppy-changes/easyrpg-save-path.patch` | 对 EasyRPG Player 的改动 | GPL-3.0-or-later | 重新 diff 的结果与补丁内容一致 |
| `pocket-floppy-changes/liblcf-system-icu.patch` | 对 liblcf 构建文件 `CMakeLists.txt` 的改动 | MIT（liblcf） | 重新 diff 的结果与补丁内容一致 |
| `pocket-floppy-changes/icu-shim/`、`mpg123_log.c` | 一起编进 `RPG2kCore.framework` 的附加文件（用系统接口代替 ICU 的几个函数；mpg123 日志接口） | 随 EasyRPG 按 GPL-3.0-or-later 提供 | 2026-11-16 构建时实际使用的副本 |
| `pocket-floppy-changes/build.sh`、`mkfw.sh` | 编译脚本、打包成 framework 的脚本 | — | `mkfw.sh` 里开发机的绝对路径换成了 `$HOME/...`，其余不变 |
| `deps/liblcf-0.8.1.tar.xz`、`fmt-10.2.1.zip`、`inih-r58.tar.gz`、`pixman-0.42.2.tar.gz`、`libpng-1.6.44.tar.xz` | 静态链接进 `RPG2kCore.framework` 的依赖库源码 | MIT / MIT / BSD-3-Clause / MIT / libpng | 各项目官方发布包（easyrpg.org、github.com/fmtlib/fmt、github.com/benhoyt/inih、cairographics.org、libpng.org）；构建时解开的目录与包比对，除 liblcf 的 `CMakeLists.txt`（上面的补丁）外没有改动。 |

EasyRPG 链接的 mpg123、libogg、libvorbis 和 libretro-common（`7caf0cd9`）用的是 mkxp-z 那边下载的同一份，源码见 `gpl-engines/mkxp-z/subprojects/`。

### 5.4 mkxp-z — `gpl-engines/mkxp-z/`

| 文件 | 内容 | 许可证 | 来源 / 如何确定 |
|---|---|---|---|
| `mkxp-z-650cb088.tar.xz` | mkxp-z 源码，commit `650cb0888a07d0b5044e131160ddfa53feaf595b`（2026-06-30，「Merge branch 'misc-fixes' into libretro」） | GPL-2.0-or-later | https://github.com/white-axe/mkxp-z 的 `libretro` 分支（mkxp-z 的 libretro 版本）。用构建时的本地仓库 `git archive` 这个 commit 生成，内容与 GitHub 上该 commit 相同。 |
| `pocket-floppy-changes/01-pocket-floppy-ios-build-win32api.diff` | 第一批改动（2026-11-14）：iOS 交叉编译设定、Win32API 替代实现、文件系统和编码的小改动 | GPL-2.0-or-later | `git diff 650cb088 a1ad9e73` |
| `pocket-floppy-changes/02-binding-sandbox-2026-11-15.diff` | 第二批改动（2026-11-15，首次编译 RGSSCore 之前） | 同上 | 本地仓库里未提交的改动，用 `git diff` 生成 |
| `pocket-floppy-changes/03-font-2026-12-07.diff` | 第三批改动（2026-12-07）：字体按 SFNT 名称查找 | 同上 | 同上 |
| `pocket-floppy-changes/all-changes-as-of-3.0.0.diff` | 01+02+03 合在一起，即 3.0.0 实际编译的全部改动 | 同上 | `git diff 650cb088`（对工作目录）；与 2026-12-09 公开在 github.com/suns131/pocket-floppy 的 `mkxp-z-pocket.patch` 内容相同 |
| `pocket-floppy-changes/original/` | 当时另存的两份补丁原件（2026-11-14、2026-12-07） | 同上 | 原样保留，只把第一份补丁信头里的作者邮箱换成 GitHub noreply 地址。以上面重新生成的 diff 为准。 |
| `subprojects/<名称>-<commit>.tar.xz` | mkxp-z 通过 Meson wrap 下载、编进 `RGSSCore.framework` 的依赖库源码，按构建时的工作目录原样打包（不含 `.git`；和上游 commit 相比，可能多出或改动了 Meson 套用的构建文件，这些覆盖文件的原件在 mkxp-z 源码的 `subprojects/packagefiles/`）。文件名里的 commit 是该依赖 git 仓库当时的 HEAD | 各自的许可证：FluidSynth、mpg123、libsndfile、OpenAL Soft、libiconv 为 LGPL；libidn 为 LGPL/GPL 双许可；uchardet 为 MPL-1.1/GPL-2.0/LGPL-2.1 三选一；FreeType 为 FTL/GPL-2.0 二选一；其余（boost、FLAC、Ogg、Vorbis、Opus、Theora、theoraplay、PhysicsFS、zlib、stb、picosha2、pixman-region、Priority-Deque、libretro-common）为宽松许可 | 每个依赖的上游地址和版本写在 mkxp-z 源码的 `subprojects/*.wrap` 里 |
| `subprojects/packagecache/` | libiconv 1.18、libidn 1.43、uchardet 0.0.8 的原始上游源码包（Meson 当时下载的原件） | 同上 | wrap 文件里写的 GNU / freedesktop 下载地址 |

编译设定（来自构建日志）：Meson 1.12.1，`meson setup -Dbuildtype=release -Dlibretro=true -Dlibretro_save_states=true -Db_lto=false -Dcjk_fallback_font=true --cross-file=cross-ios-dev.ini`（模拟器用 `cross-ios-sim.ini`；两个 cross 文件在补丁 01 里）。

没有收录的：Khronos 的 OpenGL-Registry（`d38ff693`）、EGL-Registry（`3ae2b7c4`）只提供头文件，Apache-2.0 / MIT，体积大（约 190 MB），按 wrap 文件里的地址和 commit 可以取得；libretro 版 mkxp-z 在编译时下载的 Ruby、libyaml、zlib、picosha2、wabt 都是宽松许可（Ruby 为 BSD-2-Clause / Ruby License），mkxp-z 对 Ruby 的补丁在 mkxp-z 源码的 `libretro/` 目录里。
