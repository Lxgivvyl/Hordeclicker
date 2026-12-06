## Hordeclicker v1.0.0 for Windows x64

First portable release of Hordeclicker, an independent autoclicker for the Horde character creation screen in WoW Forever. Tested on Windows 11 x64; Windows 10 compatibility has not been verified.

### Download and run

1. In **Assets**, download **Hordeclicker-v1.0.0-win-x64.zip**. GitHub's **Source code** archives do not contain the Windows app.
2. Verify the ZIP with **SHA-256** below.
3. Extract the entire archive, keep `_internal` next to `Hordeclicker.exe`, and run the EXE from the extracted folder. No installation is required.

Hordeclicker does not unlock the faction or guarantee character creation. It is not affiliated with or endorsed by Blizzard. Automated input may violate the [Blizzard End User License Agreement](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) and could result in account sanctions.

### Verify the download

**SHA-256:** `f8cbfc6acaab231f44c5ab6c62f7a98fd30a9df00fd0a80fb88982dec65c12c8`

In PowerShell, from the folder containing the ZIP:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.0-win-x64.zip'
```

Compare the entire result with the digest above. A matching hash verifies file integrity, not safety.

[English guide](https://github.com/Lxgivvyl/Hordeclicker/blob/main/README.md) · [Українська інструкція](https://github.com/Lxgivvyl/Hordeclicker/blob/main/docs/uk.md) · [Report an issue](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md)
