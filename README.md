# ZiConnect

**Real-time messaging, calling, and social sharing — powered by `@ZiName`.**

ZiConnect brings direct messaging, group conversations, voice and video calls, a focused social feed, and short-form vertical Reels into one clean web and Android experience. Connected with **ZiName**, anyone can discover and reach people by a single `@handle` without exposing personal phone numbers or email addresses.

---

## Core Features of ZiConnect

- **Real-Time Messaging & Message Requests**
  - One-on-one chats and group threads synchronized in real time.
  - Message Requests keep conversations from people outside your mutual circle separate until you accept or decline.
  - Supports replies, reactions, polls, media attachments, pinned chats, typing and presence indicators, and 24-hour Daily Thoughts.
- **Voice, Video & Group Calling**
  - Low-latency peer-to-peer WebRTC audio and video calls with call history and missed-call indicators.
  - Multi-participant group calls with Smart View spotlight layout and compact participant management.
- **Social Feed, Reels & Profile Studio**
  - Browse **For You**, **Following**, **People**, **Chats**, and **Mutual** feeds without cluttered interfaces.
  - Share photo carousels, text posts, and vertical Reels, manage saved bookmarks, and curate your profile.
- **Privacy, Verification & Encrypted Cloud Backups**
  - Private account mode with follow-request approvals, block/restrict tools, and content reporting.
  - Optional Android Google Drive chat backups encrypted on-device with **AES-256-GCM** and **Argon2id** (`drive.file` scoped access — keys stay on your device).
  - Self-service account management and permanent account deletion controls.

---

## About ZiName (`@universal-id`)

**ZiName** is the universal identity layer behind ZiConnect:

- **One Handle Everywhere:** Replace fragmented usernames and exposed contact info with a single verifiable `@ZiName` handle.
- **OAuth 2.0 + PKCE Sign-In:** Uses standard Authorization Code + Proof Key for Code Exchange (`S256`) so client apps never handle your raw password across redirects.
- **Strict Public Privacy Boundaries:** Guest and directory lookups only display public profile details (display name, `@handle`, bio, avatar) — never private email addresses, phone numbers, or birthdates.
- **Connected App & Device Controls:** Inspect connected app permissions (scopes), review active device sessions, and revoke individual sessions or apps at any time.

---

## Download ZiConnect for Android (`v1.0.6` · Build `2060`)

Download the official verified Android APK from the [**GitHub Releases**](https://github.com/ziuro/ZiConnect/releases/latest) page.

| Property | Value |
|---|---|
| Release File | `ZiConnect-Android-v1.0.6.apk` |
| Version | `1.0.6` (Build `2060`) |
| Package ID | `com.ziconnect.app` |
| Supported Android Versions | Android 7.0+ (`minSdk 24` · `targetSdk 36`) |
| Supported Architectures | `arm64-v8a`, `armeabi-v7a` |
| Download Size | `53.51 MB` (`51.03 MiB` / `53,510,314` bytes) |
| APK SHA-256 | `88d83c531964aea356d4237204e8b38131c1657548240cd87d0beca2d04f00ec` |
| Signing Certificate SHA-256 | `6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a` |

### What's New in `v1.0.6` (Build `2060`)

- **Unified Flagship Calling Screen UI:** Image-3 hero portrait layout (`>50%` portrait height across both SIM and WebRTC calls), enlarged borderless top-left `ziconnect` brand mark beside top-right action buttons, clean `Default User Profile` fallback silhouettes, and no duplicate small circular avatar.
- **SIM Parity & Lock-Screen Incoming Fix:** Full Telecom lock-screen, screen-off, and foreground parity with internet calls across incoming alerts and Frame-0 overlays, eliminating duplicate dialer screens and stale ongoing notifications.
- **SIM Missed Call Notifications & Launcher Badges:** Expandable grouped SIM missed-call notifications opening directly into ZiConnect with synchronized launcher badge counts.
- **Smart Call History, Contact Profile & Calling Settings:** Simultaneous Google Phone-style incoming/outgoing call grouping with SIM slot indicators, saved-name vs full-name clarity, capped scrollable contact call history with quick Block/Delete controls, multi-select bulk deletion, and a dedicated Call Settings hub.
- **Smaller Optimized Binary:** Icon tree-shaking (~95% reduction on bundled icon font) and separated debug symbols trimmed universal APK size by `2.55 MB` (`53.51 MB`) and AAB size by `4.17 MB`.

### Quick Install Steps

1. Download **`ZiConnect-Android-v1.0.6.apk`** from [Releases](https://github.com/ziuro/ZiConnect/releases/latest) on your Android device (or tap **Update Now** from the in-app notification if you already have an earlier direct build installed).
2. Open the downloaded file and allow **Install unknown apps** if prompted by Android.
3. Tap **Install** (or **Update** if upgrading from `v1.0.5` / `v1.0.4` / `v1.0.3` or an earlier compatible direct build to preserve your local session and settings).

### Optional Desktop Verification

Verify the APK checksum and signing certificate before sideloading:

```bash
# 1. Verify file checksum
shasum -a 256 ZiConnect-Android-v1.0.6.apk
# Expected: 88d83c531964aea356d4237204e8b38131c1657548240cd87d0beca2d04f00ec

# 2. Verify APK signing certificate
apksigner verify --verbose --print-certs ZiConnect-Android-v1.0.6.apk
# Expected Signer #1 SHA-256: 6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a
```

---

### Previous Releases (Preserved)

| Version | Build | APK File | SHA-256 | Release Page |
|---|---|---|---|---|
| `1.0.5` | `2053` | `ZiConnect-Android-v1.0.5.apk` (`56,061,286` bytes) | `78a3badf93ffa95b2407c648dfc321808df26aa4f3fc7af460c4a2c79b00d81b` | [v1.0.5-build2053](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.5-build2053) |
| `1.0.5` | `2052` | `ZiConnect-Android-v1.0.5.apk` (`52,998,350` bytes) | `72f78ff3fafeac8f9b4ef6845f05378496a505bbadf1f3d15eeef06609de4e70` | [v1.0.5](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.5) |
| `1.0.4` | `2040` | `ZiConnect-Android-v1.0.4.apk` (`33,934,784` bytes) | `78bf4803ed085e8fed7baa99bb280cfd013395700e6a03acee32a4f601bc77a4` | [v1.0.4](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.4) |
| `1.0.3` | `2039` | `ZiConnect-Android-v1.0.3.apk` (`33,830,880` bytes) | `122ba111eab70fe59bfa2f58c518fcd91be624a2dda2cc856f80884fc348143c` | [v1.0.3](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.3) |
