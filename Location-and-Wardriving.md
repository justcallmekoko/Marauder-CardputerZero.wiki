# Location and wardriving

## GPS

Use **Device → Radio Setup** to enable a detected GPS receiver. **Location → GPS Status** shows receiver, fix, satellites, and coordinates. The top-bar GPS badge distinguishes Off, Wait, No data, Busy, a fix, or the number of satellites used when supplied. **GPS Track** records positions once per second while a fix is available. Press `Enter` to start or stop recording; `Esc` stops, saves, and returns. The screen reports the output filename and saved position count while it waits for or receives fixes. Track files are `track_*.csv` under `~/Documents/Marauder/gps` with `utc,latitude,longitude` columns. Disabling GPS or exiting releases the reader.

## Remote ID

**Location → Remote ID** detects supported Wi-Fi Beacon/NAN and Bluetooth LE Remote ID broadcasts. Either radio can collect alone. The live list shows aircraft identity, transport, Wi-Fi channel when known, signal, and distance when the Cardputer has a fresh GPS fix. Select an aircraft for Information and passive Fox hunt. The map centers on the Cardputer, shows reported aircraft positions and recent paths, and prompts for GPS when no fix exists. It needs an actual aircraft broadcast; a quiet screen is not evidence that no aircraft is nearby.

For Wi-Fi Remote ID, select an available adapter under **WiFi → Setup → WiFi Adapter** and enable monitor mode. For Bluetooth, choose an enabled controller under **Bluetooth → Setup → Bluetooth Adapter**. Before a fresh scan, Marauder checks both selections. If only one radio is ready, it asks whether to continue with that transport alone. If neither is ready, it directs you to adapter setup. The active Wi-Fi channel and a Wi-Fi/Bluetooth status appear on the detector screen.

The focused Wi-Fi scan listens on channel **6** and, if the selected adapter supports it, channel **149**. It stays on channel 6 for about three seconds and channel 149 for about one second after each tune. A Wi-Fi Beacon Remote ID transmitter on another channel will not appear in this focused scan. Bluetooth collection is independent of the Wi-Fi channel.

Previously detected aircraft remain available when you return to Remote ID; the list does not start a new scan until you press `D`. An empty list starts collection when at least one compatible radio is ready. `D` checks the radios again before restarting. `I` or **HELP** opens the screen's key guide.

## Offline maps

**Device → Offline Maps** lets you choose an installed style and zoom or download an optional world, region, country, US state, or Around GPS tile pack. It shows estimated size and available storage. `Z`/`C` changes zoom, `Enter` downloads or selects, `Esc` pauses a download, and `Delete` asks before removing a pack. Large packs can take many minutes; partial downloads can resume. Tiles are used by Remote ID and the wardrive map. Outside pack coverage, the app reports that no tile is available. With **Censor display On**, tiles and plotted locations are hidden to avoid disclosing the operator's position.

![Offline map packs with estimated size and free storage](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/offline-map-packs.png)

*This version 0.6.84 capture shows the pack picker and storage estimate. Censor display is on, so a map view would hide tiles and plotted locations.*

## Wardrive

![Privacy-edited photo of the wardrive feed](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-feed-redacted.png)

*Device photo from an earlier build, edited to mask SSIDs and MAC addresses. Current count behavior is described below.*

**Location → Wardrive** starts a session on entry. It visits supported channels using idle monitor-capable Wi-Fi adapters and also discovers Bluetooth devices through an enabled controller. Connected Wi-Fi or hotspot adapters are skipped. A valid GPS fix is required before a device is counted or saved: sightings without a fix are not added to the dedupe set, so they can be recorded later when GPS returns. The on-screen Wi-Fi, Bluetooth, and total counts represent unique saved observations for the session. The CSV count reports geotagged rows in the current log; it is separate from the capped AP recon list.

Choose a Wi-Fi collection adapter and/or an enabled Bluetooth controller before starting. Marauder verifies that an eligible Wi-Fi interface is still present; it can put idle supported adapters into monitor mode for the session and restore them afterward. If only Wi-Fi or Bluetooth is ready, it asks before continuing with that radio alone. GPS is still required to save observations.

Press `M` to cycle four views:

