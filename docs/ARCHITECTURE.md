# Architecture

The firmware turns an ESP32-S3 into the Portal's local network peer. It creates the access point, supplies the small network services used by the Portal's setup screens, and routes the intercepted HTTPS requests to the tracked page and payload assets.

```mermaid
flowchart LR
    Portal[Portal 6.0.0]
    AP[Wi-Fi SoftAP\n192.168.4.1]
    DHCP[DHCP lease\n192.168.4.2]
    DNS[DNS\nA to 192.168.4.1]
    NTP[SNTP\nbuild epoch plus uptime]
    HTTP[HTTP dispatcher]
    HTTPS[HTTPS dispatcher]
    Update[Update manifest]
    Telemetry[Telemetry OK response]
    Auth[Authorization page route]
    Page[Embedded page assets]
    APK[Launcher partition\n0x300000]

    Portal --> AP
    AP --> DHCP
    Portal --> DNS
    Portal --> NTP
    Portal --> HTTP
    Portal --> HTTPS
    HTTP --> Update
    HTTPS --> Telemetry
    HTTPS --> Auth
    Auth --> Page
    Page --> Portal
    Portal -->|post-root download| APK
    APK --> Portal
```

## Service boundaries

| Service | Source | Interface | Behavior |
| --- | --- | --- | --- |
| SoftAP and DHCP | `main/wifi_ap.c` | 2.4 GHz Wi-Fi | Creates `PSPortalJailbreak` and leases the Portal an address |
| DNS | `main/dns_server.c` | UDP 53 | Answers A queries with the ESP32 gateway |
| SNTP | `main/ntp_server.c` | UDP 123 | Returns a build-time NTP epoch advanced by uptime |
| HTTP | `main/http_server.c` | TCP 80 | Serves status, probes, and the launcher APK |
| HTTPS | `main/http_server.c` | TCP 443 | Routes the update, telemetry, authorization, and page flows |
| APK storage | `main/apk_store.c` | Flash partition | Reads the launcher bytes from `0x300000` |
| Asset generation | `tools/make_web_content.py` | Build host | Produces C arrays for the page, update manifest, and TLS material |

## Request routing

The dispatcher uses the HTTP `Host` header after removing the query component from the path. The update host returns the bundled manifest for the expected information path. Telemetry receives a small successful JSON response. The Sony authorization GET route receives the embedded page and its assets so the WebView can start the exploit page before the normal account flow completes. Probe hosts receive empty success responses. The gateway serves the status page and the APK path.

The sign-in route was the key S3 behavior change. The original handler returned the standard `invalid_grant` JSON body for `ca.account.sony.com`. The final handler serves the page for the authorization GET, page assets, and lightweight report paths. Token requests retain the existing refusal body.

## Build data flow

```mermaid
flowchart TD
    Source[Tracked web and payload files]
    ADB[Host ADB public key]
    Cert[make_certs.py]
    Stage[build_and_flash.py staging]
    Embed[make_web_content.py]
    Generated[main/generated]
    IDF[ESP-IDF build]
    App[ESP32-S3 application image]
    APK[Vulcan APK]
    Board[Flash on the board]

    Source --> Stage
    ADB --> Embed
    Cert --> Embed
    Stage --> Embed
    Embed --> Generated
    Generated --> IDF
    IDF --> App
    App --> Board
    APK --> Board
```

The certificate generator writes a two-day backdated leaf. It first tries the OpenSSL date options and uses Python `cryptography` when the installed OpenSSL version does not accept them. That fallback matters because the Portal can report a clock slightly behind the host build time.
