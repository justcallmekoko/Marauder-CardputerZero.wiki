# LAN Toolkit

**LAN Toolkit** is a separate launcher menu for discovering IPv4 hosts on a connected local network and examining services they expose. It uses the selected network link; it does not require Wi-Fi monitor mode. Use it only on networks you are authorized to assess.

![LAN Toolkit menu with Host Discovery and Service Search](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/lan-toolkit.png)

## Choose the link

Connect the Cardputer through Ethernet or Wi-Fi, then open **LAN Toolkit**. The scan setup shows the selected interface and its IPv4 address. Press `C` there to cycle connected links. The selected link determines the local subnet and where probes are sent. A host's MAC address may remain unresolved if the selected link cannot resolve that host at layer 2; an IP response alone does not supply a MAC address.

## Discover hosts

Open **Host Discovery**. Use `F`/`X` to move through the methods and `Enter` to check any available combination of:

| Method | What it contributes |
| --- | --- |
| **ARP neighbor** | Evidence from the selected link's neighbor discovery and cache. |
| **ICMP echo** | Hosts that answer ping. The option is marked unavailable if ping sockets are not permitted. |
| **TCP services** | Open or refused responses on TCP 80, 443, 22, or 445. |

Select **Start discovery** to begin. Hosts appear as responses arrive, with the tested-address count and scan state above the list. `Esc` stops an active scan. A later visit to **Host Discovery** opens the existing host list on the same interface rather than starting another scan; press `D` to discard the list and configure a new sweep.

## Search the subnet for services

Open **Service Search** to find hosts answering on specific TCP ports. Choose **Important services** for the built-in set of 23 ports, or **Custom ports** to type numbers separated by commas, such as `22,80,443`. On the Cardputer keyboard, use `Sym+V` for a comma. The result list and progress update as ports are checked. A host appears when at least one selected port answers. `Esc` stops an active search. Results already found remain available while the app is open.

Host Discovery can open a host list populated by Service Search on the same link. To start a different scan, press `D` from the results. Changing links returns to setup so results from one link are not treated as results from another.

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

Press `S` from the host list for **All hosts**, **OS guess**, **Device type**, or **Open port**. The filter menu shows how many collected hosts match each category and value before you open it. These filters use observations already in the session; probe hosts or ports first when a category has no values. The list is kept for the current app session and is not a saved recon file.

The on-screen **Censor display** setting does not make LAN addresses or service details safe to publish. Review screenshots and service output before sharing them.
