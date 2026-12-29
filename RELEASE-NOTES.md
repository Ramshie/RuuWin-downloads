# RuuWin 0.1.0-preview.2.1

Preview 2.1 fixes a Bluetooth startup problem in preview 2. On some PCs, Windows briefly reports that the Bluetooth scan is still starting even when the adapter is on. RuuWin now waits for startup to finish within the existing timeout. Retry and shutdown cancel a pending scan.

## Updating

Close any running copy of RuuWin before opening the new Windows 11 x64 EXE. Your saved sensors stay in place. The app requires a Bluetooth LE adapter and nearby Ruuvi sensors broadcasting RAWv2. It is self-contained and unsigned. Verify the SHA-256 against the matching checksum file. Windows may show a publisher or reputation warning.

## Validation

A local build displayed fresh readings from two previously saved sensors across multiple updates on one Windows PC. Tests cover delayed startup, timeouts and retry. Windows Sandbox was skipped for this patch. Clean installation, sleep and resume, SmartScreen reputation and other hardware configurations remain unverified for this release.

EXE SHA-256

    1C26B2A9F83130045C884C1ED2AECAD09F3A7568B1AE1A96A5A6711AAF1AC97E
