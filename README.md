# ModAVD7Zip

ModAVD 新引擎（Windows）静态链接的 7-Zip 24.09 的对应源码。7-Zip 按 LGPL-2.1-or-later 发布，其中部分代码是 BSD-3-Clause / BSD-2-Clause，这里提供它的源码。

源码放在 Release `v24.09` 的附件里：

- `7zip-24.09.tar.gz`：官方仓库 ip7z/7zip 标签 `24.09`（提交 `e5431fa6f5505e385c6f9367260717e9c47dc2ee`）的源码包，原样未改。
- `sevenzip-24.09-module.tar.gz`：AOSP Bazel 注册表（`platform/build/bazel` 提交 `3085c55124eb9bcf544c56032d154a1c7b3bdbf6`）里的 sevenzip 24.09 模块目录，含构建文件、路径映射补丁 `0001-path-mapping.patch` 和覆盖文件。新引擎就是用它在官方源码上构建的。
- 校验和见附件 `SHA256SUMS.txt`。

---

Corresponding source for 7-Zip 24.09, which the ModAVD new engine (Windows) links statically. 7-Zip is distributed under LGPL-2.1-or-later, with parts under BSD-3-Clause / BSD-2-Clause; this repository provides its source.

The source is attached to Release `v24.09`:

- `7zip-24.09.tar.gz`: the source archive of tag `24.09` (commit `e5431fa6f5505e385c6f9367260717e9c47dc2ee`) from the official ip7z/7zip repository, unmodified.
- `sevenzip-24.09-module.tar.gz`: the sevenzip 24.09 module directory from the AOSP Bazel registry (`platform/build/bazel` commit `3085c55124eb9bcf544c56032d154a1c7b3bdbf6`), with the build files, the path-mapping patch `0001-path-mapping.patch` and the overlay files. The new engine is built from the official source with this module.
- Checksums are in the attached `SHA256SUMS.txt`.
