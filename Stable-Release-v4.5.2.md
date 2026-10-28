# Stable v4.5.2

> Historical page for 4.5.2. The current release is [[4.6.0|Stable-Release-v4.6.0]].

[[中文|正式版-v4.5.2]] · [[Home]] · [[Install and upgrade|Upgrade-to-v4.5.2]] · [Download v4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.5.2)

Released **2026-10-26**. This page summarizes the current 4.5 series. Original notes: [4.5.2](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.2.md), [4.5.1](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.1.md), [4.5.0](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/releases/v4.5.0.md).

## New and Improved in 4.5.2

- **F10 before overlay capture:** Save preset and Save single-Mod preset flush loader state first, then wait for a changed file and two matching reads. No write within 5 seconds means no preset is saved.
- **Explicit fallback:** if no window is selected, sending is off or permission is insufficient, cancel to configure input or explicitly read the existing file. That file may contain stale values. With no `d3dx_user.ini` configured, combination capture saves the Mod set alone.
- **Refresh:** a new overlay button, plus automatic refresh after successful enable, disable, link switching or combination restoration. Replaced Mods follow their replacement; a disabled Mod with no replacement has its old bindings cleared.
- **Faster Mods with many bindings:** cached INI scans and reused buttons, no hidden-view redraws, and text-only updates for status changes.
- **Names and labels:** directory links, loader state restore and combination presets are no longer experimental. Variant-file import remains unverified; F10 hot apply and online auto-translation remain experimental.
- Source and documentation now live under `src/`, `tests/`, `tools/`, `docs/` and related directories. The runnable package layout is unchanged.

## Other Features in the 4.5 Series

| Feature | Where and how it works |
| --- | --- |
| Character avatars | Repository character list: custom image first, manual binding next, then folder-name matching. Use the avatar button or context menu to change, bind, restore or remove. |
| Several Mods per character | Directory-link mode defaults to one; enable the character's multi-select option for several. Copy mode does not automatically remove other copies for that character. |
| Named state slots | Mod Details → State Slots: several sets of numeric persistent values for the same Mod. The latest saved, updated or restored slot is marked current. |
| More state operations | Update, rename, write Mod defaults with backups and read-back checks, import variant files (unverified), and whole `d3dx_user.ini` snapshots. |
| Single-Mod capture from overlay | Ctrl + Alt + K → Save single-Mod preset: enter a name and save a state slot for the current Mod. Blank names and duplicates within that Mod are rejected. |
| F10 hot apply (experimental) | Explicitly select hot reload when restoring a slot or snapshot. Overlay slot switching has a separate option, off by default. |
| Game-window detection | Supported game windows are detected automatically; enabling input remains manual. Endfield requires an elevated manager. |

The shortcut panel, character following, repositories, combination presets and bundles, browsing, downloads, library tools, updates and backups remain available. See [[Combination and State Presets|Combination-and-State-Presets-v4.5]] and the [shortcut guide](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/guides/Mod-Shortcut-Panel.en.md).

## Upgrade and Known Issues

- Older stable versions can check app updates or use a fully extracted ZIP; existing configuration remains supported. Preview and separate-beta users should follow the [[upgrade guide|Upgrade-to-v4.5.2]].
- Overlay capture sends F10 and briefly reloads the game scene. F10 before capture and experimental hot apply during restoration use separate flows.
- F10 before capture was verified with a simulated loader, without automated real-game verification yet. Variant import has not been verified with real exported files.
- Hot apply depends on the loader saving and rereading its parameter file on F10. Custom reload keys, permission problems or undelivered input can affect the result; universal live restoration for arbitrary Mods is not promised.
- The occasional online-details crash [#15](https://github.com/uyujkk/Integrated_Mod_Manager/issues/15) remains unreproduced.
- Third-party Mods and loaders may lead to account penalties. Automated, simulated-loader and file checks do not guarantee real-game compatibility or account safety.

## Verification and Licensing

The [published release record](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.5.2) reports 1312 passing tests, 0 failures and 0 skips, all four coverage gates passing, and Release builds with 0 warnings and 0 errors. An isolated upgrade using the 4.5.1 updater preserved configuration, repositories and backups; the restored old-version copy matched its runtime hash. These automated and isolated checks do not replace real-game validation.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/verification/v4.5.2.md) · [CI for the release commit](https://github.com/uyujkk/Integrated_Mod_Manager/actions/runs/40374301682)

The package as a whole is **AGPL-3.0-only**. Other repository files without a different notice retain MIT individually. See [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.5.2/docs/LICENSING.md) for component attribution and third-party notices.
