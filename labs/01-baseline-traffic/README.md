# Lab 01 — Baseline Network Traffic Analysis

## Objective

Capture 100 packets from a local Wi-Fi interface and investigate normal network activity using Wireshark and TShark.

## Methodology

1. Verify non-root capture permissions.
2. Capture 100 packets on `wlp3s0`.
3. Examine protocol hierarchy and IP endpoints.
4. Inspect TCP sequence numbers, acknowledgments and flags.
5. Inspect available TLS server names.
6. Document observations, limitations and follow-up questions.

## Results

The initial investigation identified Ethernet, IPv6, TCP and TLS-related activity, multiple IP and MAC addresses, and a ChatGPT-related TLS server name. TCP traffic included ACK and PSH/ACK flags.

See [findings](findings.md) and [reproduction commands](commands.md).

## Limitations

The capture was limited to 100 packets and may have started after connections were established. Exact packet counts, endpoint identities and stream completeness have not been independently verified. This lab is a baseline investigation, not an intrusion detection verdict.
