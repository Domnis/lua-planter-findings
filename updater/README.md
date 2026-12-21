# Lua Updater 1.2.0

The manufacturer's own tool to update the planter's firmware over USB, kept here because its download page is gone.
The files are unmodified copies of the ones held by the Wayback Machine:

| File | System | Archived on | Source |
| --- | --- | --- | --- |
| `Installer-Lua_Updater-1.2.0.exe` | Windows 10 | 2021-01-02 | [Wayback Machine](http://web.archive.org/web/20210102184927/https://static1.squarespace.com/static/51e2b920e4b084ee7b28f247/t/5e622d8b4ef6804b47e9c4f0/1583492749475/Installer-Lua_Updater-1.2.0.exe) |
| `Installer-Lua_Updater-1.2.0.dmg` | macOS, Intel (Rosetta needed on Apple silicon) | 2021-01-02 | [Wayback Machine](http://web.archive.org/web/20210102185001/https://static1.squarespace.com/static/51e2b920e4b084ee7b28f247/t/5e7c565972887b4f41372ff3/1585207072119/Installer-Lua_Updater-1.2.0.dmg) |

To check a download, run `shasum -a 256 -c SHA256SUMS` in this folder.

The software belongs to its manufacturer, Mu Design. It came without a licence and is kept here only so that owners can
maintain their planters. It will be removed if the rights holder asks.

## Before you start

- **You may not need it.** Plant settings from the [generator](../generator/index.html) have been seen working on a
  planter that is probably older than 1.2.0. The update should mainly matter for the other codes: firmware version,
  modes, brightness and power saving.
- **Nobody has tested these files for this repository.** They were only inspected, not run. An interrupted update can
  leave the planter unusable, so you do this at your own risk.
- **Neither installer is signed**, so Windows and macOS will warn you. Compare the checksums first.

Both installers contain the same firmware (507904 bytes, SHA-256
`9791ccf02435db5ab2af4309ec5189f3d95acc13b13e47a847878869fc9d6949`).

## Steps

Summarised from the manufacturer's support page of February 2020:

1. Remove the inner pot and the wireless charger.
2. Gently peel off the silicone shell. Once it is partly off, turn Lua upside down to finish.
3. Unplug the USB cable of the wireless charging receiver.
4. Connect Lua's micro-USB port to the computer, with a cable that carries data and not only power.
5. Install and start the updater, then follow its instructions. Do not unplug anything while it is working.
6. Plug the charging receiver back in, then put the shell back, lining up its dimple with the hole in the bottom case.

To check the result, show Lua the "Firmware version" code from the generator: version 1.2.0 stays on screen for
30 seconds. If the update fails, the tool asks you to unplug the USB cable and start again from the beginning.
