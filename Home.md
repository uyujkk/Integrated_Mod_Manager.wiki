# Integrated Mod Manager Wiki

当前正式版 / Current stable release: **[v4.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.0.0)** · 2026-10-05

使用根目录 `IntegratedModManager.exe` 启动。完整解压，保留 WinUI3 目录；需要 Windows x64 和 .NET 8 x64 运行时。

Run the root `IntegratedModManager.exe`. Fully extract and keep WinUI3; Windows x64 and the .NET 8 x64 runtime are required.

## 4.0 新功能 / What's New

- 默认文件列表，可切换封面视图和独立组合预设工作区。
- 保存已启用 Mod 组合及持久参数；先恢复组合，再回写匹配的 `d3dx_user.ini` 参数。
- 调整搜索、预览、快捷键和部署位置；列表局部滚动，底部状态栏更紧凑。
- Files by default, switchable Covers, and a dedicated Combination Presets workspace.
- Save enabled Mods with persistent values; restore the set first, then matching `d3dx_user.ini` values.
- Clearer browsing, details, and deployment, panel-local scrolling, and a compact status bar.

## 开始使用 / Get Started

- [[中文：4.0 正式版|正式版-v4.0.0]]
- [[English: Stable 4.0|Stable-Release-v4.0.0]]
- [[中文：组合与状态预设|组合与状态预设-v4.0]]
- [[English: Combination and State Presets|Combination-and-State-Presets-v4.0]]
- [[中文：升级到 4.0|升级到-v4.0]]
- [[English: Upgrade to 4.0|Upgrade-to-v4.0]]
- [中文完整手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/用户手册.zh-CN.md)
- [Complete English User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/User-Guide.en.md)

## 支持范围 / Support Boundary

| 内容 / Area | 范围 / Boundary |
| --- | --- |
| 仓库、复制/联接部署、在线下载、更新、备份 / Repositories and deployment | Retained |
| 文件、封面、组合预设 / Files, Covers, Presets | Available in 4.0 |
| 单 Mod 状态槽位、组合与参数 / Individual slots and combinations | Recognized numeric `global persist`, matched by Mod namespace |
| Mod 原始 INI / Original Mod INIs | Read for declarations; never rewritten by state restoration |
| 其他 Mod 参数 / Unrelated runtime values | Preserved during targeted restoration |
| 任意 Mod 通用热恢复 / Universal live-state restoration | Not supported |
| 游戏内存读写、注入、自动 F10 / Memory access, injection, synthetic F10 | Not implemented |

保存前先让加载器落盘（通常为 F10）；恢复前退出游戏和加载器。参数备份在原文件旁，部署撤销不等于撤销参数。文件验证不代表所有游戏画面已验证；不保证所有 Mod 兼容，也不承诺账号零风险。

Have the loader save before capture (usually F10), and exit the game and loader before restoring. Parameter backups are beside the file; deployment Undo does not undo parameters. File checks are not proof of every game's rendering, universal compatibility, or absence of account risk.

## 历史版本与实验 / History and Experiments

[4.0-beta](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.0-beta) 与 [3.9.5](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v3.9.5) 保留为独立历史版本。Beta 不接入自动更新；正式版可以检查更新。

The separate beta and previous stable release remain available. The beta has no app self-updates; the stable app uses the normal update channel.

v3.8.1–v3.8.2 的三条实验仍在 `archive/...` 分支，没有作为原型合并发布。4.0 使用定向、离线参数恢复，不重新启用整文件热覆盖、双 F10 桥接或常驻控制器。以下页面保留历史事实，不代表当前 4.0 的全部功能。

The three archived prototypes remain separate. 4.0 uses targeted offline restoration, not whole-file hot replacement, a double-F10 bridge, or a resident controller. Historical pages retain their original findings.

- [[中文归档索引|实验归档索引]] · [[English Archive|Experiment-Archive-Index]]
- [[中文实验结论|跨-Mod-状态实验]] · [[English Findings|Cross-Mod-State-Experiments]]
- [[中文开发记录|v3.8.1-到-v3.8.2-实验开发记录]] · [[English Notes|v3.8.1-to-v3.8.2-Experiment-Development-Notes]]
- [[历史 v3.9.0|正式版-v3.9.0]] · [[Historical v3.9.0|Stable-Release-v3.9.0]]

## 项目入口 / Project

[Source](https://github.com/uyujkk/Integrated_Mod_Manager) · [Documentation](https://github.com/uyujkk/Integrated_Mod_Manager/tree/main/docs) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md) · [Verification](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.0.0.md) · [Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)

维护者 / Maintainer: uyujkk。感谢 / Thanks to [CaramelizedCUDA](https://github.com/CaramelizedCUDA) for the existing Bandizip fallback ([PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)). Developer Tools remains a separate 3.9.5 application.
