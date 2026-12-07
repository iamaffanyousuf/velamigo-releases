# Velamigo – Official Releases

**Private. Direct. Effortless.**

Velamigo is a peer-to-peer file-sharing and media-streaming platform designed to make sharing files, streaming videos, and collaborating across devices simple and private.

This repository contains official Android APK releases, version history, release notes, and download information for Velamigo.

## 📥 Download Velamigo

Get the latest Android release from the GitHub Releases page:

**[Download Latest Release](https://github.com/iamaffanyousuf/velamigo-releases/releases/latest)**

| Information | Details |
|---|---|
| Application | Velamigo |
| Package ID | `app.velamigo.share` |
| Current Version | 1.0.0 |
| Platform | Android |
| Distribution | APK |

## ✨ Features

- **Direct P2P File Sharing:** Transfer files directly between connected devices using WebRTC.
- **Private Sharing Rooms:** Create private rooms and invite others using a room code.
- **Password Protection:** Protect sharing rooms with an optional password.
- **Real-Time Chat:** Communicate with connected peers.
- **Video Streaming:** Stream videos directly from another device.
- **Watch Together:** Synchronize video playback with other participants.
- **No Mandatory Accounts:** Start sharing without creating an account.
- **No Central File Storage:** Files are not uploaded to a central cloud-storage service.
- **Cross-Platform Access:** Join sharing rooms through a web browser or the Android application.

## 🔐 Privacy & Security

Velamigo is designed around direct peer-to-peer communication.

- WebRTC provides encrypted data transport using DTLS.
- File chunks are verified using SHA-256 integrity checks.
- Private rooms support password protection.
- Room access can be controlled by the host.
- No TURN relay infrastructure is used; direct connectivity depends on network compatibility.

**Important:** File-transfer data is intended to travel directly between peers. Signaling infrastructure coordinates connections and room management but does not act as central file storage.

## 📱 Installation

1. Visit the [Latest Releases](https://github.com/iamaffanyousuf/velamigo-releases/releases/latest) page.
2. Download the latest `Velamigo-*.apk` file.
3. Open the downloaded APK on your Android device.
4. Allow installation from your browser or file manager if Android requests permission.
5. Complete installation and launch Velamigo.

## 🌐 Web Application

You can also access Velamigo directly through your browser without installing the Android application.

**[Open Velamigo Web App](https://velamigo.vercel.app/)**

## 📋 Version History

| Version | Release | Description |
|---|---|---|
| 1.0.0 | Initial Release | First public release of Velamigo |

For detailed changes, see the [Release Notes](https://github.com/iamaffanyousuf/velamigo-releases/releases).

## ⚙️ Network Requirements

- An active internet or local network connection.
- A compatible modern browser or supported Android device.
- Direct WebRTC connectivity between peers.

Velamigo uses STUN-assisted connectivity without TURN relays. Some restrictive networks may prevent direct peer connections.

## 🛠️ Technology

- React
- TypeScript
- Vite
- Node.js
- Express
- WebSocket
- WebRTC
- Capacitor
- Android / Gradle

## ⚠️ Disclaimer

Velamigo is provided as-is. Transfer speeds and connection availability depend on the devices, network conditions, and NAT configurations of connected peers.

Always verify that you are sharing files with trusted recipients.

## 📬 Support & Feedback

Found a bug or have a suggestion?

Please open an issue in this repository or contact the project developer.

---

**Velamigo – Share directly. Stay connected.**

© 2026 Velamigo. All rights reserved.
