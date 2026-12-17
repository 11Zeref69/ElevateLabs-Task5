# Task 5: Capture and Analyze Network Traffic Using Wireshark

## Overview
Captured live network traffic on an active wireless interface using Wireshark (`dumpcap`) and analyzed the resulting `.pcapng` file to inspect protocol distribution, DNS lookups, encrypted transport sessions, ICMP traffic, and top IP conversations.

## Environment & Tools
* **OS:** Arch Linux
* **Tool:** Wireshark / Dumpcap `5.0.0` & `tshark`
* **Interface:** `wlp0s20f3` (Wi-Fi)
* **Local Host IP:** `[REDACTED_LOCAL_IP]`
* **Local Gateway / DNS:** `[REDACTED_GATEWAY_IP]`

## Steps Followed
1. Started a live capture on the active wireless interface (`wlp0s20f3`) using Wireshark.
2. Generated normal browsing, background app, and connectivity (ping) traffic.
3. Stopped the capture after ~75 seconds and saved the output as `capturedpacketfile.pcapng`.
4. Analyzed the capture using Wireshark display filters (`dns`, `icmp`, `tcp`, `udp`, `tls`, `http`) and `tshark` / `capinfos` statistics.
5. Saved protocol filter screenshots in the `screenshots/` directory.

## Findings

### Capture Summary
* **File Name:** `capturedpacketfile.pcapng`
* **File Size:** `33 MB` (`31 MB` data size)
* **Total Packets Captured:** `32,533`
* **Capture Duration:** `75.06 seconds`
* **Average Bit Rate:** `3,382 kbps` (`422 kBps`)
* **Average Packet Rate:** `433 packets/s`
* **Average Packet Size:** `975.42 bytes`
* **Network Layer Split:** IPv4 `32,386` frames (`99.55%`), IPv6 `143` frames (`0.44%`), ARP `4` frames (`0.01%`)

### Protocol Breakdown (Display Filter Counts)
| Protocol | Packet Count | % of Total (32,533) | Key Observations |
| :--- | :--- | :--- | :--- |
| **UDP** | `28,541` | `87.73%` | Dominated the capture; primarily QUIC traffic (`27,918` frames), plus DNS (`535`), raw UDP data (`78`), and SSDP (`8`). |
| **QUIC** | `27,918` | `85.81%` | Encrypted UDP-based transport (HTTP/3) carrying the bulk of the transfer volume. |
| **TCP** | `3,979` | `12.23%` | Persistent connections carrying encrypted TLS traffic (`3,844` IPv4 frames, `86` IPv6 frames). |
| **TLS** | `1,682` | `5.17%` | Encrypted application sessions over TCP. |
| **DNS** | `535` | `1.64%` | Domain name queries and responses routed via `[REDACTED_GATEWAY_IP]`. |
| **ICMP** | `2` | `0.01%` | IPv4 echo request/reply connectivity check (`icmpv6` accounted for an additional `57` frames). |
| **HTTP** | `0` | `0.00%` | No plaintext HTTP traffic observed; all web traffic was encrypted. |

*(Note: Percentages exceed 100% when summed because layered protocols overlap—for example, `dns` and `quic` frames are also counted under `udp`, and `tls` frames are counted under `tcp`.)*

### Top IPv4 Conversations
| Local Host | Remote Endpoint | Total Frames | Total Data | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `[REDACTED_LOCAL_IP]` | `57.144.95.32` | `9,744` | `10 MB` | Highest-volume conversation in the capture. |
| `[REDACTED_LOCAL_IP]` | `142.251.151.2` | `5,687` | `5,511 kB` | External HTTPS/QUIC traffic. |
| `[REDACTED_LOCAL_IP]` | `142.251.153.2` | `2,789` | `2,793 kB` | External HTTPS/QUIC traffic. |
| `[REDACTED_LOCAL_IP]` | `99.86.30.105` | `1,898` | `2,216 kB` | External CDN/web traffic. |
| `[REDACTED_LOCAL_IP]` | `142.251.152.120` | `1,337` | `1,335 kB` | External HTTPS/QUIC traffic. |
| `[REDACTED_LOCAL_IP]` | `142.251.157.119` | `1,136` | `781 kB` | External HTTPS/QUIC traffic. |
| `[REDACTED_LOCAL_IP]` | `[REDACTED_GATEWAY_IP]` | `535` | `64 kB` | Local gateway/DNS resolution traffic. |

## Files in This Repository
* `capturedpacketfile.pcapng` — Packet capture file from `wlp0s20f3`.
* `screenshots/DNS.png` — Filtered DNS traffic.
* `screenshots/https.png` — Filtered HTTPS/TLS traffic.
* `screenshots/icmp.png` — Filtered ICMP traffic.
* `screenshots/tcp.png` — Filtered TCP traffic.
* `screenshots/udp.png` — Filtered UDP traffic.
* `README.md` — Capture summary, methodology, and findings.

## Privacy & Redaction Notes
* Personal/local identifiers (local host IP, gateway IP, exact capture timestamps, hardware model, and file hashes) have been redacted from this documentation.
* No unencrypted HTTP payloads were present in the capture.
