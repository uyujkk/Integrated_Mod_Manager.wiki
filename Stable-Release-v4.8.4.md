# Stable v4.8.4

[[中文|正式版-v4.8.4]] · [[Home]] · [Download v4.8.4](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.4)

> History: the current release is [[4.9.1|Stable-Release-v4.9.1]].

4.8.4 was the current release of the 4.8 series when this page was written. It follows 4.8.3 and changes only the Online page; for the rest of the 4.8 series, see [[Stable 4.8.3|Stable-Release-v4.8.3]]. Original notes: [4.8.4](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.4/docs/releases/v4.8.4.md).

## What's new

Users said the Online page's filter state and buttons were hard to read, and the category bar needed a better layout. This release reworks those parts of the Online page ([#151](https://github.com/uyujkk/Integrated_Mod_Manager/pull/151)).

- **Active filters at a glance:**
  - Whenever something narrows the list, a row appears under the search box. It shows the match count on the page ("This page: 1/2 matches"), then one chip for each filter: a category other than the default, character, author, search, the Show filter, and any sort other than hotness.
  - The ✕ on a chip removes only that filter.
  - **Clear all** goes back to the default list: search, category, character, author, the Show filter and the sort are all reset.
  - The row is hidden when nothing is filtered.
- **Buttons say what they do:**
  - The filter button reads "Show: All on page ▾" and turns to the accent colour while it filters.
  - The ☆ and ⚙ buttons read **Authors & saved** and **Download options** where there is room, and show only their icons in a narrow window.
  - The sort box shows a dot when it isn't sorting by hotness.
  - Every toolbar and paging button has a tooltip and an accessible name.
- **A tidier category bar:**
  - Subcategories sit under the top-level tabs as a row of filled chips, with **All** first.
  - ‹ › arrows appear only when the row doesn't fit, and the mouse wheel scrolls it.
  - In a narrow window the top-level categories fold into a **Category: X ▾** drop-down in the toolbar.
- The new texts are in Chinese, English and Russian. The app, launcher, updater and Developer Tools use version 4.8.4.

![The 4.8.4 Online page in sample mode: category tabs and subcategory chips, labelled toolbar buttons, sample characters and sample Mods](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/v4.8.4/docs/assets/screenshots/online-v4.8.4.png)

The screenshot uses the Online page's offline sample mode with synthetic data.

## Install and upgrade

- Download `Integrated_Mod_Manager-v4.8.4.zip` and the matching `.sha256` from the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.4).
- Fully extract it, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime.
- 4.x stable releases update in the app (Settings → app updates). Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.4.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- The new Online page was not checked with screenshots in a high-contrast theme. The page uses only theme resources.
- The Russian interface was checked through its texts only, without screenshots.
- In the narrowest English window, the sort box still cuts off at "Sort by", as before.
- The open checks from 4.8.3 still apply. These were checked only with a test window, synthetic data or offline sample pages:
  - the overlay sending F10 in a real game (saving a preset, switching state slots), and character follow;
  - the tray icon's own right-click menu and double-click;
  - **Run launcher** with a real launcher;
  - signing in, liking and unliking on the GameBanana page with a real account.

  See [[Stable 4.8.3|Stable-Release-v4.8.3]].

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.4/docs/verification/v4.8.4.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.4/docs/LICENSING.md).
