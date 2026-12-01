# Wi-Fi

![Wi-Fi menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wifi-menu.png)

Wi-Fi groups **Discover**, **Monitor**, **Attacks**, and **Setup**. Select an adapter under **Setup → WiFi Adapter** first. Raw-frame screens require monitor mode; **Traffic Graph** also offers an Adapter source that reads interface counters without monitor mode.

## Discover

See [Read discovery results](Reading-Discovery-Results) for what AP, station, vendor, and handshake indicators do and do not establish.

**Access Points** populates as raw frames arrive. Its header shows the tuned channel. In the **0.6.84 preview**, an existing list opens without restarting collection; an empty list starts collecting, and `D` clears the list and starts a new scan. Press `I` or the printed **HELP** key for a scrolling guide to every action on the current screen.

![Censored access point list in the 0.6.84 test build](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-list-censor.png)

![Access point keyboard guide in the 0.6.84 test build](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-key-guide.png)

*0.6.84 preview screenshots with Censor display enabled. The visible name prefixes are from nearby networks; no coordinates or full addresses are shown.*

Select an AP for Information, **Observed clients**, Traffic filter, passive Fox hunt, and available target actions.

![Censored AP operations menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-actions-censor.png)

Information includes ESSID, BSSID, channel, vendor when known, RSSI, frame counts, advertised security, and EAPOL handshake/PMKID sightings. `D` cycles overview, authentication, and encryption pages. The security interpreter reads advertised WPA/RSN methods, ciphers, protected-management-frame flags, and related elements; it does not establish what a particular client negotiated. A reported handshake is based on observed frame metadata; it does not verify a MIC or guarantee a saved PCAP.

![Censored AP information overview](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-info-censor.png)

![Advertised AP authentication details](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-security-censor.png)

**Stations** includes devices seen sending probe requests, authentication or association requests, or client data, even when no AP association was observed. Its information screen shows the evidence and any observed AP. The AP's client list is based on observed frames; proximity and a few packets cannot prove a live connection. Station RSSI comes from frames that station transmitted. `S` searches, `O` sorts, and `F`/`X` scrolls continuously. In the 0.6.84 preview, a populated station, probe-request, or Pineapple list also opens paused; `D` starts a fresh scan.

**Probe Requests** lists requested SSIDs, including wildcard requests. **Pineapple Detector** lists candidates matching beacon fingerprints or multiple advertised SSIDs. Its clues do not prove that the hardware is a Wi-Fi Pineapple. **Remote ID** is under Location.

## Monitor

**Raw Frames** displays type, sender, receiver, RSSI when available, tuned channel, and shown/received counts. `Z`/`C` manually changes supported channels; `H` toggles automatic hopping. It starts on one channel. `T` opens display filters, including beacon, probe, deauth/disassoc, EAPOL/PMKID, SAE, data, association, authentication, action, control, Remote ID, and Pineapple. Feed colors match the filter list. `B` toggles AP, station, and probe list building while capture continues; the BUILD badge reports its state. `Enter` opens APs; `D` opens stations. The built lists remain available under Discover during the same app session on the same adapter.

An AP or station **Traffic filter** pins the relevant channel and shows matching frames with type, sender, receiver, RSSI, channel, and count. An AP ESSID replaces its BSSID in rows when known. `F`/`X` browses recent feed history. This display filter does not change an all-frame PCAP recording.

**Traffic Graph** shows packet rates over time. **Setup → Traffic Source → Monitor** tunes the adapter to a supported channel and adds driver-reported busy airtime where available. `Z`/`C` tunes. **Adapter** source reads interface counters and does not cover every RF channel.

## PCAP and device actions

`P` starts or stops an **all-frame** Wi-Fi PCAP recording. The status bar shows `REC ALL`. AP and station operation menus offer **target recording**, saving frames whose sender or receiver matches that device on a fixed channel; badges show `REC AP` or `REC STA`. `P` stops whichever recording is active. Display filters do not affect all-frame recording. Recording stops at the configured free-space reserve or app exit. **Device → Files & Storage → Saved captures** shows filenames, size, date, and deletion with confirmation. `E` exports one capture to USB `Marauder/pcap`; `A` exports all. At the drive picker, `O` selects Skip, Rename, or Replace for same-name files. Stop recording before exporting. Files are under `~/Documents/Marauder/pcap` on the Cardputer.

**Fox hunt** is a passive, channel-pinned signal view showing RSSI, freshness, sightings, and a strength trace. Only transmissions from the target refresh its signal. It is a relative guide, not a distance measurement.

**Attacks** contains explicitly selected and confirmed tools. From an AP's operations menu, choose **Deauthenticate** or **Channel switch** only after checking the AP identity and channel shown on screen. Review the tool's selected targets and confirmation screen before transmitting; `Esc` backs out without starting it. The result reports what the local radio accepted, not proof of delivery or client behavior.

Deauth can address selected observed clients or a broadcast address. Channel Switch sends spoofed beacons for selected observed APs on a different supported channel in the same band. Both are limited to three rounds and at most 16 selected targets. Protected management frames can prevent unprotected deauthentication from working. **Beacon Spam** and **Evil Portal** are unavailable placeholders. Use active tools only with authorization.
