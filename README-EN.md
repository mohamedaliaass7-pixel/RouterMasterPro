# Router Master Pro — Final Release (v1.0.0)

Native Android router administration application built with **Kotlin**, **Jetpack Compose**, **Material Design 3**, **MVVM**, **Coroutines**, **Room (v3)**, **Android Keystore (AES-256-GCM)**, **BiometricPrompt**, **WorkManager**, and host-restricted **Android WebView**, prioritizing **ZTE H1601P V9**.

- **Application Name**: `Router Master Pro`
- **Package Name**: `com.routermaster.pro`
- **Version**: `1.0.0` (`versionCode = 5`)
- **SDK Support**: `minSdk = 26` (Android 8.0) through `targetSdk = 35` (Android 15)
- **Languages**: Arabic (default, full RTL) and English (LTR)
- **Themes**: Professional Dark Navy & Cyan (default) + optional Light Mode

---

## Key Capabilities Across All Stages

1. **Home & Connection**: Local gateway detection (`Wi-Fi`, `Ethernet`, and authorized `VPN`), manual IP entry (default `192.168.1.1`), HTTP/HTTPS probing, per-host opt-in self-signed LAN TLS, explicit timeout & HTTP 401/403 session expiration handling, duplicate-request guards, and an honest dashboard with zero fabricated data.
2. **Connected Devices & Access Control**: Verified XML device parsing (`ZteH1601pV9Adapter`), search & status filters, persistent custom naming, device details, new device detection, persistent event history, and capability-gated blocking/unblocking/temporary & timed pause (never simulated).
3. **Usage, Telemetry & Diagnostics**: Live Android device speed (`TrafficStats`), router WAN totals & uptime when supported, Room daily usage persistence with native Compose Canvas charts, Ping/DNS diagnostics, Wi-Fi RSSI & coverage meter, Android 13+ notifications, 15-minute WorkManager background checks, and UTF-8 BOM CSV export via `FileProvider`.
4. **Tools, WebView, Reboot & Authorized VPN**: Full host-restricted Router Admin WebView (with `DisposableEffect` cleanup, load progress bar, main-frame error banner, and logout confirmation), capability-gated Router Reboot with confirmation dialog, and Authorized VPN Remote Management status & guidance (`TRANSPORT_VPN`).
5. **Router Credentials & Account Recovery (`بيانات دخول الراوتر`)**: Multi-router profiles, AES-256-GCM Keystore vault with explicit consent, BiometricPrompt protection for reveal/copy/recover/delete, Android 13+ `EXTRA_IS_SENSITIVE` clipboard handling, confirmation dialogs before destructive deletes, official model recovery guides (ZTE H1601P V9 priority), and last-resort factory reset checklist warning before losing ISP settings.

---

## Build Final APK (`RouterMasterPro-Final.apk`)

Requires **Android Studio Ladybug/Meerkat+** (or JDK 17 + Android SDK Platform 35):

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:copyFinalApk
```

Output APK location:
`app/build/outputs/apk/RouterMasterPro-Final.apk`

---

## Included Documentation

- `README-AR.md` — Arabic overview
- `Compatibility-Report.md` — Detailed ZTE H1601P V9 & generic router compatibility matrix
- `Test-Report.md` — Honest verification and test coverage report
- `Installation-Guide-AR.md` — Arabic build & Android installation guide
- `User-Guide-AR.md` — Complete Arabic user manual
