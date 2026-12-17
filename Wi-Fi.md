# Wi-Fi

![Wi-Fi menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wifi-menu.png)

Wi-Fi groups **Discover**, **Monitor**, **Attacks**, and **Setup**. Select an adapter under **Setup → WiFi Adapter** first. Raw-frame screens require monitor mode; **Traffic Graph** also offers an Adapter source that reads interface counters without monitor mode. **Setup → Saved Networks** is currently an unavailable placeholder.

## Discover

See [Read discovery results](Reading-Discovery-Results) for what AP, station, vendor, and handshake indicators do and do not establish.

**Access Points** populates as raw frames arrive. Its header shows the tuned channel. An existing list opens without restarting collection; an empty list starts collecting, and `D` clears the list and starts a new scan. Press `I` or the printed **HELP** key for a scrolling guide to the actions on the current screen.

![Censored access point list in version 0.6.84](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-list-censor.png)

![Access point keyboard guide in version 0.6.84](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-key-guide.png)

*Version 0.6.84 screenshots with Censor display enabled. The visible name prefixes are from nearby networks; no coordinates or full addresses are shown.*

Select an AP for Information, **Observed clients**, Traffic filter, passive Fox hunt, and available target actions.

![Censored AP operations menu](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-actions-censor.png)

Information includes ESSID, BSSID, channel, vendor when known, RSSI, frame counts, advertised security, and EAPOL handshake/PMKID sightings. `D` cycles overview, authentication, and encryption pages. The security interpreter reads advertised WPA/RSN methods, ciphers, protected-management-frame flags, and related elements; it does not establish what a particular client negotiated. A reported handshake is based on observed frame metadata; it does not verify a MIC or guarantee a saved PCAP.

![Censored AP information overview](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-info-censor.png)

![Advertised AP authentication details](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/ap-security-censor.png)

**Stations** includes devices seen sending probe requests, authentication or association requests, or client data, even when no AP association was observed. Its information screen shows the evidence and any observed AP. The AP's client list is based on observed frames; proximity and a few packets cannot prove a live connection. Station RSSI comes from frames that station transmitted. `S` searches, `O` sorts, and `F`/`X` scrolls continuously. A populated station, probe-request, or Pineapple list also opens paused; `D` starts a fresh scan.

**Probe Requests** lists requested SSIDs, including wildcard requests. Select one retained, named, non-wildcard SSID to open **Karma**. It sets up one open Evil Portal AP on a reviewed supported channel, using that requested name; it does not start a multi-SSID responder. The live session has a five-minute limit. Check the target and channel before transmitting, and see [Evil Portal](Evil-Portal) for HTML, submissions, and cleanup. **Pineapple Detector** lists candidates matching beacon fingerprints or multiple advertised SSIDs. Its clues do not prove that the hardware is a Wi-Fi Pineapple. **Remote ID** is under Location.

### Pwnagotchi detector

**Discover → Pwnagotchi** listens for Pwnagotchi-style Wi-Fi beacons with the shared `DE:AD:BE:EF:DE:AD` source address and a status payload. It sweeps the selected monitor-mode adapter's supported channels and adds matching names to a live list. The header shows the channel currently being sampled. Select a result for **Information** (advertised name, version, uptime, pwnd count, deauth policy, channel, RSSI, and beacon count) or **Fox hunt** (a channel-pinned signal view matched by name).

`F`/`X` moves through results, `Enter` opens actions, `Space` pauses or resumes collection, and `D` clears the list for a fresh scan. If results already exist when you reopen the detector, the list opens paused until you restart it. `I` opens the full key guide.

![Pwnagotchi detector listening with no matching beacons](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/pwnagotchi-detector-empty.png)

*Cardputer screenshot with Censor display enabled. No matching beacon was present during this capture.* The shared MAC and self-reported status are clues, not proof of device identity or independently verified activity.

## Monitor

**Raw Frames** displays type, sender, receiver, RSSI when available, tuned channel, and shown/received counts. `Z`/`C` manually changes supported channels; `H` toggles automatic hopping. It starts on one channel. `T` opens display filters with left-aligned selection checkboxes, including beacon, probe, deauth/disassoc, EAPOL/PMKID, SAE, data, association, authentication, action, control, Remote ID, and Pineapple. `Enter` toggles a filter. Feed colors match the filter list. `B` toggles AP, station, and probe list building while capture continues; the BUILD badge reports its state. `Enter` opens APs; `D` opens stations. The built lists remain available under Discover during the same app session on the same adapter.

