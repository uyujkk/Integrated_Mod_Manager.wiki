# Stable v4.8.5

[[中文|正式版-v4.8.5]] · [[Home]] · [Download v4.8.5](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.5)

> History: the current release is [[4.9.1|Stable-Release-v4.9.1]].

4.8.5 was the current release of the 4.8 series when this page was written. It is a fix release that follows 4.8.4; for the rest of the 4.8 series, see [[Stable 4.8.4|Stable-Release-v4.8.4]]. Original notes: [4.8.5](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.5/docs/releases/v4.8.5.md).

## What's new

Users reported that Mods deployed with directory junctions could not be turned off ([#154](https://github.com/uyujkk/Integrated_Mod_Manager/issues/154)). This release fixes that and a related problem found while checking it ([#155](https://github.com/uyujkk/Integrated_Mod_Manager/pull/155)).

- **Junction-deployed Mods can be turned off again:**
  - With **Deploy Mods with directory junctions** on, double-clicking a deployed Mod or choosing **Remove from target** always stopped with "The Mod repository and the loader's Mods folder overlap" and changed nothing. The overlap check added in 4.8.0 followed the manager's own junction, which always led back to the Mod's own folder.
  - The check now follows every folder above the deployed folder, but not the deployed folder itself. A loader Mods folder inside the repository, or one that reaches it through a link, still stops before any file is changed.
  - Removing it deletes only the junction; the Mod in the repository is not touched.
  - A same-named link in the loader folder that points somewhere else (another Mod, or a link you made) now shows where it points and asks first. Even then only the link is removed, never the folder it points to.
- **The manager recognises its own links when the repository path goes through a junction or symbolic link:**
  - When the repository folder was itself a link (for example `G:\Mods` pointing to another drive), turning a Mod off was refused as "a junction pointing outside the repository", switching Mods for the same character left two Mods linked for one character, and combination presets did not recognise enabled Mods.
  - These checks now compare both the stored path and the resolved real path. Links pointing outside the repository are still refused.
- The Windows App SDK moves to the 1.7 servicing update 1.7.260224002 ([#153](https://github.com/uyujkk/Integrated_Mod_Manager/pull/153)). The runtime ships inside the app, so nothing extra needs installing.
- The new confirmation text is in Chinese, English and Russian. The app, launcher, updater and Developer Tools use version 4.8.5.

## Install and upgrade

- Download `Integrated_Mod_Manager-v4.8.5.zip` and the matching `.sha256` from the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.5).
- Fully extract it, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime.
- 4.x stable releases update in the app (Settings → app updates). Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.5.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- The junction fixes are covered by automated tests with real directory junctions, but have not yet been checked in a real game with the EFMI loader.
- The new "Link from elsewhere" confirmation was not checked with screenshots, and its Russian text has not been reviewed by a native speaker.
- Renaming a character still finds junctions only by the path stored in them. It misses only links made with a different spelling of the repository path, which the manager itself does not create.
- The known issues from 4.8.4 still apply: the Online page was not checked with screenshots in a high-contrast theme or in Russian. These were checked only with a test window, synthetic data or offline sample pages:
  - the overlay sending F10 in a real game (saving a preset, switching state slots), and character follow;
  - the tray icon's own right-click menu and double-click;
  - **Run launcher** with a real launcher;
  - signing in, liking and unliking on the GameBanana page with a real account.

  See [[Stable 4.8.4|Stable-Release-v4.8.4]].

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.5/docs/verification/v4.8.5.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.5/docs/LICENSING.md).
