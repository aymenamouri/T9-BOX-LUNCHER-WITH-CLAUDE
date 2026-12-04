# Rules for this repo

Goal: debloat the T9 Android box and install a custom Apple TV style launcher.
Work on the real device over ADB (port 5555), step by step, and verify each
change with a screenshot pulled from the box. Ask before anything that depends
on my preferences.

## Setup
- If tools/, docs/ or examples/ are missing, run
  `git clone https://github.com/Gathin23/cleanyourtv upstream` and use its
  tools (tools/disable.sh etc.) so the safety checks stay in place.
- I am on Windows. Use PowerShell-compatible commands, or the Python adb-shell
  package if the stock adb fails.

## Safety
- Back up first: full package list, disabled list, getprop, all settings, plus a
  restore script that re-enables everything disabled. Save in backups/.
- Only `pm disable-user --user 0`. Never uninstall system packages.
- Never disable: permission controller, package installer, ext services/shared,
  com.android.providers.* (calendar/contacts/dictionary aside), systemui, shell,
  phone, settings, tv.settings, `android`, Play Store, Play Services, keyboard,
  remote/Bluetooth services.
- Never open packages named factory/production/fac menu.
- One pm command per shell call. Small batches, screenshot between them.
- Wait ~15 s after the last batch before rebooting, then compare `pm list packages -d`.
- Check the box accepts APKs and that SDK >= 26 before building the launcher.
- Ask me which streaming apps, voice assistant, cast and update services I use.

## Finish
- Switch off network/wireless/USB debugging, reboot, confirm port 5555 refuses
  connections (tools/adb-closed.py), then give me restore script,
  build-and-install script and README updates.
