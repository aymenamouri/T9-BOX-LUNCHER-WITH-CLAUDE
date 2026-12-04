# T9 Android box cleanup

Debloat a generic "T9" Android TV box and replace its launcher with a clean
Apple TV style home screen. Work is done over ADB with Claude Code, based on
the upstream project https://github.com/Gathin23/cleanyourtv.

## Device

- Box: generic "T9" Android box (usually Rockchip, Android 9 or 10)
- IP address: _fill in_
- Android version / SDK: _fill in_ (`getprop ro.build.version.release`, `getprop ro.build.version.sdk`)

## Layout

- `CLAUDE.md`   rules Claude Code follows in this repo
- `backups/`    package lists, getprop output and settings saved before any change
- `upstream/`   clone of cleanyourtv (created by Claude Code, not committed)

## How to use

1. On the box: enable Developer options, USB debugging and network ADB.
2. Put your computer on the same network and note the box's IP.
3. Run `claude` in this folder and say: "Follow CLAUDE.md. The box IP is X.X.X.X."

## Undo

- Re-enable a package: `adb shell pm enable <package>`
- Restore everything: run the restore script saved in `backups/`.
- Private DNS off: `adb shell settings put global private_dns_mode opportunistic`

## Dock order / wallpaper

_Filled in after the launcher is built._
