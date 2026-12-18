# Device settings and files

![Device menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/device-menu.png)

**Device** is a scrollable, grouped list for hardware, offline maps, wardriving settings, display, storage, accounts, background activity, and system information. `F`/`X` browses, `Enter` opens, and `Esc` returns. Follow the bottom key guide for screen-specific actions.

## Hardware, display, and privacy

**Radio Setup** lists Wi-Fi, Bluetooth, and GPS devices with hardware details and enabled state. Its inventory refreshes every four seconds while the page is open; press `D` to refresh immediately after attaching an adapter. Wi-Fi and Bluetooth adapter selection live under each radio's **Setup** menu. Monitor-mode preferences are remembered, restored to their prior state on exit, and reapplied at launch when the adapter is idle.

**Expansion USB** controls the top GPIO expansion connector's HAT_P0/P1 pins. Press `Enter` to switch between **GPIO** (GPIO26/GPIO23) and **USB** routing. USB mode also enables expansion 5 V for a connected peripheral. The choice persists across app launches; Marauder applies it on startup and restores the routing and power state it found on normal exit. Another function such as the GPS helper can keep expansion 5 V on while Marauder is open. Other Cardputer USB ports are unaffected. The row shows the live state or **Unavailable** if control cannot be read.

![Expansion USB enabled in the Device menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/expansion-usb.png)

**Offline Maps** manages local tile packs for the Remote ID and wardrive maps. **Wardrive Settings** controls channel dwell, priority channels, Wi-Fi adapter participation, cluster mode and core link, optional C5 encryption, and up to ten geofences. See [Location and wardriving](Location-and-Wardriving) and [Cluster wardriving](Cluster-Wardriving) for setup and on-screen behavior.

**Channel dwell → Smart weighting** applies to local-only wardriving; see [Location and wardriving](Location-and-Wardriving) for its effect and a screenshot.

**C5 Wardriver Flash** downloads and verifies supported C5 Wardriver release images, keeps a copy for offline use, and installs over a connected USB serial port. The full install erases the C5; the app-only mode requires a matching partition layout. See [Flash a C5 Wardriver](C5-Wardriver-Flashing) before choosing a mode.

**Display & Privacy** offers battery icon, percentage, or both; brightness; idle dimming; and **Censor display**. The battery indicator changes color with charge. The first key after idle dimming wakes the screen. **Censor display** masks on-screen identifiers and locations, but does not alter saved files.

![Censor display On](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/censor-on.png)

## Files and storage

![Files and Storage menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/files-menu.png)

**Saved captures** opens category lists for Handshakes, AP, Station, Raw, or All captures, then shows each PCAP's filename, size, and date. The Handshakes category counts complete captures; file badges distinguish Complete from unconfirmed or unverified results. See [Capture handshakes](Handshake-Capture). Press `E` to export one file or `A` to export all files to an attached USB drive's `Marauder/pcap` folder. On the drive picker, `O` cycles the same-name rule: **Skip** (default), **Rename** with a numbered suffix, or **Replace**. The screen shows completed files and copied bytes; `Esc` cancels. Stop recording before exporting. Press `Delete` and confirm to remove a capture. **Recon sessions** stores saved AP, station, probe, and Bluetooth inventories and can [import Wi-Fi PCAP from USB](Recon-Sessions-and-PCAP-Import).

**LAN sessions** lists saved host-discovery and service-search evidence with date, size, host count, and a **PARTIAL** marker when a scan was incomplete. `Enter` opens the recorded hosts offline, without starting a scan; `E` exports the file to USB `Marauder/lan`. The same list is available under **LAN Toolkit → Saved sessions**. See [LAN Toolkit](LAN-Toolkit).

**Bluetooth evidence** lists timestamped `.ble.jsonl` advertising-report captures. `Enter` shows file information, `E` exports one to USB `Marauder/bluetooth`, and `R` refreshes the list. These are HCI reports, not Bluetooth PCAPs. Start or stop recording with `R` in **Bluetooth → Monitor → Raw Advertisements**; the recording includes reports hidden by a display filter. See [Bluetooth](Bluetooth).

