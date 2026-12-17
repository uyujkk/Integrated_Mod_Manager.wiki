# Stable v4.8.11

[[中文|正式版-v4.8.11]] · [[Home]] · [Download v4.8.11](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.11)

> History: the current release is [[4.9.1|Stable-Release-v4.9.1]].

4.8.11 was the current stable release when this page was written. It follows 4.8.10: a smoother Online page, a Repositories page that stays usable during downloads, no false 3DMigoto conflicts and the Endfield Mod compatibility check. Earlier: [[Stable 4.8.10|Stable-Release-v4.8.10]]. Original notes: [4.8.11](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.11/docs/releases/v4.8.11.md).

## What's new

This release makes the Online page smoother, keeps the Repositories page usable during downloads, stops false file-conflict prompts for 3DMigoto Mods, and adds a read-only Mod compatibility check for Endfield repositories.

- **A smoother Online page** ([#179](https://github.com/uyujkk/Integrated_Mod_Manager/pull/179)):
  - Lists, paging, switching characters and large previews in details are faster. Requests use compression, a connection that cannot be made in 10 seconds is given up, connections are reused for at most 2 minutes, and changing the proxy setting switches to new connections at once.
  - At most 6 images download at the same time, and the large preview in details comes first. Some of the images already shown stay in memory (up to 240 images, 96 MiB), so they are not read again when you page back.
  - A Mod archive download that receives no data for 45 seconds now fails instead of hanging.
  - The first time the Online page opens without cached character lists, it waits up to 8 seconds so the characters show their translated names instead of English ones for a long time. Both character-list sources are read at the same time, and a failed read is not retried for 2 minutes.
  - Interface settings are saved together in the background; closing the window still saves at once.
- **Mod details no longer wait for translation** ([#180](https://github.com/uyujkk/Integrated_Mod_Manager/pull/180)):
  - Online Mod details open with the original text, and the previews and download buttons work at once. The note at the top shows "Translating content automatically…" and is replaced when the translation is ready; when only part was translated, it says the rest stays in the original language.
  - When the translation service times out, cannot be reached or refuses access, the first failure stops the remaining translations and the original text is shown, instead of waiting for a timeout per item. Each request waits at most 8 seconds. Translating shortcut descriptions during an install works the same way.
  - Text translated earlier in the same session is remembered, so opening the same details again sends no request.
- **The Repositories page stays usable during downloads** ([#175](https://github.com/uyujkk/Integrated_Mod_Manager/pull/175), [#177](https://github.com/uyujkk/Integrated_Mod_Manager/pull/177)):
  - While online Mods download in the background, the character list, the Mod list and turning Mods on and off keep working; the character buttons no longer all stop responding until a Mod is deployed.
  - While you browse a character on the Repositories page, a finished download only refreshes the list and shows a notification; it no longer jumps to the downloaded Mod's character. After downloading from the Online or Updates page, going back to the Repositories page still selects the new Mod.
  - After deploying, removing or refreshing Mods, the character list on the left keeps its scroll position instead of jumping to the top.
  - While a download into a character's folder is unfinished, renaming that character, or deleting or deploying a Mod that is still being extracted, shows "A download into … hasn't finished yet. Try again when it's done." Nothing is changed.
  - After restoring an install backup, the character list stays clickable.
- **No more false file conflicts for 3DMigoto Mods** ([#174](https://github.com/uyujkk/Integrated_Mod_Manager/pull/174)): turning on several 3DMigoto Mods for different characters or resources, which all contain generic file names such as `merged.ini`, used to ask you to confirm a conflict; it no longer does. Folders starting with `DISABLED` and a `Read Me.txt` at the top level no longer count as conflicts either. Mods without an INI, Mods whose overrides cannot be confirmed, and Mods that really change the same resource still report a conflict.
- **Endfield Mod compatibility check** ([#173](https://github.com/uyujkk/Integrated_Mod_Manager/pull/173)):
  - In an Endfield repository, the Repositories page has **Check Endfield Mod compatibility** beside the view buttons. It only reads each Mod's INI files and compares them with the loader's versions; it changes no files and repairs nothing.
  - What it finds: a Mod that needs a newer EFMI; one that needs XXMI DLL 1.3.2 or later (dHash texture matching); the old matching form (`match_first_index` without `match_index_count`); and RabbitFX in use but not enabled in the loader. With an Intel graphics card it also points out a skeleton buffer declaration that may be affected.
  - The results come in four groups (Problems, Keep an eye on, Could not be judged, Nothing found), each Mod with Open folder, together with the EFMI, XXMI DLL and RabbitFX versions found. The feature search (Ctrl+K) finds it, and the Endfield launch guides describe it.
- **Other**:
  - When another program has `config.ini` or `beta-shell.json` open for a moment, saving settings retries instead of failing; in that case a save can take up to about 0.4 seconds longer ([#176](https://github.com/uyujkk/Integrated_Mod_Manager/pull/176)).
  - The app, launcher, updater and Developer Tools use version 4.8.11. The What's New dialog describes 4.8.11 and shows once after upgrading.

Thanks to [RedContritio](https://github.com/RedContritio) for [#174](https://github.com/uyujkk/Integrated_Mod_Manager/pull/174), [#175](https://github.com/uyujkk/Integrated_Mod_Manager/pull/175), [#179](https://github.com/uyujkk/Integrated_Mod_Manager/pull/179) and [#180](https://github.com/uyujkk/Integrated_Mod_Manager/pull/180).

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.11), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v4.8.11.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.8.11.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each. To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v4.8.11.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.11.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- The Online page speed-ups and the translation changes are checked by automated tests (including local stand-in servers and the UI tests on GitHub Actions); they were not checked by hand on a slow network or on a network where the translation service cannot be reached.
- The first time the Online page opens without cached character lists, the Mod list shows Loading for up to 8 seconds first.
- The Endfield compatibility check reads only the declarations in INI files; it cannot see problems in the textures, models or buffers themselves. It was not checked with screenshots, in the light and high-contrast themes or in Russian, or on an Intel graphics card.
- The installer and the program are not signed with a commercial code-signing certificate, so Windows SmartScreen may report an unknown publisher. Download only from this repository's Releases page.
- The known issues listed for 4.8.10 still apply; see the [v4.8.10 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.11/docs/releases/v4.8.10.md#known-issues).
- See the [v4.8.0 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.11/docs/releases/v4.8.0.md#not-yet-confirmed-in-a-real-game) for the scope of other game and loader verification.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.8.11.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.11/docs/LICENSING.md).
