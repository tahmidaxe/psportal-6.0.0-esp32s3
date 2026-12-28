# Research handoff for the Portal 6.0.0 ESP32-S3 run

This document turns the device session into a reproducible engineering record. It keeps measured observations, implementation decisions, and interpretations close to the evidence that supports them.

## Scope

The work adapted an ESP32 Portal jailbreak server to an ESP32-S3 and matched it to a PlayStation Portal running system software 6.0.0. The final board created the local Wi-Fi network, served the update and sign-in routes, delivered the 6.0.0 web chain, and provided the Vulcan launcher APK from flash.

The final device run reached Vulcan. The Portal screen showed the Vulcan setup page and later the Vulcan settings page. The ESP32 serial trace showed successful Portal requests, the root stage marker `SHELL_OK`, the launcher request, and the temporary network service state.

## Experimental configuration

| Item | Value |
| --- | --- |
| Portal firmware | 6.0.0 |
| ESP target | ESP32-S3 |
| Chip revision | v0.2 |
| Embedded flash | 8 MB GD |
| Build system | ESP-IDF 6.2 |
| Host operating system | Windows |
| Serial bridge | Silicon Labs CP210x |
| Serial port | `COM5` |
| Access point | `PSPortalJailbreak` |
| Gateway | `192.168.4.1` |
| Portal lease in the final run | `192.168.4.2` |
| Launcher | Vulcan v0.37.1 |
| Firmware build variant | `--fw73 --apk` |

The network was isolated. The ESP32 answered the hostnames used by the Portal locally, so the device could load the page and its assets through the same HTTPS flow that the system software screens use.

## System model

```mermaid
flowchart TB
    subgraph portal[PlayStation Portal 6.0.0]
        setup[Network and update screens]
        webview[Portal WebView]
        native[Native root stages]
        adb[Temporary wireless ADB]
        launcher[Vulcan launcher]
        setup --> webview
        webview --> native
        native --> adb
        adb --> launcher
    end

    subgraph s3[ESP32-S3 firmware]
        ap[SoftAP and DHCP]
        dns[DNS responder]
        ntp[SNTP responder]
        dispatch[HTTP and HTTPS dispatcher]
        manifest[Update manifest]
        page[Exploit page assets]
        apk[Launcher flash partition]
        ap --> dns
        ap --> ntp
        ap --> dispatch
        dispatch --> manifest
        dispatch --> page
        dispatch --> apk
    end

    setup -->|joins PSPortalJailbreak| ap
    setup -->|time query| ntp
    webview -->|intercepted HTTPS| dispatch
    page -->|root payload| native
    adb -->|HTTP download| apk
```

The `main/` component owns the network services. `tools/build_and_flash.py` prepares the page variant and invokes the generators before ESP-IDF compiles the firmware. `tools/make_web_content.py` embeds the page, update manifest, certificate chain, and private leaf key into generated C arrays. The generated arrays are ignored because they contain build-time material.

## Starting point and source selection

