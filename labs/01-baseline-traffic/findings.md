# Investigation Findings

## Observations

| Observation | Interpretation | Confidence / limitation |
| --- | --- | --- |
| Frame count exceeded individual protocol counts | Frame metadata applies to every captured packet; protocol layers are nested | Qualitative observation |
| Ethernet, IPv6 and TCP appeared | Multiple network layers were present | Exact counts not recorded |
| Multiple MAC and IP addresses appeared | Link-layer and network-layer endpoints were observed | Device identities not established |
| ACK and one PSH/ACK packet were noticed | TCP acknowledgment and data delivery behavior | Stream and payload lengths not verified |
| ChatGPT appeared in TLS server-name metadata | At least one connection was consistent with ChatGPT-related activity | Does not prove all traffic was ChatGPT |
| Direct IP browsing returned errors, a GitHub error page and a Jio-related page | IP-based browsing is unreliable for attribution due to shared hosting and hostname requirements | Ownership not verified; certificate warnings should not be bypassed |

## Security relevance

TLS metadata, endpoint statistics and TCP behavior can support network triage even when application content is encrypted. These observations alone do not establish malicious or benign intent.

## Follow-up investigation

- Record protocol counts and endpoint packet/byte totals.
- Compare IPv4 and IPv6 endpoint statistics.
- Identify one TCP stream and check for a complete handshake.
- Inspect TCP payload lengths and retransmissions.
- Use passive IP attribution (RDAP/WHOIS and reverse DNS) rather than browsing unfamiliar IPs.

## Conclusion

The initial capture demonstrated basic protocol identification and traffic inspection. Further controlled captures are needed for reliable session reconstruction and anomaly detection.
