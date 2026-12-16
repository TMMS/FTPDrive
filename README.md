# FTPDrive — Distribution & Installer

This folder contains the prebuilt Windows installer for **FTPDrive**.

## Release Artifact

| File | Architecture | Size | SHA-256 |
| --- | --- | --- | --- |
| `FTPDrive-Setup-1.0.0-x64.exe` | Windows x64 (Windows 10 / 11) | 3.69 MB (3,870,026 bytes) | `ED9014129D423E94633BDBC0F5EACE70F018A5363E53901344176A68B2F7CD83` |

Verify the checksum in PowerShell:

```powershell
Get-FileHash .\FTPDrive-Setup-1.0.0-x64.exe -Algorithm SHA256
```

## Installation

1. Run `FTPDrive-Setup-1.0.0-x64.exe`.
   > **Note:** Because the binary is not Authenticode-signed, Windows SmartScreen may show an *"Unknown publisher"* warning. Click **More info** → **Run anyway** if you trust the file and its SHA-256 checksum matches above.
2. The installer automatically:
   - Installs `FTPDrive.exe`, `LICENSE`, and `THIRD_PARTY_NOTICES.md` to `C:\Program Files\FTPDrive`.
   - Checks if **WinFsp** is already installed and, if missing, silently installs the bundled official WinFsp 2.2 runtime (`winfsp-2.2.26323.msi`).
   - Optionally creates a Desktop shortcut and a *Start with Windows* (`--minimized`) startup entry.
   - Launches **FTPDrive** under your normal (non-elevated) user session.

## Uninstalling

- Open **Windows Settings → Apps → Installed apps → FTPDrive → Uninstall**.
- Your saved account configurations in `%APPDATA%\FTPDrive\accounts.json` are preserved.
- Any *Start with Windows* registry entry for FTPDrive is cleaned up automatically.
- If WinFsp was installed and no other application on your PC uses it, you can uninstall **WinFsp** separately from **Installed apps**.

## Rebuilding This Installer

From the repository root:

```powershell
.\installer\build_installer.ps1
```

## License & Third-Party Notices

FTPDrive is licensed under the **MIT License** (see `../LICENSE`).

- **WinFsp - Windows File System Proxy, Copyright (C) Bill Zissimopoulos** ([https://github.com/winfsp/winfsp](https://github.com/winfsp/winfsp)) — used and redistributed under the WinFsp FLOSS Special Exception.
- **Fugue Icons 3.5.6** by Yusuke Kamiyamane ([https://p.yusukekamiyamane.com/](https://p.yusukekamiyamane.com/)) — licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
