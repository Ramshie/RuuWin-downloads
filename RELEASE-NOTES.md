# RuuWin 0.1.0-preview.2

This experimental Windows 11 x64 preview improves sensor identity handling, Bluetooth recovery and dashboard accessibility.

- Sensor cards show whether readings are live or stale. Discovery removes inactive entries without deleting saved sensors.
- Different sensors remain separate when they share a Bluetooth address. Saves are coordinated and damaged settings are preserved before replacement.
- The dashboard adapts to narrow windows, provides sensor-specific control labels and offers a retry action when Bluetooth is unavailable.

The app reads Ruuvi RAWv2 broadcasts and requires a Bluetooth LE adapter for sensor reception. It stores sensor names, identities and order locally. It does not store reading history or require an account or internet connection.

The exact release EXE passed offline startup and upgrade checks on Windows 11 Enterprise 24H2 x64 build 26100.10251. Two same-name sensor cards were also checked at wide and compact window sizes. Tab and arrow keys reached the actions and details on both cards. We checked light, dark and high contrast themes and enlarged text at 150% on a 96 DPI display. Other Windows builds, physical Bluetooth behavior, screen reader speech, higher display scaling, anonymous browser download and SmartScreen reputation remain unverified for this EXE.

The self-contained EXE is unsigned. Windows showed an “Unknown Publisher” warning during a Windows Sandbox test of the browser-downloaded EXE. The app then opened with no further warning observed. Warnings can vary by system. Verify its SHA-256 against the supplied checksum file before running it.

EXE SHA-256: `6C0D254EB7668A22B250FB36EAFE0D0232BA9B6FABC6DF7F7EC31295DDE35F98`
