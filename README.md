# Hordeclicker

![Hordeclicker: the Horde character creation lock screen in WoW Forever](assets/hordeclicker-cover.jpg)

A free, portable Windows x64 autoclicker for Horde character creation in WoW Forever (World of Warcraft).

[Releases](https://github.com/Lxgivvyl/Hordeclicker/releases) · [Video demo](https://youtu.be/86Qr7rZCTDw) · [Report a bug](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md) · [Українською](docs/uk.md)

Hordeclicker sends Enter to the selected WoW window and uses screen recognition to decide when to stop. It does not unlock the Horde, predict when character creation will reopen, or guarantee that a character will be created.

> Hordeclicker is an independent third-party tool, not approved by Blizzard. Automated input may violate the [Blizzard End User License Agreement](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) and can result in account sanctions.

## Download and run

1. Open [Releases](https://github.com/Lxgivvyl/Hordeclicker/releases), select **v1.0.0**, and expand **Assets**.
2. Download `Hordeclicker-v1.0.0-win-x64.zip`. Do not download GitHub’s **Source code** ZIP or TAR.GZ: those do not contain the Windows app.
3. Verify the ZIP against the [SHA-256 checksum](SHA256SUMS.txt). In PowerShell, run this from the folder containing the ZIP:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.0-win-x64.zip'
   ```

4. Extract the **entire** ZIP. Keep `_internal` next to `Hordeclicker.exe` and launch the EXE from the extracted folder. No installation is required.
5. Choose your app and WoW client languages and follow the on-screen instructions.

A matching hash verifies file integrity, not safety. This release was tested on Windows 11 x64; Windows 10 has not been verified.

## Features

- Sends Enter to the selected WoW window, including while it is in the background.
- Uses image and text recognition to read the character creation screen and stops when it recognizes a return to character selection.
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
