# Install or Upgrade to v4.6.0

> The same steps apply to 4.6.1; use `Integrated_Mod_Manager-v4.6.1.zip` and its checksum.

[[中文|升级到-v4.6.0]] · [[Home]] · [[Features and known issues|Stable-Release-v4.6.0]] · [Download](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.6.0)

## New Installation

1. Use Windows 10 1809 or later, x64, with the .NET 8 x64 runtime. The package bundles the Windows App SDK; normal use does not require the SDK or Visual Studio.
2. Download `Integrated_Mod_Manager-v4.6.0.zip` and `Integrated_Mod_Manager-v4.6.0.zip.sha256`, then verify them below.
3. Fully extract into a new writable folder, keep the directory structure, and run the root `IntegratedModManager.exe`. Do not copy only the EXE or run inside the ZIP.
4. Create or edit a repository on the Dashboard. The Repositories page then shows a **Get started** card with the remaining steps: choose the game, set the Mod repository folder, set the deploy target.

## From an Older Stable Release

1. Close the manager and back up its entire folder. For state presets, also back up the Mod library, target Mods directory and active `d3dx_user.ini`.
2. In the old app, open Settings → **Project Links and App Version**, click **Check App Updates** and confirm 4.6.0. The 4.5.2 → 4.6.0 updater flow has an isolated upgrade record; check other old versions individually.
3. Alternatively, extract the full ZIP over the old folder, or into a new one and copy `WinUI3/config.ini`, `WinUI3/beta-shell.json` and any needed `cache` and `backups` with both apps closed. Don't let two managers operate on the same target.
4. On first start a "New in 4.6.0" dialog lists the changes once. Check paths, deployment mode, character multi-select, presets, the parameter file and input settings.

## From a Local Preview

Local preview builds (for example 4.5.0-preview and 4.5.2-preview.1) have app self-update off, so they can't update in the app, and before 4.6.0 they also saved the update settings as off.

1. Download the full 4.6.0 ZIP.
2. Quit the manager completely, including the tray icon.
3. Extract the ZIP over the preview's folder. The package has no configuration, repositories or backups, so those are kept.
4. Start 4.6.0, open Settings → **Project Links and App Version**, turn on **Check for app updates at startup** and pick an **App update interval**, or click **Check App Updates**.

From 4.6.0 on, running a preview build no longer changes these two settings.

## Where Things Moved

| Before (4.5) | In 4.6 |
| --- | --- |
| Avatar button and multi-select toggle above the character list | **More** above the list, or right-click a character |
| Source link above the details | **Source** row in the details table, with an edit button |
| Download tasks only on the Updates page | Also under **Downloads** at the foot of the navigation |
| Online **View details** side panel | Click a card: a drawer opens on the right |
| "Floating panel" button on the Shortcuts page | **Open** in the **In-game overlay** module header |
| `Ctrl+U` described as checking app updates | `Ctrl+U` opens the Updates page; app updates are in Settings |

## Verify the Download

In the download directory:

```powershell
Get-FileHash -LiteralPath .\Integrated_Mod_Manager-v4.6.0.zip -Algorithm SHA256
Get-Content -LiteralPath .\Integrated_Mod_Manager-v4.6.0.zip.sha256
```

Both hash and filename must match the checksum file.

If upgrading fails, keep the old version, settings and logs, then try a full extraction in a new folder. Don't delete settings to troubleshoot. Redact private paths and parameter contents before reporting problems.

[Release notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.6.0.md) · [Upgrade verification](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/verification/v4.6.0.md) · [User guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/guides/en/User-Guide.md)
