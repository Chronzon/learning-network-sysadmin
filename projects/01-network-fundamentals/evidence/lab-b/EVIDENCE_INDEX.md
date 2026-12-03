# Lab B — Evidence index

Original screenshots, chronological order. Use a representative subset in README rather than embedding everything.

| File | Evidence |
| --- | --- |
| `01-pc-a-local-success-remote-failure.webp` | PC-A to PC-B 4/4; remote server 0/2 before inter-switch connection. |
| `02-pc-c-to-server-local-ping.webp` | PC-C to server 4/4 on local subnet. |
| `03-remote-ping-after-switch-uplink.webp` | Remote ping still fails 0/2 after reported inter-switch connection; link state not separately captured. |
| `04-router-initial-interface-state.webp` | Router interfaces initially administratively down. |
| `05-router-gi0-0-gui-config.webp` | Gi0/0 address and mask configured, port still disabled in screenshot. |
| `06-first-connected-and-local-routes.webp` | Gi0/0 up/up; connected /24 and local /32 routes. |
| `07-router-both-networks-and-server-ping.webp` | Both interfaces up/up; two C and two L routes; router ping 4/5. |
| `08-pc-a-remote-ping-no-gateway.webp` | Remote ping fails before host gateway configuration. |
| `09-router-inbound-icmp.webp` | Inbound ICMP, TTL 128, destination MAC Gi0/0; ICMP ID 0x0006 seq 11. |
| `10-router-inbound-osi-model.webp` | Router ingress Gi0/0 and original MAC/IP fields. |
| `11-router-ip-forwarding-awaiting-arp.webp` | Outbound PDU TTL 127, no Ethernet header yet; ARP events visible. ICMP ID 0x0002 seq 1. |
| `12-sw2-outbound-icmp.webp` | SW2 outgoing frame TTL 127, destination server MAC, ICMP ID 0x0002 seq 2. |
| `13-sw2-inbound-icmp.webp` | Matching SW2 inbound capture, ID 0x0002 seq 2, IP ID 0x000f. |
| `14-server-missing-return-route.webp` | Server receives request; generates reply but drops it because default gateway is not set. Full pre-rebuild Gi0/1 MAC visible. |
| `15-restored-remote-ping.webp` | After rebuild and gateway fix: first 3/4, then 4/4, TTL 127. |
| `16-router-arp-table-after-rebuild.webp` | Router ARP table, two own interface addresses and two learned neighbors. |
| `17-pc-a-arp-cache-after-rebuild.webp` | PC-A learns gateway MAC rather than remote server MAC; also shows successful ping. |

## Documentation notes

- Recommended README evidence: 03 (failed despite reported switch link), 07 (routes), 09 and 13 (representative pre/post routing headers), 14 (explicit missing return path), 15 (restored connectivity), 16–17 (ARP ownership). Use 12–13 as a matched SW2 ingress/egress pair.
- Router captures 09, 11 and 13 are different ICMP requests; do not present them as a single packet trace. 11 shows an intermediate PDU awaiting Layer 2 resolution, not a complete transmitted Ethernet frame.
- Laptop shutdown required rebuilding the lab. Before rebuild R1 MACs were 0010.119A.1101 and 0010.119A.1102; after rebuild 0030.A372.6501 and 0030.A372.6502. IP plan unchanged. Keep instances separate.
- Initial ping timeouts may relate to ARP or simulator timing; exact cause not confirmed.
- Full six-pair final acceptance outputs, standalone inter-switch link evidence, persistent IOS configuration and final topology screenshot after rebuild are not supplied here. The .pkt is saved separately by the learner.
- Recreate clear SVG/Mermaid diagrams for two broadcast domains, hop-by-hop MAC changes, routing vs switching, and missing return path. Keep README comprehensive but not exhaustive, with what/how/why and reproducible configuration.
