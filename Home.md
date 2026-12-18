# Marauder for Cardputer Zero

Marauder is a keyboard-driven Wi-Fi, Bluetooth, LAN, GPS, and wardriving app for the Cardputer Zero. This wiki follows the current main branch. Some screenshots show earlier builds; use the written controls when a screen has changed.

![Marauder launcher showing WiFi, Bluetooth, LAN Toolkit, and Location; Device is the fifth entry](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/launcher.png)

## Get started

1. [Install and update](Install-and-Update) — install the release package or use AppStore when Marauder is listed there. The in-app update screen checks versions; it does not install packages.
2. [Getting started](Getting-Started) — learn the keyboard, status bar, radio setup, and display privacy setting.
3. [Radio and hardware support](Radio-and-Hardware-Support) — check what a Wi-Fi adapter, Bluetooth controller, GPS receiver, or connected LAN link needs for each tool.

## Choose a toolkit

### Wi-Fi

Start with [Wi-Fi](Wi-Fi) for AP and station discovery, raw frames, traffic views, and PCAP recording. Use [Reading discovery results](Reading-Discovery-Results) to interpret observed APs, clients, vendors, and security indicators. [Recon sessions and PCAP import](Recon-Sessions-and-PCAP-Import) explains saved lists and rebuilding lists from a USB capture.

The active tools have their own guides: [Capture handshakes](Handshake-Capture), [Channel Switch Announcement](Channel-Switch-Announcement), and [Evil Portal](Evil-Portal).

### Bluetooth

[Bluetooth](Bluetooth) covers adapter selection, nearby-device and device-type discovery, raw advertisements, filters, activity analysis, device information, and Fox hunt.

### LAN Toolkit

[LAN Toolkit](LAN-Toolkit) explains live LAN announcements, host discovery, TCP and UDP service searches, saved LAN sessions, port probing, and host-list filters.

### Location and wardriving

[Location and wardriving](Location-and-Wardriving) covers GPS, Remote ID, offline maps, geofences, and the wardrive views. [Cluster wardriving](Cluster-Wardriving) explains the Cardputer core link and C5 node assignments. Use [Wardrive upload setup](Wardrive-Upload-Setup) for WiGLE and WDGWars credentials, checks, and log uploads.

### Device and files

[Device settings and files](Device-Settings-and-Files) covers radio and expansion USB controls, display privacy, storage, captures, wardrive logs, accounts, background jobs, and update checks. [Flash a C5 Wardriver](C5-Wardriver-Flashing) explains how to cache verified C5 firmware and install it over USB serial.

## Reference and help

- [Keyboard reference](Keyboard-Reference) — shortcuts by screen, including the contextual key guide.
- [Troubleshooting](Troubleshooting) — setup, collection, map, upload, and LAN problems.
- [About and licensing](About-and-Licensing) — project ownership, license, and third-party notices.

Use radio and network tools only where you are authorized to test. A detected fingerprint is a clue, not proof of a device's identity. Captures and GPS logs retain original data even when the screen is censored.
