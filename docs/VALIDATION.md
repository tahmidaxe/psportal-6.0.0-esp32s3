# Validation record

This file separates device observations from the conclusions drawn from them. It records the successful ESP32-S3 and Portal session with the original Vulcan APK, followed by the later flash of the Portal-specific APK.

## Portal run with the original launcher

| Check | Result | Evidence |
| --- | --- | --- |
| S3 connection | Pass | CP210x bridge present on `COM5` |
| Flash write | Pass | esptool verified the application image and APK partition |
| Firmware boot | Pass | AP, DHCP, DNS, SNTP, HTTP, and HTTPS startup messages appeared |
| Portal association | Pass | Portal joined and received `192.168.4.2` |
| Network checks | Pass | Portal requests reached the dispatcher after the certificate fix |
| Update flow | Pass | Update manifest requests appeared in the serial log |
| Sign-in route | Pass | Authorization GET served the embedded page |
| Page assets | Pass | `v8prim.js`, `root_adb_payload.js`, `root_adb.js`, and `root_ui.js` loaded |
| Root stage | Pass | Report stream included `raw.verdict SHELL_OK` |
| Launcher | Pass | User saw the Vulcan setup screen and Vulcan settings |

## Launcher refresh on December 28, 2026

The ESP32-S3 was rebuilt and reflashed on `COM5` with `assets/Vulcan-Portal-0.37.1-45.apk`. The APK is 902,978 bytes and has SHA-256 `776bd3886c86205273e5521d4badcb39dfb47b7372af83128fb9c8d881428818`. Its manifest identifies package `dev.vulcanlauncher.portal`, version code `45`, version name `0.37.1-portal.5`, and launch activity `dev.vulcanlauncher.MainActivity`. ZIP integrity and the APK signature verified before flashing.

The build script now uses this pinned local APK and generates an install script that starts its package and requests the Android HOME role for it. The new package ID differs from the original `dev.vulcanlauncher`, so a prior installation of the original launcher on the Portal remains installed until it is removed there.

ESP-IDF built the `--fw73 --apk` image for the connected ESP32-S3 v0.2 with 8 MB flash. Esptool wrote the application image and APK at `0x300000`, then verified both writes by hash. After a reset, the board reported the following state over `COM5`:

```text
AP 'PSPortalJailbreak' up on channel 1 (open), gateway 192.168.4.1
launcher APK present: 902978 bytes (partition 'launcher' @ 0x300000)
Server listening on port 443
http :80 + https :443 up
```

This confirms the board flash, boot, and local service startup. Installation and launch of this specific APK on the Portal await a new Portal-side run.

## Serial evidence from the original launcher run

The board booted with the following important state.

```text
Chip type: ESP32-S3 (QFN56), revision v0.2
SPI Flash Size: 8MB
AP 'PSPortalJailbreak' up on channel 1, gateway 192.168.4.1
DNS responder on :53, A queries -> 192.168.4.1
NTP responder on :123
launcher APK present: 883875 bytes
Server listening on port 443
http :80 + https :443 up
```

After the Portal joined, the dispatcher showed successful requests for the network probes, telemetry, update manifest, authorization page, and page assets. The report stream then showed root-stage messages ending in `SHELL_OK`.

## Earlier automatic validation

The tracked `7_3_0_WIP/VALIDATION_6_0_0.md` records the earlier clean-device run. Its evidence included the following output.

```text
raw.root.dex bytes=49460 key=709 b64=30580
raw.root.rc wrote=0_4
GET 192.168.4.1/launcher.apk -> asset -> /launcher.apk (883875 B)
exfil /rb: FORBID=1. DLRC=0 SIZE=883875. Success. PMRC=0.
INSTALLED=package:/data/app/.../dev.vulcanlauncher.../base.apk
Starting: Intent { cmp=dev.vulcanlauncher/.MainActivity }. AMRC=0.
raw.verdict: SHELL_OK via=root_adb
```

The same record reported `adb shell id` with `uid=2000(shell)`, SELinux Permissive, TCP port 5555, and Vulcan in the foreground. It also recorded the Vulcan package as the HOME role holder after the role command was applied.

## Cold-boot observations

| Boot | Outcome | Device evidence |
| --- | --- | --- |
| 1 | Pass | Root markers cleared, launcher request, successful install and start, ADB 5555 |
| 2 | Fail | Native stage did not land, no launcher request, no ADB 5555 |
| 3 | Pass | Root markers cleared, launcher request, successful install and start, ADB 5555 |

The observed count was two successes in three cold boots. The failed run stopped in the native stage, so the launcher installation script was not the cause of that failure. The documented recovery is a Portal reboot followed by one new attempt.

## Failure fixes verified during the work

### Certificate validity

The Portal initially reported a date and time error. The first generated certificate started after the Portal's displayed clock. The generator was changed to preserve the two-day backdate on systems whose OpenSSL version lacks the date options. A rebuilt certificate began two days before generation time. Successful HTTPS requests followed that flash.

### Authorization route

The first ESP32 handler returned `invalid_grant` JSON for the authorization host. Source inspection showed that this body was generated by the firmware itself. The handler now sends the embedded page for the authorization GET and its absolute-path assets. The final serial trace showed the authorization request followed by all four page assets.

### Portal clock

The Portal clock was corrected to Central time during troubleshooting. The final firmware also carries the backdated certificate so a small clock offset does not immediately invalidate the HTTPS leaf.

## Interpretation limits

The device evidence supports an end-to-end result for the tested hardware, firmware version, and payload variant. It does not measure general reliability across Portal units, ESP32-S3 boards, radio environments, or future system software versions. The cold-boot result is a three-run observation and should be reported with that sample size.

The root and ADB state are temporary across a Portal reboot. The installed launcher and home role persisted in the observed device state. The repository records implementation and validation evidence. It does not include a statistical experiment design or a claim of compatibility beyond Portal 6.0.0.
