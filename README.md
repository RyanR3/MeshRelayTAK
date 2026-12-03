# MeshRelay ATAK Plugin

The MeshRelay ATAK Plugin is a push-to-talk plugin for [ATAK](https://tak.gov). It puts MeshRelay voice channels inside the ATAK screen, with its own connection to a MeshRelay server, to other MeshRelay users on the local network, or directly to MeshRelay phones in range, so you can talk without leaving the map.

It is part of the MeshRelay family:

- **[MeshRelay app](https://github.com/RyanR3/MeshRelay)**: the Android push-to-talk app.
- **[MeshRelay Server](https://github.com/RyanR3/MeshRelayServer)**: the server that links phones, dispatch consoles and radio bridges (open source, AGPL-3.0).
- **MeshRelay ATAK Plugin** (this repository): a complete MeshRelay client inside ATAK, with its own sign-in. It does not need the MeshRelay app.
- **[MeshRelay Lite](https://github.com/RyanR3/MeshRelayLite)**: a smaller ATAK plugin that has no connection of its own and instead controls the MeshRelay app on the same phone.

Use one plugin or the other, not both: see [Known limits](#known-limits).

## Download

**Latest release: [V3.5](https://github.com/RyanR3/MeshRelayTAK/releases/latest)** (plugin version 1.5). There is one APK per ATAK version. Install the one that matches the ATAK on the phone:

| Plugin APK | ATAK version |
|---|---|
| `ATAK-Plugin-MeshRelay-1.5--5.6.0-civ-release.apk` | ATAK-CIV **5.6.x** |
| `ATAK-Plugin-MeshRelay-1.5--5.7.0-civ-release.apk` | ATAK-CIV **5.7.x** |
| `ATAK-Plugin-MeshRelay-1.5--5.8.0-civ-release.apk` | ATAK-CIV **5.8.x** |

All three are signed release builds from the tak.gov third-party plugin pipeline.

## Requirements

- **Official ATAK-CIV 5.6, 5.7 or 5.8**, from the Google Play Store or tak.gov. The plugin is tak.gov-signed, so it loads only on official ATAK builds. It will not load on a developer (SDK) build of ATAK.
- For server features (sign-in, server and agency channels, always-listen, ad-hoc groups, unit status, emergencies, history, shared channels, channels on the map): a [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer) account, run by your agency or hosted for it by R3 Systems.
- Shared channels need MeshRelay Server v4.12.0 or later. The Listen, Stop, Make my channel and area buttons on shared-channel and area map markers need MeshRelay Server v4.13.0 or later.
- Without a server, the plugin can still talk to other MeshRelay users on the same Wi-Fi or LAN, or to MeshRelay phones in range over Wi-Fi Direct.
- For Wi-Fi Direct and Automatic modes: Google Play services on the phone.

## Install

1. Download the APK for your ATAK version (see the table above) on the phone.
2. Open the file to install it. If Android asks, allow your browser or file manager to install unknown apps. Your MDM can also deploy it.
3. In ATAK, open **Plugins** and load **MeshRelay** if it is not loaded automatically. The MeshRelay button appears on the ATAK toolbar.
4. Open MeshRelay from the toolbar, then Settings, and choose a connection mode. For a server, scan the one-time QR code from your server's dashboard, or enter the server address, your username and password. A server QR code keeps the Server or Automatic mode you chose and otherwise switches to Automatic.

**Updating:** install the new APK over the old one. Each ATAK version's build has its own version code, so an MDM such as Samsung Knox accepts it as an update.

**Starting with ATAK:** if you leave MeshRelay running (you did not turn it off with X), it starts again with ATAK, without opening its window. X turns MeshRelay off until you open it again.

## Features

### Connection modes
- **Server**: through a MeshRelay server over the internet, with secure sign-in and automatic reconnect, also when the first connection fails.
- **Local network**: directly between MeshRelay users on the same Wi-Fi or LAN (multicast).
- **Wi-Fi Direct**: phone to phone over Bluetooth and Wi-Fi with no network, using Google Nearby Connections. Phones relay for each other. Needs Google Play services.
- **Automatic**: the server (when one is set up and reachable), the local network and Wi-Fi Direct at once. Each transmission plays once, whichever way it arrives.

### Network
- **Network panel** on the main screen: the name of the Wi-Fi network the phone is on, the phone's Wi-Fi IP address, and how many MeshRelay users are active. It shows "--" when the phone is not on Wi-Fi.

### Voice
- Push-to-talk with 16 kHz Opus audio, interoperable with the MeshRelay app and server.
- Direct Talk to one user.
- Dual Watch: listen to two channels and talk on either, with the server and on the local network.
- Always listen: hear other channels whatever channel is selected, each transmission labelled with its own channel (server mode).
- Selected channel priority (on by default): while your selected channel has traffic it plays alone, and always-listen, radio and Dual Watch B audio waits until it has been quiet for a moment.
- Mixing of simultaneous talkers, a jitter buffer and reordering for unstable networks.
- Full Duplex option.
- Loudspeaker or earpiece, and Bluetooth and USB audio devices.
- Volume slider that follows the phone's real playback volume and goes all the way down to 0. Emergency audio is not turned down by the slider.

### Audio behaviour
- No call mode: received audio plays without switching the phone into a phone call, so ATAK's own sounds and your media volume are left alone. A Bluetooth headset's microphone link is opened only while you transmit.
- Local tones for floor granted, floor denied, channel busy, queued (keep talking: the server records your transmission and plays it after the current talker), PTT released, and connection lost and restored.
- Presence tones when another user joins or leaves the local network or Wi-Fi Direct.
- Tone volume (Low, Mid, Full) and an on/off switch, separate from the system volume.

### Channels
- Several channels, each with its own name, colour and encryption setting.
- Agency and mutual-aid channels from the server, with the names your agency gives them.
- Ad-hoc groups: create a group with chosen members, accept or decline invitations, and remove groups (a group you created is deleted for all members).
- Listen-only channels (broadcast channels, where only the broadcaster talks, and the server's EMERGENCY channel) are marked, and the plugin does not transmit on them.
- Shared channels (server mode): open **Find channels** to search the channels other agencies share, by name or by area, and add the ones you need to your channel list. Select a shared channel to talk on it, or turn on always-listen for it. The plugin checks with the server after every sign-in that the shared channels you kept are still available to you.
- History: recent transmissions on a channel, with transcripts when your agency has transcription on, and replay. When the server's history is not available, the plugin shows what this phone heard.

### Dispatch and emergencies (server mode)
- Unit status (Available, Busy, En route, On scene, Out of service), shown to dispatch. Busy and Out of service mute channel audio; Direct Talk and emergencies still come through.
- Raise an emergency: Status, then EMERGENCY, opens a 3-second red countdown that you can cancel. The alert carries your position from ATAK's own marker.
- Optional open mic after an emergency, so dispatch can hear what is happening. It is never opened on a radio or bridge channel (100 and up) or in Direct Talk.
- An EMERGENCY hardware button can open the same countdown, only while ATAK is in front. It never sends without the countdown.
- Emergency alerts from others: an alert tone and a dialog with Locate, which moves the map to the caller's position when the alert includes one.

### Channels on the map
- A radio (LMR) channel bridged by the MeshRelay server can appear in ATAK as a map marker.
- Tap the marker and press play in its radial menu to listen in the background; press stop to end.
- The marker shows "(listening)" and a blue ring pulses around it while audio is coming through.
- Listen-only, through your MeshRelay sign-in. Play is offered only on markers from the server you are signed in to.
- Shared-channel markers: tap the marker for **Listen** / **Stop** (hear the channel without changing your selected channel) and **Make my channel** (add it to your list and select it). The marker shows "(listening)" on your phone while you listen.
- Area markers: a button that opens Find channels with the shared channels in that area.
- Marker buttons act only on markers from the server you are signed in to, and only after that server confirms the channel is available to you.

### Hardware PTT buttons
- Headset and Falcom-style media buttons, volume keys, the Samsung XCover key, rugged-phone and accessory PTT buttons that send vendor PTT broadcasts, and the Klein USB shoulder mic (read directly over USB for true press-and-hold).
- Several buttons per role: general PTT, Dual Watch channel A and B, and EMERGENCY.
- Works in the background and with the screen off. Volume keys and other phone keys need the optional accessibility service. Headset media buttons, vendor PTT buttons and the Klein USB mic do not, and the Samsung XCover key can instead be given to MeshRelay in the phone's XCover button setting.
- Button diagnostics shows what each button sends, without transmitting.
- Works alongside the MeshRelay app: while ATAK is in front the plugin handles the buttons. When ATAK is not in front, the plugin leaves the buttons to the MeshRelay app if the app is installed; without the app, the plugin keeps handling them.
- Floating on-screen PTT button.

### Security
- AES-256 channel encryption, with key sharing by QR code and key groups.
- Secure sign-in to the server, with the server's identity checked on every connection.
- QR sign-in: scan the one-time code from the server dashboard; the plugin keeps the device key the server issues.
- Your password, device key and channel keys are stored encrypted on the phone, never in plain storage. If the phone's encrypted storage cannot be opened, they are not saved: the password lasts until ATAK closes and you sign in again the next time.

### Status
- When the server refuses to join this phone, for example because your callsign is the name of another account, the status line says **Not joined** with the server's reason, instead of looking connected. The floating PTT button then does not show LIVE when you press it.

### Plugin window
- Minimize (-) hides the window and keeps MeshRelay running.
- X turns MeshRelay off, and asks first if you are listening to a radio channel.

Text messaging is not part of the plugin: use ATAK's own chat.

## Known limits

- **Wi-Fi Direct has no floor control.** Without a server nothing stops two people talking at once, and there is no busy tone.
- **Over Wi-Fi Direct you hear only your selected channel and Dual Watch B.** Always-listen channels, channel-name updates and the MeshRelay app's Wi-Fi Direct channels (200 to 239) are not carried over Wi-Fi Direct.
- **Encrypted channels over Wi-Fi Direct and the local network work only when every phone has the same encryption setting and key for that channel.** A phone without the key hears nothing on that channel.
- **Do not run Wi-Fi Direct in both the MeshRelay app and the plugin on the same phone.** The phone is then on the mesh twice and plays each transmission twice. Use Wi-Fi Direct or Automatic in only one of them.
- **In Automatic mode, a Wi-Fi network that appears after MeshRelay started can be picked up late** for local-network talk.
- **Emergency position needs MeshRelay server v4.10.0 or later.** Older servers ignore the position the plugin sends with an emergency, so dispatch and TAK see the alert without it. On some server versions, audio from an ad-hoc group can play as your selected channel when you are not on the group channel.
- **Removing an ad-hoc group you did not create only removes it from your list.** The server keeps you a member until you disconnect.
- **Full Duplex stops after 2 minutes**, the maximum length of one transmission.
- **With both MeshRelay plugins loaded, a radio-channel marker shows two play buttons**, one from each plugin. Load only one of the two plugins.
- **Android switches the accessibility service off when the plugin is updated.** Turn it back on after an update if you use it.
- **Text messages are not supported.** Use ATAK's chat.
- MeshRelay is not a replacement for calling 911 or for your agency's primary radio system.

## What's new in V3.5 (plugin version 1.5)

Plugin 1.5 needs **MeshRelay Server v4.7.0 or later** and is the version to use with MeshRelay Server v4.15.0. It includes the changes of plugin 1.4, which was not released on its own.

- **Encrypted sign-in only.** The plugin now signs in only with MeshRelay's encrypted sign-in and sends nothing in plain text, before or after signing in. The old unencrypted sign-in is gone completely, including the fallback that used it when a server did not answer the encrypted one: someone on the network path could block the encrypted sign-in to push the plugin onto the old one, whose password proof can be cracked offline. Anything the plugin receives that is not part of the encrypted sign-in or of the encrypted session is dropped. This needs **MeshRelay Server v4.7.0 or later**, and it is required for servers that have dropped the old sign-in. When a server does not answer, the plugin keeps retrying on its usual schedule and says that the server did not answer and may need updating. When a server needs a newer client, the plugin shows the server's message ("This server needs MeshRelay ...") as it is, does not ask you to check your password, and does not retry until the settings change or the plugin is updated.
- **The server key from the QR code is now pinned.** A server QR code from the MeshRelay dashboard carries the server's identity key. Until now the plugin ignored it and trusted whatever key the server showed at the first sign-in. The plugin now saves the key from the QR code before it signs in, so it signs in only to the server that holds that key. Scanning a server QR code now shows the server, the username, the agency and the start of the server key's fingerprint, and applies them only when you confirm.
- **Server key fingerprints.** Settings shows the start of the saved server key's fingerprint, to compare with the server dashboard. At the first sign-in to a server without a QR code, the plugin saves the server's key and shows its fingerprint once. If a server later shows a different key, the plugin refuses to sign in and shows both fingerprints.
- **Forget server key.** A new button in Settings (under the server settings) forgets the saved key of the configured server, after a confirmation. Use it only when the server was reinstalled or moved on purpose; scanning the server's QR code again is the safer way, since it carries the right key.
- **Large-agency rosters.** With a server that supports it, the list of online units now arrives in pages and then as changes only, so agencies with thousands of units get a complete list without the server sending the whole list again and again. Direct Talk has a filter box, and the member list in Create Group is a scrolling list with a filter, so both stay quick with thousands of names. Older servers keep sending the list as before.
- Presence on the server now comes only from the server's list of online units. The plugin no longer uses other units' relayed heartbeats for it.
- Version 1.5 sends one new thing to the MeshRelay server: it asks the server for a fresh copy of the online-units list when its copy is out of date. The request carries only the version number of the list it has. The privacy note is updated to describe this, the encrypted-only sign-in and the saved server key.

**From plugin 1.4 (first released here):**

- **Emergency alerts from others stay up while they are active.** In 1.3 an alert from another unit disappeared from the phone after 10 minutes, even when the server still had that emergency open. An alert now stays until the server clears it, or until 35 minutes have passed without the server sending it again or any emergency-channel audio from that unit. Hide still hides it on your phone only.
- **Emergencies from other agencies:** when the server sends the emergency of a unit from another agency that shares a mutual-aid or shared channel with you, the plugin shows it as "callsign [Agency]" (MeshRelay Server v4.14 or later).
- **Local network and Wi-Fi Direct ignore the MeshRelay app's direct alerts.** The MeshRelay app's channel announcements and emergency alerts sent directly between phones are not plugin features. In 1.3 they could be taken for unencrypted audio and clear an encrypted channel's lockout icon. The plugin now drops them before anything else; emergencies reach the plugin only through the server.
- **The local network never uses a VPN or mobile data.** Local network talk goes out only over Wi-Fi, a wired (USB or Ethernet) link or a hotspot. It never uses a VPN or overlay network (such as ZeroTier, WireGuard or Tailscale) or the mobile network; with none of those links up, nothing is sent to the local network. The server connection still uses the phone's default network, VPN included.
- **Server-only controls follow the connection mode.** The unit status button (Available, Busy and the others, with EMERGENCY) is shown only when MeshRelay uses a server, and now appears as soon as you sign in, without closing and reopening the plugin window. It is hidden again when you leave server mode. The Dual Watch button also shows the right state after MeshRelay is turned off with X and on again.
- **Microphone permission is asked for properly.** The plugin's microphone runs under the plugin's own permission, not ATAK's. When the plugin had no microphone permission (for example after a reinstall), pressing PTT could make the plugin stop again and again ("MeshRelay keeps stopping"). The plugin now checks first, asks for the permission when you open the plugin window or press PTT (once per opening), and shows a message instead of stopping.
- Version 1.4 sends nothing new. The privacy note is updated to describe the emergency and local network changes above.

## What's new in V3.4 (plugin version 1.3)

- **Shared channels:** Find channels searches the channels other agencies share, by name or by area, and adds them to your channel list (MeshRelay Server v4.12.0 or later).
- **Shared-channel and area markers on the map:** Listen, Stop and Make my channel on a shared-channel marker, and the channels in an area from an area marker (MeshRelay Server v4.13.0 or later).
- **"Not joined" status:** when the server refuses to join this phone (for example, your callsign is the name of another account), the status line shows the server's reason, and the floating PTT button no longer shows LIVE on a refused press.
- **Volume slider:** follows the phone's real playback volume and goes down to 0. Emergency audio is not turned down by the slider.
- **One-time QR sign-in now keeps working.** In 1.2, leaving Settings after scanning a one-time QR code could put the used QR code back in place of the sign-in key the server had just issued, so the next sign-in was refused and a new QR code was needed. Settings now only saves what you type or scan, and shows the issued key (masked) once the server has sent it.
- **A server QR code switches to Automatic mode** instead of Server, unless you had already chosen Server or Automatic (the same as the MeshRelay app).
- **A refused sign-in is not repeated.** Changing an unrelated setting while signed out no longer sends the same refused password again, and you get one message instead of one per change. Change the address, username, agency or password, scan a new QR code, or turn MeshRelay off and on to try again.
- **Fewer reconnects:** leaving Settings without changing anything no longer restarts the connection, and a QR scan restarts it once.
- **Clearer Automatic status line:** the local network shows "LAN off" (no Wi-Fi or local network), "LAN ready" (on the network, no other MeshRelay phone heard yet) or "LAN up" (another MeshRelay phone heard), instead of "LAN down" whenever no one else was on the same Wi-Fi.
- **The network interface setting is gone.** The plugin picks the network for the local network mode by itself: the Wi-Fi or wired network the phone is using, then Wi-Fi, wired/USB or hotspot, and a VPN or ZeroTier network only when there is nothing else. It never uses mobile data.

## What's new in V3.3 (plugin version 1.2)

- **Wi-Fi Direct and Automatic connection modes**, compatible with the MeshRelay app.
- **Emergencies:** raise an emergency from the plugin (with a 3-second countdown), optional open mic, EMERGENCY hardware button.
- **Dispatch:** unit status, channel history with transcripts.
- **Channels:** always-listen, Dual Watch with the server, selected channel priority, ad-hoc groups, listen-only channels, agency channel names, up to 50 agency channels.
- **Hardware PTT:** several buttons per role, Samsung XCover button setting, vendor PTT buttons, Klein USB shoulder mic, Button diagnostics. Hardware key presses are written to the phone's system log only for your assigned buttons (version 1.1 logged every key its accessibility service saw).
- **Audio:** no call mode, a queued tone, smoother playback on unstable networks.
- **Sign-in and reconnect:** retries after a failed first connection; radio-channel markers are checked against the server you are signed in to; the password is never saved unencrypted (without encrypted storage on the phone, you sign in again after ATAK restarts).
- **About MeshRelay** in Settings, with the licence, privacy note and open-source licences.

## Licence

The MeshRelay ATAK Plugin is closed source. It is free to use, and you may redistribute unmodified copies of the published APKs (for example in a plugin catalogue or MDM) as long as the licence and notices go with them and no fee is charged for the plugin. See [LICENSE](LICENSE) for the full terms, including the warranty disclaimer. Parts of the plugin derived from the TAK SDK plugin template remain under the TAK Software License Agreement; see [NOTICE.md](NOTICE.md). The same texts are in the plugin under Settings > About MeshRelay.

## Privacy

The plugin has no analytics, advertising or crash reporting, and sends no routine position reports. See [PRIVACY.md](PRIVACY.md) for what is sent where and what each permission is used for.

## Third-party software

The plugin uses open-source components under their own licences, and Google Play services under Google's terms. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Support

Report problems and ask questions on the [Issues](https://github.com/RyanR3/MeshRelayTAK/issues) page. For accounts, channels or server problems, contact your agency's MeshRelay administrator.

## Trademarks

ATAK and TAK are trademarks of the TAK Product Center. MeshRelay is not affiliated with or endorsed by the TAK Product Center, Google, Samsung or any radio or accessory manufacturer. Samsung and XCover are trademarks of their owner.
