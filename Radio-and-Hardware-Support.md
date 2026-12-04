# Radio and hardware support

Marauder enumerates the interfaces available on the Cardputer. A device appearing in **Radio Setup** means it was detected; the operations it can perform depend on its driver, current state, and supported channels. Select the collection adapter under the corresponding **WiFi → Setup** or **Bluetooth → Setup** menu.

| Hardware | Current app use | Requirement or limit |
| --- | --- | --- |
| Internal or USB Wi-Fi interface | Adapter inventory, selection, connection status, supported-channel list, and Evil Portal AP operation | Raw 802.11 collection needs driver-supported monitor mode. Evil Portal instead needs nl80211 AP mode on the selected 2.4/5 GHz channel. Use an idle interface; the app warns before interrupting a live connection or hotspot. |
| Monitor-capable Wi-Fi adapter | AP/station discovery, raw frame feed, traffic graph, PCAP, Remote ID, wardriving, Deauth, and Channel Switch Announcement | Marauder tunes only channels reported for the selected adapter. Active tools also need raw frame transmission; injection capability remains unverified until separately tested, and a driver or product name alone does not prove it. |
| Internal or USB Bluetooth controller | LE discovery, advertisement feed, device filters, fox hunt, Remote ID, and wardriving | Choose an enabled controller. BlueZ manages discovery; a restricted helper reads received HCI advertising reports and their available bytes. This does not provide Bluetooth PCAP or arbitrary frame transmission. |
| CAP/Grove or USB GPS receiver | GPS status, track, Remote ID map, and geotagged wardriving | Marauder reads an existing gpsd-managed port or checksum-valid serial NMEA. A valid fix is required for wardrive counts, saved device rows, and map position. |
| USB storage drive | Import classic Wi-Fi PCAP or portal HTML; export saved PCAP and Evil Portal credential captures | The Wi-Fi importer accepts classic `.pcap` with radiotap or raw 802.11 frames, not `.pcapng` or Bluetooth captures. Portal credential exports are plaintext JSONL under `Marauder/credentials`. |

The development configuration includes a Cardputer Zero with the CAP LoRa1262/GNSS module and an Alfa AWUS036ACM USB Wi-Fi adapter (`mt76x2u`). That is a tested configuration, **not** a universal compatibility list. Check **WiFi → Setup → WiFi Adapter** for each adapter's monitor support, current mode, channels, driver, and connection state. The adapter selection is remembered when the same hardware is detected again. Monitor-mode preferences are remembered, restored to the prior state at exit, and reapplied on the next launch when the adapter is present and idle.

Wardriving can divide supported channels into blocks across several idle Wi-Fi adapters. Connected or hotspot adapters are skipped. Bluetooth can still contribute observations when no Wi-Fi monitor adapter is available. See [Location and wardriving](Location-and-Wardriving) and [Troubleshooting](Troubleshooting).

Before live collection, Marauder checks that the required interface is present and selected. Wi-Fi frame capture requires monitor mode; Bluetooth discovery requires an enabled selected controller. Remote ID and wardriving can use one available transport after an on-screen warning. Saved discovery lists can still be read without an active adapter, while new scans and live actions check again.
