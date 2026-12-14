# Stable v4.8.9

[[中文|正式版-v4.8.9]] · [[Home]] · [Download v4.8.9](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.9)

> History: the current release is [[4.9.0|Stable-Release-v4.9.0]].

4.8.9 was the current release of the 4.8 series when this page was written. It follows 4.8.8; for the installer, the smaller ZIP and the soft edges, see [[Stable 4.8.8|Stable-Release-v4.8.8]]. Original notes: [4.8.9](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.9/docs/releases/v4.8.9.md).

## What's new

This release fixes the Online page's update-time sort and Zenless Zone Zero's character list, and the character list can be sorted by name.

- **Sort by updated time** ([#166](https://github.com/uyujkk/Integrated_Mod_Manager/pull/166)):
  - It now uses GameBanana's "latest modified" sort. The old sort left Mods out: Endfield's Skins › Enemies has two Mods and showed none, and Weapons showed 8 of 17. Its order could also disagree with the dates on the cards.
  - The results are now as complete as with the other sorts, and every page follows the card dates from newest to oldest.
- **Browse by character** ([#166](https://github.com/uyujkk/Integrated_Mod_Manager/pull/166)):
  - Kay and Mimino join Endfield's character list.
  - When the official Endfield site can't be read, the list comes from the built-in one, and a list cached earlier now gets the characters added to the built-in list without waiting for the cache to expire. Favorite characters are kept.
  - An **A–Z** button beside "Browse by character" sorts the characters by the name shown in the app language (pinyin order in Chinese). The choice is remembered, and favorites stay first. When a narrow window folds the rail into a drop-down list, the list uses the same order.
  - The rail and the drop-down list no longer have "All Skins": it showed the same Mods as All among the subcategory chips. All in the avatar list still shows every character's Mods.
- **Zenless Zone Zero's character list**: GameBanana recently put three Zenless Zone Zero characters into a group (Sunbringer). Since then the manager read only those three character categories, so other characters could show incomplete results. Groups and plain categories are now both read; games whose characters are all grouped, such as Honkai: Star Rail, are read as before.
- **Other**: The app, launcher, updater and Developer Tools use version 4.8.9. The What's New dialog describes 4.8.9 and shows once after upgrading. The user guides' Online section describes the character order and the two All buttons. The release lists every download's SHA-256 in one `SHA256SUMS.txt` instead of a `.sha256` beside each; in-app updates check it as before.

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.9), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v4.8.9.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.8.9.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- From 4.8.9, `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each (before, each download had its own `.sha256`). To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v4.8.9.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.9.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- The A–Z button's look in the running app, the horizontal rail's height, and the Online page in the light and high-contrast themes and in Russian were not checked by hand with screenshots; the UI tests passed on GitHub Actions.
- The installer and the program are not signed with a commercial code-signing certificate, so Windows SmartScreen may report an unknown publisher. Download only from this repository's Releases page.
- The known issues listed for 4.8.8 still apply; see the [v4.8.8 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.9/docs/releases/v4.8.8.md#known-issues).
- See the [v4.8.0 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.9/docs/releases/v4.8.0.md#not-yet-confirmed-in-a-real-game) for the scope of other game and loader verification.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.8.9.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.9/docs/LICENSING.md).
