# LAN Toolkit

**LAN Toolkit** is a separate launcher menu for watching local announcements, discovering IPv4 hosts, and examining TCP and UDP services. It uses the selected connected network link; it does not require Wi-Fi monitor mode. Use it only on networks you are authorized to assess.

![An earlier LAN Toolkit menu; newer builds also include Live LAN, UDP Services, and Saved sessions](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/lan-toolkit.png)

## Choose the link

Connect the Cardputer through Ethernet or Wi-Fi, then open **LAN Toolkit**. The scan setup shows the selected interface and its IPv4 address. Press `C` there to cycle connected links. The selected link determines the local subnet and where probes are sent. A host's MAC address may remain unresolved if the selected link cannot resolve that host at layer 2; an IP response alone does not supply a MAC address.

## Watch live LAN activity

Open **Live LAN** for a scrolling feed of ARP, DHCP, mDNS, SSDP, LLDP, and IPv6 Neighbor Discovery announcements. The header shows the selected link, total events, and distinct source MAC addresses. Select an event and press `Enter` for its time, protocol, source IP and MAC when available, and summary. Press `D` to stop or restart listening; while stopped, `C` changes the link.

IPv4 sources in the feed also populate **Host Discovery** without starting a sweep. Open Host Discovery afterward to inspect those hosts; press `D` there if you want a fresh active scan. Announcements with no usable IPv4 source remain in the feed but cannot create an IPv4 host entry. On a normal switched network, the feed sees broadcasts, multicast, and traffic delivered to the selected interface. It does not show every unicast exchange between other devices.

## Discover hosts

Open **Host Discovery**. Use `F`/`X` to move through the methods and `Enter` to check any available combination of:

| Method | What it contributes |
| --- | --- |
| **ARP neighbor** | Evidence from the selected link's neighbor discovery and cache. |
| **ICMP echo** | Hosts that answer ping. The option is marked unavailable if ping sockets are not permitted. |
| **TCP services** | Open or refused responses on TCP 80, 443, 22, or 445. |

Select **Start discovery** to begin. Hosts appear as responses arrive, with the tested-address count and scan state above the list. `Esc` stops an active scan. A later visit to **Host Discovery** opens the existing host list on the same interface rather than starting another scan; press `D` to discard the list and configure a new sweep.

Press `V` from the live host list to save its current evidence, including a partial scan. The saved file retains the link, selected methods, times, hosts, port results, names, and fingerprint evidence. A partial session is labeled **PARTIAL**.

## Search the subnet for services

Open **Service Search** to find hosts answering on specific TCP ports. Choose **Important services** for the built-in set of 23 ports, or **Custom ports** to type numbers separated by commas, such as `22,80,443`. On the Cardputer keyboard, use `Sym+V` for a comma. The result list and progress update as ports are checked. A host appears when at least one selected port answers. `Esc` stops an active search. Results already found remain available while the app is open.

Host Discovery can open a host list populated by Service Search on the same link. To start a different scan, press `D` from the results. Changing links returns to setup so results from one link are not treated as results from another.

Press `V` from Service Search results to save the current hosts and port scope, even before the search finishes.

## Find UDP services

Open **UDP Services**, choose any combination of **DNS / 53**, **NTP / 123**, and **CoAP / 5683** with the left-aligned checkboxes, then select **Start UDP Search**. `C` changes the connected link in setup. Marauder sends a protocol-specific request to each address on the selected local IPv4 block, up to 254 other addresses. The results list fills as validated replies arrive; `Enter` shows a reply's host, service, port, and response detail. `D` returns to setup.

The progress bar and counters distinguish **R** confirmed protocol replies, **N** no reply, **C** closed ports, **U** unexpected replies, and **E** local errors. No reply is inconclusive: it does not establish whether a UDP service is open or closed. This is a targeted DNS/NTP/CoAP search, not a general scan of every UDP port.

## Reopen saved LAN sessions

Open **LAN Toolkit → Saved sessions** or **Device → Files & Storage → LAN sessions**. The list shows file date, size, host count, and whether collection was partial. `Enter` reopens the recorded hosts and evidence **offline**, without sending new probes or name lookups. `E` exports the selected session to an attached USB drive under `Marauder/lan`; `R` refreshes the file list. Earlier saved session files remain readable. The saved session is separate from the in-memory live host list.

## Examine a host

Select a host and press `Enter` for its actions:

| Action | Result |
| --- | --- |
| **Information** | IPv4 address, resolved MAC and vendor when available, discovery evidence, port summary, inferred device type, and OS hint. |
| **Probe ports** | Choose 23 important TCP ports, ports 1–1024, all ports 1–65535, or a custom comma-separated list. A progress bar tracks the selected range. `Esc` stops the probe. |
| **Open ports** | Lists ports that answered. The summary distinguishes open, refused, no reply, and probe errors. Select an open port to inspect its service. |
| **OS fingerprint** | Shows a ranked OS guess, a color-coded evidence score, and the observations behind it. Distinctive service ports, SSH/HTTP banners, and ICMP reply TTL can contribute. Even one distinctive port may yield a low-confidence guess. |
| **Names & services** | Checks reverse DNS PTR, mDNS PTR, and DNS-SD advertisements on the selected local link. Each name is labeled with its source. |

The OS percentage is a **rule-based confidence score**, not a measured probability or a full TCP/IP stack fingerprint. A service name, banner, DNS name, certificate, or device type can be misleading. Treat these fields as clues to verify with another source.

### Service Inspector

From **Open ports**, select a port and press `Enter`. The inspector makes a bounded check appropriate to the port: SSH can show a greeting and host-key fingerprint; HTTP can show response details and page title; HTTPS can show TLS and certificate details; SMB can show the negotiated dialect. Other ports show a greeting if one is sent. Printer data ports 9100–9107 are **connect-only**; the inspector sends no payload to them. A successful connection establishes what answered at that moment, not that the service is secure or trustworthy.

## Find hosts in the collected list

Press `S` from the host list for **All hosts**, **OS guess**, **Device type**, or **Open port**. The filter menu shows how many collected hosts match each category and value before you open it. These filters use observations already in the session; probe hosts or ports first when a category has no values. The live list lasts for the current app session unless you save its evidence with `V`.

The on-screen **Censor display** setting does not rewrite saved LAN evidence or make every service detail safe to publish. Review screenshots and exported files before sharing them.
