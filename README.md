# FluxShell Releases

Official binary release distribution for FluxShell. Source code lives in [FluxShell/fluxshell-app](https://github.com/FluxShell/fluxshell-app); the automatically generated source archives of this repository are not the application source code.

## Components and release tags

| Component | Latest Alpha | Release tag pattern | Assets |
| --- | --- | --- | --- |
| Android (arm64) | `0.1.0-alpha.4.5.4` (versionCode 29) | `v<version>` (e.g. `v0.1.0-alpha.4.5.4`) | signed `FluxShell-<version>-arm64.apk`, `SHA256SUMS.txt` |
| Windows Desktop (x64) | `0.1.0-alpha.8.4` | `desktop-v<version>` | `FluxShell-<version>-Setup-x64.exe`, `SHA256SUMS.txt` |
| Relay (self-hosted) | `1.0.0` | `relay-v<version>` | `FluxShell-Relay-<version>-src.tar.gz`, `SHA256SUMS.txt` |

Previous releases and tags (`0.1.0-alpha.4.3.x`, `0.1.0-alpha.3.x`, repository expansions, package updates) are kept unchanged.

## Verification

- **Android APK:** signed with the existing FluxShell release certificate (`CN=FluxShell, O=FluxShell`, SHA-256 `ac3a688b867bce138ab9c43140e28a850919b8d44eca7bf1106920581e8b555f`). Verify with `apksigner verify --print-certs FluxShell-<version>-arm64.apk`.
- **Windows Setup.exe:** alpha installers are not Authenticode-signed; verify SHA-256 against `SHA256SUMS.txt` and the official release page before running. FluxShell Desktop 0.1.0-alpha.8.4 and newer checks updates over HTTPS, validates the manifest and verifies the downloaded installer SHA-256; installation is always started only by the user.
- **Relay archive:** source archive with `Dockerfile`, `docker-compose.yml`, `Caddyfile`, `.env.example`, tests and scripts. No real `.env`, database, keystore or other secrets are included.
- **SHA256SUMS.txt** is attached to every release.

## Update manifests

Android and Windows update manifests are published by the official website infrastructure:
`https://fluxshell.github.io/fluxshell-repository/` (`app-update.json` is the backward-compatible alpha manifest; `app-update-alpha.json`, `app-update-stable.json`, `desktop-update-alpha.json`, `desktop-update-stable.json` and `update-channels.json` describe the alpha prerelease and stable channels).

## Links

- Website: https://fluxshell.github.io/
- Source code: https://github.com/FluxShell/fluxshell-app
- Package recipes: https://github.com/FluxShell/fluxshell-packages
- APT repository: https://github.com/FluxShell/fluxshell-repository
- Issues: https://github.com/FluxShell/fluxshell-app/issues