**Wardrive logs** lists CSV files and separate WiGLE and WDGWars upload states. `U` uploads the selected file to WiGLE, `W` to WDGWars, `B` to both, and `A` sends pending destinations across saved logs. Upload screens show file or batch progress. **Sent 100%** means bytes have been transferred; the app may still await a server response. **Uploaded** means confirmed; **Queued** means WDGWars processing was not yet confirmed. Deletion asks for confirmation.

![Wardrive logs with per-service upload states](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-logs-list.png)

**Portal HTML** is a local file browser and USB importer for [Evil Portal](Evil-Portal). Press `I` to choose a drive, browse root-level `.html` or `.htm` files, mark individual files with `Enter` using the left-aligned checkboxes, and import marked files with `I` or all with `A`. Import progress appears on screen; `Esc` cancels. Local files can be inspected or deleted. They are stored under `~/Documents/Marauder/portal` and are not modified when served.

**Portal credentials** lists saved `evil-portal-*.jsonl` captures. Open a file to browse grouped submissions and their HTML filename, client address, and plaintext fields. Press `E` to export one capture to USB `Marauder/credentials`, or `Delete` and confirm to remove it locally. These records remain plaintext even when Censor display is enabled.

Files & Storage also includes screenshot destination, free-space reserve (64 MiB by default), and image cache. Press `PRSC` to save a screenshot. Recording stops at the free-space reserve. Censoring does not rewrite existing files.

## Accounts and uploads

For a step-by-step setup and upload walkthrough, see [Set up wardrive uploads](Wardrive-Upload-Setup).

**Accounts and uploads** stores a WiGLE API name/token and WDGWars API key in owner-only configuration files. Enter them on the Cardputer or choose **Import credentials**. For USB import, put one value in each applicable file at the drive root: `wigle_api_name`, `wigle_token_key`, and `wdg_wars_api_key`. The app shows found fields and uses left-aligned checkboxes to mark which to import. Remove or securely erase the USB copies after use. Use the credential checks in the menu to see Valid, Invalid, or Unavailable. An active network connection is needed. Upload policy defaults to Manual; a trusted Wi-Fi profile can restrict manual uploads to that profile. Uploads remain user-triggered under either policy.

Never include API credentials in a screenshot, issue, or wiki page. The saved wardrive CSV contains precise locations even when displayed values were masked.

## Background activity

**Device → Activity** shows wardrive upload, PCAP export, and offline map jobs together. While a job runs, its row shows progress and the current file or phase. When it finishes, the row keeps the most recent result for this app session; long messages scroll so the full result can be read. `Esc` returns to the menu without changing the job. The top bar shows **UP**, **USB**, or **MAP** while one of these jobs runs, or **2+** when more than one runs. The idle PCAP **P** hint makes room for the activity badge; an active recording or PCAP error stays visible.

![Device Activity screen with the three background-job rows](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/activity-screen.png)

*Idle state shown; an active job replaces its row's idle text with progress and phase information.*

An upload continues after leaving its screen. In the PCAP export picker, `Esc` cancels the export; on Offline Maps, `Esc` pauses a download. The Activity page reports those outcomes after the job finishes.

## System information and app updates

**System Info** provides Summary, System, Interfaces, USB/Peripherals, and Tools pages. It reports detected hardware and installed command-line tools. Their presence does not mean Marauder uses them for raw Wi-Fi frame collection, which has its own C++ capture and parser.

**App Updates** compares the installed version with the approved AppStore listing and displays available release notes. Press `D` to check again. If the screen reports an update, exit Marauder and update through AppStore. A newer GitHub release can appear as **Awaiting AppStore** until its listing is approved; the app does not install packages itself. To install a GitHub release sooner, use the verified package instructions in [Install and update](Install-and-Update).
