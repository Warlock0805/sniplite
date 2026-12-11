# sniplite-pin 维护手册

## 项目和分支

| 名称 | 用途 |
| --- | --- |
| `origin` | 自己的 fork 和安装包发布渠道。[Warlock0805/sniplite](https://github.com/Warlock0805/sniplite) |
| `upstream` | 截图和贴图程序的上游源码。[MrTangLuyao/sniplite](https://github.com/MrTangLuyao/sniplite) |
| `main` | 跟随上游 `main`，供同步比较。 |
| `pin-enhancements` | 贴图增强和 fork 更新渠道所在分支。日常开发和构建用此分支。 |

贴图交互参考 [tylearymf/SETUNA2](https://github.com/tylearymf/SETUNA2)。两项目的署名见 [LICENSE](../LICENSE)，用户操作见 [简体中文 README](README.zh-CN.md)。

## 构建 Windows x64 发布包

在仓库根目录打开 PowerShell。可使用已解压的 w64devkit 2.11.0。仅在当前终端调整 PATH。

```powershell
$snipBin = Join-Path (Get-Location) 'build\toolchains\w64devkit-2.11.0\w64devkit\bin'
$env:PATH = "$snipBin;$env:PATH"
gcc --version
windres --version
# 如 NSIS 3 不在 PATH 或默认安装位置，先将 MAKENSIS 指向 makensis.exe。
cmd.exe /d /c build.bat
if ($LASTEXITCODE -ne 0) { throw 'sniplite 构建失败' }
& .\build\sniplite.com version
Get-FileHash -Algorithm SHA256 .\build\sniplite_win_setup_amd64.exe
```

将 `$snipBin` 指向 MinGW-w64 的 `bin`。安装包需要 NSIS 3 Unicode，可用环境变量 `MAKENSIS` 指定 `makensis.exe`。`build.bat` 在 `build` 下生成程序、命令行、安装包和 `portable/sniplite.exe`。 [w64devkit](https://github.com/skeeto/w64devkit) · [NSIS](https://nsis.sourceforge.io/) · [构建脚本](../build.bat)

打包发布附件时，将上游的 `sniplite_ocr.zip` 解压到 `build`，使模型、运行库和许可证位于 `build/ocr`，再运行 `pack.bat`。脚本校验 OCR 文件，并将安装包、普通便携版和带 OCR 的便携版输出到 `build/dist`。 [上游 OCR 发布](https://github.com/MrTangLuyao/sniplite/releases/tag/ocr-2) · [打包脚本](../pack.bat)

## 发布和升级

在 fork 的 GitHub Releases 创建 `vX.Y.Z`，让标签指向用于构建的 `pin-enhancements` 提交。上传 `build/dist` 中的三份附件，再发布为 Latest。保留 `sniplite_win_setup_amd64.exe` 文件名，应用按此名称下载更新。发布后核对 Latest、标签提交及附件的 SHA-256。 [GitHub Releases](https://github.com/Warlock0805/sniplite/releases) · [Latest](https://github.com/Warlock0805/sniplite/releases/latest)

后续升版时同时核对 [src/common.h](../src/common.h)、[res/sniplite.rc](../res/sniplite.rc) 和 [res/setup.rc](../res/setup.rc) 中的版本号。软件比较标签的三段数字版本，只有高于当前版本才提示更新。

- 软件更新仓库由 [src/update.h](../src/update.h) 的 `UPDATE_REPO` 指定。当前为 `Warlock0805/sniplite`。
- OCR 模块和运行库由 [src/ocr_get.c](../src/ocr_get.c) 指向上游 `ocr-2`，使用代码里固定的校验值。
- `sniplite.ini` 默认在可执行文件旁，也可在首选项中另选位置。贴图缓存 `sniplite.pins` 与可执行文件相邻。
- 验证升级和卸载时，隔离安装目录、当前用户的卸载注册项及开始菜单和启动快捷方式。检查配置、贴图缓存、OCR 文件和启动项的保留，模拟文件占用验证回滚，并确认卸载保留无关文件。
- 退出正在运行的版本后，在仓库根目录运行 `.\build\sniplite.com capture --wait --json --out .\build\rotation-check.png`。旋转选区后按 Enter，核对 JSON 的 `width` 和 `height` 是否等于 PNG 尺寸。保存带标注的 PNG 和包含画面变化的 MP4，重新打开检查输出。

### 已发布基线

截至 2026-12-11，fork 的最新正式版为 `v1.7.6`，发布标签指向 `e8d9d538c099bbda034cf373b51bb6091fbb131a`。安装包大小为 634368 字节，SHA-256 如下。本地构建与 GitHub 附件一致。 [v1.7.6](https://github.com/Warlock0805/sniplite/releases/tag/v1.7.6)

```text
526d48b1f84e884fc5501c0dd1efbf290287a259460f66c3034f51a97149ef1e
```

## 同步上游

从工作区干净的 Git 副本开始。如果 `git remote -v` 里只有 `origin`，先补上上游地址。

```powershell
git remote add upstream https://github.com/MrTangLuyao/sniplite.git
```

```powershell
git fetch --no-tags upstream main
git switch main
git merge --ff-only upstream/main
git push origin main
git switch pin-enhancements
git merge main
```

同步时只获取上游 `main`。fork 的版本标签指向自己的发布提交。合并后重新构建，复核双击收起、误关恢复、重启恢复、贴图快捷键、既有配置、OCR 下载和软件更新地址，再将 `pin-enhancements` 推送到 `origin`。
