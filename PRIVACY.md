# MeshRelay ATAK Plugin privacy note

This note describes what the MeshRelay ATAK Plugin (plugin version 1.5) does with your data. It is published by R3 Systems, the maker of the plugin. The plugin itself sends nothing to R3 Systems: it talks only to the MeshRelay server it is set up with and to other MeshRelay phones on your local network or in radio range. Who can see your data depends on who runs that server. Most servers are run by the agency that uses them. Where R3 Systems hosts the server for an agency, R3 Systems is that server's operator.

## In short

- No analytics, no advertising, no crash reporting, no tracking. The plugin does not report to R3 Systems on its own.
- The plugin sends no routine position reports. Your position in TAK is handled by ATAK itself, under ATAK's own settings. The only position the plugin sends is the one inside an emergency alert you raise.
- What you say goes only to the places listed below: the MeshRelay server your agency set up, other MeshRelay phones on your channels, and Google Play services when you use Wi-Fi Direct.

## Where data goes

**The MeshRelay server your agency configures.** Its operator receives:
- your sign-in (username and password, or the one-time QR enrollment and the device key created from it) and the client name "atak-plugin", which tells the server what kind of MeshRelay client signed in and carries no version or device details. The plugin signs in only with MeshRelay's encrypted sign-in, and everything it exchanges with the server after that is encrypted; it no longer uses the older unencrypted sign-in, and it never sends your password itself;
- your voice transmissions and your channel activity (which channels you join, listen to and talk on, Direct Talk calls, ad-hoc groups you create or disband, and your answers to group invitations);
- your unit status (for example Available or En route);
- emergency alerts you raise. An alert carries one position: where ATAK shows your own marker when the alert is sent. The plugin repeats the alert, reading that position again, until the server confirms it, and sends no position after that;
- your requests for a channel's history: the list of recent transmissions, their recordings and their transcripts;
- your searches in Find channels: the text you type, or the area you pick, is sent with your callsign to the server you are signed in to, which answers with the shared channels that match;
- requests for the list of online units: the server sends the plugin the list of your agency's units that are online. When the plugin's copy is out of date (for example after a missed update), it asks the server for a fresh copy. The request carries only the version number of the copy the plugin has;
- the shared channels you keep: after every sign-in, and when the server says its list of shared channels changed, the plugin sends the ids of the shared channels you keep so the server can confirm they are still available to you. Selecting a shared channel or turning on always-listen for it tells the server, as for any other channel, and the server then sends you its audio.

Plugin version 1.5 sends one thing that version 1.4 did not: the requests for the list of online units described above.

The server can record transmissions and create transcripts. How long recordings and transcripts are kept is decided by the server's operator under their own policy.

**Servers hosted by R3 Systems.** Some agencies have R3 Systems host their MeshRelay server. On a hosted server, R3 Systems has administrator access and can see everything the server holds: accounts, recordings, transcripts, messages and positions. That data is on the server only because the service needs it to work. R3 Systems uses its access only to run and support the service. It does not sell the data, does not use it for advertising or any other purpose, and does not share it with anyone outside your agency unless the law requires it. If you are not sure who runs your server, ask your agency's administrator.

**Other phones on the local network.** In the Local network and Automatic modes the plugin sends to the local Wi-Fi or LAN on the multicast addresses 239.255.0.x, only over Wi-Fi, a wired (USB or Ethernet) link or a hotspot. It never sends this traffic over a VPN or overlay network (such as ZeroTier, WireGuard or Tailscale) or over the mobile network; when none of those links is up, nothing is sent to the local network. Anyone on that network can receive:
- your voice on a channel (on an encrypted channel, encrypted with the channel key);
- presence heartbeats, which are not encrypted and carry your MeshRelay username (normally your ATAK callsign);
- channel key sharing and channel-name updates used to keep the channel list in step between devices.

**Phones in range (Wi-Fi Direct and Automatic modes).** These modes link phones directly over Bluetooth and Wi-Fi using Google Nearby Connections:
- The plugin advertises your MeshRelay username to phones in range, or "username (TAK)" when the MeshRelay app is also installed on your phone.
- Any MeshRelay phone in range is accepted automatically, without a prompt, and receives what the plugin sends: your voice, presence heartbeats with your username, and key sharing.
- On an unencrypted channel, any such phone can hear your voice. On an encrypted channel, your voice stays encrypted with the channel key, and only phones that hold that key can hear it.
- Your phone also relays other users' traffic to the phones it is linked to, up to 4 hops from the sender. Traffic on encrypted channels stays encrypted while it is relayed.
- These modes need Google Play services on the phone. Google's handling of the data it processes for Nearby Connections is covered by Google's own terms and privacy policy.

**Emergencies from others.** Emergency alerts from your server are shown in ATAK, with Locate to move the map to the caller's position when the alert includes one. The server can also send you the emergency of a unit of another agency that shares a mutual-aid or shared channel with you; it is shown with that agency's name after the callsign. An alert is kept on the phone, in memory only, until the server clears it, or 35 minutes after the server last sent it or the unit's emergency audio, and is gone when ATAK closes. Hide only hides it on your phone. Emergency alerts that other MeshRelay phones send directly on the local network or over Wi-Fi Direct are not shown by the plugin; over Wi-Fi Direct your phone still relays them to the phones it is linked to, as it relays other traffic.

