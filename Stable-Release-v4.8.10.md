# Stable v4.8.10

[[中文|正式版-v4.8.10]] · [[Home]] · [Download v4.8.10](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.10)

> History: the current release is [[4.9.0|Stable-Release-v4.9.0]].

4.8.10 was the current stable release when this page was written. It follows 4.8.9 and adds the Network setting for the proxy. Earlier: [[Stable 4.8.9|Stable-Release-v4.8.9]]. Original notes: [4.8.10](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.10/docs/releases/v4.8.10.md).

## What's new

This release adds a Network group to Settings, where you choose whether and which proxy the app uses to reach the internet ([#169](https://github.com/uyujkk/Integrated_Mod_Manager/issues/169)).

- **Settings › Network › Proxy** ([#170](https://github.com/uyujkk/Integrated_Mod_Manager/pull/170)):
  - **Use the system proxy**: the default, the same as before; the proxy set in Windows.
  - **Use this proxy**: type `http://host:port` or `socks5://host:port` (`http://` may be left out) and press Enter or select **Save**. A port is required. A user name and password are not supported, and an address with either is refused. Until a valid address is saved, the system proxy is used.
  - **No proxy**: connect directly.
- **What it covers**: the Online page's lists, details and images, app update checks and downloads, character lists, translations and Mod downloads. A change applies from the next request, without a restart. Local addresses (such as `127.0.0.1`) never go through a typed proxy. The GameBanana page uses the new setting the next time it opens.
- **Test connection**: tries GitHub, GameBanana and the official Endfield site at once with the current setting and shows one line per site: the time, or a timeout, the reason it failed, or that the proxy asks for a user name and password.
- **Saving and diagnostics**: the setting is saved in `beta-shell.json` as `NetworkProxy` and `NetworkProxyAddress`; a typed address is kept when you choose another option. The diagnostics report records only which option is chosen, not the proxy address.
- **Other**:
  - The feature search (Ctrl+K) finds "Network proxy", and the user guides describe the setting in §11.1.
  - The app, launcher, updater and Developer Tools use version 4.8.10. The What's New dialog describes 4.8.10 and shows once after upgrading.
  - The release workflow now writes `SHA256SUMS.txt` itself ([#168](https://github.com/uyujkk/Integrated_Mod_Manager/pull/168)); it has the same content as in 4.8.9, with the app's ZIP on the first line.
  - The UI tests on GitHub Actions run in three parallel parts ([#171](https://github.com/uyujkk/Integrated_Mod_Manager/pull/171)); the downloads are not affected.

## Install and upgrade

- From the [release page](https://github.com/uyujkk/Integrated_Mod_Manager/releases/tag/v4.8.10), download one of these:
  - **Installer** `Integrated_Mod_Manager-Setup-v4.8.10.exe`: run it. It installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\Integrated Mod Manager` by default, and adds a Start menu entry. Remove it from Windows Settings › Apps; settings, caches, backups and logs in its folder are kept.
  - **Portable ZIP** `Integrated_Mod_Manager-v4.8.10.zip`: fully extract it into a writable folder, keep the `WinUI3` folder, and run `IntegratedModManager.exe` from the root folder.
- `SHA256SUMS.txt` on the release page lists the SHA-256 of every download, one line each. To check a download, run `Get-FileHash .\Integrated_Mod_Manager-v4.8.10.zip -Algorithm SHA256` and compare the hash with that file's line. The in-app update finds the ZIP's line itself.
- It requires Windows 10 1809 or later, x64 and the .NET 8 x64 runtime. The installer offers the runtime's download page when it is missing.
- The app keeps its data in its own folder, so it can't be installed under Program Files.
- 4.x stable releases update in the app (Settings → app updates), installed or portable. Or extract the new release to a new folder and copy `WinUI3/config.ini` and `WinUI3/beta-shell.json` into it.
- Before you update, back up:
  - the app folder;
  - the target Mods folder;
  - the loader's active `d3dx_user.ini`.
- After the update, the What's New dialog shows once.
- The matching Developer Tools are `Integrated_Mod_Manager_Developer_Tools-v4.8.10.zip` on the same release page. The app's updater does not install them; see [[Developer Tools|Developer-Tools]].

## Known issues and verification

- Proxies that need a user name and password are not supported, and there is no way to send only some sites through the proxy. [#169](https://github.com/uyujkk/Integrated_Mod_Manager/issues/169) asks whether either is needed.
- No real proxy server was tried by hand. Automated tests use a local stand-in HTTP proxy to confirm that requests go through it and that a changed setting applies to the next request; for SOCKS5 only the address parsing is tested. By hand, only the system proxy (all three sites reached) and a local port with nothing listening (connection refused) were tried.
- The Network group was checked with screenshots only in the dark theme and the Chinese interface, not in the light and high-contrast themes or in Russian.
- The installer and the program are not signed with a commercial code-signing certificate, so Windows SmartScreen may report an unknown publisher. Download only from this repository's Releases page.
- The known issues listed for 4.8.9 still apply; see the [v4.8.9 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.10/docs/releases/v4.8.9.md#known-issues).
- See the [v4.8.0 notes](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.10/docs/releases/v4.8.0.md#not-yet-confirmed-in-a-real-game) for the scope of other game and loader verification.

[Verification record](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/verification/v4.8.10.md) · [Changelog](https://github.com/uyujkk/Integrated_Mod_Manager/blob/main/docs/releases/CHANGELOG.md)

The package as a whole is **AGPL-3.0-only**; see [Licensing](https://github.com/uyujkk/Integrated_Mod_Manager/blob/v4.8.10/docs/LICENSING.md).
