# RuuWin downloads

RuuWin displays nearby Ruuvi RAWv2 sensor readings on Windows 11 x64. A Bluetooth LE adapter is needed for sensor reception. Pairing and internet access are not required.

## Preview 2

[Release notes and all assets](https://github.com/Ramshie/RuuWin-downloads/releases/tag/v0.1.0-preview.2) · [Windows x64 EXE](https://github.com/Ramshie/RuuWin-downloads/releases/download/v0.1.0-preview.2/RuuWin-0.1.0-preview.2-win-x64.exe) · [SHA-256 checksums](https://github.com/Ramshie/RuuWin-downloads/releases/download/v0.1.0-preview.2/SHA256SUMS.txt)

The preview 2 assets include `RuuWin-0.1.0-preview.2-win-x64.exe`, `SHA256SUMS.txt`, the MIT license and third-party notices. The EXE is self-contained and unsigned. Windows showed an “Unknown Publisher” warning during a Windows Sandbox test of the browser-downloaded EXE. The app then opened with no further warning observed. Warnings can vary by system.

Download the EXE and checksum file to the same folder and check the hash in PowerShell:

```powershell
Get-FileHash .\RuuWin-0.1.0-preview.2-win-x64.exe -Algorithm SHA256
```

The result must match the EXE entry in `SHA256SUMS.txt` and this SHA-256:

```text
6C0D254EB7668A22B250FB36EAFE0D0232BA9B6FABC6DF7F7EC31295DDE35F98
```

The EXE is 96,626,851 bytes. If the hash differs, do not run it. Do not disable Windows security features to run the app.

The exact EXE passed offline Windows 11 Enterprise 24H2 startup and upgrade checks. The dashboard was reviewed in light, dark and high contrast themes and with enlarged text. Physical Bluetooth, screen reader speech, higher display scaling, anonymous browser download and SmartScreen reputation remain unverified. See the [release notes](RELEASE-NOTES.md) for details.

## Use, update and remove

Press **Tab** to enter the sensor cards. Use the **arrow keys** to move between cards and between the actions menu and **More details**. Press **Tab** again to leave the group.

Use **Add sensor** to find nearby RAWv2 broadcasts. A reading more than 60 seconds old is marked stale. Missing measurements show `—`. Battery percentage is not estimated. If scanning does not start, check Windows Bluetooth, LE adapter support and the sensor's broadcast format, then use **Retry scan**. Closing the app stops scanning.

There is no installer or auto-update. To update, close RuuWin, download the newer version, verify its checksum and launch it. Settings remain under `%LOCALAPPDATA%\RuuWin` when the EXE is replaced. To remove RuuWin, close it and delete the downloaded EXE. Delete that settings folder only if you also want to remove saved sensors and diagnostics. Windows may retain extracted runtime files under `%TEMP%\.net` until temporary files are cleaned.

`%LOCALAPPDATA%\RuuWin\sensors.json` stores sensor names, identities and order. A damaged settings file is preserved before the next successful save. An unhandled WinUI exception may create `last-error.txt` in the same folder. Review these files before sharing because they can contain sensor identities and diagnostics.

## Repository and license

This repository contains downloads and public documentation. Its independent Git history and version tag identify documentation, not the executable's source commit. Application source, source history and private development evidence are maintained separately. GitHub's automatic source archives contain only this repository's documentation and license material. Download the EXE from the release assets to run RuuWin.

RuuWin is licensed under [MIT](LICENSE.txt). [Third-party notices](THIRD-PARTY-NOTICES.txt) cover bundled dependencies. The release's checksum file covers the EXE, license and notices.
