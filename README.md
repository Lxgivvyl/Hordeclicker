# Hordeclicker

**A free, portable Windows x64 autoclicker for Horde character creation in WoW Forever (World of Warcraft).**

[Download Hordeclicker](https://github.com/Lxgivvyl/Hordeclicker/releases) · [Watch the demo](https://youtu.be/86Qr7rZCTDw) · [Report a bug](https://github.com/Lxgivvyl/Hordeclicker/issues/new) · [Українською](docs/uk.md)

If Horde character creation is temporarily locked in WoW Forever, the game controls when it reopens. Hordeclicker automates attempts from the character creation screen and can stop when it recognizes a return to character selection. It does not unlock the faction, predict when it will reopen, or guarantee that a character will be created.

> **Before you use it:** Hordeclicker is a third-party automation tool, not affiliated with or endorsed by Blizzard. Automated input may violate [Blizzard’s rules](https://eu.forums.blizzard.com/en/wow/t/prohibitions-on-third-party-software/583048) and could lead to account sanctions.

## Download and run

1. Open [Releases](https://github.com/Lxgivvyl/Hordeclicker/releases) and expand **Assets**.
2. Download `Hordeclicker-v1.0.0-win-x64.zip` rather than GitHub’s automatically generated **Source code** archive.
3. Extract the entire ZIP. Keep `_internal` next to `Hordeclicker.exe`. No installation is required.
4. If you decide to proceed after reviewing the account risk, choose your interface and game-client languages, then follow the app’s on-screen instructions.

[▶ Watch the video demo](https://youtu.be/86Qr7rZCTDw)

## What it does

- Sends Enter to the selected WoW window, including in the background.
- Uses image and text recognition to read the character creation interface.
- Stops and can play a sound when it recognizes character selection.
- Includes a multilingual interface and ships as a portable ZIP.

## Privacy and independent verification

The build audit found that screen frames are processed in memory during ordinary operation and found no telemetry or automatic update calls in the normal application paths. Optional diagnostic capture can save screenshots locally. The audit did not conclusively attribute a separate network event observed in the development environment.

Before opening the ZIP, compare its SHA-256 with [the v1.0.0 checksum](SHA256SUMS.txt). In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath ".\Hordeclicker-v1.0.0-win-x64.zip"` from the download folder. A matching hash checks file integrity; it does not certify safety or mean the tool is permitted by Blizzard.

## FAQ

**Can this create a character while the faction is locked?** No. The restriction is controlled by the game.

**What if I can’t launch it?** Extract the whole archive to a new folder first. Don’t run the EXE by itself or directly from the ZIP.

**Is Windows 10 supported?** The build was checked on Windows 11. Windows 10 compatibility has not been verified.

**How do I report a problem?** Open a [GitHub issue](https://github.com/Lxgivvyl/Hordeclicker/issues/new) with your Windows version, app version, game-client language, and what you expected to happen. Remove account details and other personal information from any screenshots or logs.

## Support the project

Hordeclicker is free. Donations are optional and do not unlock features, downloads, or support.
