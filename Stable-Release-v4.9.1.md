# Stable v4.9.1

[[中文|正式版-v4.9.1]] · [[Home]] · [Download v4.9.1](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.9.1)

> [!IMPORTANT]
> **An important security update. We recommend that everyone upgrades.** A code review after 4.9.0 found problems that could delete, overwrite or damage files: some could delete folders outside the repository or the loader folder, some lost files, links or records when a delete, an undo, a combination restore or an update failed, and one emptied the settings at startup. This release fixes them and adds no features.

> History: the current release is [[5.0.0|Stable-Release-v5.0.0]], which includes the security fixes on this page.

4.9.1 was the current stable release when this page was written. It follows 4.9.0 and only fixes problems found in a code review after 4.9.0 that could delete, overwrite or damage files; it adds no features. Earlier: [[Stable 4.9.0|Stable-Release-v4.9.0]]. Original notes: [4.9.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.1/docs/releases/v4.9.1.md).

## What's new

- **Deleting and undoing act only on the folders you confirmed**:
  - Deleting a Mod deletes only the folder you confirmed. If the folder was swapped or its content changed after the confirmation, nothing is deleted, links included, and you are told where the folder is ([#202](https://github.com/uyujkk/Integrated_Mod_Manager/pull/202)).
  - When a character folder is a link (junction or symbolic link) to somewhere outside the repository, deleting a Mod in it is refused. This is checked at the confirmation and again right before the delete ([#204](https://github.com/uyujkk/Integrated_Mod_Manager/pull/204)).
  - A failed delete leaves the Mod whole: the folder is renamed aside first, and links and records go only once it can be deleted. Files that still cannot be deleted stay in a `.imm-deleting-…` folder that the library scan skips ([#198](https://github.com/uyujkk/Integrated_Mod_Manager/pull/198)). Mods with read-only files can now be deleted; a read-only file with other hard links keeps its attribute ([#192](https://github.com/uyujkk/Integrated_Mod_Manager/pull/192)).
  - Undoing an install touches only folders directly in the target folder. Undoing an old backup after the target was changed to one of its subfolders no longer deletes the whole target folder ([#190](https://github.com/uyujkk/Integrated_Mod_Manager/pull/190)). When the target is reached through a link that has since been pointed elsewhere, the undo stops instead of deleting the folder in the new place ([#193](https://github.com/uyujkk/Integrated_Mod_Manager/pull/193)).
  - Before an undo, the backup is checked for changes ([#203](https://github.com/uyujkk/Integrated_Mod_Manager/pull/203)). When an undo fails partway, each folder is put back on its own, and one that cannot be is reported with where its earlier content is. A folder the undo had restored is taken back only after checking it is still the one put there; otherwise it is kept ([#192](https://github.com/uyujkk/Integrated_Mod_Manager/pull/192), [#204](https://github.com/uyujkk/Integrated_Mod_Manager/pull/204)).
- **Your folders are no longer taken for the manager's copies**:
  - An unrecorded folder in the loader folder with the same name used to be claimed as the manager's copy when its file names and sizes matched, and a later combination restore could remove it. The content is now compared byte by byte, and a copy that two Mods match equally is claimed by neither ([#195](https://github.com/uyujkk/Integrated_Mod_Manager/pull/195), [#200](https://github.com/uyujkk/Integrated_Mod_Manager/pull/200)). Records that 4.9.0 and earlier claimed by names and sizes are checked again when next used.
  - When a combination restore or an undo cannot roll back completely, the folders involved are marked for review: they are never removed or replaced as the manager's copies, and the mark survives a restart until you take them over. When the settings cannot be written, the marks are kept in `copy-review-pending.json` ([#197](https://github.com/uyujkk/Integrated_Mod_Manager/pull/197), [#200](https://github.com/uyujkk/Integrated_Mod_Manager/pull/200), [#203](https://github.com/uyujkk/Integrated_Mod_Manager/pull/203)).
  - Before writing a slot, saving a single-Mod slot or using Write as Mod defaults, the manager checks that the deployment in the loader really is this Mod, never a same-named external copy ([#197](https://github.com/uyujkk/Integrated_Mod_Manager/pull/197)).
- **Settings are no longer emptied**:
  - Cleaning up duplicate tracking records at startup used to write an empty `beta-shell.json`, losing repositories, combinations, slots and preset pictures. It now changes only the tracking records in `config.ini` ([#190](https://github.com/uyujkk/Integrated_Mod_Manager/pull/190)).
  - When a field in `beta-shell.json` has the wrong type, a good backup is used; when neither the file nor a backup can be read, the file is kept as `beta-shell.json.unreadable-<time>` before defaults load. A failed save says which file failed ([#194](https://github.com/uyujkk/Integrated_Mod_Manager/pull/194)). When saving a combination, an import or a slot fails, the change is also undone in the interface ([#203](https://github.com/uyujkk/Integrated_Mod_Manager/pull/203)).
- **App updates and Setup**:
  - A failed update is rolled back file by file; when not every file could be put back, it no longer says "restored" or starts a mix of old and new files ([#191](https://github.com/uyujkk/Integrated_Mod_Manager/pull/191)). Once the new version runs, a success log that cannot be written no longer rolls it back ([#196](https://github.com/uyujkk/Integrated_Mod_Manager/pull/196)).
  - In-app updates from 4.9.1 on write what to put back to the disk before they change any program file. An update cut off by a power loss or a forced close is put back on the next start through the launcher, before the app opens. Every file is written whole beside its place and then swapped in, so the launcher cannot be left damaged. Opening the app while an update runs asks you to wait for it. An update counts as done only once the new version's window has opened ([#204](https://github.com/uyujkk/Integrated_Mod_Manager/pull/204)).
  - Installing over an existing install with Setup no longer deletes the program files it has just installed when the earlier file list used `/` in paths ([#201](https://github.com/uyujkk/Integrated_Mod_Manager/pull/201)).
- **Other fixes**:
  - A character rename that fails partway also restores the references in combinations and slots ([#191](https://github.com/uyujkk/Integrated_Mod_Manager/pull/191)). Restoring an install backup no longer leaves half-copied folders in the loader folder when staging fails ([#192](https://github.com/uyujkk/Integrated_Mod_Manager/pull/192)).
  - The Endfield setup undoes its changes to the XXMI configuration and restore point when its launch settings cannot be saved ([#198](https://github.com/uyujkk/Integrated_Mod_Manager/pull/198)).
  - Importing a cover no longer overwrites or deletes pictures in the Mod ([#202](https://github.com/uyujkk/Integrated_Mod_Manager/pull/202)).
  - The Updates page replaces a Mod in the repository that holds it, not the selected one; check results stay in step with the tracked Mods; a Mod update download no longer stays "queued" ([#200](https://github.com/uyujkk/Integrated_Mod_Manager/pull/200)).
  - Hot reload no longer sends F10 when the loader has overwritten the file just written. Character name reading no longer takes a name two characters share, or a fragment of a word, for one character ("malice" is no longer read as "Alice") ([#200](https://github.com/uyujkk/Integrated_Mod_Manager/pull/200)).
  - Fixed: switching between same-named Mods in copy mode, adding Mods in a batch to a combination with values, conflicts among Mods restored together, deployed-name clashes in a batch add, the deploy switch clicked twice, and backup paths after a character rename ([#200](https://github.com/uyujkk/Integrated_Mod_Manager/pull/200), [#203](https://github.com/uyujkk/Integrated_Mod_Manager/pull/203)).
  - Pull requests run only the UI smoke tests; every UI test runs on main, by hand and for releases ([#199](https://github.com/uyujkk/Integrated_Mod_Manager/pull/199)).
  - The app, launcher, updater and Developer Tools use version 4.9.1. The What's New dialog describes 4.9.1 and shows once after upgrading.

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.9.1), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v4.9.1.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.9.1.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each. To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v4.9.1.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.9.1.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

**Upgrading to 4.9.1:**

- **Updating from 4.9.0 to 4.9.1 in the app** is done by 4.9.0's own updater, which does not yet put back an update that was cut off. Do not shut down or force-close the program during the update. You can also download the 4.9.1 Setup and install over the existing install; it already includes the fix from [#201](https://github.com/uyujkk/Integrated_Mod_Manager/pull/201). Updates from 4.9.1 on have this protection.
- Copy records that 4.9.0 and earlier claimed by file names and sizes are checked again when next used. A folder whose content differs from the repository's Mod becomes an external folder and is left alone; you can take it over by hand once you have checked it.
- Folders marked for review are not handled automatically. Take them over after checking, or deploy the matching Mod again.

## Known issues and verification

- These fixes were checked by automated tests and the review's probe programs; deleting, undoing, restoring combinations and replacing Mods through updates were not each tried in a real game on a real Mod library.
- Putting back an in-app update that was cut off was checked only in tests and simulations (including a cross-process check with the built updater and launcher), not by cutting the power on a real install.
- Opening `WinUI3\ModFolderCopier.WinUI.exe` directly, without the launcher, does not check for or put back an update that was cut off.
- Neither Setup nor the program has a commercial code signature, so Windows SmartScreen may warn about an unknown publisher. Download only from this repository's Releases page.
- The known issues listed for 4.9.0 still apply; see the [v4.9.0 release notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.1/docs/releases/v4.9.0.md#known-issues).

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.9.1.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.1/docs/LICENSING.md).
