# Lab 02 — TCP Session Reconstruction

## Objective
Reconstruct a complete TCP session using packet-level evidence, from connection establishment through HTTP data transfer to termination.

## Environment
- Fedora Linux 45 Workstation, ThinkPad X270
- Tools: TShark, Wireshark
- Interface: `wlp3s0`
- Target: `example.com` (HTTP/1.1, TCP port 80)
- Capture: `captures/lab02-tcp-session.pcapng` (kept locally)

## Methodology
1. Start a filtered capture on the Wi-Fi interface.
2. Generate a controlled HTTP request using curl.
3. Identify TCP conversations and the HTTP request's stream number.
4. Isolate stream 0 and inspect SYN, ACK, PSH and FIN flags.
5. Analyze relative sequence numbers, acknowledgments, payload lengths and timestamps.
6. Verify the HTTP response and connection termination.

## Results
A single 13-packet TCP conversation was observed. The handshake completed in 70.606 ms, the HTTP request received `200 OK`, and both endpoints acknowledged each other's FIN. The observed session lasted 220.537 ms.

- [Reproducible commands](commands.md)
- [Detailed findings](findings.md)

## Learning outcomes
- Learned to generate controlled traffic with curl, capture it using TShark and reconstruct an individual TCP session.
- Developed an intuitive understanding of TCP through a phone-call analogy: initiating a call (SYN), receiving a response (SYN-ACK), confirming the connection (ACK), exchanging information (data transfer) and ending the conversation (FIN and ACK).
- Observed how HTTP operates over TCP by identifying the GET request and the server's `200 OK` response.
- Learned to interpret relative sequence numbers, acknowledgment numbers, TCP flags and payload lengths to track data delivery.
- Calculated the observed round-trip time (70.523 ms) and total session duration (220.537 ms) from frame timestamps, distinguishing RTT from one-way latency.
- Identified orderly connection termination by examining FIN-ACK packets and the final acknowledgments.
- Developed a baseline understanding of normal TCP behavior that can support future investigations of reconnaissance and suspicious traffic.

## Security relevance
TCP reconstruction helps analysts distinguish connection attempts, established sessions, data exchange and connection termination. Plaintext HTTP also demonstrates why encryption matters. This controlled sample is not a comprehensive threat assessment.

**Status:** Completed — controlled TCP session reconstructed.
