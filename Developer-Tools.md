# 开发者工具 / Developer Tools

[[Home]] · [下载 / Download v4.8.8](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.8) · [完整说明 / Full README](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/tools/DeveloperTools/README.md)

## 中文

开发者工具是一个独立的小程序，帮助开发者、Mod 作者和翻译者查看集成化 Mod 管理器的数据。它的版本号和主程序相同。从 4.8.3 起，每次发布都附带单独的附件 `Integrated_Mod_Manager_Developer_Tools-vX.Y.Z.zip`。日常使用不需要它。

**安装和打开**

- 把压缩包解压到主程序所在的文件夹（有 `IntegratedModManager.exe` 的那个），会生成一个 `DeveloperTools` 文件夹。
- 之后可以从两个地方打开它：
  - 主程序的“设置 → 诊断与问题报告 → 开发者工具”；
  - 命令面板（Ctrl+K）里的“打开开发者工具”。
- 还没安装时，这两个入口会打开发布页。
- 也可以把它放在任何地方单独运行，然后在界面上选择主程序的数据文件夹（`WinUI3`）。
- 软件自动更新只更新主程序，不会下载或更新开发者工具。

**能做什么**

| 页面 | 作用 |
| --- | --- |
| 概览 | 版本、仓库数量、占用空间、关键文件和运行环境。 |
| 仓库 | 检查文件夹、启动器和部署方式是否一致。 |
| 状态记录 | 检查复制记录、状态槽位和失效的目录链接。 |
| 日志 | 合并、筛选和跟随日志。 |
| 缓存 | 查看缓存大小。在线缓存和 GameBanana 登录在确认后可以清除，但只能在主程序关闭时清除。 |
| Mod 按键 | 给 Mod 作者：快捷键页和浮窗会从一个 Mod 读到哪些按键，以及哪些按键不能发送、为什么。 |
| 翻译检查 | 给翻译者：找出缺少的键、多余的键、主程序无法填入的占位符和空文字。 |
| 文件 | 以文字查看设置文件和日志。 |
| 诊断 | 导出去除隐私信息的诊断报告。 |

开发者工具默认只读：它不修改主程序的设置、仓库或 Mod，也不运行命令，不碰游戏，不上传任何内容。

## English

The Developer Tools are a small standalone app that helps developers, Mod authors and translators look at Integrated Mod Manager's data. They carry the app's version number. From 4.8.3 on, every release has them as a separate asset, `Integrated_Mod_Manager_Developer_Tools-vX.Y.Z.zip`. You don't need them for everyday use.

**Install and open**

- Extract the ZIP into the app's folder (the one with `IntegratedModManager.exe`). It creates a `DeveloperTools` folder.
- You can then open them from two places:
  - the app's Settings → Diagnostics and issue report → **Developer Tools**;
  - **Open Developer Tools** in the command palette (Ctrl+K).
- Before they are installed, both open the release page.
- They also run on their own from anywhere. Then choose the app's data folder (`WinUI3`) in the tools.
- The app's updater updates only the app. It never downloads or updates the Developer Tools.

**What they do**

| Page | What it does |
| --- | --- |
| Overview | Version, repositories, storage, key files and runtime. |
| Repositories | Checks that folders, launchers and the deployment mode agree. |
| State records | Checks copy records, state slots and broken directory links. |
| Logs | Merges, filters and follows the logs. |
| Caches | Shows cache sizes. Online caches and the GameBanana sign-in can be cleared after a confirmation, but only while the app is closed. |
| Mod keys | For Mod authors: which keys the Shortcuts page and overlay read from a Mod, and which keys can't be sent and why. |
| Translations | For translators: missing keys, extra keys, placeholders the app can't fill, and empty texts. |
| Files | Shows the settings files and logs as text. |
| Diagnostics | Exports a sanitized diagnostic report. |

The tools are read-only by default. They don't change the app's settings, repositories or Mods, run no commands, never touch a game and upload nothing.
