# Integrated Mod Manager Wiki

当前正式版 / Current stable: **[v4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.5.2)** · 2026-10-26

用于 Windows 的 Mod 仓库、部署、浏览下载与预设管理工具。完整解压并保留 `WinUI3` 目录，使用根目录 `IntegratedModManager.exe` 启动。需要 Windows 10 1809 或更高版本、x64 和 .NET 8 x64 运行时。

A Windows tool for Mod repositories, deployment, browsing, downloads and presets. Fully extract the package, keep `WinUI3`, and run the root `IntegratedModManager.exe`. Requires Windows 10 1809 or later, x64, and the .NET 8 x64 runtime.

## 开始使用 / Get Started

| 内容 / Topic | 中文 | English |
| --- | --- | --- |
| 当前版本与已知问题 / Release and known issues | [4.5.2 正式版](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/正式版-v4.5.2) | [Stable 4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Stable-Release-v4.5.2) |
| 安装、升级与校验 / Install, upgrade and verify | [升级到 4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/升级到-v4.5.2) | [Upgrade to 4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Upgrade-to-v4.5.2) |
| 仓库、组合与单 Mod 状态 / Repository, combinations and single-Mod state | [4.5 组合与状态预设](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/组合与状态预设-v4.5) | [4.5 Combination and State Presets](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Combination-and-State-Presets-v4.5) |
| 快捷键、浮窗与角色跟随 / Shortcuts, overlay and character following | [快捷键指南](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/Mod-Shortcut-Panel.zh-CN.md) | [Shortcut Panel Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/Mod-Shortcut-Panel.en.md) |
| 快速使用 / Quick start | [快速手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/快速使用手册.md) | [Quick Start](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/Quick-Start.en.md) |
| 完整说明 / Full guide | [中文手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/用户手册.zh-CN.md) | [User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/User-Guide.en.md) |

[下载 / Download](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.5.2) · [内置终末地启动与风险 / Integrated Endfield Launch](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/Endfield-Bridge.md)

## 4.5 系列更新 / What's New in 4.5

- **角色头像与多选**：可自定义或绑定角色头像；目录联接模式默认每个角色启用一个 Mod，可按角色允许多个。
- **单 Mod 状态槽位**：保存多套命名参数，更新、重命名、写入 Mod 默认值（自动备份）、保存整份参数文件快照；变体导入仍待验证。
- **浮窗保存**：4.5.1 加入命名并保存单 Mod 预设；4.5.2 保存组合或单 Mod 预设前发送 F10，确认参数文件写入并稳定后捕获，5 秒超时则不保存。
- **浮窗刷新与提速**：新增刷新按钮，部署变化后自动刷新；优化多按键 Mod 的扫描和按钮更新。
- **F10 热应用（实验）**：游戏运行时恢复槽位或快照，浮窗可热切换槽位；需要主动开启相关选项并配置按键发送。
- **Avatars and multiple Mods:** customize or bind avatars; directory-link mode defaults to one Mod per character, with a per-character option for several.
- **Single-Mod slots:** named values, update and rename, backed-up writes to Mod defaults, and whole-file snapshots. Variant import remains unverified.
- **Overlay capture:** 4.5.1 adds named single-Mod presets; 4.5.2 sends F10 before saving either preset type and waits for a stable loader-file write, cancelling after a 5-second timeout.
- **Refresh and speed:** a Refresh button, automatic refresh after deployment changes, and faster scanning and button updates for Mods with many bindings.
- **F10 hot apply (experimental):** restore slots or snapshots while the game runs, including overlay slot switching; explicitly enable the relevant options and input first.

详细变化 / Details: [4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.2.md) · [4.5.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.1.md) · [4.5.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.0.md)

## 界面 / Interface

截图使用隔离演示仓库、占位角色与演示 Mod，不代表实机游戏验证。Screenshots use an isolated demo repository with placeholder characters and Mods; they are not real-game validation.

![角色头像与多 Mod / Character avatars and multiple Mods](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/v4.5.2/docs/assets/screenshots/repository-avatars-v4.5.png)

