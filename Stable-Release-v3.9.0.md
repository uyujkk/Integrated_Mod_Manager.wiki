# Stable Release v3.9.0

> Historical page: original version facts are retained. Current stable 4.0.0 supports targeted offline combination/state restoration; see [[Home]] and [[Preset guide|Combination-and-State-Presets-v4.0]]. Universal live-state experiments are not re-enabled.

> This page describes released functionality only. The v3.8.1–v3.8.2 cross-Mod internal-state experiments are not part of v3.9.0.

## Download and Start

1. Open the [latest GitHub Release](https://github.com/uyujkk/Integrated_Mod_Manager/releases/latest).
2. Download `Integrated_Mod_Manager-v3.9.0.zip` and its `.sha256` file.
3. Extract the complete archive to a writable folder; do not run it inside the ZIP.
4. Start `IntegratedModManager.exe` from the package root.

The package temporarily retains `ModFolderCopier.exe` only for the v3.8.5-to-v3.9.0 automatic-update transition. Users should launch the new official entry point.

## v3.9.0 Highlights

- Redesigned dashboard, repository workspace, online browser, update, and settings pages with wide, split, and compact layouts.
- Per-repository Mod library, target directory, launcher, and online-source settings.
- Optional minimize-to-tray behavior with basic repository, Mod-count, source, and version information.
- Read-only discovery of `[Key...]` sections in Mod `.ini` files, with more readable action descriptions in the current application language.
- No fixed ten-row shortcut editor limit; defensive scan limits remain to protect the interface from abnormal input.
- Completed Arknights: Endfield GameBanana, Wiki, and online character-directory presets.
- Fixed crashes in archive selection and unstable download-progress reporting.
- Retained safe archive validation, directory-junction deployment, rollback backups, and application updates.

## Directory-Junction Boundary

A directory junction makes the loader target and the library Mod point to one physical directory. If the loader writes configuration inside the Mod folder, that write remains in the library.

It does not guarantee preservation or restoration of:

- EFMI's root-level `d3dx_user.ini`;
- variables that exist only in game memory;
- hotkey, command-chain, or runtime-calculation results that are never written to disk;
- arbitrary third-party Mod `$variables`.

## Documentation

- [Quick Start](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/Quick-Start.en.md)
- [Complete User Guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/User-Guide.en.md)
- [v3.9.0 Release Report](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/%E6%9B%B4%E6%96%B0%E6%8A%A5%E5%91%8A.md)
- [Full Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)
- [[Experiment Archive|Experiment-Archive-Index]]

## Safety Notice

The project does not read or write game-process memory, inject DLLs, bypass anti-cheat, payments, subscriptions, CAPTCHAs, or restrictions set by Mod authors. XXMI/EFMI and third-party Mods remain third-party game-modification environments. Users must follow the rules of the game, platform, and Mod authors.
