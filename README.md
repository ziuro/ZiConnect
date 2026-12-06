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

## Download ZiConnect for Android (`v1.0.3`)

Download the official verified Android APK from the [**GitHub Releases**](https://github.com/ziuro/ZiConnect/releases/latest) page.

| Property | Value |
|---|---|
| Release File | `ZiConnect-Android-v1.0.3.apk` |
| Version | `1.0.3` (Build `2039`) |
| Package ID | `com.ziconnect.app` |
| Supported Android Versions | Android 7.0+ (`minSdk 24` · `targetSdk 36`) |
| Supported Architectures | `arm64-v8a`, `armeabi-v7a` |
| Download Size | `33.83 MB` (`32.26 MiB` / `33,830,880` bytes) |
| APK SHA-256 | `122ba111eab70fe59bfa2f58c518fcd91be624a2dda2cc856f80884fc348143c` |
| Signing Certificate SHA-256 | `6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a` |

### Quick Install Steps

1. Download **`ZiConnect-Android-v1.0.3.apk`** from [Releases](https://github.com/ziuro/ZiConnect/releases/latest) on your Android device.
2. Open the downloaded file and allow **Install unknown apps** if prompted by Android.
3. Tap **Install** (or **Update** if upgrading from an earlier compatible direct build to preserve your local session and settings).

### Optional Desktop Verification

Verify the APK checksum and signing certificate before sideloading:

```bash
# 1. Verify file checksum
shasum -a 256 ZiConnect-Android-v1.0.3.apk
# Expected: 122ba111eab70fe59bfa2f58c518fcd91be624a2dda2cc856f80884fc348143c

# 2. Verify APK signing certificate
apksigner verify --verbose --print-certs ZiConnect-Android-v1.0.3.apk
# Expected Signer #1 SHA-256: 6b3cc745f2509580029a38e2a0aa531263ba21cd0a357d3510f95f22e9721b8a
```
