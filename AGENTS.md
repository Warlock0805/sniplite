# sniplite-pin 开发说明

- 这是基于 sniplite 的 Windows 截图与贴图工具。贴图交互参考 SETUNA2，使用仓库原有的 C、Win32 和 x86-64 汇编实现。
- 日常开发使用 `pin-enhancements`。`main` 跟踪上游，`origin` 指向 `Warlock0805/sniplite`，`upstream` 指向 `MrTangLuyao/sniplite`。
- 从仓库根目录运行 `build.bat`。先准备 MinGW-w64 的 `gcc` 和 `windres`，安装包还需要 NSIS 3 Unicode。安装包输出为 `build/sniplite_win_setup_amd64.exe`。
- 贴图窗口和会话恢复见 `src/pin.c`，偏好和快捷键见 `src/config.c`、`src/settings.c`，界面翻译见 `src/lang_text.h`，对话框资源见 `res/sniplite.rc`。调整交互时同步校对快捷键、界面和用户说明。
- 升级和卸载使用隔离的测试账户或等效的注册表与快捷方式隔离。配置位置和验收流程见 [维护手册](docs/MAINTENANCE.zh-CN.md#发布和升级)。
- 用户用法见 [简体中文 README](docs/README.zh-CN.md)。构建、更新渠道和上游同步见 [维护手册](docs/MAINTENANCE.zh-CN.md)。
