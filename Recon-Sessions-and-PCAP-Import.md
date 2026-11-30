# Recon sessions and PCAP import

Saved recon sessions and USB Wi-Fi PCAP import are in the main branch after [PR #19](https://github.com/justcallmekoko/Marauder-CardputerZero/pull/19). USB import was tested on the Cardputer Zero with build 0.6.81.

![Recon sessions browser](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/recon-sessions.png)

## Save a recon session

Press `V` in supported Wi-Fi or Bluetooth discovery lists to save the current device inventory. Open **Device → Files & Storage → Recon sessions** to browse dated, adapter-labeled AP, station, probe, and Bluetooth observations later, including after restarting the app. Saved entries are read-only historical observations; selecting them does not start a live action against a device.

## Import a Wi-Fi PCAP from USB

In **Recon sessions**, press `I` to browse an attached USB drive. Press `R` to refresh the drive list after inserting media, `Enter` to browse a drive, and `Enter` again to choose a capture. The importer looks for classic `.pcap` files at the drive root or in `Marauder/pcap`. It stages a copy locally, then parses radiotap or raw 802.11 frames into AP, station, and probe lists. The copy is committed to Saved captures only after import succeeds. Copy and parse progress are shown; `Esc` cancels. PCAPng and Bluetooth packet imports are not supported. The saved PCAP preserves raw evidence while the recon lists are summaries.

The current importer accepts files up to **4 GiB** and bounds the reconstructed lists and its working memory. A successful import does not mean every packet or device in a large file will be represented in the visible lists. Do not remove the USB drive while a copy is in progress. Imported observations are read-only; return to a live collection screen to collect current traffic.
