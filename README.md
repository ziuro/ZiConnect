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

## Download ZiConnect for Android (`v1.0.8` · Build `2080`)

Download the official verified Android APK from the [**GitHub Releases**](https://github.com/ziuro/ZiConnect/releases/latest) page.

| Property | Value |
|---|---|
| Release File | `ZiConnect-Android-v1.0.8.apk` |
| Version | `1.0.8` (Build `2080`) |
| Package ID | `com.ziconnect.app` |
| Supported Android Versions | Android 7.0+ (`minSdk 24` · `targetSdk 36`) |
| Supported Architectures | `arm64-v8a`, `armeabi-v7a` |
| Download Size | `54.09 MB` (`51.59 MiB` / `54,090,922` bytes) |
| APK SHA-256 | `0999de79ec166f65069a338395a468604869c3f4f2f11ab4261f92a793667b18` |
| Signing Certificate SHA-256 | `6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a` |

### What's New in `v1.0.8` (Build `2080`)

- **Permanent E2EE Messaging & Recovery:** Persistent SQLCipher storage, offline outbox queuing, self-history decryption via Cloud Key Vault, isolated background media crypto (`Sodium.runIsolated`), Android fallback-key & last-resort MLS key-package fixes, and race-free wipe/logout cleanup.
- **Carrier Video Calling (ViLTE) & Call UI:** Native carrier video calling alongside WebRTC call/video press-and-hold switching, call-history type indicators, and clean bird brand logo across calling screens.
- **System & Light Themes + Launch Cache:** Adaptive Light and System-default themes, cached launch theme & caller avatars for offline caller ID, Google Drive call-history backup, and unified `4dp` surface corners.
- **Simplified Auth & Settings UI:** Streamlined phone-number onboarding and clean, low-clutter Settings across **End-to-End Encryption**, **Chat Backup**, **Privacy & Security**, **Notifications**, **Account**, **Chat History Sync**, and **Data & Storage**.

### Quick Install Steps

1. Download **`ZiConnect-Android-v1.0.8.apk`** from [Releases](https://github.com/ziuro/ZiConnect/releases/latest) on your Android device (or tap **Update Now** from the in-app notification if you already have an earlier direct build installed).
2. Open the downloaded file and allow **Install unknown apps** if prompted by Android.
3. Tap **Install** (or **Update** if upgrading from `v1.0.6` / `v1.0.5` / `v1.0.4` / `v1.0.3` or an earlier compatible direct build to preserve your local session and settings).

### Optional Desktop Verification

Verify the APK checksum and signing certificate before sideloading:

```bash
# 1. Verify file checksum
shasum -a 256 ZiConnect-Android-v1.0.8.apk
# Expected: 0999de79ec166f65069a338395a468604869c3f4f2f11ab4261f92a793667b18

# 2. Verify APK signing certificate
apksigner verify --verbose --print-certs ZiConnect-Android-v1.0.8.apk
# Expected Signer #1 SHA-256: 6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a
```

---

### Previous Releases (Preserved)

| Version | Build | APK File | SHA-256 | Release Page |
|---|---|---|---|---|
| `1.0.6` | `2060` | `ZiConnect-Android-v1.0.6.apk` (`53,510,314` bytes) | `88d83c531964aea356d4237204e8b38131c1657548240cd87d0beca2d04f00ec` | [v1.0.6](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.6) |
| `1.0.5` | `2053` | `ZiConnect-Android-v1.0.5.apk` (`56,061,286` bytes) | `78a3badf93ffa95b2407c648dfc321808df26aa4f3fc7af460c4a2c79b00d81b` | [v1.0.5-build2053](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.5-build2053) |
| `1.0.5` | `2052` | `ZiConnect-Android-v1.0.5.apk` (`52,998,350` bytes) | `72f78ff3fafeac8f9b4ef6845f05378496a505bbadf1f3d15eeef06609de4e70` | [v1.0.5](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.5) |
| `1.0.4` | `2040` | `ZiConnect-Android-v1.0.4.apk` (`33,934,784` bytes) | `78bf4803ed085e8fed7baa99bb280cfd013395700e6a03acee32a4f601bc77a4` | [v1.0.4](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.4) |
| `1.0.3` | `2039` | `ZiConnect-Android-v1.0.3.apk` (`33,830,880` bytes) | `122ba111eab70fe59bfa2f58c518fcd91be624a2dda2cc856f80884fc348143c` | [v1.0.3](https://github.com/ziuro/ZiConnect/releases/tag/v1.0.3) |
