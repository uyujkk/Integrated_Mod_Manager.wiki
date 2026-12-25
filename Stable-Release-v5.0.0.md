# Stable v5.0.0

[[中文|正式版-v5.0.0]] · [[Home]] · [Download v5.0.0](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v5.0.0)

Switch Mods without leaving the game. 5.0.0 is the current stable release. It follows 4.9.1 and includes its security fixes. Earlier: [[Stable 4.9.1|Stable-Release-v4.9.1]]. Every item in detail: [full release notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v5.0.0/docs/releases/v5.0.0.md#whats-new).

<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/overlay-mods-v5.0.0.png" width="230" alt="The in-game overlay's Mods page">
<img src="https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/overlay-wheel-v5.0.0.png" width="330" alt="The selection wheel">

The pictures show made-up test data, not a real game.

## What's new

- **In-game overlay**: see a character's Mods with their pictures and enable, replace, undo or go back to the original look; search, favourites and presets are there too.
- **Selection wheel**: hold a hotkey, move to a Mod and release. Rest on it for about a second to choose one of its presets.
- **Automatic refresh** (Endfield): the reload key is pressed for you. With the shader cache on, a switch went from several seconds to about one (measured on one computer).
- **Outfits and random Mods**: save clothes, weapons and effects as one set, or get a random Mod by hand, on a timer, at the start or when a character comes in.
- **Character recognition** (Endfield): the squad bar tells who you control, with no region to select. It asks once about each new operator, and the switch is remembered.
- **Looks and controls**: four styles, a mini toolbar or a ball, mouse side buttons and a tour of the overlay.
- **More reliable**: one change at a time in each folder; fixed an occasional crash while the overlay closes and the program sometimes not ending with its window.

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v5.0.0), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v5.0.0.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v5.0.0.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each. To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v5.0.0.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x and 5.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v5.0.0.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

**Upgrading to 5.0.0:**

- Update from 4.9.1 in the app or install over it with Setup; settings and presets are kept.
- The overlay has a new default look and three pages: Mods, Presets and Keys.
- Input now goes on by itself when the game comes to the front. To keep it manual, turn that off under **Shortcuts › Sending**.
- The wheel, the automatic refresh and automatic random Mods are off until you set them.
- Updating in the app from 4.9.0 or earlier is done by the old version's own updater, which does not put back an update that was cut off. Do not shut down or force-close the program meanwhile, or install over it with Setup instead.

## Known issues and verification

- Endfield, deployed with directory junctions, is the only real game this was tried in; other games and copy deployment were checked only by automated tests.
- Recognition by the squad bar is new and was measured on 16:9 pictures. Correct a wrong name with **Remember character**.
- When the game runs as administrator, the manager has to as well.
- The program has no commercial code signature, so Windows may report an unknown publisher. Download only from the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v5.0.0).

[All known issues](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v5.0.0/docs/releases/v5.0.0.md#known-issues) · [Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v5.0.0.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v5.0.0/docs/LICENSING.md).
