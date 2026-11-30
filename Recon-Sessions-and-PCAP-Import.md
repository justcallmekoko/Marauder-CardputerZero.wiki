# Recon sessions and PCAP import (preview)

**Status:** This feature is in [draft PR #19](https://github.com/justcallmekoko/Marauder-CardputerZero/pull/19) and the Cardputer test build. It is not part of the current main-branch release. Physical USB import still needs a device test.

![Recon sessions preview](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/recon-sessions.png)

## Save a recon session

Press `V` in supported Wi-Fi or Bluetooth discovery lists to save the current device inventory. Open **Device → Files & Storage → Recon sessions** to browse dated, adapter-labeled AP, station, probe, and Bluetooth observations later, including after restarting the app. Saved entries are read-only historical observations; selecting them does not start a live action against a device.

## Import a Wi-Fi PCAP from USB

In **Recon sessions**, press `I` to browse an attached USB drive. The importer looks for classic `.pcap` files at the drive root or in `Marauder/pcap`. It copies the chosen file into local Saved captures, then parses radiotap or raw 802.11 frames into AP, station, and probe lists. It shows copy and parse progress; `Esc` cancels. PCAPng and Bluetooth packet imports are not supported. The copy preserves raw evidence while the session lists are summaries.

The current importer limits a file to **4 GiB** and bounds the reconstructed lists and its working memory. A successful import does not mean every packet or device in a large file will be represented in the visible lists. Do not remove the USB drive while a copy is in progress.
