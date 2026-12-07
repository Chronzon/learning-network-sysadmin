# Session 02 — Evidence index

Original conversation uploads, renamed without altering image bytes. These are observed screenshots and original learning worksheets, not newly generated evidence.
Paths below are relative to this index. All four handwritten worksheets are historical learning artifacts, not authoritative answer keys.

## Recommended README embeds

- Lab A: all three screenshots, or combine A1/A2 into a results table and embed the Layer 3 drop.
- Lab B: final topology, configured interfaces, connected routes, PC-A inter-subnet/ARP output and retest. Link the rest rather than embedding all.
- Lab C: ARP rejection at PC-B, timeout at PC-A, and recovery; optionally include the event list.
- Conceptual worksheets: optional links only; document corrected results in text.

## Evidence limitations

- The screenshots verify representative endpoints, not every PC pair or every endpoint configuration. PC-A direct ping to its own gateway was not captured, but routed connectivity and ARP support gateway operation.
- Lab B initial timeouts may be related to ARP resolution, but the cause was not independently confirmed.
- Lab C reverse ping failed; only the forward direction was inspected in Simulation Mode. Simulator ARP rejection is not a universal ARP rule.
- The saved .pkt binary state was not independently inspected. The .245 reserved-address and missing-return-gateway cases were conceptual only.

## File inventory

### lab-a

- [01-same-subnet-ping-and-arp.webp](lab-a/01-same-subnet-ping-and-arp.webp) — A1: 4/4 ping replies, TTL 128, dynamic ARP entry for .60.

- [02-different-subnet-ping-failure.webp](lab-a/02-different-subnet-ping-failure.webp) — A2: 100% loss to .70; earlier .60 ARP entry remains.

- [03-no-gateway-layer3-drop.webp](lab-a/03-no-gateway-layer3-drop.webp) — A2 simulation: no gateway, ICMP dropped at PC-A before ARP or switch transmission.

### lab-b

- [01-initial-four-lan-topology.webp](lab-b/01-initial-four-lan-topology.webp) — Four separate switch/PC groups before router installation.

- [02-pc-g-ip-configuration.webp](lab-b/02-pc-g-ip-configuration.webp) — PC-G .230/28, gateway .225.

- [03-pc-h-ip-configuration.webp](lab-b/03-pc-h-ip-configuration.webp) — PC-H .231/28, gateway .225.

- [04-gigabit-module-description.webp](lab-b/04-gigabit-module-description.webp) — Packet Tracer module description: PT-ROUTER-NM-1CGE.

- [05-router-interfaces-before-configuration.webp](lab-b/05-router-interfaces-before-configuration.webp) — Four recognized Gi6/0–Gi9/0 interfaces, unassigned and administratively down.

- [06-router-interfaces-up.webp](lab-b/06-router-interfaces-up.webp) — Four configured gateway addresses, all up/up.

- [07-connected-routing-table.webp](lab-b/07-connected-routing-table.webp) — Four connected prefixes and no gateway of last resort.

- [08-pc-a-local-ping-and-router-interface-pings.webp](lab-b/08-pc-a-local-ping-and-router-interface-pings.webp) — PC-A to .20, .129, .193 and .225, all 4/4; .20 TTL 128; router TTL 255.

- [09-pc-a-initial-inter-subnet-pings.webp](lab-b/09-pc-a-initial-inter-subnet-pings.webp) — PC-A to .130, .200, .230; first timeouts; .130 retest 4/4, remote TTL 127.

- [10-pc-a-inter-subnet-pings-and-arp.webp](lab-b/10-pc-a-inter-subnet-pings-and-arp.webp) — PC-A ARP cache contains only .1 and .20; also shows inter-subnet ping results.

- [11-pc-a-inter-subnet-retests.webp](lab-b/11-pc-a-inter-subnet-retests.webp) — Retests to .200 and .230: 4/4 each, TTL 127; cropped console.

- [12-pc-c-router-interface-pings-part1.webp](lab-b/12-pc-c-router-interface-pings-part1.webp) — PC-C to .1, .129, .193; interrupted unsuccessful ping to unassigned .226.

- [13-pc-c-router-interface-pings-part2.webp](lab-b/13-pc-c-router-interface-pings-part2.webp) — PC-C to .225 succeeds; overlapping earlier console output and .226 timeout.

- [14-pc-e-router-interface-pings.webp](lab-b/14-pc-e-router-interface-pings.webp) — PC-E reaches all four router interface IPs.

- [15-pc-g-router-interface-pings.webp](lab-b/15-pc-g-router-interface-pings.webp) — PC-G reaches all four router interface IPs.

- [16-final-vlsm-topology.webp](lab-b/16-final-vlsm-topology.webp) — R1, four switches, eight PCs; green links. Actual final topology.

### lab-c

- [01-pc-b-to-pc-a-ping-failure.webp](lab-c/01-pc-b-to-pc-a-ping-failure.webp) — Reverse direction: 100% loss, empty ARP cache.

- [02-pc-a-to-pc-b-ping-failure.webp](lab-c/02-pc-a-to-pc-b-ping-failure.webp) — Forward direction: 100% loss, empty ARP cache.

- [03-pc-b-arp-frame-received-layer1.webp](lab-c/03-pc-b-arp-frame-received-layer1.webp) — PC-B receives broadcast ARP frame at FastEthernet0.

- [04-arp-request-fields-and-event-list.webp](lab-c/04-arp-request-fields-and-event-list.webp) — ARP request fields and simulation event list; no observed ARP reply or ICMP delivery to PC-B.

- [05-pc-b-arp-rejection-layer2.webp](lab-c/05-pc-b-arp-rejection-layer2.webp) — Critical evidence: PC-B drops ARP because sender IP is in a different network.

- [06-pc-a-arp-timeout-buffered-icmp-drop.webp](lab-c/06-pc-a-arp-timeout-buffered-icmp-drop.webp) — Critical evidence: ARP timeout causes PC-A to drop buffered ICMP packet.

- [07-recovery-ping-and-arp.webp](lab-c/07-recovery-ping-and-arp.webp) — After recovery, ping .60 succeeds 4/4, TTL 128, ARP entry .60 present.

### conceptual

- [01-mismatched-mask-worksheet.jpeg](conceptual/01-mismatched-mask-worksheet.jpeg) — Original learner worksheet; 255 total for /24 is incorrect (256); network bits labels refer to borrowed bits.

- [02-multi-octet-22-initial-attempt.jpeg](conceptual/02-multi-octet-22-initial-attempt.jpeg) — Original attempt with incorrect end boundary. Correct: 192.168.12.0/22 through 192.168.15.255; usable .12.1–.15.254.

- [03-multi-octet-20-reinforcement.jpeg](conceptual/03-multi-octet-20-reinforcement.jpeg) — Correct /20 boundary exercise: 172.16.32.0–172.16.47.255. Third-octet host bits are 4, total host bits are 12; 4096 total addresses. Earlier /22 error remains visible above.

- [04-vlsm-address-plan.webp](conceptual/04-vlsm-address-plan.webp) — Handwritten VLSM practice with 192.168.100.0/24; not the actual lab parent 192.168.10.0/24. Total addresses are not usable counts; remaining .240/28 omitted in original worksheet.