<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/v4.5.2/docs/assets/screenshots/state-slots-v4.5.png" width="430" alt="单 Mod 状态槽位 / Single-Mod state slots">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/v4.5.2/docs/assets/screenshots/shortcut-overlay-v4.5.png" width="290" alt="置顶浮窗 / Always-on-top overlay">

## 功能与验证范围 / Features and Verification Limits

| 内容 / Area | 当前范围 / Current scope |
| --- | --- |
| 仓库、复制与联接、下载、更新、备份 / Repositories, deployment, downloads, updates, backups | 保留；目录联接不再标为实验 / Retained; directory links are no longer experimental |
| 组合预设、恢复到加载器 / Combination presets and loader state restore | 稳定功能；匹配数值型 `global persist` / Stable features for matching numeric `global persist` values |
| 浮窗保存前发送 F10 / F10 before overlay capture | 模拟加载器已验证；尚无真实游戏自动化验证 / Simulated-loader verification; no automated real-game validation yet |
| F10 热应用、在线自动翻译 / F10 hot apply and online auto-translation | 实验功能 / Experimental |
| 变体文件导入 / Variant-file import | 待验证；尚未使用真实导出文件验证 / Unverified with real exported files |
| 在线详情偶发闪退 / Occasional online-details crash | [#15](https://github.com/uyujkk/Integrated_Mod_Manager/issues/15) 仍未复现 / Still unreproduced |

**保存与恢复使用不同流程。** 浮窗保存前发送 F10，让加载器先落盘；普通离线恢复前应退出游戏和加载器。实验热应用会在发送 F10 时短暂把参数文件设为只读。终末地接收按键需要管理器以管理员身份运行。详见[[预设指南|组合与状态预设-v4.5]]。

**Capture and restore use different flows.** Overlay capture sends F10 to flush loader state. Exit the game and loader for ordinary offline restoration. Experimental hot apply temporarily makes the parameter file read-only around F10. Endfield input requires an elevated manager. See the [[preset guide|Combination-and-State-Presets-v4.5]].

第三方 Mod 与加载器可能导致账号处罚；文件或模拟测试不构成所有游戏兼容、画面效果或账号安全保证。发布包整体按 **AGPL-3.0-only** 分发，源文件的单独授权范围见[许可证说明](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/LICENSING.md)。

Third-party Mods and loaders may lead to account penalties. File or simulated tests do not guarantee every game's compatibility, rendering or account safety. The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/LICENSING.md) for individual source licenses.

## 历史版本与实验 / History and Experiments

下列页面保留各版本当时的行为和结论；“不发送 F10”等描述适用于旧版。当前操作请使用上方 4.5 文档。

These pages preserve their original behavior and findings. Statements such as “does not send F10” describe older releases. Use the 4.5 guides above for current operation.

- [[4.0 正式版|正式版-v4.0.0]] · [[Stable 4.0|Stable-Release-v4.0.0]]
- [[4.0 预设|组合与状态预设-v4.0]] · [[4.0 Presets|Combination-and-State-Presets-v4.0]]
- [[升级到 4.0|升级到-v4.0]] · [[Upgrade to 4.0|Upgrade-to-v4.0]]
- [[3.9.0 正式版|正式版-v3.9.0]] · [[Stable 3.9.0|Stable-Release-v3.9.0]]
- [[实验归档索引|实验归档索引]] · [[Experiment Archive|Experiment-Archive-Index]]
- [[跨 Mod 状态实验|跨-Mod-状态实验]] · [[Experiment Findings|Cross-Mod-State-Experiments]]
- [[v3.8.1–v3.8.2 开发记录|v3.8.1-到-v3.8.2-实验开发记录]] · [[Development Notes|v3.8.1-to-v3.8.2-Experiment-Development-Notes]]

## 项目入口 / Project

[Source](https://github.com/uyujkk/Integrated_Mod_Manager) · [Documentation](https://github.com/uyujkk/Integrated_Mod_Manager/tree/v4.5.2/docs) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/CHANGELOG.md) · [Verification](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/verification/v4.5.2.md) · [Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)

维护者 / Maintainer: uyujkk。感谢 / Thanks to [CaramelizedCUDA](https://github.com/CaramelizedCUDA) for the retained Bandizip fallback ([PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)). Developer Tools remains a separate 3.9.5 application.
