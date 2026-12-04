# Channel Switch Announcement

**WiFi → Attacks → Channel Switch** transmits spoofed beacon frames containing an 802.11 Channel Switch Announcement (CSA) element for selected observed access points. It is an active transmission tool. Use it only on networks and devices you own or are explicitly authorized to test.

A locally accepted frame does not prove that it was transmitted over the air, received by a client, or acted on. Client implementations can ignore the announcement.

## Requirements

- Select the intended interface under **WiFi → Setup → WiFi Adapter**.
- The interface and driver must support monitor mode, the source and destination channels, and raw frame transmission.
- Discover the target APs first, or let the Channel Switch screen collect them.
- Stop a target-specific PCAP if it pins the adapter to a frequency that conflicts with any selected AP.

The adapter inventory can report monitor support, but the app cannot guarantee injection capability from a driver or product name alone.

## Select targets

There are two entry paths:

- Open **WiFi → Attacks → Channel Switch**. The screen shows observed APs plus **Use selected APs** and **All observed APs**. Press **F/X** to browse and **Enter** on an AP to toggle it. Select **Use selected APs** when finished, or choose **All observed APs** to build a plan from all eligible observations. Press **D** to clear the inventory and restart AP discovery.
- Open **WiFi → Discover → Access Points**, select one AP, and choose **Channel switch** from its operations. That AP is preselected and the app goes directly to the same review gate.

A plan contains at most 16 unique APs. Entries without a valid unicast BSSID, source frequency/channel, beacon interval, or capability data are skipped. If no requested AP is eligible, the app reports **Selected AP/channel unsupported**.

## Destination channel selection

The app automatically chooses a different channel from those supported by the selected adapter:

- The destination remains in the source AP's band.
- 2.4 GHz APs remain in 2.4 GHz; 5 GHz APs remain in 5 GHz.
- 6 GHz APs are excluded because this implementation uses the legacy CSA element and does not carry the required operating class.
- The source channel is never selected as its own destination.

The chosen destination is shown during review as `CH source > destination`. Review every target rather than assuming all APs receive the same destination.

## Review and transmit

The confirmation screen freezes the plan and shows one target at a time. Press **F/X** to review each AP's SSID, BSSID, source channel, and automatically selected destination. Press **Esc** to cancel without transmitting.

Press **Enter** only after reviewing every target. For each AP, Marauder tunes to its source frequency and sends three bounded rounds with two spoofed beacons per round—six attempted frames per AP. Each beacon preserves the observed BSSID, SSID, beacon interval, and capability fields and adds a CSA element with mode 1 and count 255.

After the operation, the result reports how many frames the local kernel accepted. A partial result stops the batch at the failure point. It remains unknown whether any client received the frames or changed channels.

## Controls

- Target list: **F/X** browse, **Enter** toggles an AP or chooses the selected/all action, **D** restarts discovery, **Esc** returns.
- Confirmation: **F/X** reviews frozen targets, **Enter** transmits, **Esc** cancels.
- Result: **Enter** returns to the originating AP operations or target list; **Esc** returns to the target list.

## Limits and troubleshooting

- The implementation supports eligible 2.4 and 5 GHz APs only, with a maximum of 16 targets and three rounds.
- Destination channels come from the adapter's reported supported frequencies. Regulatory restrictions or driver behavior can still prevent tuning or transmission.
- A target-specific PCAP can prevent required channel changes. Stop that recording and retry.
- Hidden-SSID APs are sent with an empty SSID element when the observed beacon did not disclose a name.
- Success means the kernel accepted the frame bytes locally. It is not proof of over-air delivery, client compliance, disruption, or a lasting channel change.
