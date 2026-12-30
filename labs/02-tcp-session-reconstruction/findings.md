# Lab 02 — Investigation Findings

## Summary
A controlled HTTP connection to example.com was reconstructed using the reported TShark output. The client IP is omitted for privacy.

| Metric | Observed value |
|---|---|
| Client port | 55946 |
| Server port | 80 |
| Stream | 0 |
| Packets | 13 (7 client, 6 server) |
| Captured frame bytes | 1,896 (564 client, 1,332 server) |
| TCP payload | 1,022 bytes (94 client, 928 server) |
| HTTP | GET / HTTP/1.1; 200 OK (text/html) |
| SYN to SYN-ACK | 70.523 ms |
| SYN to final handshake ACK | 70.606 ms |
| First to last frame | 220.537 ms |

## Packet-level evidence

| Frame | Time (s) | Direction | Flags | Relative SEQ | Relative ACK | TCP payload (bytes) |
|---:|---:|---|---|---:|---:|---:|
| 1 | 0.000000000 | C → S | SYN | 0 | 0 | 0 |
| 2 | 0.070522946 | S → C | SYN, ACK | 0 | 1 | 0 |
| 3 | 0.070605975 | C → S | ACK | 1 | 1 | 0 |
| 4 | 0.070833584 | C → S | PSH, ACK | 1 | 1 | 94 |
| 5 | 0.140695625 | S → C | ACK | 1 | 95 | 0 |
| 6 | 0.147137303 | S → C | PSH, ACK | 1 | 95 | 923 |
| 7 | 0.147137800 | S → C | PSH, ACK | 924 | 95 | 5 |
| 8 | 0.147231146 | C → S | ACK | 95 | 924 | 0 |
| 9 | 0.147281438 | C → S | ACK | 95 | 929 | 0 |
| 10 | 0.147493018 | C → S | FIN, ACK | 95 | 929 | 0 |
| 11 | 0.148561142 | S → C | FIN, ACK | 929 | 95 | 0 |
| 12 | 0.148619552 | C → S | ACK | 96 | 930 | 0 |
| 13 | 0.220536633 | S → C | ACK | 930 | 96 | 0 |

C = client; S = server. The ACK field in frame 1 is not meaningful because its ACK flag is unset.

## Analysis
- Frames 1–3 establish the connection. SYN consumes one sequence number in each direction.
- Frame 4 carries 94 bytes of HTTP request data; frame 5 acknowledges byte 95 (1 + 94).
- Frames 6–7 carry 923 and 5 bytes of server response data. Frames 8–9 acknowledge bytes 924 and 929 respectively. HTTP dissection identifies a successful 200 OK response.
- Frames 10–11 contain crossing FINs, consistent with a simultaneous close. Frames 12–13 acknowledge the FINs; FIN consumes one sequence number even with zero payload.
- No reset or obvious retransmission appears in the supplied packet listing.

## Timing calculations
- Observed handshake RTT: (0.070522946 − 0) × 1000 = 70.523 ms.
- Handshake duration: (0.070605975 − 0) × 1000 = 70.606 ms.
- Observed session duration: (0.220536633 − 0) × 1000 = 220.537 ms.

## Limitations
This report uses the supplied terminal output, not an independent inspection of the raw PCAP. Timing is measured at the capture point. A single controlled session cannot establish the absence of malicious traffic elsewhere on the network. Captured frame sizes are not equivalent to physical-layer wire overhead.
