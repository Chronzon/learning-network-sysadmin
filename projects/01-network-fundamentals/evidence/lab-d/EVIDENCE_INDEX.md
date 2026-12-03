# Lab D — Network Failure & Troubleshooting

## Evidence index

| File | Observation |
|---|---|
| `01-icmp-connectivity-while-http-unavailable.webp` | PC-A pings 192.168.20.100: 4/4 replies, 0% loss, TTL 127. |
| `02-http-connection-reset.webp` | PC-A browser at http://192.168.20.100 displays Server Reset Connection. |
| `03-http-service-restored.webp` | The same URL renders the default Cisco Packet Tracer web page after restoration. |

## Context and limitations

The exercise intentionally disables and restores HTTP on SERVER-01 while retaining routed connectivity. The screenshots show the observed symptoms and recovery; the actual HTTP service toggle and TCP RST flag were not captured. The user reports saving Lab D. The actual Lab C filename is `lab-c-tcp-http.pkt`; inspect repository filenames before linking. The proposed Lab D filename is `lab-d-network-troubleshooting.pkt`, not independently verified.

## Documentation recommendation

Use a concise before/after comparison (HTTP reset versus restored page), with the successful ping as evidence that ICMP reachability is not proof of HTTP availability. Avoid implying that ping alone proves all lower-layer functionality or that a TCP RST was captured.
