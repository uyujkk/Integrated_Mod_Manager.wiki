# Integrated Mod Manager Wiki

这里是 Integrated Mod Manager 的 Wiki 导航页。正式版使用说明与历史实验记录已经分开：普通用户应优先阅读正式版文档，实验页面仅用于研究、复核和代码追溯。

This is the navigation hub for the Integrated Mod Manager Wiki. Supported release documentation is separated from historical experiments. Regular users should start with the stable documentation; experiment pages are for research, review, and source history only.

## 当前正式版本 / Current Stable Release

**v3.9.0** 是当前正式版本。官方入口为 `IntegratedModManager.exe`。

**v3.9.0** is the current stable release. The official entry point is `IntegratedModManager.exe`.

- [下载最新版 / Download the latest release](https://github.com/uyujkk/Integrated_Mod_Manager/releases/latest)
- [[中文：v3.9.0 正式版|正式版-v3.9.0]]
- [[English: Stable v3.9.0|Stable-Release-v3.9.0]]
- [中文详细用户手册](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C.zh-CN.md)
- [Complete English User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/User-Guide.en.md)

## 支持范围 / Support Boundary

| 内容 / Area | 正式支持 / Status |
| --- | --- |
| 多仓库、复制部署、配置方案、在线浏览与更新 | Supported |
| 可选 Windows 目录联接部署 | Supported; only preserves writes made inside the linked Mod folder |
| Mod `.ini` 快捷键只读识别与可读说明 | Supported, with defensive parsing limits |
| 最小化到系统托盘、响应式界面、v3.9.0 自动更新 | Supported |
| 任意第三方 Mod 内部 `$变量` 的通用自动恢复 | **Not supported** |
| 游戏进程内存读写、DLL 注入、反作弊绕过 | **Not implemented** |

目录联接解决的是“复制后配置写不回仓库”的文件同步问题。它不等同于恢复 EFMI 根目录的 `d3dx_user.ini`，也不能恢复只存在于游戏进程内存中的状态。

Directory junctions solve file synchronization for data written inside a Mod folder. They do not restore EFMI's root-level `d3dx_user.ini` or state that exists only in game memory.

## 实验归档 / Experiment Archive

v3.8.1–v3.8.2 的三条跨 Mod 内部状态路线已经作为独立 `archive/...` 分支保存。它们没有合并进 `main`，没有标签或 Release，也不会被自动更新下载。

The three v3.8.1–v3.8.2 cross-Mod internal-state approaches are preserved on separate `archive/...` branches. They are not merged into `main`, have no tag or Release, and are not delivered by automatic updates.

- [[中文实验归档索引|实验归档索引]]
- [[English Experiment Archive|Experiment-Archive-Index]]
- [[中文实验结论|跨-Mod-状态实验]]
- [[English Experiment Conclusions|Cross-Mod-State-Experiments]]
- [[中文详细开发记录|v3.8.1-到-v3.8.2-实验开发记录]]
- [[Detailed English Development Notes|v3.8.1-to-v3.8.2-Experiment-Development-Notes]]

## 项目入口 / Project Links

- [Source repository](https://github.com/uyujkk/Integrated_Mod_Manager)
- [Documentation center](https://github.com/uyujkk/Integrated_Mod_Manager/tree/main/docs)
- [Release history / 更新日志](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)
- [Issues](https://github.com/uyujkk/Integrated_Mod_Manager/issues)
- [Security policy](https://github.com/uyujkk/Integrated_Mod_Manager/security/policy)
