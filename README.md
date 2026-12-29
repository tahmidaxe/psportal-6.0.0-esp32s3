# PS Portal 6.0.0 on ESP32-S3

This repository records the ESP32-S3 firmware that was built, flashed, and verified with a PlayStation Portal running system software 6.0.0. The board creates an isolated access point named `PSPortalJailbreak`, answers the Portal's local DNS, time, HTTP, and HTTPS requests, serves the 6.0.0 exploit page, and stores the Vulcan launcher APK in a dedicated flash partition.

The device run reached the Vulcan launcher. The Portal loaded the jailbreak page, completed the on-device root stages, downloaded the launcher from the ESP32-S3, and opened Vulcan. The work was performed on an ESP32-S3 with 8 MB embedded flash over a Silicon Labs CP210x bridge on `COM5`.

## What the repository contains

The repository combines the ESP32 firmware, the 6.0.0 web payload staging, the build and flash tools, and the research handoff documentation.

```mermaid
flowchart LR
    P[PlayStation Portal 6.0.0] -->|Wi-Fi association| A[ESP32-S3 access point]
    A --> D[Local DNS responder]
    A --> N[SNTP responder]
    A --> H[HTTP and HTTPS dispatcher]
    H --> U[Update manifest response]
    H --> W[Exploit page and JavaScript]
    H --> L[Vulcan APK partition]
    W --> R[Temporary root and ADB stage]
    R --> L
    L --> V[Vulcan launcher]
```

The request path is intentionally local. The Portal receives `192.168.4.1` as its gateway and resolves the intercepted Sony hostnames to that address. The HTTPS certificate is generated during the build and includes the Sony hostnames required by the Portal's network screens and WebView.

## Verified result

| Layer | Evidence from the device run |
| --- | --- |
| Board | ESP32-S3, revision v0.2, 8 MB GD flash |
| Firmware | ESP-IDF 6.2 build, target `esp32s3` |
| Portal | System software 6.0.0 |
| Access point | `PSPortalJailbreak`, open, gateway `192.168.4.1` |
| Portal lease | `192.168.4.2` during the final run |
| HTTPS | Successful telemetry, update manifest, and sign-in page requests |
| Exploit page | Loaded from the ESP32-S3 sign-in route |
| Root stage | The page reported `SHELL_OK` through the root ADB path |
| Launcher | `GET /launcher.apk`, 883,875 bytes, followed by Vulcan opening |
| User confirmation | Vulcan setup and Vulcan settings were visible on the Portal |

The exploit has an observed native-stage failure mode. In the prior three cold boots, two reached the launcher and one stopped before the launcher request. Rebooting the Portal before another attempt is the recovery procedure recorded in the validation notes.

## Build and flash

The tested host used Windows, Python 3.12, ESP-IDF 6.2, OpenSSL, and the ESP-IDF Python environment. The build helper is the preferred entry point because it stages the 6.0.0 web files, generates the certificate, embeds the assets, builds the S3 image, and writes the APK partition.

```powershell
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --port COM5
```

For a build without a connected board, use `--no-flash`.

```powershell
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --no-flash
```

The host must have an ADB public key. Start ADB once to create the default key path, or provide a path explicitly.

```powershell
adb start-server
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --adbkey C:\path\to\adbkey.pub --port COM5
```

The helper uses [`assets/Vulcan-Portal-0.37.1-45.apk`](assets/Vulcan-Portal-0.37.1-45.apk), verifies its pinned SHA-256, and writes it at flash offset `0x300000`. The partition table reserves 1 MiB for the APK. This Portal edition has package ID `dev.vulcanlauncher.portal`, so the generated install script launches `dev.vulcanlauncher.portal/dev.vulcanlauncher.MainActivity` and selects it for the Android HOME role. It has a different package ID from the earlier stock Vulcan app; an existing stock installation on the Portal is not removed by flashing the ESP32.

Web staging is kept in `.build-staging/`, separate from the ESP-IDF `build/` directory. This allows the same command to work from a fresh checkout before CMake has created its build tree.

## Portal procedure

1. Set the Portal date, time, and Central time zone accurately before joining the test access point. The first failure was caused by the Portal clock being behind the certificate's validity start.
2. Join `PSPortalJailbreak`.
3. Open the Portal system software update screen and enter the update details view.
4. Tap **Jailbreak** once.
5. Wait for Vulcan to appear. The WebView may remain on its progress state while the root script installs and opens the launcher.
6. Use the Portal screen as the primary confirmation. The ESP32 serial log provides request evidence and the status page is available at `http://192.168.4.1/`.

The launcher can be selected as the default home application from Vulcan settings. The HOME role was also verified through the Android role command during the earlier validation run.

## Repository map

| Path | Role |
| --- | --- |
| `main/app_main.c` | Starts the access point, DNS, time, and web services |
| `main/wifi_ap.c` | Configures the ESP32-S3 SoftAP and DHCP service |
| `main/dns_server.c` | Answers intercepted A queries with `192.168.4.1` |
| `main/ntp_server.c` | Returns a build-time SNTP epoch plus board uptime |
| `main/http_server.c` | Routes update, telemetry, sign-in, page, and APK requests |
| `main/apk_store.c` | Reads the launcher partition |
| `tools/build_and_flash.py` | Stages, builds, flashes, and verifies the APK |
| `tools/make_certs.py` | Mints the local TLS leaf and generates the SNTP epoch header |
| `tools/make_web_content.py` | Embeds web files, the update manifest, and TLS material |
| `www/` | Original web chain and shared page assets |
| `7_3_0_WIP/` | The chain used for Portal 6.0.0, including validation notes |
| `payloads/info.json.jwt` | Bundled update offer response |
| `docs/` | Research handoff, architecture, and validation documents |

## Architecture and validation documents

The full research handoff is in [`docs/PORTAL_6_0_0_S3_HANDOFF.md`](docs/PORTAL_6_0_0_S3_HANDOFF.md). It explains the system model, the sequence of failures and fixes, the experimental evidence, the source provenance, and the limits of the run.

The component-level view is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). The detailed device evidence and failure analysis are in [`docs/VALIDATION.md`](docs/VALIDATION.md).

## Research use

The repository is organized so the source, generated build inputs, observed behavior, and interpretation remain distinguishable. A paper can cite the validation document for the device configuration and use the source tree to reproduce the firmware image. The recorded cold-boot count should be treated as an observed run summary. It is too small to support a general reliability estimate.

## Provenance

This work derives from the following projects and files.

- [qLiteOut by Sy1ens](https://codeberg.org/Sy1ens/qLiteOut) supplied the original ESP32 firmware structure and the earlier web chain.
- [qLiteOut-s3 by KsAmJ](https://github.com/KsAmJ/qLiteOut-s3) was inspected during the porting work and was not used as the final 6.0.0 payload source.
- [psportal-6.0.0-root](https://github.com/milh0usec/psportal-6.0.0-root) supplied the 6.0.0 validation branch and the `7_3_0_WIP` chain used in the successful run.

The repository is private. Generated certificates, generated C embedding files, cached downloads, and ESP-IDF build output remain ignored because the build recreates them from the tracked inputs.