**Shared-channel and area map markers.** These markers come from the TAK server ATAK is connected to, not from the plugin, and the plugin sends no markers. A marker arriving changes nothing. When you open a shared-channel marker's menu, and only if the marker names the MeshRelay server you are signed in to, the plugin asks that server whether the channel is available to you (it sends the channel's id). The plugin acts on a marker only when you press one of its buttons, and only if the marker belongs to the server you are signed in to and that server confirmed the channel:
- Listen tells the server to send you that channel's audio, and Stop tells it to stop. Listening from a marker is not saved: it ends when you sign out or change server, or when the server withdraws the channel.
- Make my channel keeps the shared channel (see What stays on the phone) and selects it, which tells the server as any channel change does.
- Channels in an area opens Find channels for that area, which sends the area's name to the server as a search.

While you listen to a shared channel, its marker shows "(listening)" after its name on your phone only. That label is removed from anything ATAK sends from the phone.

**Joins refused by the server.** If the server refuses to join this phone (for example because your callsign is the name of another account), the plugin shows the server's reason on screen. It sends nothing extra for this.

## Permissions and what they are used for

| Permission | Used for |
|---|---|
| Microphone | Transmitting voice when you press PTT, while Full Duplex is on, and the optional open mic after you raise an emergency. |
| Camera | Scanning QR codes (server sign-in and key sharing). No photos or video are stored or sent. |
| Bluetooth | Bluetooth headsets and Bluetooth PTT accessories, and the Wi-Fi Direct and Automatic modes. |
| Nearby devices (Bluetooth scan and advertise, Nearby Wi-Fi devices) | Finding and linking to MeshRelay phones in range in the Wi-Fi Direct and Automatic modes. Asked for only when you choose one of those modes. Not used to locate anyone. |
| Location (Android 12 and older only) | Android 12 and older require it for Bluetooth and Wi-Fi discovery in the Wi-Fi Direct and Automatic modes. The plugin does not hold this permission on Android 13 and later, and never uses it to locate you or anyone else. |
| Display over other apps | The optional floating PTT button. |
| Notifications | Showing that the plugin's microphone and hardware-button services are running, and emergency alerts. |
| Network, Wi-Fi and multicast | Connecting to the server and talking on the local network. |
| Accessibility service (optional, off until you turn it on) | Receiving the hardware buttons you assigned while ATAK is in the background or the screen is off, and checking which app is in front so the buttons can be left to the MeshRelay app when ATAK is not in front. It does not record, store or send what is on your screen. |
| Samsung XCover button setting (optional) | When you choose MeshRelay under the phone's XCover button setting, Samsung sends only that button's presses to the plugin. |
| USB accessory (optional) | Android asks once per accessory before the plugin may read a USB PTT accessory (Klein USB shoulder mic). |

## What stays on the phone

- Settings, channels, saved server channels, the shared channels you keep (a separate list for each server sign-in), channel keys and your unit status are stored on the phone in ATAK's private storage. Your server password, the device key and channel keys are stored encrypted (Android EncryptedSharedPreferences). If the phone's encrypted storage cannot be opened, none of them is saved: the password or device key is kept in memory only until ATAK closes, and you sign in again the next time. The plugin never saves the password unencrypted. A password that an older version of the plugin kept in its ordinary settings is removed from there when the plugin starts (it is moved into the encrypted storage when that can be opened).
- The identity key of each MeshRelay server you sign in to is stored on the phone in ATAK's private storage. It is the server's public key, taken from the server's QR code when you scan one, or saved at the first sign-in to that server, and it lets the plugin sign in only to the server that holds it. It is not secret and is not sent anywhere. Forget server key in Settings removes the saved key of the configured server.
- The Wi-Fi network name (SSID) and IP address shown on the plugin's main screen are read from the phone only to show them there. The plugin does not store or send them.
- Audio the phone itself received for a channel's History is kept in memory only, up to 20 transmissions per channel, and is gone when ATAK closes. It is shown when the server's history is not available. History from the server is fetched from the server when you open it.
- Like most Android apps, the plugin writes diagnostic messages to the phone's system log, which stays on the phone. It leaves the phone only if you share it yourself (Settings > Logs > Share).

**Hardware keys in the system log.** The plugin writes a hardware key press to the system log only when it is a button you assigned to MeshRelay. While the Button diagnostics screen or the dialog for adding a button is open, and only then, it logs every hardware key it sees, so you can find out what a button sends. Plugin version 1.1 logged every hardware key its accessibility service saw. No passwords, keys or voice are written to the log. The system log can be read by someone with physical access to an unlocked phone and a computer, and by apps that the device's owner or manager has given log access.

## Contact

- For your account, recordings or transcripts held on a server: contact the operator of that server: your agency's administrator, or R3 Systems where it hosts the server for your agency.
- For the plugin itself: open an issue at <https://github.com/RyanR3/MeshRelayTAK/issues>.