The original Codeberg repository was downloaded from [Sy1ens/qLiteOut](https://codeberg.org/Sy1ens/qLiteOut). Its firmware structure provided the access point, DNS, HTTP, and HTTPS foundation. The repository's default chain targeted the earlier Portal flow.

The [KsAmJ qLiteOut-S3 repository](https://github.com/KsAmJ/qLiteOut-s3) was inspected as an S3-specific candidate. Its build selection and embedded payload did not provide the final match for this Portal 6.0.0 run, so it remains provenance for the investigation rather than the final payload source.

The 6.0.0 web chain came from [milh0usec/psportal-6.0.0-root](https://github.com/milh0usec/psportal-6.0.0-root). Its `7_3_0_WIP` branch had the validation record for a 6.0.0 Portal and the `--fw73 --apk` path used for the successful device session.

## Firmware changes made for this run

| Area | Change | Reason observed in the run |
| --- | --- | --- |
| Target selection | The build helper defaults to `esp32s3` | The connected board identified as an ESP32-S3 |
| Flash layout | The configuration uses 8 MB flash and reserves `0x300000` for the APK | The board reported 8 MB embedded flash and the launcher requires its own partition |
| HTTP client address | IPv4-mapped IPv6 socket addresses are converted to IPv4 text | The page must report the Portal lease as `192.168.4.2` |
| DNS | A replies contain one authoritative address record with bounds checks | The Portal must resolve intercepted hosts to the ESP32 gateway |
| SNTP | The timestamp fields use a generated build epoch plus uptime | The Portal's network flow waits for a plausible time response |
| TLS dates | Certificates are backdated two days. Older OpenSSL versions use Python `cryptography` for the dated leaf | The first build generated a certificate that began after the Portal clock |
| Sign-in route | `ca.account.sony.com` serves the embedded page for the authorization GET and page assets | The older ESP32 handler returned the project's `invalid_grant` JSON before the exploit page could open |
| Socket capacity | The configuration reserves sixteen lwIP sockets | The Portal opens several HTTPS connections during the update and WebView stages |

The `invalid_grant` response seen on the Portal was produced by the ESP32 firmware's original SSO handler. It did not establish that Sony had rejected the account. The S3 route was changed to serve the embedded page during the sign-in WebView flow while retaining the existing response for other token requests.

## Troubleshooting record

### The initial network connection was unstable

The Portal joined the ESP32 access point, but the screen sometimes remained blank after the Wi-Fi association. The serial trace showed background network checks and TLS attempts. The PC's own Wi-Fi adapter was disabled during part of the investigation, which prevented a second host from inspecting the exchange over the air. The CP210x serial trace became the authoritative diagnostic path.

### The Portal reported a date and time problem

The Portal showed `12/27/26 5:21 AM` in Central time while the PC showed about `5:41 AM` Central. The first generated leaf certificate began at approximately `5:29 AM` Central. A Portal clock before that point could reject the TLS connection before an HTTP request reached the dispatcher.

The certificate generator was then corrected so its fallback path also honors the two-day backdate. The rebuilt leaf began two days before build time. After that image was flashed, the serial trace showed successful HTTPS telemetry, update manifest, and authorization requests.

### The sign-in screen returned JSON

The Portal displayed an object containing `error=invalid_grant`, `error_code=4159`, and an invalid refresh token message. Source inspection showed the exact response in `main/http_server.c`. The response was intentional behavior inherited from the project server. The ESP32 handler was updated to serve the page and JavaScript assets for the authorization GET route.

### The final run loaded the page and launcher

The final serial trace included the following stages.

```text
GET connectivitycheck.gstatic.com/generate_204
GET www.google.com/generate_204
POST telemetry-web.api.playstation.com/api/telemetry/v1/publish/
GET dwc.dl.playstation.net/.../info/info.json
GET ca.account.sony.com/api/authz/v3/oauth/authorize
GET ca.account.sony.com/v8prim.js
GET ca.account.sony.com/root_adb_payload.js
GET ca.account.sony.com/root_adb.js
GET ca.account.sony.com/root_ui.js
POST ca.account.sony.com/_report ... raw.verdict SHELL_OK
```

The Portal subsequently reached the Vulcan launcher. The earlier validation trace recorded the automatic launcher request as `GET /launcher.apk` with 883,875 bytes and a successful install and start report. The user confirmed the same outcome on the final Portal screen.

## Reproduction path

The repository's build helper performs the preparation in this order.

```mermaid
sequenceDiagram
    participant Host
    participant Build as build_and_flash.py
    participant ESP as ESP32-S3
    participant Portal as Portal 6.0.0

    Host->>Build: make_certs.py
    Build-->>Host: dated leaf and SNTP epoch
    Host->>Build: stage --fw73 --apk
    Build-->>Host: web_content.c and web_content.h
    Host->>Build: ESP-IDF build and flash
    Build->>ESP: firmware image
    Build->>ESP: Vulcan APK at 0x300000
    Portal->>ESP: join PSPortalJailbreak
    Portal->>ESP: DNS and SNTP queries
    Portal->>ESP: update, telemetry, and authorization requests
    ESP-->>Portal: local responses and page assets
    Portal->>ESP: launcher download after root stage
    ESP-->>Portal: Vulcan APK bytes
```

The tested command was

```powershell
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --port COM5
```

The helper accepts `--no-flash` for a build-only run and `--adbkey` for an explicit public ADB key path. The key is injected at build time into the payload. The working tree does not need a generated `main/generated` directory before the helper runs.

The web variant is staged in `.build-staging/` so it does not collide with the ESP-IDF `build/` directory on a new checkout. This fixed the clean-build failure observed while preparing this repository.

## Evidence and interpretation

| Evidence | Direct observation | Interpretation used in this record |
| --- | --- | --- |
| Board identification | esptool reported ESP32-S3 v0.2 and 8 MB GD flash | The S3 target and 8 MB configuration match the connected hardware |
| Firmware boot | Serial output showed the AP, DNS, SNTP, APK partition, and both web servers | The flashed image initialized all local services |
| Portal lease | DHCP assigned `192.168.4.2` | The Portal reached the isolated network and received the expected address |
| HTTPS flow | The serial trace showed successful HTTP dispatcher lines after TLS handshakes | The certificate and dispatcher accepted the Portal's requests |
| Exploit page | The Portal displayed a Jailbreak page and button | The sign-in route served the expected page assets |
| Root stage | The report stream included `SHELL_OK` | The payload reached the shell stage during that run |
| Launcher | The Portal displayed Vulcan setup and settings | The launcher was installed and opened successfully |

The final run established an end-to-end device result. It does not establish a population-level success rate. The available cold-boot sample was three attempts, with two successes.

## Files used for papers

`docs/VALIDATION.md` provides a compact evidence table and the cold-boot record. `docs/ARCHITECTURE.md` explains the service boundaries and request flow. This document supplies the connected narrative for a methods or systems appendix.

When citing the run, keep these claims separate.

- The firmware was flashed to an ESP32-S3 and reached the Portal's local network flow.
- The Portal was running system software 6.0.0.
- The `--fw73 --apk` chain reached the Vulcan launcher in the observed run.
- The three-run cold-boot sample produced two observed successes.
- The implementation and payload derive from the projects listed in the provenance section.

## Limits and maintenance notes

Root and wireless ADB are temporary across a Portal reboot. Installed applications and the Vulcan home role persist in the observed configuration. The native stage can fail intermittently after repeated attempts in one boot, so the recorded recovery is to reboot the Portal and retry.

The certificate and generated C arrays are build products. A fresh build creates new certificate material and a new time epoch. The cached launcher is verified by SHA-256 before it is written to the board.

The repository contains the source and payload artifacts needed for this work. ESP-IDF toolchains, the host ADB private key, cached downloads, certificates generated during a build, and serial logs from a particular machine remain outside version control or are regenerated locally.
