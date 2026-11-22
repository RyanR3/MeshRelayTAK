# MeshRelay ATAK Plugin

MeshRelay PTT is a push-to-talk communications plugin for [ATAK](https://tak.gov) that provides secure voice and channel management directly within the ATAK interface. Fully interoperable with the MeshRelay standalone Android app and server.

## Features

### Voice Communications
- Push-to-Talk with native 16 kHz Opus audio (interoperable with the MeshRelay app and server)
- Broadcast, Direct Talk, and Group Talk modes
- Dual Watch — monitor and transmit on two channels simultaneously
- Per-sender mixing so simultaneous talkers stay clear, with a jitter buffer for unstable networks
- Full-duplex audio with echo suppression
- Bluetooth and USB audio device support

### PTT Feedback Tones
- Local tones for floor granted, floor denied, channel busy, PTT released, and connection lost/restored
- Multicast presence tones when another user joins or leaves the mesh
- In-app tone volume (Low / Mid / Full) plus an on/off toggle, independent of system volume
- Incoming voice begins silently — no beep when another user talks

### Channel Management
- Multiple PTT channels with independent addressing
- Custom channel naming and color coding
- Per-channel encryption toggle
- Dynamic mutual-aid channels from server
- Create and disband ad-hoc group channels
- Always-listen channel monitoring with correct per-channel attribution
- Broadcast (single-talker, listen-only) channel enforcement

### Encryption & Security
- AES-256 encryption with SHA-256 key derivation
- Per-channel encryption control
- Server authentication with username/password

### Network Modes
- **Multicast** — LAN-based communication for local networks
- **Server** — UDP relay for NAT traversal and internet connectivity, with automatic reconnect and liveness detection
- RTP-aligned audio for interoperability with the MeshRelay app/server
- Network interface selection (Auto, ZeroTier, WiFi, VPN)

### Hardware Support
- Hardware PTT button with configurable key mapping (works in the background / screen off via the accessibility service)
- USB-C / Falcom and Samsung XCover PTT key support
- Floating on-screen PTT button overlay
- Coexists with the MeshRelay standalone app — the plugin and app yield the hardware PTT key to whichever is in the foreground
- Android 14+ accessibility service compatibility

### MCX (In Progress)
Groundwork for MCX-style operation is landing incrementally alongside the app and server: RTP-aligned audio, talk-floor control, and group types. Not everything is wired end-to-end yet; more will follow in upcoming releases.

> **Note:** Text messaging has been removed from the plugin — ATAK's own chat / DM handles messaging, so the duplicate feature was retired.

### Radio Channels on the Map
- A radio (LMR) channel bridged by the MeshRelay server can appear in ATAK as a map marker
- Tap the marker and press play in its radial menu to listen in the background; press stop to end
- The marker shows "(listening)" and a blue ring pulses around it while audio is coming through
- Listen-only, through your MeshRelay sign-in; needs a MeshRelay server that publishes radio channel markers

### Plugin Window
- Minimize (-) hides the window and keeps MeshRelay running; X turns MeshRelay off (asks first if you are listening to a radio channel)
- QR sign-in: scan the one-time code from the server dashboard; the plugin keeps the device key the server issues, so it stays signed in

## Requirements

- ATAK 5.6, 5.7 or 5.8 CIV (official tak.gov / Play Store build)
- One APK per ATAK version: install the one that matches your ATAK

## Installation

1. Download the APK for your ATAK version from [Releases](https://github.com/RyanR3/MeshRelayTAK/releases) (current: V3.2, plugin 1.1)
   - ATAK 5.6: `ATAK-Plugin-MeshRelay-1.1--5.6.0-civ-release.apk`
   - ATAK 5.7: `ATAK-Plugin-MeshRelay-1.1--5.7.0-civ-release.apk`
   - ATAK 5.8: `ATAK-Plugin-MeshRelay-1.1--5.8.0-civ-release.apk`
2. Sideload the plugin APK or import via ATAK plugin manager
3. Load and enable the MeshRelay plugin in ATAK (Plugins)

## Related

- [MeshRelay Standalone App](https://github.com/RyanR3/MeshRelay) — Android standalone PTT app
- [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer) — Go server for relay mode
