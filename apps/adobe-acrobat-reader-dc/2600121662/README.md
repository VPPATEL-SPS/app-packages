# Adobe Acrobat Reader DC — 2600121662

Team-approved installer for Adobe Acrobat Reader DC.

| Field | Value |
| --- | --- |
| Vendor | Adobe |
| Product | Acrobat Reader DC |
| Version / Build | 2600121662 |
| Language | en_US |
| Approved by | _TODO: name_ |
| Approved on | _TODO: date_ |
| Source | _TODO: vendor download URL_ |

## Files

| Architecture | File | SHA-256 |
| --- | --- | --- |
| x86 (32-bit) | `x86/AcroRdrDC2600121662_en_US.exe` | `d762037c39f8ff9e786faf565a296880a7aaa423401a86285d44e247215df829` |
| x64 (64-bit) | `x64/AcroRdrDCx642600121662_en_US.exe` | `af05505c509815e44ed4a30a59af9e4151d0ee28fed634c9c47e48d5b6046343` |

## Verify checksum

```sh
# macOS / Linux
shasum -a 256 x64/AcroRdrDCx642600121662_en_US.exe
```

```powershell
# Windows
Get-FileHash .\x64\AcroRdrDCx642600121662_en_US.exe -Algorithm SHA256
```

## Silent install (reference)

```powershell
# Adobe Reader DC silent install
.\AcroRdrDC2600121662_en_US.exe /sAll /rs /msi EULA_ACCEPT=YES
```

_TODO: confirm the switches your team standardizes on._
