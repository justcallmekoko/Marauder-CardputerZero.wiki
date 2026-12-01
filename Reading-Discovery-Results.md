# Read discovery results

Marauder's live lists reflect frames actually observed by the selected radio. Their labels help interpret evidence; they do not establish a device's identity or a current connection by themselves.

## Access points and stations

Open **WiFi → Discover → Access Points** after selecting a monitor-capable adapter. APs appear as frames arrive; the header shows the tuned channel. The Information panel shows advertised ESSID, BSSID, channel, security, vendor lookup when available, RSSI, and frame count. The security pages describe advertised authentication and cipher methods; they cannot prove what an individual client negotiated. A handshake/PMKID indicator means relevant frames were seen, not that a valid secret was recovered or a complete usable PCAP was saved.

In the **0.6.84 test build** from [draft PR #22](https://github.com/justcallmekoko/Marauder-CardputerZero/pull/22), returning to a populated AP, station, probe-request, Pineapple, Bluetooth, or Remote ID list shows the retained results without restarting collection. The channel stays put. Press `D` to clear that screen's inventory and begin a new scan; an empty list starts collection when its required radio is available. `I` opens a scrolling guide to that screen's keys. This behavior has not yet been merged into the main branch.

**Stations** also lists devices that sent a probe request, authentication or association request, or client data without a known AP. A station's Information panel identifies the evidence and any observed AP. **Observed clients** under an AP means frames suggested a relationship; a nearby station or authentication attempt does not prove it connected. RSSI for a station comes from frames it transmitted. Vendor names come from offline address-prefix lookup and can be absent or misleading for randomized addresses.

Press `S` in the live AP or Bluetooth device list to search name, address, or vendor; `Enter` applies the query and `Esc` cancels editing. An empty query clears it. Press `O` to cycle the available sort orders. The highlighted device stays selected as the live list changes. The AP and Bluetooth lists each show their 512-entry display capacity and can replace stale entries when full. This limit does **not** cap wardrive CSV observations. See [Wi-Fi](Wi-Fi) and [Bluetooth](Bluetooth) for actions and filters.

## Live, saved, and imported lists

`B` in **WiFi → Monitor → Raw Frames** controls list building for APs, stations, and probe requests without stopping capture. Remote ID and Pineapple detection have their own live inventories. Press `V` in live Wi-Fi or Bluetooth discovery to save a dated recon session. A saved session is read-only; return to live collection for traffic filters or fox hunt.

**Device → Files & Storage → Recon sessions** can also import a classic Wi-Fi `.pcap` from USB and rebuild AP, station, and probe lists. It does not accept PCAPng or Bluetooth captures. Imported evidence is an offline view, not a new live observation. See [Recon sessions and PCAP import](Recon-Sessions-and-PCAP-Import).
