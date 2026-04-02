# MeshRelay ATAK Plugin

MeshRelay PTT is a push-to-talk communications plugin for [ATAK](https://tak.gov) that provides secure voice, text messaging, and channel management directly within the ATAK interface. Fully interoperable with the MeshRelay standalone Android app.

## Features

### Voice Communications
- Push-to-Talk with raw PCM audio (32kHz mono 16-bit)
- Broadcast, Direct Talk, and Group Talk modes
- Dual Watch — monitor and transmit on two channels simultaneously
- Full-duplex audio with echo suppression
- Bluetooth and USB audio device support

### Channel Management
- Multiple PTT channels with independent addressing
- Custom channel naming and color coding
- Per-channel encryption toggle
- Dynamic mutual aid channels from server

### Text Messaging
- Direct one-to-one and broadcast messaging
- Persistent message history with conversation view

### Encryption & Security
- AES-256 encryption with SHA-256 key derivation
- Per-channel encryption control
- Server authentication with username/password

### Network Modes
- **Multicast** — LAN-based communication for local networks
- **Server** — UDP relay for NAT traversal and internet connectivity
- Network interface selection (Auto, ZeroTier, WiFi, VPN)

### Hardware Support
- Hardware PTT button with configurable key mapping
- Floating on-screen PTT button overlay
- Android 14+ accessibility service compatibility

## Requirements

- ATAK 5.6.0 CIV or later

## Installation

1. Download the latest APK from [Releases](https://github.com/RyanR3/MeshRelayTAK/releases)
2. Sideload the plugin APK or import via ATAK plugin manager

## Related

- [MeshRelay Standalone App](https://github.com/RyanR3/MeshRelay) — Android standalone PTT app
- [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer) — Go server for relay mode
