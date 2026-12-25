# Stable v4.9.0

[[中文|正式版-v4.9.0]] · [[Home]] · [Download v4.9.0](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.9.0)

> History: the current release is [[5.0.0|Stable-Release-v5.0.0]]. 4.9.0 has problems that can delete or overwrite files, fixed since [[4.9.1|Stable-Release-v4.9.1]]; please upgrade soon.

4.9.0 was the current stable release when this page was written. It follows 4.8.11 and adds character recognition to the overlay, larger overlay pictures with a first-use tour, better Mod previews and batched update checks. Character recognition is new and not yet checked in a real game. Earlier: [[Stable 4.8.11|Stable-Release-v4.8.11]]. Original notes: [4.9.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.0/docs/releases/v4.9.0.md).

## What's new

This release adds character recognition to the overlay, gives the overlay larger, sharper pictures and a first-use tour, stops using texture maps as Mod previews and can fetch several previews from GameBanana and pick the cover, batches update checks for tracked Mods, and makes creating character folders and unpacking nested archives more accurate.

- **Character recognition in the overlay (new)** ([#187](https://github.com/uyujkk/Integrated_Mod_Manager/pull/187)):
  - The overlay has a **Recognise character** switch (kept in step with the Shortcuts page), a status line and **Remember character**, which saves a reference picture for the chosen Mod's character and turns recognition on; without a recognition region it asks you to choose one first.
  - Every 0.7 seconds only the chosen region is captured, through Windows' display duplication (DXGI Desktop Duplication) when possible, which copies just that region from the graphics card; across displays, on a rotated display or after a display mode change it falls back to an ordinary screen capture.
  - Pictures are compared mainly by how their colours correlate, so a brighter, darker or tinted interface still matches. Each character keeps up to 6 reference pictures and the closest one counts; a match needs 85 % similarity, a 3 % lead over the next character and the same result 3 times in a row.
  - Without a confident picture match, the region is read with Windows' own text recognition (Windows.Media.Ocr: nothing leaves the computer and nothing is installed) and compared with the character folder names and the catalog's names and aliases. A region alone, without reference pictures, is enough to turn it on. When character names are Chinese but Windows has no Chinese text recognition, the status line says how to add it.
  - After about 3.5 seconds of black or flat frames, the status line explains that an exclusive full-screen game cannot be captured (use borderless or windowed mode) or that the region should be chosen again.
  - The names used for recognition update when the Mod list, the avatar bindings or the character catalog change.
- **Overlay pictures and tour** ([#187](https://github.com/uyujkk/Integrated_Mod_Manager/pull/187)):
  - With **Show overlay state slots as text only** off, the overlay shows the slot pictures directly and a click switches. While pictures show, the overlay widens to at least 580 (toward the middle of the screen); this width is never saved. Cards are 150×200 portraits decoded at their display size, so they are sharper.
  - New preset pictures are saved at 1280 pixels on the long side and JPEG quality 90 (was 640 and 80). Existing pictures stay as they are until you frame them again.
  - The first time the overlay opens, a tour points out each part and marks it core or common. You can skip it and see it again from the overlay's **⋯** menu or the feature search. The overlay fades and scales slightly when it shows and hides, unless reduced motion is on or Windows animations are off.
- **Feature search** ([#187](https://github.com/uyujkk/Integrated_Mod_Manager/pull/187)):
  - Tiles and results mark core and common features. In Chinese, the feature area that was called 常用 is now 通用.
  - A **Close** button to the right of the search box closes it without Esc. The All features screen closes the way it opened, shrinking into the bottom-left corner while it fades.
- **Mod previews** ([#183](https://github.com/uyujkk/Integrated_Mod_Manager/pull/183)):
  - Textures, normal maps, light maps and icons referenced by a Mod's INI files are no longer taken for previews.
  - A Mod installed from the Online page without its own preview gets up to 8 of the GameBanana screenshots (was 1), with up to 45 seconds to download them (was 30). When the full-size image fails, another size of the same image is tried.
  - A local Mod without a preview but with a known GameBanana source shows **Fetch preview from GameBanana** in its preview area. Nothing is downloaded in bulk when a repository opens.
  - A Mod with several previews can be browsed with arrows that show "file name · N / M"; when the picture shown is not the cover, **Set as cover** appears in the corner. Browsing does not change the cover; only Set as cover saves it, and the choice follows a renamed character.
  - Saving or importing a preview never overwrites an existing file or a texture referenced by an INI file; it uses a name such as `preview-2` instead.
- **Update checks for tracked Mods** ([#184](https://github.com/uyujkk/Integrated_Mod_Manager/pull/184)): up to 25 Mods are checked in one request that asks only for the 4 values the check needs, instead of opening each Mod's full page, so there are far fewer requests and less rate limiting. A rate limit (HTTP 429) is retried once; when a check is cut short, the results found are shown but the check time is not recorded, so the Mods left out are checked next time. An entry without an update time counts as a failed check instead of "up to date".
- **Character folders and nested archives** ([#185](https://github.com/uyujkk/Integrated_Mod_Manager/pull/185)):
  - When a character folder is created automatically, category folders such as `UI`, `Weapons`, `Other` or `杂项` and the game's non-character Online categories no longer count as character names, and when one language has at least 3 folders and three times as many as the other, folders are named in that language instead of asking you every time.
  - A newly installed archive loses up to 4 levels of single-folder wrapping (ignoring `__MACOSX`, `desktop.ini` and `Thumbs.db`). Updating a tracked Mod keeps the folder depth it had, so INI paths saved in combination presets keep working.
- **Other**:
  - Closing the overlay while it fades out (for example when the interface language changes) no longer hides a window that is already closed.
  - Two UI test steps that sometimes timed out now retry ([#186](https://github.com/uyujkk/Integrated_Mod_Manager/pull/186)), and Dependabot no longer proposes the Windows Community Toolkit 8.3 updates that cannot build ([#181](https://github.com/uyujkk/Integrated_Mod_Manager/pull/181)). The app itself is unchanged by these.
  - The app, launcher, updater and Developer Tools use version 4.9.0. The What's New dialog describes 4.9.0 and shows once after upgrading.

Thanks to [RedContritio](https://github.com/RedContritio) for [#183](https://github.com/uyujkk/Integrated_Mod_Manager/pull/183), [#184](https://github.com/uyujkk/Integrated_Mod_Manager/pull/184) and [#185](https://github.com/uyujkk/Integrated_Mod_Manager/pull/185).

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.9.0), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v4.9.0.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.9.0.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each. To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v4.9.0.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.9.0.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- **Character recognition is new and has not been checked in a real game.** Automated tests and pictures made to look like a game interface were used on the author's computer (text recognition took 4–15 ms per reading, a region capture about 0.7 ms); how accurate it is with different game interfaces and resolutions, and how sharp the captures are, has not been tried in a real game. An exclusive full-screen game cannot be captured.
- Text recognition needs Windows' text recognition for the language; without the Chinese one, only English names can be read.
- The overlay tour, the core and common labels and the Close button were checked with screenshots only in the dark theme and in Chinese, not in the light and high-contrast themes or in Russian.
- Previews are downloaded only into Mods that have none. When only some of them download, the preview area no longer offers the button; to get the rest, open the Mod's folder, delete the pictures whose names start with `preview` and fetch again.
- The installer and the program are not signed with a commercial code-signing certificate, so Windows SmartScreen may report an unknown publisher. Download only from this repository's Releases page.
- The known issues listed for 4.8.11 still apply; see the [v4.8.11 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.0/docs/releases/v4.8.11.md#known-issues).
- See the [v4.8.0 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.0/docs/releases/v4.8.0.md#not-yet-confirmed-in-a-real-game) for the scope of other game and loader verification.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.9.0.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.9.0/docs/LICENSING.md).
