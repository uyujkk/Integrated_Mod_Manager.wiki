# Stable v4.6.0

> History: the current release is [[4.8.2|Stable-Release-v4.8.2]]. 4.6.1 (2026-10-29) was the last fix release for 4.6: [release notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.1/docs/releases/v4.6.1.md). It updates in the app from 4.6.0.

[[中文|正式版-v4.6.0]] · [[Home]] · [[Install and upgrade|Upgrade-to-v4.6.0]] · [Download v4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.6.0)

Released **2026-10-27**. 4.6 redesigns every page; deployment, presets, state slots and the overlay work as in 4.5. Original notes: [4.6.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/releases/v4.6.0.md). For the 4.5 series see [[Stable 4.5.2|Stable-Release-v4.5.2]].

![Repository page in 4.6](https://raw.githubusercontent.com/uyujkk/Integrated_Mod_Manager/main/docs/assets/screenshots/repository-v4.6.png)

## Navigation

- The navigation collapses to an icon rail with **Collapse**, and the choice is saved.
- **Command palette (Ctrl+K):** one search over the pages, two commands (Import Mod, Refresh repository) and the current repository's characters and Mods. The search box at the top of the navigation opens it too.
- **Downloads** sit at the foot of the navigation with the running count and progress.

## Pages

| Page | What changed |
| --- | --- |
| Dashboard | A current-repository strip with status and counts; paths that show whether they exist; a character overview (click to open the character's Mods); repository cards with Switch, Manage and More actions; quick actions. |
| Repositories | Mod rows with thumbnail, tags, key-binding count, size and deploy state, plus All / Deployed only / Not deployed filters. The details table edits the source link and tags, copies the location and shows the size; the preview keeps 16:9. A new repository shows three setup steps; an empty Mod list says why and offers import. The character list's **More** button holds open folder, rename, several Mods and avatar. |
| Online | Title, states and view switch in one row; search, sort and filters in another; paging at the bottom. List and grid use one card style. Details open in a drawer on the right with previous and next. |
| Shortcuts | A toolbar (Mod, game window, sending), key-cap bindings, and collapsible **In-game overlay**, **Character follow** and **Sending** modules. |
| Updates | Fills the window instead of scrolling. Tracked Mods and download history are compact, filterable lists that only build the rows on screen. The navigation entry shows how many updates there are. |
| Settings | A two-column overview; language, theme and density are drop-downs, and the theme can follow Windows. |

## Fixes

- Local preview builds no longer save "Check for app updates at startup" and "App update interval" as off. See [getting update checks back](https://github.com/uyujkk/Integrated_Mod_Manager/wiki/Upgrade-to-v4.6.0#from-a-local-preview).
- Online details no longer fail when a description contains a bare "Key" or "Arrow".
- Switching repositories while a Mod of the old one was selected no longer throws; deleting another repository from its card no longer switches the current one.

## Known Issues and Verification

- The pages were checked in the Chinese UI with the light theme on demo data. Some pages in English or the dark theme, and the stacked Updates layout below 900 px, have not each been checked.
- Real-game F10 before saving, real exported variant files and the occasional online-details crash [#15](https://github.com/uyujkk/Integrated_Mod_Manager/issues/15) are unchanged from 4.5.2.

1470 tests pass with 0 failures and 0 skips and all coverage gates; Release builds have 0 warnings. The 4.5.2 public package's own updater upgraded an isolated copy to 4.6.0, kept its data, and the rollback copy matched. [Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/verification/v4.6.0.md) · [CI for the release commit](https://github.com/uyujkk/Integrated_Mod_Manager/actions/runs/40615229564)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.6.0/docs/LICENSING.md).
