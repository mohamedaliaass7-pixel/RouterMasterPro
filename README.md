# Router Master Pro — Native Android Application (Stages 1 + 2 + 3 + 4)

- **Package Name:** `com.routermaster.pro`
- **Version:** `1.3.0-stage4` (`versionCode = 4`)
- **Priority Router:** ZTE H1601P V9
- **Default Language:** Arabic (`ar`, RTL) with English (`en`, LTR) switcher
- **Theme:** Dark Navy & Cyan default with optional Light mode
- **Stack:** Kotlin, Jetpack Compose, Material Design 3, MVVM, Coroutines/Flow, Room v3 (`MIGRATION_1_2`, `MIGRATION_2_3`), Android Keystore (AES-256-GCM), BiometricPrompt, WorkManager, OkHttp, Android WebView, FileProvider, Gradle Kotlin DSL.

## Implemented Stages (All Previous Stages Preserved)
- **Stage 1:** Router connection (gateway detection, HTTP/HTTPS, per-host LAN self-signed TLS), Dashboard (no fake data), host-restricted Router Admin WebView, modular adapter registry prioritizing ZTE H1601P V9, Room v1, Keystore vault.
- **Stage 2:** Connected devices listing & details, search & filters, custom naming, capability-gated blocking/unblocking/pause/timed pause (never simulated), Access Control (MAC Filter), persistent Event History, and New Device Detection.
- **Stage 3:** Live upload/download speed (`TrafficStats`), router uptime & WAN telemetry (explicitly tagged by measurement source), daily usage history & Compose Canvas charts, per-device consumption when supported, Ping/DNS/Wi-Fi signal & coverage diagnostics, Android 13+ notifications, 15-minute WorkManager background monitoring, and UTF-8 BOM CSV export via `FileProvider`.
- **Stage 4 (`بيانات دخول الراوتر`):**
  1. Change router admin password (capability-gated, never simulated).
  2. Change router admin username only when supported by the detected model.
  3. Save credentials securely per router profile in Android Keystore (AES-256-GCM) with explicit consent.
  4. Biometric or device lock screen protection (`BiometricPrompt`).
  5. Reveal saved password only after verification.
  6. Copy saved password securely (`ClipDescription.EXTRA_IS_SENSITIVE` on Android 13+) + clipboard clear.
  7. Delete saved credentials with verification.
  8. Guided "نسيت كلمة السر" flow (honest, zero bypass).
  9. Guided "نسيت اسم المستخدم" flow (honest, zero bypass).
  10. Recover previously saved credentials across all saved profiles from Android Keystore.
  11. Change credentials from an authorized host-restricted WebView admin session.
  12. Official recovery guide by router model (ZTE H1601P V9 priority + ZTE ZXHN, TP-Link, Huawei, Generic).
  13. Last-resort Factory Reset guide.
  14. Prominent warning before losing ISP internet settings (PPPoE/VDSL/VLAN) with a 3-point confirmation checklist.
  15. Multi-router profile support (create, switch, delete, isolated encrypted vault per profile).

## Build & Test in Android Studio
```bash
./gradlew testDebugUnitTest assembleDebug
```
See `COMPATIBILITY_REPORT_AR.md` for the full Arabic compatibility report distinguishing verified code, hardware-dependent Android functions, and unverified live ZTE H1601P V9 endpoints.
