# Session 01 — Lab A: Evidence index

Original screenshots supplied during the lab, renamed in chronological order. Images are preserved byte-for-byte. Extract the `lab-a/` folder into the session evidence directory. This is an evidence index, not the final session README.

| File | What it supports |
| --- | --- |
| [01-initial-device-placement.webp](./01-initial-device-placement.webp) | Initial placement of one 2960-24TT switch, three PCs, and one server; before cabling. |
| [02-gateway-dns-config-screen.webp](./02-gateway-dns-config-screen.webp) | Config tab gateway/DNS screen; UI navigation context, not proof of all IPv4 settings. |
| [03-pc-a-ipconfig-and-empty-arp.webp](./03-pc-a-ipconfig-and-empty-arp.webp) | PC-A IPv4 192.168.10.2/24, MAC 0040.0b41.406e, no configured gateway, empty ARP cache. |
| [04-sw1-link-status-and-cli-mode.webp](./04-sw1-link-status-and-cli-mode.webp) | Fa0/1–4 link and line protocol up logs; CLI mode troubleshooting. |
| [05-sw1-empty-mac-table.webp](./05-sw1-empty-mac-table.webp) | Baseline empty MAC address table. |
| [06-pc-a-to-pc-b-ping-and-arp.webp](./06-pc-a-to-pc-b-ping-and-arp.webp) | PC-A to 192.168.10.3: four replies, 0% loss; one dynamic ARP entry. |
| [07-sw1-mac-table-after-first-ping.webp](./07-sw1-mac-table-after-first-ping.webp) | Two dynamic MAC entries in VLAN 1 on Fa0/1 and Fa0/2; also shows accidental ls DNS lookup. |
| [08-arp-request-broadcast-at-sw1.webp](./08-arp-request-broadcast-at-sw1.webp) | ARP broadcast from PC-A for 192.168.10.100; ingress Fa0/1, egress Fa0/2–4. |
| [09-pc-a-buffered-packet-after-arp.webp](./09-pc-a-buffered-packet-after-arp.webp) | PC-A retrieves buffered packet after ARP resolution and encapsulates it with server MAC. |
| [10-final-topology-and-stp-bpdu.webp](./10-final-topology-and-stp-bpdu.webp) | Connected star topology with green links and SW1 STP multicast BPDU; not a clean topology-only screenshot. |
| [11-icmp-inbound-at-sw1.webp](./11-icmp-inbound-at-sw1.webp) | ICMP Echo Request at SW1, PC-A to server; TTL 128, sequence 1. |
| [12-icmp-outbound-at-sw1.png](./12-icmp-outbound-at-sw1.png) | Matching outbound ICMP Echo Request; inspected MAC/IP addresses, TTL and ICMP fields unchanged. |
| [13-sw1-final-mac-table.webp](./13-sw1-final-mac-table.webp) | Four dynamic MAC entries on Fa0/1–4, VLAN 1. |
| [14-pc-a-final-arp-table.webp](./14-pc-a-final-arp-table.webp) | Three dynamic ARP entries for PC-B, PC-C and SERVER-01. |

## Documentation notes

- Suggested README figures: 03, 05, 06, 07, 08, 10, 11, 12, 13 and 14. Use other screenshots only when relevant to the explanation.
- Only the PC-A → PC-B ping summary explicitly shows 4/4 replies and 0% loss. The remaining pairwise ping tests were reported as executed by the learner; individual results were not supplied as screenshots. Do not claim independently verified success for those five tests.
- Screenshot 10 shows the connected topology alongside an STP event. No separate clean final topology screenshot was supplied.
- Screenshots 11 and 12 verify inspected header fields, not the specific ICMP egress port in the OSI Model tab.
- The Packet Tracer .pkt file is not included: the learner saved it locally. No repository files have been modified.
