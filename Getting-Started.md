# Getting started

The launcher has **WiFi**, **Bluetooth**, **LAN Toolkit**, **Location**, and **Device** entries. Four tiles are visible at a time; move to the fifth with the printed arrow keys: `Z` left, `C` right, `F` up, and `X` down. `Enter` opens the highlighted item. `Esc` goes back. Menus wrap from last to first. At the launcher, `Esc` asks for confirmation before exit. See the [keyboard reference](Keyboard-Reference) for shortcuts on collection screens and the [LAN Toolkit guide](LAN-Toolkit) for connected-network scans.

![Marauder launcher](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/launcher.png)

The top bar reports GPS, recording, battery, and time. It also shows **UP**, **USB**, **MAP**, or **2+** when background upload, PCAP export, or map jobs run; **Device → Activity** shows progress and the latest result for this app session. The bottom strip shows keys for the current screen. Colored key labels distinguish shortcuts from descriptions. `D` usually opens details or refreshes a list; follow the strip for each screen. `P` controls Wi-Fi PCAP recording from supported screens, and the printed `PRSC` key saves a screenshot to the destination chosen under **Device → Files & Storage → Screenshots**.

## Prepare the radios

1. Open **Device → Radio Setup** for Wi-Fi, Bluetooth, and GPS hardware. `F`/`X` browses; `Enter` toggles the highlighted device. The inventory refreshes every four seconds while this page is open; `D` refreshes immediately after plugging in hardware.
2. Open **WiFi → Setup → WiFi Adapter** to choose the interface for Wi-Fi collection. An asterisk marks the selected interface. `D` opens its driver, bus, PHY, bands, monitor support, and current mode details. Use `M` in the adapter list to switch an idle, supported adapter into or out of monitor mode.
3. For raw Wi-Fi collection, switch an **idle, monitor-capable** adapter into monitor mode in adapter setup. The app warns before using an adapter with a live connection or hotspot.
4. Open **Bluetooth → Setup → Bluetooth Adapter** to choose the controller for Bluetooth collection. The choice is remembered when that controller is detected again.

![Combined radio setup list](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/radio-setup.png)

The app restores temporary radio changes on exit. A saved monitor preference is reapplied on the next launch only when that adapter is present and idle. GPS is released on exit; the selected receiver is remembered.

## Protect what appears on screen

Open **Device → Display & Privacy → Censor display** and set it to **On** before showing the screen to others. It masks displayed SSIDs, MAC addresses, and coordinate fractional digits. It also hides map tiles and plotted locations, since street layouts can identify a place. This setting persists across launches.

![Censor display enabled](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/censor-on.png)

**Censor applies to the display only.** Saved PCAP and wardrive CSV files retain original identifiers and coordinates. Evil Portal is an explicit exception on screen: captured form values and saved credential records remain plaintext even when censoring is enabled. Review files separately before sharing them.
