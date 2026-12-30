# Lab 02 — Commands

Run from the repository root. Use two terminals for capture and traffic generation.

## Capture
```bash
mkdir -p captures labs/02-tcp-session-reconstruction
tshark -D
tshark -i wlp3s0 -f "tcp port 80" -w captures/lab02-tcp-session.pcapng
```

In the second terminal:
```bash
curl --http1.1 -H "Connection: close" http://example.com
```
Stop capture with Ctrl+C after the request finishes.

## Identify conversations and streams
```bash
tshark -r captures/lab02-tcp-session.pcapng -q -z conv,tcp
tshark -r captures/lab02-tcp-session.pcapng -Y "http.request"
tshark -r captures/lab02-tcp-session.pcapng -Y "http.request" -T fields -e tcp.stream -e http.host -e http.request.method
```

## Reconstruct the session
Replace stream 0 if a subsequent capture assigns a different stream number.
```bash
tshark -r captures/lab02-tcp-session.pcapng -Y "tcp.stream == 0"
tshark -r captures/lab02-tcp-session.pcapng -Y "tcp.stream == 0 && tcp.flags.syn == 1"
tshark -r captures/lab02-tcp-session.pcapng -Y "tcp.stream == 0 && http"
tshark -r captures/lab02-tcp-session.pcapng -Y "tcp.stream == 0" \
  -T fields -E header=y -e frame.number -e frame.time_relative \
  -e tcp.seq -e tcp.ack -e tcp.len -e tcp.flags
tshark -r captures/lab02-tcp-session.pcapng \
  -Y "tcp.stream == 0 && (tcp.flags.fin == 1 || tcp.flags.reset == 1)"
```

The SYN filter excludes the third handshake packet; inspect the full stream for its ACK. Keep raw captures local and verify Git ignore rules before committing.
