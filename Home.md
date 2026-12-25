# Integrated Mod Manager Wiki

当前正式版 / Current stable: **[v5.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v5.0.0)**

> [!IMPORTANT]
> **还在用 4.9.0 或更早版本的话，请尽快升级。** 旧版本有会误删、覆盖或损坏文件的问题，4.9.1 起已修复，5.0.0 也包含这些修复。在软件内更新时，请不要在更新过程中关机或强制结束程序，也可以用安装版覆盖安装。
>
> **Still on 4.9.0 or earlier? Please upgrade soon.** Those versions have problems that can delete, overwrite or damage files. They are fixed since 4.9.1, and 5.0.0 includes the fixes. When updating in the app, do not shut down or force-close the program during the update; you can also install over it with Setup.

用于 Windows 的 Mod 仓库、部署、浏览下载与预设管理工具。可以运行安装版 `Integrated_Mod_Manager-Setup-vX.X.X.exe`（只为当前账户安装，不需要管理员权限），也可以用免安装的 ZIP：完整解压并保留 `WinUI3` 目录，使用根目录 `IntegratedModManager.exe` 启动。需要 Windows 10 1809 或更高版本、x64 和 .NET 8 x64 运行时。

A Windows tool for Mod repositories, deployment, browsing, downloads and presets. Run the installer `Integrated_Mod_Manager-Setup-vX.X.X.exe` (per-user, no administrator rights), or use the portable ZIP: fully extract it, keep `WinUI3`, and run the root `IntegratedModManager.exe`. Requires Windows 10 1809 or later, x64, and the .NET 8 x64 runtime.

## 开始使用 / Get Started

