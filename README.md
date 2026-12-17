# Task 5: Capture and Analyze Network Traffic Using Wireshark

## Objective
Capture live network packets and identify basic protocols and traffic types.

## Overview
Captured live network traffic on my active wireless interface using Wireshark and inspected the packets to identify common protocols, DNS lookups, and active connections.

## Environment & Tools
* **OS:** Arch Linux (`Linux 7.3.8-arch1-1`)
* **Hardware:** 12th Gen Intel(R) Core(TM) i5-12450H
* **Tool:** Wireshark / Dumpcap `5.0.0`
* **Interface:** `wlp0s20f3` (Wi-Fi)
* **Local Gateway / DNS:** `192.168.1.1`

## Steps Followed
1. Opened Wireshark and started a live capture on the active wireless interface (`wlp0s20f3`).
2. Generated normal background, browsing, and connectivity traffic (including ping checks).
3. Stopped the capture after about a minute and saved the output as a `.pcap` file.
4. Applied display filters to isolate different protocol types and inspect packet details.

## Protocols Identified
| Protocol | What Was Observed |
| :--- | :--- |
| **DNS** | Queries resolved through `192.168.1.1` for browser, Google, and Spotify services (e.g., `ab-merchandise.opera-api.com`, `gemini.google.com`, `accounts.google.com`, `fonts.gstatic.com`, `google-analytics`, `doubleclick`). |
| **ICMP** | Echo request and reply packets from connectivity/reachability checks (and control messages like unreachable/time-exceeded if encountered). |
| **TCP** | Persistent transport connections carrying encrypted HTTPS/TLS web traffic to external hosts. |
| **UDP** | Lightweight datagram traffic including DNS lookups and Spotify UDP traffic (`SpotUdp0`). |
| **TLS / HTTP/1.1** | Application-layer web sessions negotiated with ALPN (`http/1.1`) over encrypted connections to Google and Opera API endpoints. |

## Files in This Repository
* `task5_capture.pcap` — Exported packet capture file from `wlp0s20f3`.
* Screenshots — Wireshark capture view and filtered protocol results.
* `README.md` — Summary of the capture setup and findings.

## Notes
* Filtered traffic in Wireshark using standard display filters (`dns`, `icmp`, `tcp`, `udp`, `http`, `tls`) to separate protocol layers.
* Most modern web traffic in the capture was encrypted over TLS, so packet inspection focused on protocol behavior, DNS hostnames, and connection metadata rather than plaintext payloads.