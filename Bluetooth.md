# Bluetooth

**Bluetooth → Setup → Saved Devices** is currently an unavailable placeholder.

Bluetooth has **Discover**, **Monitor**, **Attacks**, and **Setup** tiles. Open **Setup → Bluetooth Adapter** to choose the internal or USB controller for collection; the choice persists when that controller is found again. **Device → Radio Setup** controls whether it is enabled. Bluetooth discovery can take a moment to start while the controller is prepared.

Collection requires an explicitly selected, enabled controller that is still attached. Marauder shows a setup prompt before starting a collector if the controller is missing, disabled, or unselected; it does not silently switch to a different controller. A previously collected device list remains available for review, but pressing `D` or starting Fox hunt checks the controller again.

![Bluetooth main menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-menu.png)

## Discover and device types

**Nearby Devices** is a live list of Bluetooth LE advertising devices. The Discover menu also opens collectors filtered for Find My, iBeacon, Flipper, Flock, Meta, and serial modules. These are signatures and advertised names, **not verified product identities**. In particular, a serial-module name is not evidence of a card skimmer. Use the information panel to see the actual evidence, address type, available manufacturer data, name, RSSI, and sightings.

![Bluetooth device-type menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-discover.png)

A device list with results for the selected controller opens paused. Press `D` to clear that list and start a new scan. An empty list starts collection where the controller is available. Press `I` or **HELP** for the current screen's key guide. If a saved USB controller is no longer attached, select an available one under **Bluetooth → Setup → Bluetooth Adapter**.

Select a device for **Information** or **Fox hunt**. Fox hunt keeps collecting and plots the selected advertiser's signal with a freshness indicator. It cannot derive a physical distance from RSSI. Some devices rotate random addresses, which can split their sightings across entries.

## Raw advertisements

**Monitor → Raw Advertisements** displays a live LE feed with address, name, signal, detector tag, and advertisement bytes available from the received HCI report. `T` opens combinable display filters with left-aligned checkboxes; `Enter` toggles a filter. `B` toggles bounded list building, and `L` opens the built device list. `F`/`X` scrolls. The app reads passive HCI advertising reports with a restricted helper; BlueZ manages discovery. An extended advertisement may arrive in segments, and this feed does not reassemble those segments into one higher-level message.

Press `R` to start or stop **Bluetooth evidence recording**. The red **REC** indicator counts controller reports written to a `.ble.jsonl` file. Each line retains a timestamp, selected adapter, device address and address type, RSSI, and received advertisement data bytes. Display filters do **not** restrict what is recorded. Browse or export these files under **Device → Files & Storage → Bluetooth evidence**; USB export uses `Marauder/bluetooth`. These files are timestamped HCI advertising reports, not complete over-air Bluetooth PCAPs.

### Activity analyzer

**Monitor → Activity Analyzer** graphs received Bluetooth LE advertising reports from the selected controller. The large number is the current report rate per second; the screen also shows total reports, the peak rate since this view opened, and the most recently reported device and RSSI when available. `Enter` pauses or resumes, `D` restarts collection and its total count, and `Esc` returns to the menu. The on-screen graph and peak retain their earlier samples until you leave the view.

![Live Bluetooth activity analyzer](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-activity-analyzer.png)

*Live Cardputer capture with Censor display enabled.* The graph counts advertising reports received by that controller. It does not measure all Bluetooth traffic, infer RF airtime usage, or count unique devices.

Bluetooth PCAP recording is not part of the passive collector. **Attacks** has bounded active tools as well as an unavailable **Spoofing tools** placeholder:

![Bluetooth advertisement tools on the Cardputer](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-advertisement-tools.png)

*Cardputer screenshot of the Bluetooth advertisement tools menu. Opening either tool does not transmit.*

- **Advertisement tools → Swift Pair** registers a single Swift Pair-style LE advertisement through the selected, enabled controller. The review screen requires two `Enter` presses before it starts; `Enter` or `Esc` stops it. The displayed name comes from the generated advertisement, not a discovered device.
- **Advertisement tools → Apple Juice** rotates a fixed set of Apple-style LE advertising payloads through the restricted raw-HCI helper. Select a dedicated controller in **Bluetooth → Setup → Bluetooth Adapter** and leave it **powered off** in Radio Setup so the helper can claim it; a controller being used for discovery or a connection is not eligible. Opening the review screen does not transmit. Press `Enter` to arm and again to start. The live screen shows rotation count, current payload, temporary address, progress, and controller restoration using the same Marauder font as the rest of the app. It runs at most 30 one-second rotations with a 60-second safety limit. `Enter` or `Esc` stops early and the helper restores the controller. A completed rotation reports local transmission, not that a nearby phone displayed a prompt.
- **Find My Sound** is a targeted request on a freshly observed compatible Find My device. Select a Find My result and review the target before starting. The app rescans for a current address because these devices may rotate addresses. A reported accepted request does not guarantee the device played sound; the screen distinguishes accepted, uncertain, cleanup, and error outcomes.

These tools do not provide a general Bluetooth frame crafting interface. The Apple Juice controller requirement differs from the enabled-controller requirement for passive discovery.

![Apple Juice review screen with Marauder font](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/apple-juice-review.png)

*Cardputer screenshot of the nontransmitting review state. The selected adapter was unavailable during this capture, so the screen explains why it cannot start. An active session fills the rotation and payload fields as progress arrives.*

Bluetooth LE Remote ID detection is part of **Location → Remote ID** and may run alongside its Wi-Fi detector. Bluetooth collection in **Wardrive** logs distinct observed devices only when a valid GPS fix is available.
