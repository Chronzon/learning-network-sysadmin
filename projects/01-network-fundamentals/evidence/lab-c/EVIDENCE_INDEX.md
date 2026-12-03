# Lab C — Evidence index

Topology reused from Lab B. PC-A 192.168.10.2, server 192.168.20.100, HTTP over TCP port 80. Client port 1025 is specific to this simulated connection.

| File | Observation |
|---|---|
| `01-r1-arp-miss-packet-drop.webp` | R1 has no next-hop ARP entry, initiates ARP, and drops the initial packet. |
| `02-pc-a-tcp-syn-retransmission.webp` | PC-A retransmits SYN using source port 1025 and destination port 80. |
| `03-server-tcp-syn-received.webp` | Server accepts SYN and enters SYN_RECEIVED. |
| `04-pc-a-tcp-syn-ack-established.webp` | Client receives SYN+ACK and enters ESTABLISHED. |
| `05-pc-a-http-request.webp` | Client generates HTTP request with TCP ports 1025 to 80. |
| `06-tcp-http-event-sequence.webp` | Final ACK reaches server at 0.314 s; HTTP request follows at 0.315 s. |
| `07-server-tcp-ack-established.webp` | Server receives ACK and enters ESTABLISHED. |
| `08-server-http-request-response.webp` | Server processes HTTP and generates reply using source port 80 and destination port 1025. |

## Documentation guidance

Prefer a concise TCP handshake and HTTP sequence diagram, plus screenshots 06 and 08 (and 01–02 only if describing the simulator-specific ARP miss and retransmission). Do not embed every screenshot. A successful browser render was reported by the learner, but no screenshot of the rendered page was supplied. No raw HTTP status code or body is verified by these screenshots. The simulator explicitly drops the packet on the ARP miss; real implementations may buffer pending resolution. The .pkt file is maintained separately by the learner.
