# Bluetooth

Bluetooth has **Discover**, **Monitor**, **Attacks**, and **Setup** tiles. Open **Setup → Bluetooth Adapter** to choose the internal or USB controller for collection; the choice persists when that controller is found again. **Device → Radio Setup** controls whether it is enabled. Bluetooth discovery can take a moment to start while the controller is prepared.

Collection requires an explicitly selected, enabled controller that is still attached. Marauder shows a setup prompt before starting a collector if the controller is missing, disabled, or unselected; it does not silently switch to a different controller. A previously collected device list remains available for review, but pressing `D` or starting Fox hunt checks the controller again.

![Bluetooth main menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-menu.png)

## Discover and device types

**Nearby Devices** is a live list of Bluetooth LE advertising devices. The Discover menu also opens collectors filtered for Find My, iBeacon, Flipper, Flock, Meta, and serial modules. These are signatures and advertised names, **not verified product identities**. In particular, a serial-module name is not evidence of a card skimmer. Use the information panel to see the actual evidence, address type, available manufacturer data, name, RSSI, and sightings.

![Bluetooth device-type menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/bluetooth-discover.png)

A device list with results for the selected controller opens paused. Press `D` to clear that list and start a new scan. An empty list starts collection where the controller is available. Press `I` or **HELP** for the current screen's key guide. If a saved USB controller is no longer attached, select an available one under **Bluetooth → Setup → Bluetooth Adapter**.

Select a device for **Information** or **Fox hunt**. Fox hunt keeps collecting and plots the selected advertiser's signal with a freshness indicator. It cannot derive a physical distance from RSSI. Some devices rotate random addresses, which can split their sightings across entries.

## Raw advertisements

**Monitor → Raw Advertisements** displays a live LE feed with address, name, signal, detector tag, and advertisement bytes available from the received HCI report. `T` opens combinable display filters, `B` toggles bounded list building, and `L` opens the built device list. `F`/`X` scrolls. The app reads passive HCI advertising reports with a restricted helper; BlueZ manages discovery. An extended advertisement may arrive in segments, and this feed does not reassemble those segments into one higher-level message.

Bluetooth PCAP recording and arbitrary Bluetooth packet transmission are not part of this collector. The **Attacks** tile retains unavailable future-tool placeholders.

Bluetooth LE Remote ID detection is part of **Location → Remote ID** and may run alongside its Wi-Fi detector. Bluetooth collection in **Wardrive** logs distinct observed devices only when a valid GPS fix is available.
