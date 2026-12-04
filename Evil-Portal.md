# Evil Portal

**WiFi → Attacks → Evil Portal** creates a local captive access point from a selected Wi-Fi adapter and serves one imported HTML page. You can also select a discovered access point, open its actions, and choose **Evil Portal** to prefill the collected raw SSID and channel. Use this only on networks and devices you own or are explicitly authorized to test.

The portal is isolated. It provides DHCP, wildcard DNS, and HTTP for the captive page, but it does not forward client traffic to the internet.

## Prepare a portal page

Open **Device → Files & Storage → Portal HTML**. Press **I** to choose a USB drive, then select root-level `.html` or `.htm` files to import. Imported pages are stored under `~/Documents/Marauder/portal`; one page can be selected for each session. A portal file must be a non-empty regular file no larger than 16 MiB.

Ordinary HTML forms work best. The portal accepts URL-encoded POST submissions and common credential-style GET forms. Marauder adds an in-memory submit observer when the page is served so standard form fields can be captured even when the original form action is not `/capture`; the stored HTML file is not modified. Use a self-contained single page: every HTTP path serves the same HTML, so linked local assets, multipage routing, backend APIs, external HTTPS assets, JSON requests, custom JavaScript submission, or internet access may not behave as expected on the isolated AP. Portal HTML details show file metadata rather than a rendered preview.

## Start a session

1. Select a Wi-Fi interface under **WiFi → Setup → WiFi Adapter**. A dedicated idle adapter with driver-supported nl80211 AP mode is recommended; monitor mode is not required.
2. Open **WiFi → Attacks → Evil Portal**.
3. Choose **Custom SSID** or a collected access point. Selecting an AP preserves its raw collected SSID and preselects its channel; a hidden AP still requires an SSID.
4. Choose **Open network** or **WPA2 password**. A WPA2 password must contain 8–63 bytes.
5. Choose a supported 2.4 or 5 GHz channel reported by the selected adapter. Evil Portal does not offer 6 GHz channels.
6. Choose the local portal HTML file.
7. Review the SSID, security, channel, and HTML filename. Press **Enter** to start explicitly.

The selected interface is temporarily configured as an AP. Marauder prepares HTTP and DNS before making the AP joinable and advertises captive-portal discovery information, including DHCP option 114 and a CAPPORT endpoint. Apple probe paths such as `/hotspot-detect.html`, `/library/test/success.html`, and `/success.txt` receive the portal page.

An operating system can still suppress its captive assistant for a remembered network or skip its probe entirely. Association with the AP does not guarantee that a captive popup will appear. If needed, forget the network on the client, reconnect, or open any plain-HTTP page in a browser.

## Live view and captured submissions

The live header shows `<submissions> cred | <devices> dev`.

- **cred** is the number of accepted form submissions in the current session. All fields from one submission stay together as one item.
- **dev** is the number of stations currently associated with the AP, sampled from the Wi-Fi interface about once per second. It is not a DHCP-lease count, so a disconnected station drops from the total when the radio no longer reports it.

Press **F/X** to browse submissions and **Enter** to open one. Detail pages include the source HTML filename, client address, and every captured field/value pair. Captured values are deliberately shown in plain text on the Evil Portal screens even when **Censor display** is enabled. Keep the display private.

Press **Esc** from the live view to stop the portal. Marauder stops DHCP, DNS, HTTP, and the AP, then restores the interface addresses, routes, mode, and NetworkManager state it recorded before the session. If cleanup reports an error, avoid reusing that interface until its state has been checked.

## Saved credentials

Each session with accepted submissions creates an owner-only JSON Lines file under `~/Documents/Marauder/credentials` named `evil-portal-*.jsonl`. Each line contains the UTC timestamp, client address, HTML filename, and grouped form fields. Empty sessions remove their unused capture file.

Open **Device → Files & Storage → Portal credentials** to manage saved captures:

- **F/X** selects a capture or submission.
- **Enter** opens the selected capture, then opens submission details.
- **E** exports the selected JSONL file to `Marauder/credentials` on writable USB storage.
- **Delete** asks before deleting the selected local capture.
- **Esc** cancels an active read/export or returns to the previous view.

Credential files and USB exports contain plaintext sensitive data. Censor display does not rewrite or mask them. Securely remove test captures when they are no longer required.

## Limits and troubleshooting

- The selected adapter must still be present and support the chosen channel.
- Starting the portal can interrupt an existing connection or hotspot on that interface; use a separate adapter when possible.
- Only HTTP is intercepted. An HTTPS-only URL cannot be transparently replaced with the portal page.
- POST capture accepts `application/x-www-form-urlencoded` form bodies. Multipart uploads and arbitrary JSON bodies are not accepted.
- Repeated identical submissions from the same client are briefly deduplicated.
- If a client joins but no popup appears, first confirm that the live **dev** count increases. A joined client that sends no captive probe cannot be forced by the server to open its assistant.
