# Cluster wardriving

The Cardputer Zero can act as a C5 Wardriver core while it wardrives. An idle, monitor-capable Wi-Fi adapter stays on **channel 6** for ESP-NOW communication with compatible nodes. This can be the internal radio or a USB Wi-Fi adapter; no ESP32 adapter is required on the Cardputer. Other eligible Wi-Fi adapters can collect locally at the same time. The core uses the existing C5 cluster protocol; node firmware must already be configured with the **core link radio's MAC address**, not the Cardputer's network IP or another adapter's MAC.

Open **Device → Wardrive Settings**:

- **Cluster mode → Auto + local** uses the core link and available local collectors. **Local only** uses Cardputer radios without nodes. **Nodes only** uses the core link and nodes without assigning local Wi-Fi collection blocks. Bluetooth collection and GPS still follow the normal wardrive setup.
- **Core link radio** chooses the idle, channel-6-capable adapter reserved for node communication. It cannot also sweep collection channels or carry a Wi-Fi connection during that session.
- **C5 encryption** and **C5 shared key** must match the nodes. Leave encryption off when the nodes are configured without it. Set a shared key before enabling encryption; keep the key out of screenshots and shared logs.

Start **Location → Wardrive**, then press `M` until **Radio blocks** appears. The core link row shows the chosen adapter, channel, link state, and core MAC for pairing. Node rows show each connected C5 or Pager node, its assigned channels, signal, age, and observation count. Use `Z`/`C` to move between radios and nodes and `F`/`X` to page long channel assignments. The header also reports the core link and node count. A node disappearing from the list means its recent contact aged out; inspect its power, range, encryption, and channel-6 link before assuming its prior observations were lost.

The core divides supported channel coverage among available nodes by capability and updates assignments as nodes join or leave. The Cardputer's local collection adapters get their own channel blocks. A node's observation is counted and written to the wardrive CSV only with a valid **Cardputer GPS fix** and when the observation is outside an enabled geofence. The map plots the Cardputer's position at observation time, not the node's or transmitter's measured location. The same Wi-Fi, Bluetooth, and total counters include accepted local and node observations, with deduplication across sources.

See [Location and wardriving](Location-and-Wardriving) for the feed, map, counts, GPS rules, and log format. See [Troubleshooting](Troubleshooting) if the core link or nodes are missing.
