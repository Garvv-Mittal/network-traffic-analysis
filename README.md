# Network Traffic Analysis

A hands-on cybersecurity lab portfolio focused on packet capture, protocol analysis and network investigation using Wireshark and TShark.

## Environment

- OS: Fedora Workstation
- Tools: Wireshark, TShark, dumpcap
- Capture interface: `wlp3s0` (Wi-Fi)

## Investigations

| Lab | Objective | Status |
| --- | --- | --- |
| [01 — Baseline traffic](labs/01-baseline-traffic/README.md) | Identify protocols, endpoints and TCP/TLS activity | Initial analysis completed |
| 02 — TCP session reconstruction | Reconstruct a complete connection | Planned |
| 03 — Reconnaissance detection | Analyze an authorized controlled port scan | Planned |
| 04 — Suspicious traffic analysis | Investigate a public training PCAP | Planned |

## Skills demonstrated

- Packet capture and display filtering
- Protocol hierarchy and endpoint analysis
- TCP sequence numbers, acknowledgments and flags
- TLS metadata inspection
- Evidence-based reporting and recognition of analysis limitations

## Privacy and scope

Only authorized traffic is captured. Raw captures are excluded from version control by default because they may contain private network information or sensitive payloads. Published screenshots must be reviewed and redacted. No malicious activity is claimed without supporting evidence.
