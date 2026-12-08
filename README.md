# Hordeclicker

![Hordeclicker: the Horde character creation lock screen in WoW Forever](assets/hordeclicker-cover.jpg)

A free, portable Windows x64 autoclicker for Horde character creation in WoW Forever (World of Warcraft).

**Current package: v1.0.2 (FIX-01).**

[![Download free: Windows x64](https://img.shields.io/badge/Download%20FREE%20%7C%20Windows%20x64-237447?style=for-the-badge)](https://github.com/Lxgivvyl/Hordeclicker/releases/download/v1.0.0/Hordeclicker-v1.0.win-x64.zip) [![Video tutorial on YouTube](https://img.shields.io/badge/Video%20tutorial-A92B2B?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/86Qr7rZCTDw)

[![Latest release](https://img.shields.io/github/v/release/Lxgivvyl/Hordeclicker?label=release&color=356baf)](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) [![GitHub release downloads](https://img.shields.io/github/downloads/Lxgivvyl/Hordeclicker/total?label=downloads&color=526075)](https://github.com/Lxgivvyl/Hordeclicker/releases) [![GitHub stars](https://img.shields.io/github/stars/Lxgivvyl/Hordeclicker?label=stars&color=975b17)](https://github.com/Lxgivvyl/Hordeclicker/stargazers)

[Download ZIP](https://github.com/Lxgivvyl/Hordeclicker/releases/download/v1.0.0/Hordeclicker-v1.0.win-x64.zip) · [Latest release](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) · [Video tutorial](https://youtu.be/86Qr7rZCTDw) · [Report a bug](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md)

**Languages:** [Українська](docs/uk.md) · [Deutsch](docs/de.md) · [Français](docs/fr.md) · [Español](docs/es.md) · [Polski](docs/pl.md) · [Русский](docs/ru.md) · [Português (Brasil)](docs/pt-BR.md) · [Italiano](docs/it.md)

## Can't create a Horde character in WoW Forever?

A Horde faction lock is set by the game. Hordeclicker sends Enter to the selected WoW window and uses screen recognition to decide when to stop. It does not unlock the Horde, predict when character creation will reopen, or guarantee that a character will be created.

> Hordeclicker is an independent third-party tool, not approved by Blizzard. Automated input may violate the [Blizzard End User License Agreement](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) and can result in account sanctions.

> **Update v1.0.2 (FIX-01):** If screen capture or recognition fails, Enter presses may continue even after a character is created. Automatic stopping depends on reliable recognition of the character selection screen. To stop manually, use STOP or Ctrl+Shift+F8.
>
> The previously suggested UI Scale of 77% may help recognition on some systems, but is not guaranteed. The OCR models are unchanged.

## Download and run

1. Open the [latest release](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) and expand **Assets**.
2. Download `Hordeclicker-v1.0.win-x64.zip`. Do not download GitHub's **Source code** ZIP or TAR.GZ: those do not contain the Windows app.
3. Verify the ZIP against the [SHA-256 checksum](SHA256SUMS.txt). In PowerShell, run this from the folder containing the ZIP:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.win-x64.zip'
   ```

4. Extract the **entire** ZIP. Keep `_internal` next to `Hordeclicker.exe` and launch the EXE from the extracted folder. No installation is required.
5. Choose your app and WoW client languages and follow the on-screen instructions.

A matching hash verifies file integrity, not safety.

## Windows compatibility

- **Windows 11 x64:** v1.0.2 passed local test-stand checks; full in-game acceptance of this version is pending.
- **Windows 10 22H2 x64:** compatibility improvements implemented; practical testing is pending.
- Automatic selection of the appropriate Windows Graphics Capture mode.
- No separate installation of Python or Tesseract is required.

## Features

- Sends Enter to the selected WoW window, including while it is in the background.
- Uses image and text recognition to read the character creation screen. Automatic stopping depends on recognizing the character selection screen; if recognition fails, manual stopping may be necessary.
- Supports multiple interface and game-client languages.

## Privacy and support

Screen recognition runs locally. Optional diagnostics can save screenshots to disk. Before attaching screenshots or logs, remove account details and other personal information.

If something fails, [open a GitHub issue](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md) with your app version, Windows version, game-client language, and the steps to reproduce it.

## Voluntary donations

Hordeclicker is free to download and use. Donations are optional and do not unlock downloads, features, or support.

| Asset and network | Address |
| --- | --- |
| USDT — TRC20 (TRON) | `TLHBHGq5KdrL9quzyJ9BeiVK5mS4sVfk7t` |
| USDT — BEP20 (BNB Smart Chain) | `0xdbb8d08526a7926ffebc3a99348c79c8a90b1080` |
| SOL — Solana | `CdTupSYt234Nooo2apTjgvRMgqX6gUVzH6GwypGUG8sB` |

Use only the asset and network shown for each address.

**Developed by @Lxgivvyl**

**FOR THE HORDE!**

