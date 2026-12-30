
# Network Traffic Analysis

A hands-on cybersecurity lab portfolio focused on packet capture, protocol analysis and network investigation using Wireshark and TShark.

The project aims to develop a practical understanding of normal network behaviour before progressing towards detecting suspicious and potentially malicious activity.

## Environment

- OS: Fedora Workstation
- Tools: Wireshark, TShark, dumpcap
- Capture interface: `wlp3s0` (Wi-Fi)

## Investigations

| Lab | Objective | Status |
| --- | --- | --- |
| [01 — Baseline traffic](labs/01-baseline-traffic/README.md) | Identify protocols, endpoints and TCP/TLS activity | Completed |
| [02 — TCP session reconstruction](labs/02-tcp-session-reconstruction/README.md) | Reconstruct and analyze a complete TCP connection using controlled HTTP traffic | Completed |
| 03 — Reconnaissance detection | Analyze an authorized controlled port scan | Planned |
| 04 — Suspicious traffic analysis | Investigate a public training PCAP | Planned |

## Skills demonstrated

- Packet capture and display filtering
- Protocol hierarchy and endpoint analysis
- Controlled network traffic generation
- TCP stream isolation and session reconstruction
- TCP sequence numbers, acknowledgments and flags
- TCP connection establishment and termination analysis
- HTTP request and response analysis
- Round-trip time (RTT) and session duration calculation
- TLS metadata inspection
- Evidence-based reporting and recognition of analysis limitations

## Key learning outcomes

### Lab 01 — Baseline traffic

- Understanding normal network activity through packet capture and analysis.
- Identifying communicating endpoints and active network protocols.
- Inspecting TLS metadata and understanding the limitations of encrypted traffic analysis.
- Developing familiarity with Wireshark and TShark.

### Lab 02 — TCP session reconstruction

- Generating controlled HTTP traffic to investigate a complete TCP session.
- Developing an intuitive understanding of TCP through the phone-call analogy.
- Understanding the three-way handshake through SYN, SYN-ACK and ACK packets.
- Analyzing HTTP GET requests and successful server responses.
- Tracking data transfer using TCP sequence and acknowledgment numbers.
- Calculating RTT and session duration using frame timestamps.
- Understanding connection termination through FIN-ACK and final acknowledgments.
- Establishing a foundation for identifying abnormal TCP behaviour in future investigations.

## Investigation highlights

| Metric | Lab 02 result |
| --- | --- |
| Total packets captured | 13 |
| Observed handshake RTT | 70.523 ms |
| TCP handshake duration | 70.606 ms |
| Total session duration | 220.537 ms |
| TCP payload transferred | 1,022 bytes |
| HTTP response | 200 OK |
| Connection termination | Orderly FIN-based closure |

## Privacy and scope

Only authorized traffic is captured. Raw captures are excluded from version control by default because they may contain private network information or sensitive payloads. Published screenshots must be reviewed and redacted. No malicious activity is claimed without supporting evidence.