1. **Feed**: large Wi-Fi, Bluetooth, and total counters above recent named or addressed devices.
2. **Map**: Wi-Fi and Bluetooth sightings plotted at the Cardputer position where first observed, with a red GPS route and compact counters. This is the observer location, not a measured transmitter location.

   ![Privacy-edited photo of the wardrive map](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-map-redacted.png)

   *Device photo from an earlier build; the map geography was replaced for privacy. Current counts and controls may differ.*
3. **Channels**: distribution of unique Wi-Fi APs by primary channel; Bluetooth is counted separately.

   ![Wardrive channel distribution on the Cardputer](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-channels-censor.png)

4. **Radio blocks**: each active Wi-Fi adapter and the channels assigned to it. `Z`/`C` switches adapters; `F`/`X` pages through its channel blocks. A priority marker means some channels receive extra visits.

   ![Wardrive radio-block assignment on the Cardputer](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-radio-blocks.png)

`Enter` stops a session; pressing it again starts a new file and resets session counts. `Esc` stops and saves. **Device → Wardrive Settings** controls channel dwell, priority channels, and whether all idle adapters or only the selected adapter participate. With several adapters, supported channels are divided into blocks; priority channels get an extra visit. Temporary monitor sessions are restored when collection stops.

**Device → Wardrive Settings → Channel dwell → Smart weighting** makes local-only wardriving revisit channels with more detected devices more often. It does not change the fixed core link or node assignments in cluster sessions. The choice is saved across app launches.

![Wardrive dwell time and smart weighting settings](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-channel-dwell.png)

*Cardputer screenshot with Smart weighting Off. Select the row and press `Enter` to toggle it.*

The same settings menu also controls **cluster mode**, the dedicated channel-6 core link radio, and optional C5 encryption. In **Auto + local**, nodes and the Cardputer's available collection radios contribute to one wardrive session. **Local only** excludes nodes; **Nodes only** reserves the core link without local Wi-Fi collection blocks. The Radio blocks view shows the core MAC for node pairing and each node's channel assignment. See [Cluster wardriving](Cluster-Wardriving) for setup and how node observations reach the counters and CSV.

![Wardrive settings: dwell, priority, and adapter participation](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-settings.png)

*These three screen captures are from version 0.6.84 with Censor display enabled. They show channel counts and radio assignments without coordinates or device identifiers.*

### Geofences

Open **Device → Wardrive Settings → Geofences** to configure up to ten named circular areas. Select an empty slot, then press `M` to mark the Cardputer's current position as its center; this requires a GPS fix. You can also edit the name, latitude, longitude, and radius manually. The radius can be **0.01–10.00 miles**; press `S` while editing latitude or longitude to change its sign. Set **Enabled** to On and select **Save**. `Del` on a saved slot asks before deleting it. Geofences are kept when you close and reopen the app.

![Wardrive geofence slots with Censor display enabled](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-geofences.png)

During wardriving, the header shows **IN** or **OUT** and the distance to a fence's center in feet or miles. When more than one enabled fence applies, an area you are inside takes precedence; otherwise the nearest enabled fence is shown. **GF GPS WAIT** means a fix is needed to determine your position. Inside an enabled fence, **GF PAUSE** appears and Wi-Fi and Bluetooth sightings, unique counts, map points, and route points are not saved. A device seen there can still be saved if observed again after leaving. Other collection screens are unaffected. Censor display masks fence names and coordinates on screen but does not alter saved wardrive logs.

![Wardrive showing an active geofence and distance to its center](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-geofence-active.png)

To upload a completed log, first [set up WiGLE or WDGWars credentials](Wardrive-Upload-Setup), then open **Device → Files & Storage → Wardrive logs**. Uploads are manual and show separate service status. For a missing count or map point, see [Troubleshooting](Troubleshooting).

Wardrive logs are `wardrive_*.csv` under `~/Documents/Marauder/gps`. Each row has UTC time, radio type, address, name, channel, RSSI, security, Bluetooth address type, latitude, longitude, and observed frequency. This is the app's local format. WiGLE upload converts it to WiGLE 1.6 and identifies the hardware as CardputerZero with Marauder as the brand; the original CSV remains unchanged. The file contains original identifiers and precise coordinates even with Censor display enabled. Bluetooth rotating addresses may appear as more than one device. Open **Device → Files & Storage → Wardrive logs** to inspect or upload a log.
