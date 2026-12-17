# ScreenShot

A background screenshot tool for Windows, macOS and Linux. It lives in the
tray (the menu bar on macOS), captures with a keystroke, lets you mark up the
result, and puts the image on the clipboard - or in a file, if you would
rather keep it.

This repository only hosts the installers. Download them from the
[latest release](https://github.com/zodems/ScreenShot-releases/releases/latest);
its notes say which file to pick for your system.

## Requirements

| System | Needs |
| --- | --- |
| Windows | Windows 10 or later |
| macOS | macOS 14 Sonoma or later, Screen Recording permission |
| Linux, Wayland | PipeWire and xdg-desktop-portal with the ScreenCast (version 4 or later), GlobalShortcuts and FileChooser portals (GNOME 48+, KDE Plasma 6, Hyprland, ...) |
| Linux, X11 | RandR |

## Installing

- **Windows** - `ScreenShot-<version>-windows-setup.exe` installs into
  `%LOCALAPPDATA%\Programs\ScreenShot` without administrator rights, picks the
  x64 or ARM64 build itself, adds a Start menu entry and a sign-in entry, and
  is removed under Settings > Apps. The `.zip` files hold the bare
  `ScreenShot.exe` for use without installing.
- **macOS** - open the DMG and drag ScreenShot to Applications. To start it
  at login, add it under System Settings > General > Login Items.
- **Linux** - the `.deb`, `.rpm` and Arch packages install system-wide and
  start ScreenShot with your session. The `.tar.gz` installs for one user:
  unpack it and run `./install.sh` (`--no-autostart` skips the session start,
  `--uninstall` removes it).
- **GNOME** - the Linux packages and `install.sh` add the ScreenShot
  extension, which ScreenShot switches on by itself. It shows ScreenShot in
  the top bar of every screen and puts a capture button next to the battery
  in Quick Settings. Installed while you are logged in, it shows up after the
  next login.

`SHA256SUMS` in each release lists the checksum of every file, and
`SHA256SUMS.asc` signs it with the ScreenShot release key
([screenshot-release-signing.asc](screenshot-release-signing.asc), fingerprint
`D7E5 BB6D 6DF4 1073 8E0E  E84C CDEA D51F 54E9 0A86`). To check a download on
Linux, with the files in one folder:

```
gpg --import screenshot-release-signing.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The macOS app and disk image are signed with a Developer ID and notarized by
Apple, so macOS opens them without a warning. The Windows builds are not
code-signed yet; Windows SmartScreen may warn before the installer runs (More
info > Run anyway).

## License

Copyright (c) 2026 Teknolig. All rights reserved. See [LICENSE](LICENSE).