An AP or station **Traffic filter** pins the relevant channel and shows matching frames with type, sender, receiver, RSSI, channel, and count. An AP ESSID replaces its BSSID in rows when known. `F`/`X` browses recent feed history. This display filter does not change an all-frame PCAP recording.

**Traffic Graph** shows packet rates over time. **Setup → Traffic Source → Monitor** tunes the adapter to a supported channel and adds driver-reported busy airtime where available. `Z`/`C` tunes. **Adapter** source reads interface counters and does not cover every RF channel.

### Channel analyzer and summary

**Monitor → Channel Analyzer** sweeps the selected monitor-mode adapter's supported channels and shows the most recent packet rate and cumulative frame count for each sampled channel. **Monitor → Channel Summary** shows cumulative frames and the beacon, probe, and data breakdown by channel. The highlighted row is the channel currently tuned. `M` switches between the two views, `F`/`X` scrolls the channel rows, `Enter` pauses or resumes, and `D` clears counts and starts a fresh sweep. `I` opens the key guide.

![Live Wi-Fi channel analyzer](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wifi-channel-analyzer.png)

![Live Wi-Fi channel summary](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wifi-channel-summary.png)

*Live Cardputer captures with Censor display enabled.* Rates reflect the time the radio spent on each channel. Counts are observed frames, not a simultaneous measurement of all channels or a measure of airtime utilization. A quiet row can mean no frames were heard during its dwell period.

## PCAP and device actions

`P` starts or stops an **all-frame** Wi-Fi PCAP recording. The status bar shows `REC ALL`. AP and station operation menus offer **target recording**, saving frames whose sender or receiver matches that device on a fixed channel; badges show `REC AP` or `REC STA`. `P` stops whichever recording is active. Display filters do not affect all-frame recording. Recording stops at the configured free-space reserve or app exit. **Device → Files & Storage → Saved captures** shows filenames, size, date, and deletion with confirmation. `E` exports one capture to USB `Marauder/pcap`; `A` exports all. At the drive picker, `O` selects Skip, Rename, or Replace for same-name files. Stop recording before exporting. Files are under `~/Documents/Marauder/pcap` on the Cardputer.

**Fox hunt** is a passive, channel-pinned signal view showing RSSI, freshness, sightings, and a strength trace. Only transmissions from the target refresh its signal. It is a relative guide, not a distance measurement.

**Attacks** contains explicitly selected and confirmed tools. From an AP's operations menu, choose **Deauthenticate** or **Channel switch** only after checking the AP identity and channel shown on screen. Review the tool's selected targets and confirmation screen before transmitting; `Esc` backs out without starting it. The result reports what the local radio accepted, not proof of delivery or client behavior.

Deauth can address selected observed clients or a broadcast address. **Channel Switch** sends spoofed beacons carrying a Channel Switch Announcement for selected observed APs. It automatically chooses a different adapter-supported channel in the same 2.4 or 5 GHz band, excludes 6 GHz targets, and requires per-target review before three bounded rounds. At most 16 unique APs are included. See [Channel Switch Announcement](Channel-Switch-Announcement) for the complete selection flow, frame cadence, controls, limits, and result meaning. Protected management frames can prevent unprotected deauthentication from working.

An AP's **Capture handshake** action lets you select multiple observed stations or the broadcast address, then review an AP-wide EAPOL/PMKID capture with bounded deauthentication. It also accepts a naturally occurring handshake from any station on that AP. See [Capture handshakes](Handshake-Capture) for the controls, limits, and saved-file badges.

**Evil Portal** creates an isolated open or WPA2 captive AP using a custom SSID or the raw SSID/channel of a collected AP. It serves imported local HTML, groups fields from each form submission, shows currently associated stations, and saves plaintext JSONL captures for later viewing or USB export. See [Evil Portal](Evil-Portal) for setup, controls, storage, privacy, and captive-popup limitations. **Beacon Spam** remains unavailable. Use active tools only with authorization.
