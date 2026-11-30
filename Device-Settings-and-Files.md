# Device settings and files

![Device menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/device-menu.png)

**Device** is a scrollable, grouped list for hardware, display, storage, accounts, and system information. `F`/`X` browses, `Enter` opens, and `Esc` returns. Follow the bottom key guide for screen-specific actions.

## Hardware, display, and privacy

**Radio Setup** lists Wi-Fi, Bluetooth, and GPS devices with hardware details and enabled state. Refresh with `D` after attaching an adapter. Wi-Fi and Bluetooth adapter selection live under each radio's **Setup** menu. Monitor-mode preferences are remembered, restored to their prior state on exit, and reapplied at launch when the adapter is idle.

**Display & Privacy** offers battery icon, percentage, or both; brightness; idle dimming; and **Censor display**. The battery indicator changes color with charge. The first key after idle dimming wakes the screen. **Censor display** masks on-screen identifiers and locations, but does not alter saved files.

![Censor display On](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/censor-on.png)

## Files and storage

![Files and Storage menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/files-menu.png)

**Saved captures** lists PCAP filename, size, and date. Select a file for details or press `Delete` and confirm to remove it. **Wardrive logs** lists CSV files and separate WiGLE and WDGWars upload states. `U` uploads the selected file to WiGLE, `W` to WDGWars, `B` to both, and `A` sends pending destinations across saved logs. Upload screens show file or batch progress. **Sent 100%** means bytes have been transferred; the app may still await a server response. **Uploaded** means confirmed; **Queued** means WDGWars processing was not yet confirmed. Deletion asks for confirmation.

Files & Storage also includes screenshot destination, storage reserve, image cache, and offline map storage. Recording stops at the free-space reserve. Censoring does not rewrite existing files.

## Accounts and uploads

**Accounts and uploads** stores a WiGLE API name/token and WDGWars API key in owner-only configuration files. Use the credential checks in that menu to see Valid, Invalid, or Unavailable. An active network connection is needed. Upload policy defaults to Manual; a trusted Wi-Fi profile can restrict manual uploads to that profile. Uploads remain user-triggered under either policy.

Never include API credentials in a screenshot, issue, or wiki page. The saved wardrive CSV contains precise locations even when displayed values were masked.

## System information

**System Info** provides Summary, System, Interfaces, USB/Peripherals, and Tools pages. It reports detected hardware and installed command-line tools. Their presence does not mean Marauder uses them for raw Wi-Fi frame collection, which has its own C++ capture and parser.
