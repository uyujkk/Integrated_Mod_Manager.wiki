# Integrated Mod Manager Wiki

当前正式版 / Current stable: **[v4.6.1](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.6.1)** · 2026-10-29

用于 Windows 的 Mod 仓库、部署、浏览下载与预设管理工具。完整解压并保留 `WinUI3` 目录，使用根目录 `IntegratedModManager.exe` 启动。需要 Windows 10 1809 或更高版本、x64 和 .NET 8 x64 运行时。

A Windows tool for Mod repositories, deployment, browsing, downloads and presets. Fully extract the package, keep `WinUI3`, and run the root `IntegratedModManager.exe`. Requires Windows 10 1809 or later, x64, and the .NET 8 x64 runtime.

## 开始使用 / Get Started

| 内容 / Topic | 中文 | English |
| --- | --- | --- |
| 当前版本与已知问题 / Release and known issues | [4.6.0 正式版](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/正式版-v4.6.0) | [Stable 4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Stable-Release-v4.6.0) |
| 安装、升级与校验 / Install, upgrade and verify | [升级到 4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/升级到-v4.6.0) | [Upgrade to 4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Upgrade-to-v4.6.0) |
| 快速上手 / Quick start | [快速上手](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/快速上手.md) | [Quick Start](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Quick-Start.md) |
| 完整说明 / Full guide | [用户手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/用户手册.md) | [User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/User-Guide.md) |
| 仓库、组合与单 Mod 状态 / Repository, combinations and single-Mod state | [组合与状态预设](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/组合与状态预设-v4.5) · [状态槽位](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/状态槽位.md) · [组合预设](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/组合预设.md) | [Combination and State Presets](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Combination-and-State-Presets-v4.5) · [State Slots](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/State-Slots.md) · [Combination Presets](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Combination-Presets.md) |
| 快捷键、浮窗与角色跟随 / Shortcuts, overlay and character following | [快捷键与浮窗](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/快捷键与浮窗.md) | [Shortcut Panel and Overlay](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Shortcut-Panel.md) |
| 在线浏览与下载 / Browse and download | [浏览与下载](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/浏览与下载.md) | [Browse and Download](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Browse-and-Download.md) |
| 内置终末地启动 / Integrated Endfield launch | [终末地启动](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/终末地启动.md) | [Endfield Launch](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Endfield-Launch.md) |

[下载 / Download](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.6.1) · [软件结构 / Software structure](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/development/Software-Structure.md)

## 4.6 更新 / What's New in 4.6

- **全部页面重新设计**：导航可以收起成图标栏；`Ctrl+K` 命令面板搜索页面、当前仓库的角色和 Mod；下载进度显示在导航底部。
- **Mod 仓库**：列表显示缩略图、标签、快捷键数量、大小和部署状态，可按状态筛选；详情信息表可编辑来源和标签；新仓库显示设置步骤。
- **在线、快捷键与设置**：卡片统一样式，详情在抽屉中打开；按键以键帽样式显示，功能分成可折叠模块；设置两栏总览，主题可跟随系统。
- **更新页**：铺满窗口；已追踪 Mod 和下载历史改为可筛选、可搜索的紧凑列表。
- 本地预览版不再关闭软件更新检查；从预览版换回正式版见[[升级到 4.6.0|升级到-v4.6.0]]。
- **4.6.1**：新 Mod 自动建“默认”槽位；浮窗保存时加载器没有新写入，可以选择读取现有文件；修复一批排版和显示问题；设置页新增反馈 QQ 群。
- **Every page redesigned:** a collapsible navigation, a `Ctrl+K` command palette over pages, characters and Mods, and download progress at the foot of the navigation.
- **Mod repository:** rows with thumbnails, tags, key counts, size and deploy state, state filters, an editable details table, and setup steps for a new repository.
- **Online, shortcuts and settings:** one card style with a details drawer; key-cap bindings with collapsible modules; a two-column settings overview with a follow-Windows theme.
- **Updates page:** fills the window; tracked Mods and download history are compact lists with filters and search.
- Local preview builds no longer turn off app update checks; to move back from one, see [[Upgrade to 4.6.0|Upgrade-to-v4.6.0]].
- **4.6.1:** new Mods get a "Default" slot; when the loader writes nothing new, the overlay lets you save from the existing file; layout and display fixes; Settings lists the feedback QQ group.

详细变化 / Details: [4.6.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.1/docs/releases/v4.6.1.md) · [4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.6.0.md) · [4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.5.2.md) · [4.5.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.5.1.md) · [4.5.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.5.0.md)

## 界面 / Interface

截图来自 4.6.0 发布包的隔离副本和模拟演示仓库（占位角色、生成的头像与预览图、演示 Mod），不代表实机游戏验证。Screenshots come from an isolated copy of the 4.6.0 package with a synthetic demo repository (placeholder characters, generated avatars and previews, demonstration Mods); they are not real-game validation.

![仓库页 / Repository page](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/repository-v4.6.png)

![仪表板 / Dashboard](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/dashboard-v4.6.png)

<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/command-palette-v4.6.png" width="520" alt="命令面板 / Command palette">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/state-slots-v4.6.png" width="240" alt="单 Mod 状态槽位 / Single-Mod state slots">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/shortcut-overlay-v4.5.png" width="240" alt="置顶浮窗 / Always-on-top overlay">

