# Stable v4.8.3

[[中文|正式版-v4.8.3]] · [[Home]] · [Download v4.8.3](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.3)

> History: the current release is [[4.8.4|Stable-Release-v4.8.4]].

4.8.3 was the current release of the 4.8 series when this page was written. It follows 4.8.2; for the rest of the 4.8 series, see [[Stable 4.8.2|Stable-Release-v4.8.2]]. Original notes: [4.8.3](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.3/docs/releases/v4.8.3.md).

## What's new

- **Faster startup:**
  - The Mod workspace and the Online page are now created the first time you open them. If the app was last closed on the Dashboard, Settings, Updates or Shortcuts, startup no longer creates those two pages.
  - Measured on one computer with synthetic test data, from start until the main window shows (median of 7 runs):

    | Page the app opens on | 4.8.2 | 4.8.3 |
    | --- | --- | --- |
    | Dashboard | 1,030 ms | 900 ms |
    | Online page | 950 ms | 820 ms |
    | Mod workspace | 970 ms | 940 ms |

  - The first visit to the Mod workspace now has to create the page, so it takes about 80 ms longer (210 → 290 ms). Later visits are as fast as before.
- **Developer Tools as a separate download:**
  - From this release on, every release has `Integrated_Mod_Manager_Developer_Tools-v4.8.3.zip` beside the app's ZIP. You don't need it for everyday use.
  - The tools were rebuilt with the app's look, in Chinese, English and Russian.
  - They read the app's data without changing it.
  - See [[Developer Tools|Developer-Tools]].
- **Internal restructure:**
  - Installing, downloads, presets, state slots, shortcuts, the overlay, app updates and the tray moved out of the main window into their own parts. The main window's code went from about 10,400 lines to about 3,600.
  - There are no data format changes, and no behaviour changes are intended.
  - Before each move, new UI tests pinned what the app did. The number of UI tests grew from 79 to 121.

## Install and upgrade

- Download `Integrated_Mod_Manager-v4.8.3.zip` and the matching `.sha256` from the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.3).
- Fully extract it, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime.
- 4.x stable releases update in the app (Settings → app updates). Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The app's updater does not install the Developer Tools. Download them again if you want the version that matches the app.

## Known issues and verification

These were checked only with a test window, synthetic data or offline sample pages:
- The overlay sending F10 in a real game (saving a preset, switching state slots), and character follow. The rest of the 4.8.2 overlay checks are listed in [[Stable 4.8.2|Stable-Release-v4.8.2]].
- The tray icon's own right-click menu and double-click.
- **Run launcher** with a real launcher.
- Signing in, liking and unliking on the GameBanana page with a real account.

The timings were measured on one computer. With many Mods and characters, the first visit to the Mod workspace takes noticeably longer.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.3/docs/verification/v4.8.3.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.3/docs/LICENSING.md).
