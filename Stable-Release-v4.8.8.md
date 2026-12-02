# Stable v4.8.8

[[中文|正式版-v4.8.8]] · [[Home]] · [Download v4.8.8](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.8)

> History: the current release is [[4.8.9|Stable-Release-v4.8.9]].

4.8.8 was the current release of the 4.8 series when this page was written, and the first with an installer. It follows 4.8.7; for the rest of the 4.8 series, see [[Stable 4.8.7|Stable-Release-v4.8.7]]. Original notes: [4.8.8](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.8/docs/releases/v4.8.8.md).

## What's new

This release adds an exe installer, makes the ZIP smaller, and softens scrolling areas and page changes.

- **Installer** ([#163](https://github.com/uyujkk/Integrated_Mod_Manager/pull/163)):
  - A new download, `Integrated_Mod_Manager-Setup-v4.8.8.exe` (about 24 MB), with exactly the same program as the ZIP.
  - It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default. It adds a Start menu entry and, if you choose, a desktop shortcut. Setup is in Chinese, English and Russian.
  - It can't be installed under Program Files or Windows, because the app keeps its settings, cache and backups in its own folder.
  - Installing over an older version removes program files the new version no longer has, as the in-app updater does.
  - If the .NET 8 Runtime is missing, Setup says so at the end and can open its download page.
  - Uninstall it from Windows Settings › Apps: the program files go, including files that in-app updates added later; settings, caches, backups and logs stay.
  - In-app updates work as in the ZIP version; the updater still downloads the ZIP.
- **A smaller ZIP** ([#163](https://github.com/uyujkk/Integrated_Mod_Manager/pull/163)):
  - Down from 46.5 MB to about 38 MB. The package carries only the start guide, the licensing notes and this release's notes (What's New › Read the full feature notes still opens offline), with their links pointing to GitHub.
  - The user guides, screenshots, older release notes and verification records stay on GitHub; the ? in the title bar and Help already opened the guides online.
  - Updating from an older version removes the guides and screenshots the package no longer carries.
- **Soft scrolling edges** ([#162](https://github.com/uyujkk/Integrated_Mod_Manager/pull/162)):
  - Where a scrolling area has more content past an edge, that edge fades out over its last 28 pixels; an edge the content has reached stays sharp.
  - This covers every page's scrolling areas and lists (Dashboard, Repository, Online, Updates, Shortcuts, Settings) and the feature search's tiles and results.
  - Scroll bars are not faded and rounded outlines stay smooth; clicks, keyboard focus, scrolling and screen readers work as before.
- **Transitions** ([#162](https://github.com/uyujkk/Integrated_Mod_Manager/pull/162)):
  - Changing pages, the Updates views, the repository's list, cover and preset views, the details tabs and new results on the Online page come in with a quick fade and a short rise, as in Windows 11.
  - Reduce motion turns them off.
- **Scroll bars and the Online list** ([#162](https://github.com/uyujkk/Integrated_Mod_Manager/pull/162)):
  - A scroll bar widened by the pointer has a light, see-through track in the light and dark themes; high contrast keeps the system one.
  - The Online character rail and the repository lists leave room for the widened bar.
  - On wide rows of the Online list, likes, views and downloads line up in columns; the update time stays under the author. Narrow rows keep the old line.
- **Other**: The app, launcher, updater and Developer Tools use version 4.8.8. The What's New dialog describes 4.8.8 and shows once after upgrading. The homepage, Quick Start and User Guide describe both downloads.

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.8), download one of these (each has a matching `.sha256`):
  - **Installer** `Integrated_Mod_Manager-Setup-v4.8.8.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.8.8.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once. Updating from an older version removes the guides and screenshots the package no longer carries; they are on GitHub.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.8.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- The installer and the program are not signed with a commercial code-signing certificate, so Windows SmartScreen may report an unknown publisher. Download only from this repository's Releases page.
- Installer: automated tests cover installing, refusing Program Files, cleaning up old files when installing over a version, and uninstalling with the data kept. Only the first page of Setup was looked at by hand (dark), and the prompt on a PC without .NET 8 was not seen in practice.
- The soft edges and transitions were checked by hand in the dark theme only, not in the light theme, a high-contrast theme (that needs a system setting changed), Russian, the live online site or a character rail long enough to scroll. Dialogs, the downloads flyout and the in-game overlay are unchanged.
- The known issues listed for 4.8.7 still apply; see the [v4.8.7 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.8/docs/releases/v4.8.7.md#known-issues).
- See the [v4.8.0 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.8/docs/releases/v4.8.0.md#not-yet-confirmed-in-a-real-game) for the scope of other game and loader verification.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.8.8.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.8/docs/LICENSING.md).
