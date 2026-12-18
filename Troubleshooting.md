# Troubleshooting

## LAN Toolkit finds no hosts or only a few MAC addresses

Open **LAN Toolkit → Host Discovery** and check the connected interface shown above the methods. Press `C` to choose another local IPv4 link, select at least one available method, then choose **Start discovery**. Hosts may ignore ICMP or the selected TCP probes, and Service Search only lists hosts answering on the chosen ports. A host can answer by IP while its MAC remains unresolved on the selected link. For scan setup, filters, and service checks, see [LAN Toolkit](LAN-Toolkit).

## A LAN port probe looks incomplete

The **All 65535 ports** scope can take much longer than the important-services or first-1024 choices. Watch the checked/total progress. **Refused** means a connection was rejected, **no reply** means no response arrived before the probe limit, and **error** is a local probe failure. `Esc` stops the active probe; the host retains the results checked so far. A service title, banner, or OS guess is an observation, not a confirmed identity.

## Live LAN is quiet or UDP Services finds no replies

Check the connected link at the top of the screen; use `C` to change it in UDP setup or while Live LAN is stopped. Live LAN sees broadcasts, multicast, and traffic addressed to that link, not all switched-network traffic. UDP Services only checks DNS 53, NTP 123, and CoAP 5683 on the local IPv4 block. **N** means no reply and is inconclusive; a device may filter the probe or answer on another port. A validated reply appears in the result list. See [LAN Toolkit](LAN-Toolkit).

## A saved LAN or Bluetooth file is missing

Press `V` from LAN host or service results to save that session. For Bluetooth, press `R` in **Raw Advertisements** and check the red REC count before stopping. Browse under **Device → Files & Storage → LAN sessions** or **Bluetooth evidence** and press `R` to refresh. The Bluetooth files are `.ble.jsonl` controller reports, not PCAPs. See [LAN Toolkit](LAN-Toolkit) and [Bluetooth](Bluetooth).

## Expansion USB shows unavailable or a peripheral is not powered

**Device → Expansion USB** controls the top expansion connector, not the other Cardputer USB ports. If the row shows **Unavailable**, the app could not read that control. In USB mode the app routes HAT_P0/P1 to USB and requests expansion 5 V. A GPS helper or another function can also hold 5 V on while Marauder is open, so the pin-routing state and power state need not change together. The saved choice is reapplied at launch; normal exit restores the hardware state seen before startup. See [Device settings and files](Device-Settings-and-Files).

## A Wi-Fi collector will not start

Open **WiFi → Setup → WiFi Adapter**, choose the intended interface, and inspect its monitor capability and current mode. Raw-frame discovery and filters need monitor mode. If the adapter carries a live connection or hotspot, use a different idle adapter or confirm that you intend to interrupt that connection. The Traffic Graph's **Adapter** source can read interface counters without monitor mode, but it is not a view of all RF channels.

## A list or graph looks empty

Check the tuned channel on the screen. Raw Frames starts on one channel; `Z`/`C` tunes manually and `H` enables hopping. Ensure list building is on if you expect Raw Frames to populate AP/station/probe lists. A display filter may hide captured frames without changing raw PCAP recording. An AP or station traffic filter stays on the target's relevant channel.

A list that already has results opens without resuming collection. This is expected; press `D` when you want to discard those results and start a fresh scan. Press `I` for the current screen's key guide.

## Remote ID does not detect an aircraft

Check that a Wi-Fi adapter is selected and in monitor mode, or that a Bluetooth controller is selected and enabled. Remote ID warns when one transport is unavailable and asks before continuing with the other. Its Wi-Fi scan listens on channel 6 and, on a supported adapter, channel 149. A Beacon broadcast on another channel, an unsupported transport, or a transmitter outside reception range will not appear. The detector shows its current Wi-Fi channel and whether Bluetooth is active. A saved list opens paused; press `D` to start a new scan.