| 内容 / Topic | 中文 | English |
| --- | --- | --- |
| 当前版本、安装升级与已知问题 / Release, install, upgrade and known issues | [5.0.0 正式版](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/正式版-v5.0.0) | [Stable 5.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Stable-Release-v5.0.0) |
| 快速上手 / Quick start | [快速上手](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/快速上手.md) | [Quick Start](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Quick-Start.md) |
| 完整说明 / Full guide | [用户手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/用户手册.md) | [User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/User-Guide.md) |
| 仓库、组合与单 Mod 状态 / Repository, combinations and single-Mod state | [组合与状态预设](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/组合与状态预设-v4.5) · [状态槽位](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/状态槽位.md) · [组合预设](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/组合预设.md) | [Combination and State Presets](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Combination-and-State-Presets-v4.5) · [State Slots](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/State-Slots.md) · [Combination Presets](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Combination-Presets.md) |
| 快捷键、浮窗、轮盘与角色识别 / Shortcuts, overlay, wheel and character recognition | [快捷键与浮窗](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/快捷键与浮窗.md) | [Shortcut Panel and Overlay](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Shortcut-Panel.md) |
| 在线浏览与下载 / Browse and download | [浏览与下载](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/浏览与下载.md) | [Browse and Download](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Browse-and-Download.md) |
| 开发者工具（单独下载）/ Developer Tools (separate download) | [开发者工具](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Developer-Tools#中文) | [Developer Tools](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Developer-Tools#english) |
| 内置终末地启动 / Integrated Endfield launch | [终末地启动](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/zh-CN/终末地启动.md) | [Endfield Launch](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/Endfield-Launch.md) |

[下载 / Download](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v5.0.0) · [软件结构 / Software structure](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/development/Software-Structure.md)

## 5.0 新增 / What's New in 5.0

- **在游戏里换 Mod**：浮窗分成“模组”“预设”“快捷键”三页，可以启用、停用、替换、逐个切换、恢复原皮和撤销，用的是和主窗口一样的检查和备份。
- **选择轮盘**：按住一个键，在鼠标周围选 Mod、搭配或 Mod 的预设，松开就换上；可以用鼠标侧键。
- **换好就能看到**：终末地里可以自动刷新游戏；让加载器缓存着色器后，切换从好几秒降到约 1 秒（一台电脑上的结果）。
- **搭配和随机换装**：把一个角色的衣服、武器和特效存成一套；随机换一套，或让它定时、在启动时、角色出场时自动换。
- **浮窗外观**：硬朗工业、毛玻璃、精致层次、重工科幻四种风格，轮盘可以调透明，浮窗还能收成一行或一个悬浮球。
- **角色识别**：终末地里看队伍栏就知道主控是谁，不用框选；其他游戏先看名字再比对图片。识别更快，支持 HDR 显示器，可以锁定当前角色。

- **Switching Mods in the game:** the overlay has the pages **Mods**, **Presets** and **Keys**. It enables, disables, replaces and steps through Mods, brings back the original look and undoes, with the main window's checks and backups.
- **Selection wheel:** hold a key, choose a Mod, an outfit or one of a Mod's presets around the mouse, and release. Side buttons of the mouse work too.
- **Seeing the change:** in Endfield the game can refresh itself, and with the loader keeping its compiled shaders a switch went from several seconds to about one (on one computer).
- **Outfits and random Mods:** save a character's clothes, weapons and effects as one set; switch to a random Mod, or let one come on a timer, at the start or when a character comes into the field.
- **Looks:** the styles Industrial, Frosted glass, Refined and Heavy sci-fi, a wheel you can see through, and an overlay that shrinks to one row or to a ball.
- **Character recognition:** in Endfield the squad bar says who is controlled, with no region to select; elsewhere the name is read first and pictures are compared after that. It is faster, works on HDR displays and can be locked.

[5.0.0 完整更新说明 / Full release notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v5.0.0.md) · [验证范围 / Verification scope](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v5.0.0.md)

## 版本历史 / Version History

| 版本 / Version | 主要内容 | Highlights | 说明 / Notes |
| --- | --- | --- | --- |
| **5.0.0** | 在游戏里换 Mod：三页浮窗、选择轮盘、自动刷新、搭配、随机换装、四种浮窗风格和悬浮球 | Switching Mods in the game: an overlay with three pages, a selection wheel, automatic refresh, outfits, random Mods, four overlay styles and a ball | [5.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v5.0.0.md) |
| **4.9.1** | 重要安全更新：删除和撤销只作用于确认过的文件夹，不再把你的文件夹当成管理器的副本，设置不再被清空，应用更新被打断后可以还原 | Important security update: deleting and undoing act only on confirmed folders, your folders are no longer taken for the manager's copies, settings are no longer emptied, and a cut-off app update is put back | [4.9.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.9.1.md) |
| **4.9.0** | 浮窗角色识别（新功能）、更大的浮窗图片和导览、更好的 Mod 预览图、批量检查更新 | Character recognition in the overlay (new), larger overlay pictures and a tour, better Mod previews, batched update checks | [4.9.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.9.0.md) |
| **4.8.11** | 在线页更流畅、Mod 详情不等翻译、下载时仓库页可用、不再误报 3DMigoto 冲突、终末地 Mod 兼容性检查 | Smoother Online page, Mod details without waiting for translation, Repositories usable during downloads, no false 3DMigoto conflicts, Endfield Mod compatibility check | [4.8.11](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.11.md) |
| **4.8.10** | 网络代理设置（系统代理、自己填写或不用代理）和连接测试 | Network proxy setting (system, your own or none) with a connection test | [4.8.10](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.10.md) |
| **4.8.9** | 修复在线页按更新时间排序、绝区零角色列表恢复完整、补上小刻和米米诺、角色 A–Z 排序 | Online sort by update time fixed, complete Zenless Zone Zero character list, Kay and Mimino, A–Z character sort | [4.8.9](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.9.md) |
| **4.8.8** | 按用户安装的 exe 安装版、更小的 ZIP、柔和的边缘和简短的切换动画 | Per-user exe installer, smaller ZIP, soft edges and short page transitions | [4.8.8](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.8.md) |
| **4.8.7** | 功能搜索改用 Windows 11 磁贴，从左下角弹出 | Windows 11 tiles in the feature search, opening from the bottom-left | [4.8.7](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.7.md) |
| **4.8.6** | 功能更好找：右键操作有了按钮、能列出全部功能的搜索、上手清单 | Easier-to-find features: buttons for right-click actions, a search over every feature, First steps | [4.8.6](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.6.md) |
| **4.8.5** | 用目录联接部署的 Mod 可以正常关闭 | Mods deployed with directory junctions can be turned off again | [4.8.5](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.5.md) |
| **4.8.4** | 在线页筛选标签、更清楚的按钮和分类 | Online filter chips, clearer buttons and categories | [4.8.4](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.4.md) |
| **4.8.3** | 启动更快，开发者工具单独下载 | Faster startup, Developer Tools as a separate download | [4.8.3](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.3.md) |
| **4.8.2** | 浮窗重新设计、在 GameBanana 上点赞、切页更快 | Redesigned overlay, liking Mods on GameBanana, faster page switching | [4.8.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.2.md) |
| **4.8.1** | GameBanana 分类浏览、跨页排序 | GameBanana categories, sorting across pages | [4.8.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.1.md) |
| **4.8.0** | 全部页面重新设计、五处数据安全修复 | Every page redesigned, five data-safety fixes | [4.8.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.8.0.md) |
| **4.7** | 预设图片、浮窗外观、方案分享、其他游戏、“默认”槽位；4.7.1–4.7.3：.NET 8 更新器、更稳定的角色列表、俄语界面 | Preset pictures, overlay looks, sharing presets, other games, Default slots; 4.7.1–4.7.3: .NET 8 updater, sturdier character lists, Russian interface | [4.7.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.7.0.md) · [4.7.3](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.7.3.md) |
| **4.6** | 全部页面重新设计、Ctrl+K 命令面板；4.6.1：新 Mod 自动有“默认”槽位 | Every page redesigned, Ctrl+K command palette; 4.6.1: Default slots for new Mods | [4.6.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.6.1.md) · [4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.6.0.md) |
| **4.5** | 角色头像、一个角色启用多个 Mod、单 Mod 状态槽位、F10 热应用 | Character avatars, several Mods per character, single-Mod state slots, F10 hot apply | [4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.5.2.md) · [4.5.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.5.0.md) |
| **4.4** | Mod 快捷键面板与置顶浮窗、跟随出场角色、更新器支持超长路径 | Mod shortcut panel and overlay, following the active character, long-path updates | [4.4.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.4.0.md) |
| **4.3** | 内置终末地启动、INI 冲突提示、Mod 更新提醒 | Integrated Endfield launch, INI conflict warnings, Mod update notifications | [4.3.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.3.1.md) |
| **4.2** | 下载任务中心、作者收藏、批量标签与保存筛选 | Download task center, saved authors, batch tags and saved filters | [4.2.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.2.0.md) |
| **4.1** | 组合包导出与安装、仓库扫描提速 | Portable combination bundles, faster repository scanning | [4.1.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v4.1.0.md) |
| **3.9** | 界面重构、由 [CaramelizedCUDA](https://github.com/CaramelizedCUDA) 贡献的 Bandizip 备用解压（[PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)）、独立开发者工具 | Redesigned interface, Bandizip fallback by [CaramelizedCUDA](https://github.com/CaramelizedCUDA) ([PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)), standalone Developer Tools | [3.9.5](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/v3.9.5.md) |

完整历史 / Full history: [更新日志 / Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

<details>
<summary>4.7–4.8.11 每个版本的说明 / What each 4.7–4.8.11 release changed</summary>

- **4.8.11**：在线页更流畅：请求使用压缩，连接 10 秒连不上就放弃，图片同时最多下载 6 张且详情大图优先，最近显示过的图片留在内存里，压缩包下载 45 秒收不到数据就结束而不是一直卡住。Mod 详情先显示原文，译文随后替换；翻译服务连不上时，第一次失败就停止翻译剩下的内容。后台下载在线 Mod 时，仓库页仍能正常使用，下载完成不会跳到它的角色，角色列表停在原来的位置。同时启用多个含有 `merged.ini` 这类通用文件名的 3DMigoto Mod，不再要求确认冲突。终末地仓库的“检查终末地 Mod 兼容性”列出需要更新 EFMI 或 XXMI DLL、使用旧匹配写法或缺少 RabbitFX 的 Mod，不修改任何文件。
- **4.8.10**：“设置 › 网络”决定软件怎样联网：“使用系统代理”（默认，和以前一样）、“使用此代理”（填写 `http://地址:端口` 或 `socks5://地址:端口`，不支持用户名和密码）或“不使用代理”。适用于在线页和图片、软件更新、角色列表、翻译和 Mod 下载，从下一次请求起生效，GameBanana 页面在下次打开时采用。“测试连接”会连接 GitHub、GameBanana 和终末地官网，显示每个用了多久或失败的原因。
- **4.8.9**：在线页的“按更新时间排序”改用 GameBanana 的“最近修改”顺序，不再漏掉 Mod（终末地 Skins 下的 Enemies 原来两个 Mod 一个都不显示），并按卡片上的日期排列。终末地的角色列表补上小刻和米米诺，以前缓存的名单也会补上内置名单里新加的角色。“按角色浏览”标题旁的 **A–Z** 按名称排序角色（中文按拼音），选择会记住，收藏的角色仍在最前。角色栏里的“全部 Skins”去掉了，子分类标签里的“全部”是同一个范围。GameBanana 把绝区零的三个角色放进一个分组后，角色列表只剩这三个角色的分类，现在恢复完整。
- **4.8.8**：除了免安装的 ZIP，新增安装版 `Integrated_Mod_Manager-Setup-v4.8.8.exe`：只为当前 Windows 账户安装，不需要管理员权限，不能装在 Program Files（软件会写入自己的文件夹），装在旧版本上会清理旧文件，可以在 Windows 设置 › 应用里卸载，设置、缓存、备份和日志会保留。ZIP 从 46.5 MB 减到约 38 MB：只带“开始使用”指南、许可说明和本版更新说明，用户手册留在网上。滚动区域还有内容的一边会渐隐，页面和视图切换时快速淡入并轻微上移（打开“减少动效”时关闭），变宽的滚动条有浅色轨道，在线列表较宽的行把统计数字排成对齐的几列。
- **4.8.7**：功能搜索（Ctrl+K）保留开始屏幕式布局，磁贴改成 Windows 11 风格：半透明卡片、按页面着色的小图标，背景是一层较薄的亚克力，后面的页面模糊地透出来。打开时从左下角展开，磁贴一列一列地滑入。一个功能第一次选中时带你看位置，之后再选就直接使用（按下按钮、展开分组或列表、切换视图），会改动数据的功能只移焦点。Tab 在分组之间切换；指引框会等折叠分组展开完，并跟着页面移动。
- **4.8.6**：功能更好找。原来只能右键的操作有了按钮（选中角色后的头像、重命名、打开文件夹和“可同时启用多个”；在线页的“加入稍后下载”和“收藏作者”；更新页每行的“打开文件夹”）。搜索（Ctrl+K）知道 82 个功能和它们的位置，默认像开始屏幕一样按页面排成磁贴，选中一个就带你到那里并框出位置（“设置 › 搜索显示方式”可以改成简略列表）。新安装后仪表板有会自动打勾的“上手清单”，取代了引导弹窗；每页第一次打开时有一条提示；标题栏的 ? 打开当前页的使用说明。
- **4.8.5**：修复版本。用目录联接部署的 Mod 可以正常关闭了（以前总提示仓库和加载器文件夹重叠）：只删除联接本身，同名但指向别处的链接会先询问。仓库文件夹本身是联接或符号链接时，关闭 Mod、同角色切换和组合预设都能认出管理器自己的链接。Windows App SDK 更新到 1.7.260224002。
- **4.8.4**：在线页改版：搜索框下方一行列出正在用的筛选，每个筛选一个可以单独移除的标签，“全部清除”连分类和排序一起恢复；“显示”“作者与收藏”“下载选项”按钮写明用途，工具栏和翻页的每个按钮都有提示文字和读屏名称；子分类改为第一个是“全部”的标签行，放不下时出现 ‹ › 箭头，窗口较窄时一级分类收进“分类：X ▾”下拉菜单。
- **4.8.3**：启动更快：Mod 工作区和在线页改为第一次打开时才创建，停在其他页时启动快约 130 毫秒，第一次打开 Mod 工作区多等约 80 毫秒。开发者工具改为单独下载，可从设置或命令面板打开。主窗口拆成独立的部分，界面测试从 79 个增加到 121 个。
- **4.8.2**：游戏内浮窗重新设计：带状态圆点的标题栏，在浮窗里选择目标窗口和开关发送，键帽式按键，高度跟随内容、可调大小、按显示器记住位置并贴边，⋯ 菜单，跟随应用主题。在线页 Mod 详情的爱心按钮可在管理器里打开 GameBanana 页面点赞，设置里可清除这份登录。设置页分组不再跳动，“新功能”和更新说明新增 Discord 按钮，切页更快。
- **4.8.1**：在线页按 GameBanana 分类浏览，跨页按点赞、下载量和更新时间排序；修复在线页重复加载和拖拽最大化黑屏。
- **4.8.0**：全部页面重新设计（导航栏和标题栏搜索、卡片式仪表盘与设置、带命令栏的 Mod 工作区、带抽屉的在线页、三个视图的更新页、一列卡片的快捷键页、更清楚的对话框），并修复五处可能误删文件或留下失效链接的问题。
- **4.7**：预设图片与图片切换、浮窗外观、鼠标穿透和自动对比度、不含 Mod 文件的方案分享、首次安装选择语言和游戏、每个 Mod 的“默认”槽位、批量操作；4.7.1–4.7.3 带来 .NET 8 更新器、更稳定的在线角色列表和俄语界面。
- **4.8.11:** The Online page is smoother: requests use compression and give up a connection after 10 seconds, at most 6 images download at once with the large preview in details first, recent images stay in memory, and an archive download that receives nothing for 45 seconds fails instead of hanging. Mod details open with the original text and the translation follows; when the translation service cannot be reached, the first failure stops the rest. While online Mods download, the Repositories page keeps working, a finished download no longer jumps to its character, and the character list keeps its scroll position. Turning on several 3DMigoto Mods that share generic file names such as `merged.ini` no longer asks to confirm a conflict. In an Endfield repository, **Check Endfield Mod compatibility** lists Mods that need a newer EFMI or XXMI DLL, use the old matching form or miss RabbitFX, without changing any file.
- **4.8.10:** Settings › Network chooses how the app reaches the internet: **Use the system proxy** (the default, as before), **Use this proxy** with `http://host:port` or `socks5://host:port` (no user name or password), or **No proxy**. It covers the Online page and its images, app updates, character lists, translations and Mod downloads, applies from the next request, and reaches the GameBanana page the next time it opens. **Test connection** tries GitHub, GameBanana and the official Endfield site and shows the time or the reason for each.
- **4.8.9:** Sort by updated time on the Online page asks GameBanana for the latest-modified order, so it no longer leaves Mods out (Endfield's Skins › Enemies showed none of its two) and follows the dates on the cards. Endfield's character list gains Kay and Mimino, and a list cached earlier picks up characters added to the built-in list. An **A–Z** button beside Browse by character sorts the characters by name (pinyin in Chinese) and is remembered; favorites stay first. The rail's All Skins entry is gone, since All among the subcategory chips shows the same Mods. Zenless Zone Zero's character list is complete again after GameBanana grouped three of its characters.
- **4.8.8:** An installer, `Integrated_Mod_Manager-Setup-v4.8.8.exe`, besides the portable ZIP: it installs for your Windows account only, without administrator rights, refuses Program Files (the app writes to its own folder), cleans up files an older version had, and uninstalls from Windows Settings › Apps while keeping settings, caches, backups and logs. The ZIP is about 38 MB instead of 46.5 MB: it carries only the start guide, the licensing notes and the current release notes, and the guides stay online. Scrolling areas fade out at an edge with more content, pages and views come in with a short fade and rise (off with reduced motion), widened scroll bars get a light track, and wide rows of the Online list line up their stats in columns.
- **4.8.7:** the feature search (Ctrl+K) keeps its start-screen layout with Windows 11 tiles: translucent cards with a page-coloured icon over a thin acrylic backdrop that shows the page blurred. It opens from the bottom-left, the tiles sliding in column by column. The first pick of a feature shows where it is; after that a pick uses it (presses the button, opens the group or list, switches the view), while features that change data only get the focus. Tab moves between groups, and the guide ring waits for folded groups and follows the page.
- **4.8.6:** features are easier to find. Actions that were only in right-click menus have buttons (the selected character's avatar, rename, folder and Several at once; save for later and save author on the Online page; an open-folder button on each Updates row). The search (Ctrl+K) knows 82 features and where they are; by default it opens like a start screen of tiles grouped by page, and picking one takes you to the place and outlines it (Settings › Search style switches to a brief list). After a first install the dashboard has a First steps card that ticks itself off, instead of a tips popup; each page shows one tip the first time; the ? in the title bar opens the guide for the page.
- **4.8.5:** a fix release. Mods deployed with directory junctions can be turned off again (before, it always said the repository and loader folders overlap): only the junction is removed, and a same-named link that points elsewhere asks first. When the repository folder is itself a junction or symbolic link, turning Mods off, switching Mods for the same character and combination presets recognise the manager's own links. The Windows App SDK moves to 1.7.260224002.
- **4.8.4:** a reworked Online page: a row under the search box lists the active filters as chips you can remove one at a time, and Clear all also resets the category and sort. The Show, Authors & saved and Download options buttons say what they do, and every toolbar and paging button has a tooltip and an accessible name. Subcategories are a row of chips with All first, with ‹ › arrows when they don't fit, and a narrow window folds the top-level categories into a Category: X ▾ drop-down.
- **4.8.3:** faster startup: the Mod workspace and the Online page are created the first time you open them, so starting on another page is about 130 ms faster, and the first visit to the Mod workspace takes about 80 ms longer. The Developer Tools are a separate download, opened from Settings or the command palette. The main window was split into its own parts, and UI tests grew from 79 to 121.
- **4.8.2:** a redesigned in-game overlay: a title bar with a status dot, the target window and a send switch in the overlay, key caps, a height that follows the content, resizing, a place remembered per display with edge snapping, a ⋯ menu, and the app's theme. The heart button in a Mod's details opens its GameBanana page inside the manager to like it, and Settings can clear that sign-in. Settings groups stay put, What's New and the release notes have a Discord button, and pages switch faster.
- **4.8.1:** GameBanana categories on the Online page, sorting across pages by likes, downloads and last updated, and fixes for an Online reload loop and a black area after drag-to-maximize.
- **4.8.0:** every page redesigned (navigation pane with title-bar search, card-based Dashboard and Settings, a Mod workspace with a command bar, an Online page with a drawer, Updates in three views, Shortcuts as one column of cards, clearer dialogs), and five fixes for problems that could delete the wrong files or leave broken links.
- **4.7:** preset pictures and switching by picture, overlay looks, click-through and automatic contrast, sharing a preset without Mod files, a language and game choice on first install, a Default slot for every Mod, and batch actions; 4.7.1–4.7.3 added a .NET 8 updater, more reliable online character lists and a Russian interface.

详细变化 / Details: [5.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v5.0.0/docs/releases/v5.0.0.md) · [4.9.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.1/docs/releases/v4.9.1.md) · [4.9.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.0/docs/releases/v4.9.0.md) · [4.8.11](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.11/docs/releases/v4.8.11.md) · [4.8.10](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.10/docs/releases/v4.8.10.md) · [4.8.9](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.9/docs/releases/v4.8.9.md) · [4.8.8](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.8/docs/releases/v4.8.8.md) · [4.8.7](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.7/docs/releases/v4.8.7.md) · [4.8.6](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.6/docs/releases/v4.8.6.md) · [4.8.5](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.5/docs/releases/v4.8.5.md) · [4.8.4](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.4/docs/releases/v4.8.4.md) · [4.8.3](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.3/docs/releases/v4.8.3.md) · [4.8.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.2/docs/releases/v4.8.2.md) · [4.8.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.1/docs/releases/v4.8.1.md) · [4.8.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.0/docs/releases/v4.8.0.md) · [4.7.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.0/docs/releases/v4.7.0.md) · [完整更新日志 / Full changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

</details>

## 界面 / Interface

截图来自 5.0.0 构建的独立副本和仓库自带的模拟测试数据（示例角色和测试 Mod、示例的状态槽位和组合预设、离线样例模式的在线页），不代表实机游戏验证。Screenshots come from an isolated copy of the 5.0.0 build with the repository's synthetic test data (a sample character and test Mods, sample state slots and combination presets, the Online page in its offline sample mode); they are not real-game validation.

![仪表板与上手清单 / Dashboard with First steps](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/dashboard-v5.0.0.png)

![Mod 工作区 / Mod workspace](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/repository-v5.0.0.png)

![功能搜索 / Feature search](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/feature-search-v5.0.0.png)

![在线页与详情 / Online page with details](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/online-details-v5.0.0.png)

<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/state-slots-v5.0.0.png" width="240" alt="状态槽位 / State slots">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/overlay-mods-v5.0.0.png" width="230" alt="游戏内浮窗 / In-game overlay">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/overlay-wheel-v5.0.0.png" width="330" alt="选择轮盘 / Selection wheel">

![组合预设 / Combination presets](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/combination-presets-v5.0.0.png)

![快捷键页 / Shortcuts page](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/shortcut-panel-v5.0.0.png)

![更新页 / Updates page](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/updates-v5.0.0.png)

## 功能与验证范围 / Features and Verification Limits

| 内容 / Area | 当前范围 / Current scope |
| --- | --- |
| 仓库、复制与联接、下载、更新、备份 / Repositories, deployment, downloads, updates, backups | 稳定功能 / Stable |
| 组合预设、恢复到加载器 / Combination presets and loader state restore | 稳定功能；匹配数值型 `global persist` / Stable for matching numeric `global persist` values |
| 4.8 界面 / 4.8 interface | 每一步都与改动前的构建对比整窗截图（中英俄 × 浅色、深色）；高对比度、讲述人和 Tab 顺序未逐页手动检查 / Whole-window screenshots compared with the previous build at every step (Chinese, English, Russian × light, dark); high contrast, Narrator and Tab order not checked page by page |
| 5.0.0 在游戏里换 Mod / 5.0.0 switching Mods in the game | Core 测试（2770 个）、全部界面测试和从 4.9.1 升级、回滚的演练已通过。维护者在终末地里试用过（目录联接部署，4K HDR 显示器），反馈基本正常，没有逐项记录；其他游戏、复制部署和长时间的定时换装没有在真实游戏里试过，发布前最后的几处修复也只有自动测试 / Core tests (2770), every UI test and an upgrade-and-rollback rehearsal from 4.9.1 passed. The maintainer used it in Endfield (directory junctions, a 4K HDR display) and reported basically no problems, without a record of each item; other games, copy deployment and long use of timed random Mods were not tried in a real game, and the last fixes before the release have automated tests only |
| 4.9.1 安全修复 / 4.9.1 security fixes | Core 测试（2471 个）、更新器测试（60 个）、编译好的更新器和启动器的跨进程检查，以及发布流程的全部界面测试和从 4.9.0 升级、回滚的演练已通过；没有在真实游戏和真实 Mod 库上逐一操作删除、撤销、恢复组合和更新替换，也没有在真实安装上做断电测试 / Core tests (2471), updater tests (60), a cross-process check with the built updater and launcher, every UI test in the release workflow and an upgrade-and-rollback rehearsal from 4.9.0 passed; deleting, undoing, restoring combinations and update replacement were not each tried on a real game and Mod library, and no power cut was tested on a real install |
| 4.9.0 浮窗角色识别、预览图与批量更新检查 / 4.9.0 overlay character recognition, previews and batched update checks | Core 测试（2227 个）、本机 40 个界面测试和发布流程的全部界面测试已通过；角色识别只用仿游戏界面的图片检查过，尚未在真实游戏中核对；导览和标签只在深色、中文下截图检查 / Core tests (2227), 40 local UI tests and every UI test in the release workflow passed; character recognition was checked only with pictures made to look like a game interface, not yet in a real game; the tour and labels were checked with screenshots only in the dark theme and Chinese |
| 4.8.11 在线页、下载时的仓库页与终末地兼容性检查 / 4.8.11 Online page, Repositories during downloads and Endfield compatibility check | 自动测试（包括本机模拟的服务器）和发布流程的界面测试已通过；没有在慢速网络或翻译服务连不上的真实网络下手动核对；兼容性检查没有截图检查 / Automated tests (including local stand-in servers) and the release workflow's UI tests passed; not checked by hand on a slow network or where the translation service cannot be reached; the compatibility check was not checked with screenshots |
| 4.8.10 网络代理设置 / 4.8.10 network proxy setting | 单元测试和本机模拟的代理已验证；没有用真实的代理服务器手动试过，只在深色主题和中文界面下截图检查 / Verified with unit tests and a local stand-in proxy; not tried by hand with a real proxy server, and checked with screenshots only in the dark theme and Chinese |
| 4.8.9 在线排序、角色列表与 A–Z / 4.8.9 Online sort, character lists and A–Z | 单元测试和真实网站检查（GameBanana、终末地官网）已验证，界面测试在 main 和发布流程中全部通过；A–Z 按钮、横向角色栏和绝区零的角色列表没有在运行的软件里查看 / Verified with unit tests and live-site checks (GameBanana, the official Endfield site), and the UI tests passed on main and in the release workflow; the A–Z button, the horizontal rail and Zenless Zone Zero's character list were not looked at in the running app |
| 4.8.8 安装版、更小的 ZIP 与柔和边缘 / 4.8.8 installer, smaller ZIP and soft edges | 安装、拒绝 Program Files、覆盖安装和保留数据的卸载由自动测试验证（本地和 GitHub Actions），界面测试在发布流程中全部通过；安装界面只手动看过第一页，柔和边缘只在深色主题下检查 / Installing, refusing Program Files, reinstalling and uninstalling with the data kept are verified by automated tests (locally and on GitHub Actions), and the UI tests passed in the release workflow; only Setup's first page was checked by hand, and the soft edges only in the dark theme |
| 4.8.7 Windows 11 磁贴与直接使用 / 4.8.7 Windows 11 tiles and direct use | 界面测试（全部 131 个通过）和英文深色截图已验证；浅色、高对比度和俄语界面未截图检查，82 个功能的直接使用没有逐个在真实使用中核对 / Verified with UI tests (all 131 passed) and English dark-theme screenshots; light, high contrast and Russian not checked with screenshots, and direct use not checked feature by feature in real use |
| 4.8.6 功能搜索、上手清单与页面提示 / 4.8.6 feature search, First steps and page tips | 界面测试（全部 129 个通过）和中文深色截图已验证；高对比度和俄语界面未截图检查 / Verified with UI tests (all 129 passed) and Chinese dark-theme screenshots; high contrast and Russian not checked with screenshots |
| 4.8.5 联接部署修复 / 4.8.5 junction fixes | 使用真实目录联接的自动测试已验证；尚未在真实游戏和 EFMI 加载器中核对 / Verified with automated tests on real directory junctions; not yet checked in a real game with the EFMI loader |
| 4.8.4 在线页 / 4.8.4 Online page | 界面测试和截图对照已验证（中英 × 浅色、深色 × 宽、窄窗口）；高对比度和俄语界面未截图检查 / Verified with UI tests and screenshot comparisons (Chinese, English × light, dark × wide, narrow); high contrast and Russian not checked with screenshots |
| 4.8.2 新浮窗 / 4.8.2 overlay | 测试窗口和合成数据已验证；尚未在真实游戏中核对 / Verified with a test window and synthetic data; not yet checked in a real game |
| 在线点赞 / Online likes | 离线样例页面已验证；尚未用真实账号验证登录和点赞 / Verified with offline sample pages; sign-in and liking not verified with a real account |
| 浮窗保存前发送 F10 / F10 before overlay capture | 模拟加载器已验证；尚无真实游戏自动化验证 / Simulated-loader verification; no automated real-game validation yet |
| 切换状态槽位（写入后发送 F10）/ Switching state slots (written, then F10) | 稳定功能（5.0 起不再标为实验）；能否生效取决于加载器和 Mod，不保证所有组合都兼容 / Stable, no longer marked experimental since 5.0; whether it takes effect depends on the loader and the Mod, and not every combination is guaranteed |
| 在线自动翻译 / Online auto-translation | 实验功能 / Experimental |
| 变体文件导入 / Variant-file import | 待验证；尚未使用真实导出文件验证 / Unverified with real exported files |
| 在线详情偶发闪退 / Occasional online-details crash | [#15](https://github.com/uyujkk/Integrated_Mod_Manager/issues/15) 仍未复现 / Still unreproduced |

**保存与恢复使用不同流程。** 浮窗保存前发送 F10，让加载器先落盘；普通离线恢复前应退出游戏和加载器。切换状态槽位会在发送 F10 时短暂把参数文件设为只读。终末地接收按键需要管理器以管理员身份运行。详见[[预设指南|组合与状态预设-v4.5]]。

**Capture and restore use different flows.** Overlay capture sends F10 to flush loader state. Exit the game and loader for ordinary offline restoration. Switching a state slot temporarily makes the parameter file read-only around F10. Endfield input requires an elevated manager. See the [[preset guide|Combination-and-State-Presets-v4.5]].

第三方 Mod 与加载器可能导致账号处罚；文件或模拟测试不构成所有游戏兼容、画面效果或账号安全保证。发布包整体按 **AGPL-3.0-only** 分发，源文件的单独授权范围见[许可证说明](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/LICENSING.md)。

Third-party Mods and loaders may lead to account penalties. File or simulated tests do not guarantee every game's compatibility, rendering or account safety. The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/LICENSING.md) for individual source licenses.

## 历史版本与实验 / History and Experiments

下列页面保留各版本当时的行为和结论；“不发送 F10”等描述适用于旧版。当前操作请使用上方的使用手册。

These pages preserve their original behavior and findings. Statements such as “does not send F10” describe older releases. Use the guides above for current operation.

- [[4.9.1 正式版|正式版-v4.9.1]] · [[Stable 4.9.1|Stable-Release-v4.9.1]]
- [[4.9.0 正式版|正式版-v4.9.0]] · [[Stable 4.9.0|Stable-Release-v4.9.0]]
- [[4.8.11 正式版|正式版-v4.8.11]] · [[Stable 4.8.11|Stable-Release-v4.8.11]]
- [[4.8.10 正式版|正式版-v4.8.10]] · [[Stable 4.8.10|Stable-Release-v4.8.10]]
- [[4.8.9 正式版|正式版-v4.8.9]] · [[Stable 4.8.9|Stable-Release-v4.8.9]]
- [[4.8.8 正式版|正式版-v4.8.8]] · [[Stable 4.8.8|Stable-Release-v4.8.8]]
- [[4.8.7 正式版|正式版-v4.8.7]] · [[Stable 4.8.7|Stable-Release-v4.8.7]]
- [[4.8.6 正式版|正式版-v4.8.6]] · [[Stable 4.8.6|Stable-Release-v4.8.6]]
- [[4.8.5 正式版|正式版-v4.8.5]] · [[Stable 4.8.5|Stable-Release-v4.8.5]]
- [[4.8.4 正式版|正式版-v4.8.4]] · [[Stable 4.8.4|Stable-Release-v4.8.4]]
- [[4.8.3 正式版|正式版-v4.8.3]] · [[Stable 4.8.3|Stable-Release-v4.8.3]]
- [[4.8.2 正式版|正式版-v4.8.2]] · [[Stable 4.8.2|Stable-Release-v4.8.2]]
- [[4.6.0 正式版|正式版-v4.6.0]] · [[Stable 4.6.0|Stable-Release-v4.6.0]] · [[升级到 4.6.0|升级到-v4.6.0]] · [[Upgrade to 4.6.0|Upgrade-to-v4.6.0]]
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

[Source](https://github.com/uyujkk/Integrated_Mod_Manager) · [Documentation](https://github.com/uyujkk/Integrated_Mod_Manager/tree/main/docs) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md) · [Verification](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v5.0.0.md) · [Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)

维护者 / Maintainer: uyujkk。感谢 / Thanks to [CaramelizedCUDA](https://github.com/CaramelizedCUDA) for the retained Bandizip fallback ([PR #4](https://github.com/uyujkk/Integrated_Mod_Manager/pull/4)). Developer Tools are a separate download with the app's version; see [[Developer Tools|Developer-Tools]].