![快捷键页 / Shortcuts page](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/shortcut-panel-v4.6.png)

![更新页 / Updates page](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/updates-v4.6.png)

## 功能与验证范围 / Features and Verification Limits

| 内容 / Area | 当前范围 / Current scope |
| --- | --- |
| 仓库、复制与联接、下载、更新、备份 / Repositories, deployment, downloads, updates, backups | 稳定功能 / Stable |
| 组合预设、恢复到加载器 / Combination presets and loader state restore | 稳定功能；匹配数值型 `global persist` / Stable for matching numeric `global persist` values |
| 4.6 新界面 / 4.6 interface | 中文浅色主题已检查；英文、深色主题部分页面未逐一检查 / Checked in Chinese with the light theme; some English and dark-theme pages not each checked |
| 浮窗保存前发送 F10 / F10 before overlay capture | 模拟加载器已验证；尚无真实游戏自动化验证 / Simulated-loader verification; no automated real-game validation yet |
| F10 热应用、在线自动翻译 / F10 hot apply and online auto-translation | 实验功能 / Experimental |
| 变体文件导入 / Variant-file import | 待验证；尚未使用真实导出文件验证 / Unverified with real exported files |
| 在线详情偶发闪退 / Occasional online-details crash | [#15](https://github.com/uyujkk/Integrated_Mod_Manager/issues/15) 仍未复现 / Still unreproduced |

**保存与恢复使用不同流程。** 浮窗保存前发送 F10，让加载器先落盘；普通离线恢复前应退出游戏和加载器。实验热应用会在发送 F10 时短暂把参数文件设为只读。终末地接收按键需要管理器以管理员身份运行。详见[[预设指南|组合与状态预设-v4.5]]。

**Capture and restore use different flows.** Overlay capture sends F10 to flush loader state. Exit the game and loader for ordinary offline restoration. Experimental hot apply temporarily makes the parameter file read-only around F10. Endfield input requires an elevated manager. See the [[preset guide|Combination-and-State-Presets-v4.5]].

第三方 Mod 与加载器可能导致账号处罚；文件或模拟测试不构成所有游戏兼容、画面效果或账号安全保证。发布包整体按 **AGPL-3.0-only** 分发，源文件的单独授权范围见[许可证说明](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/LICENSING.md)。

Third-party Mods and loaders may lead to account penalties. File or simulated tests do not guarantee every game's compatibility, rendering or account safety. The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/LICENSING.md) for individual source licenses.

## 历史版本与实验 / History and Experiments

下列页面保留各版本当时的行为和结论；“不发送 F10”等描述适用于旧版。当前操作请使用上方 4.6 文档。

These pages preserve their original behavior and findings. Statements such as “does not send F10” describe older releases. Use the 4.6 guides above for current operation.

- [[4.5.2 正式版|正式版-v4.5.2]] · [[Stable 4.5.2|Stable-Release-v4.5.2]] · [[升级到 4.5.2|升级到-v4.5.2]] · [[Upgrade to 4.5.2|Upgrade-to-v4.5.2]]
- [[4.0 正式版|正式版-v4.0.0]] · [[Stable 4.0|Stable-Release-v4.0.0]]
- [[4.0 预设|组合与状态预设-v4.0]] · [[4.0 Presets|Combination-and-State-Presets-v4.0]]
- [[升级到 4.0|升级到-v4.0]] · [[Upgrade to 4.0|Upgrade-to-v4.0]]
- [[3.9.0 正式版|正式版-v3.9.0]] · [[Stable 3.9.0|Stable-Release-v3.9.0]]
- [[实验归档索引|实验归档索引]] · [[Experiment Archive|Experiment-Archive-Index]]
- [[跨 Mod 状态实验|跨-Mod-状态实验]] · [[Experiment Findings|Cross-Mod-State-Experiments]]
- [[v3.8.1–v3.8.2 开发记录|v3.8.1-到-v3.8.2-实验开发记录]] · [[Development Notes|v3.8.1-to-v3.8.2-Experiment-Development-Notes]]

## 反馈与交流 / Feedback and Chat

- 问题反馈：[GitHub Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)，或软件“设置 → 诊断与问题报告”。
- QQ 群 **1041384622**：反馈问题、交流使用心得；也欢迎明日方舟和明日方舟：终末地玩家来聊游戏日常，一起参加音律联觉等线下活动。
- [Discord](https://discord.gg/G9nszEQgrV)：反馈问题、交流使用心得。
- Report problems on [GitHub Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues) or from Settings → Diagnostics and Issue Report in the app.
- QQ group **1041384622**: report problems and share tips; Arknights and Arknights: Endfield players are welcome too, for everyday game chat and joining offline events such as Ambience Synesthesia.
- [Discord](https://discord.gg/G9nszEQgrV): report problems and share tips.

## 项目入口 / Project

[Source](https://github.com/uyujkk/Integrated_Mod_Manager) · [Documentation](https://github.com/uyujkk/Integrated_Mod_Manager/tree/main/docs) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md) · [Verification](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/verification/v4.6.0.md) · [Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)

维护者 / Maintainer: uyujkk。感谢 / Thanks to [CaramelizedCUDA](https://github.com/CaramelizedCUDA) for the retained Bandizip fallback ([PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)). Developer Tools remains a separate 3.9.5 application.