## Bluetooth takes time to start or shows no devices

Check **Device → Radio Setup** and **Bluetooth → Setup → Bluetooth Adapter**. Discovery needs the selected controller enabled and available. Bluetooth LE advertisers may transmit intermittently or rotate addresses. A device-specific signature filter only shows matching evidence; try Raw Advertisements to inspect the full received feed.

## Apple Juice will not arm or start

Select the intended dedicated controller under **Bluetooth → Setup → Bluetooth Adapter**, then leave it powered **off** under **Device → Radio Setup**. The raw-HCI helper cannot claim a controller still used by BlueZ discovery or an active connection. Opening the review page is inert; press `Enter` twice to arm and start. During a run, the screen shows rotation progress and the current payload. After stopping, wait for the controller-restored state before using Bluetooth discovery again. See [Bluetooth](Bluetooth).

## Cluster nodes do not appear

Choose a dedicated idle, monitor-capable **Core link radio** supporting channel 6 under **Device → Wardrive Settings**, and use a cluster mode other than Local only. Pair each node with the **core link MAC shown in Radio blocks**. Confirm that nodes are powered, within range, on the C5 Wardriver protocol, and use the same encryption setting and shared key as the Cardputer. A Wi-Fi connection on the proposed core link adapter prevents it from staying on the fixed communication channel. See [Cluster wardriving](Cluster-Wardriving).

## C5 Wardriver flashing does not start

Check the board choice, USB serial port, and saved verified release under **Device → C5 Wardriver Flash**. Press `R` after plugging in the C5. An app-only install needs a matching partition table; use a full install only after reviewing its erase warning. Keep the USB connection stable through readback verification. See [Flash a C5 Wardriver](C5-Wardriver-Flashing).

## Wardrive shows devices but saves few or none

The counters and CSV include only distinct observations made while GPS has a valid fix and a row was saved. A device seen before a fix is deliberately not counted or deduplicated, so it can be logged when seen again with a fix. Check **Location → GPS Status**. The 512-entry AP recon display limit does not cap wardrive logs.

## Map tiles or points are missing

Confirm a GPS fix, an installed map pack covering the current location, and the selected zoom. **Censor display On** intentionally hides tiles and plotted locations. In wardriving, points are placed at the Cardputer's location when a device was first observed with a fix, rather than at the transmitter's true position.

## Upload appears to pause at 100%

Transferred bytes can reach 100% while the service is still answering or processing a job. Check the phase, elapsed time, and final status. **Uploaded** is confirmed, **Queued** is still unconfirmed, and **Unavailable** during a credential check can indicate a network or service problem.

## A PCAP import is missing

Open **Device → Files & Storage → Recon sessions**, press `I`, then `R` if the drive was just inserted. The importer accepts classic `.pcap`, not `.pcapng`, at the drive root or `Marauder/pcap`; files over 4 GiB are not listed. See [Recon sessions and PCAP import](Recon-Sessions-and-PCAP-Import).

## Channel Switch has no eligible targets or will not send

Use a selected monitor-mode adapter that supports both the observed source channel and another channel in the same band. The tool supports 2.4 and 5 GHz APs, not 6 GHz. It skips observations missing a valid BSSID, source channel/frequency, beacon interval, or capability data. Stop any target-specific PCAP that pins the adapter to a conflicting frequency. A successful result reports only frames accepted by the local kernel, not client behavior. See [Channel Switch Announcement](Channel-Switch-Announcement).

## An Evil Portal client joins but no popup appears

Check the live **dev** count. If it increases, the station is associated even if its operating system does not open a captive assistant. Remembered networks can suppress captive probes; forget the network and reconnect, or open a plain-HTTP page manually. Marauder serves common Apple probe paths and CAPPORT discovery, but it cannot force a client that sends no probe to display a popup. If **dev** stays at zero, check the selected adapter, AP channel, and client association. See [Evil Portal](Evil-Portal).
