# Keyboard reference

The bottom strip gives shortcuts for the current screen. The **HELP** key opens contextual help where available. `I` also opens a scrolling key guide on collection and device-list screens. The guide lists actions for that particular view; `F`/`X` scrolls it, and `I`, **HELP**, or `Esc` closes it without activating the underlying screen. The printed arrow keys are `F` up, `X` down, `Z` left, and `C` right; `Enter` selects and `Esc` goes back. Menu selection wraps around at the edges. At the launcher, `Esc` opens an exit confirmation.

![Contextual AP-list keyboard guide in version 0.6.84](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-key-guide.png)

| Screen | Keys |
| --- | --- |
| Tile menus | `F`/`X` and `Z`/`C` move between tiles, including entries outside the four visible slots; `Enter` opens. |
| List menus | `F`/`X` scroll; `Enter` opens or changes the selected item. |
| Radio Setup | `F`/`X` chooses a detected radio, `Enter` enables or disables it, `D` refreshes the inventory. |
| LAN Host Discovery setup | `F`/`X` chooses ARP neighbor, ICMP echo, TCP services, or Start discovery; `Enter` checks a method or starts the scan; `C` changes the connected link. |
| LAN Service Search setup | `F`/`X` chooses important services or custom ports; `Enter` starts the search or opens the editor; `C` changes the connected link. |
| LAN host or service results | `F`/`X` browses hosts; `Enter` opens host actions; `S` opens counted filters; `D` starts a new setup. `Esc` stops a running scan and leaves the screen. |
| Live LAN | `F`/`X` scrolls announcements; `Enter` shows details; `D` stops or starts listening; `C` changes the link while stopped; `Esc` returns. |
| UDP Services | In setup, `F`/`X` chooses DNS, NTP, CoAP, or Start; `Enter` toggles a checkbox or begins probing; `C` changes the link. In results, `F`/`X` browses validated replies, `Enter` shows details, and `D` returns to setup. |
| Saved LAN sessions | `F`/`X` browses; `Enter` opens recorded hosts offline; `E` exports to USB; `R` refreshes. Press `V` in a live host or service result list to save its current evidence. |
| LAN port editor and results | Type TCP ports separated by `Sym+V` commas; `Backspace` edits and `Enter` starts. In open ports, `F`/`X` browses and `Enter` inspects a service; `Esc` stops an active probe or returns. |
| LAN host filters and details | `F`/`X` browses filter values, evidence, or detail lines; `Enter` applies a filter or retries a service/name check where shown; `Esc` returns. |
| Wi-Fi adapter picker | `F`/`X` chooses an adapter, `C`/`Enter` selects it, `D` shows details, `M` toggles monitor mode when permitted. |
| Wi-Fi discovery lists | `F`/`X` scrolls; `Enter` opens a result; `S` searches and `O` sorts where shown. `D` clears the current list and starts a new scan; on AP information, `D` changes the security page. `I` opens the key guide. |
| Pwnagotchi detector | `F`/`X` browses results and actions; `Enter` opens the selected result or action; `Space` pauses or resumes; `D` clears the list and rescans; `I` opens the key guide. |
| Wi-Fi channel analyzer and summary | `M` switches views; `F`/`X` scrolls channels; `Enter` pauses or resumes; `D` clears counts and restarts; `I` opens the key guide. |
| Channel Switch Announcement | In the target list, `F`/`X` browses, `Enter` toggles an AP or chooses selected/all, `D` restarts discovery, and `Esc` returns. In confirmation, `F`/`X` reviews frozen targets, `Enter` transmits, and `Esc` cancels. |
| Capture handshake | In the AP's station picker, `F`/`X` browses and `Enter` toggles stations or chooses selected/broadcast. In review, `Enter` starts and `Esc` cancels. During capture, `F`/`X` changes the active deauthentication target when several were selected; `Esc` stops. |
| Evil Portal setup and live view | `F`/`X` chooses items; `Enter` advances, starts after review, or opens a captured submission; typing edits SSID/password fields; `Backspace` deletes; `Esc` cancels editing, moves back, or stops a live portal. In submission detail, `F`/`X` changes pages. |
| Raw Wi-Fi frames | `Z`/`C` tunes a supported channel, `H` toggles channel hopping, `B` toggles AP/station/probe list building, `T` opens frame filters, `Enter` opens observed APs, `D` opens observed stations. |
| Bluetooth raw advertisements | `B` toggles list building, `T` opens filters, `L` opens observed devices, `R` starts or stops `.ble.jsonl` evidence recording, `Enter` pauses or opens the selected item according to focus. |
| Bluetooth evidence files | `F`/`X` browses; `Enter` shows file information; `E` exports to USB; `R` refreshes. |
| Bluetooth activity analyzer | `Enter` pauses or resumes; `D` restarts collection and its total count; `Esc` returns. |
| Bluetooth attack review | For Swift Pair or Apple Juice, `Enter` arms and a second `Enter` starts; while active, `Enter` or `Esc` stops. `Esc` cancels from review. |
| Traffic graph | `Z`/`C` tunes the monitor channel. |
| Remote ID | `F`/`X` selects an aircraft, action, or tab; `Enter` opens its actions. `D` starts a new detection scan and `I` opens the key guide. |
| GPS Track | `Enter` starts or stops track recording; `Esc` stops, saves, and returns. |
| Wardrive | `M` cycles Feed, Map, Channels, and Radio blocks. In Radio blocks, `Z`/`C` changes local adapter, core link, or node and `F`/`X` pages channel blocks. `Enter` stops or starts a session. The header shows geofence status and center distance when configured. |
| Device → Wardrive Settings → Geofences | `F`/`X` chooses a slot or field, `Enter` edits or saves, `M` marks the current GPS position, and `Del` asks to remove a saved fence. While editing latitude or longitude, `S` changes the sign. |
| Saved captures | `F`/`X` browses, `Enter` shows file details, `E` exports one file, `A` exports all, `Del` asks to delete, `P` starts or stops Wi-Fi PCAP recording. On the USB drive picker, `O` cycles Skip/Rename/Replace; `Esc` cancels an active export. |
| Wardrive logs | `U` uploads the selected log to WiGLE, `W` to WDGWars, `B` to both, `A` uploads pending logs, `Del` asks to delete. |
| Portal HTML | `F`/`X` browses; `Enter` opens details or marks a USB file; `I` chooses USB/imports marked files; `A` imports all; `Del` asks to delete a local page; `Esc` cancels an active import or returns. |
| Portal credentials | `F`/`X` browses captures, submissions, or detail pages; `Enter` opens; `E` exports the selected capture; `Del` asks to delete; `Esc` cancels an active operation or returns. |
| Device → Offline Maps | `F`/`X` browses packs, `Z`/`C` changes zoom, `Enter` downloads/resumes/selects, `Del` asks to remove a pack. |
| Device → Expansion USB | `Enter` changes the top expansion connector between GPIO and USB routing; the row shows its live state. |
| Device → C5 Wardriver Flash | `T` board, `V` saved version, `S` USB serial port, `M` app or full mode, `D` download, `C` check update, `R` refresh ports/files, `Enter` review, `Y` confirm flash, `Esc` cancel before writing. |
| Device → Activity | View current progress and the latest result for uploads, PCAP exports, and map jobs; `Esc` returns. |
| System Info | `F`/`X` changes page, `D` shows details or summary, `C`/`Enter` refreshes. |
| App Updates | `F`/`X` scrolls release notes; `D` checks again; `Esc` returns. Install an available update in AppStore after exiting Marauder. |

`P` starts or stops **Wi-Fi** PCAP recording from supported screens; a `REC` badge shows when it is active. It does not record Bluetooth advertisements. `R` in **Raw Advertisements** records Bluetooth HCI reports to a separate evidence file. The top bar shows **UP**, **USB**, **MAP**, or **2+** for background jobs; open **Device → Activity** for details and results. `PRSC` saves a screenshot. In live Wi-Fi or Bluetooth discovery, `V` saves the current recon inventory; in LAN host results, `V` saves the current LAN evidence. Some keys change meaning with focus or an open dialog; follow the screen's key strip or HELP panel.
