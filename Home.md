# 跨 Mod 状态实验 / Cross-Mod State Experiments

本 Wiki 独立记录 Integrated Mod Manager 基于 v3.8.0 原始软件开展的跨 Mod 内部状态保存研究。它不替代项目 README，也不把未完成的实验功能描述为正式能力。

This wiki independently documents the cross-mod internal-state persistence research conducted from the original Integrated Mod Manager v3.8.0 baseline. It does not replace the project README or present unfinished prototypes as released functionality.

## 当前结论 / Current Conclusion

> **对任意第三方 XXMI / EFMI Mod 的内部 `$变量` 进行通用、自动、可靠的跨 Mod 保存与恢复，现阶段暂时无法实现。**
>
> **Universal, automatic, and reliable persistence of internal `$variables` across arbitrary third-party XXMI / EFMI mods is temporarily infeasible.**

v3.8.1 的整文件热覆盖、变量合并与双 F10 桥接，以及 v3.8.2 的 EFMI 常驻控制器都是未发布实验，不包含在 v3.8.5 安装包中。

The v3.8.1 whole-file hot replacement, variable merge and two-F10 bridge, plus the v3.8.2 EFMI resident controller, were unreleased experiments and are not included in the v3.8.5 package.

## v3.8.5 已实现的范围 / What v3.8.5 Implements

- 可选的 Windows 目录联接部署，让加载器和仓库访问同一份 Mod 目录。
- Preserves configuration files that the loader actually writes inside the linked mod folder.
- 同一角色链接另一个 Mod 时，安全断开之前的受管目录联接。
- Retains the original copy-deployment mode.
- 不恢复 EFMI 根目录的 `d3dx_user.ini`，也不处理仅存在于游戏进程内存中的状态。
- Does not read or write game-process memory, inject DLLs, press F10 automatically, or bypass anti-cheat systems.

## 选择语言 / Choose a Language

- [[中文完整报告|跨-Mod-状态实验]]
- [[Complete English Report|Cross-Mod-State-Experiments]]

## 项目链接 / Project Links

- [Integrated Mod Manager repository](https://github.com/uyujkk/Integrated_Mod_Manager)
- [v3.8.5 Release](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v3.8.5)
- [Source conclusion document](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/%E8%B7%A8Mod%E7%8A%B6%E6%80%81%E4%BF%9D%E5%AD%98%E8%AF%95%E9%AA%8C%E7%BB%93%E8%AE%BA.md)
- [CHANGELOG](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/CHANGELOG.md)
