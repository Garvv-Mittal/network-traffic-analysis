# Reproduction Commands

Run from the repository root on an authorized network. Replace the interface if necessary.

## Capture

```bash
dumpcap -D
tshark -i wlp3s0 -c 100 -w captures/first-capture.pcapng
```

## Overview

```bash
tshark -r captures/first-capture.pcapng -q -z io,phs
tshark -r captures/first-capture.pcapng -q -z endpoints,ip -z endpoints,ipv6
tshark -r captures/first-capture.pcapng -q -z endpoints,eth
```

## Protocol inspection

```bash
tshark -r captures/first-capture.pcapng -Y 'tcp'
tshark -r captures/first-capture.pcapng -Y 'dns'
tshark -r captures/first-capture.pcapng -Y 'tls'
tshark -r captures/first-capture.pcapng -Y 'tcp.stream == 0'
```

## Extract TLS server names

```bash
tshark -r captures/first-capture.pcapng -Y 'tls.handshake.extensions_server_name' -T fields -e frame.number -e tls.handshake.extensions_server_name
```

## Inspect TCP fields

```bash
tshark -r captures/first-capture.pcapng -Y 'tcp' -T fields -E header=y -e frame.number -e tcp.stream -e tcp.srcport -e tcp.dstport -e tcp.seq -e tcp.ack -e tcp.flags -e tcp.len
```

## Anomaly checks (not proof of an attack)

```bash
tshark -r captures/first-capture.pcapng -Y 'tcp.analysis.retransmission'
tshark -r captures/first-capture.pcapng -Y 'tcp.flags.reset == 1'
tshark -r captures/first-capture.pcapng -Y 'dns.flags.rcode != 0'
```

An empty result means no matching packets were decoded in this capture, not that the behavior never occurred.
