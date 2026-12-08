## Hordeclicker v1.0.2 (FIX-01) for Windows x64

Current portable package of Hordeclicker. The existing v1.0.0 release tag and download filename are retained to preserve existing links. Version 1.0.2 passed local Windows 11 x64 test-stand checks; full in-game acceptance and practical Windows 10 testing are pending.

**Update v1.0.2 (FIX-01):** If screen capture or recognition fails, Enter presses may continue even after a character is created. Automatic stopping depends on reliable recognition of the character selection screen. To stop manually, use STOP or Ctrl+Shift+F8.

### Download and run

1. In **Assets**, download **Hordeclicker-v1.0.win-x64.zip**. GitHub's **Source code** archives do not contain the Windows app.
2. Verify the ZIP with **SHA-256** below.
3. Extract the entire archive, keep `_internal` next to `Hordeclicker.exe`, and run the EXE from the extracted folder. No installation is required.

Hordeclicker does not unlock the faction or guarantee character creation. It is not affiliated with or endorsed by Blizzard. Automated input may violate the [Blizzard End User License Agreement](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) and could result in account sanctions.

### Verify the download

**SHA-256:** `f29f8fde31ff7a974e5f518caca0e64fc83c5129b3629224f94f59c4e83c179c`

In PowerShell, from the folder containing the ZIP:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.win-x64.zip'
```

Compare the entire result with the digest above. A matching hash verifies file integrity, not safety.

[English guide](https://github.com/Lxgivvyl/Hordeclicker/blob/main/README.md) · [Українська інструкція](https://github.com/Lxgivvyl/Hordeclicker/blob/main/docs/uk.md) · [Report an issue](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md)
