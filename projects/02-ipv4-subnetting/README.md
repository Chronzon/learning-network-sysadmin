# Session 02 — IPv4 & Subnetting

This session uses three Cisco Packet Tracer labs to turn an address plan into forwarding decisions. Lab A isolates the effect of a subnet boundary, Lab B routes between four right-sized networks, and Lab C uses Simulation Mode to locate a failure that ping alone could not explain.

The [evidence index](evidence/INDEX.md) catalogs 26 simulator screenshots and four historical worksheets. Use the corrected calculations below as the reference. The screenshots cover representative tests, and the saved Packet Tracer configurations were not independently inspected.

## From an IPv4 address to a forwarding decision

An IPv4 address contains 32 bits displayed as four octets. Each octet has bit weights `128 64 32 16 8 4 2 1`, so decimal 50 becomes `00110010`. A CIDR prefix such as `/26` fixes the first 26 bits as network bits and leaves six host bits. Its subnet mask, `255.255.255.192`, has ones in the network positions and zeros in the host positions.

Bitwise AND keeps a bit only when both inputs are one. Applying the mask to `192.168.10.70/26` preserves the first three octets and gives `01000110 AND 11000000 = 01000000` in the last octet. The network is `192.168.10.64/26`. Setting all host bits to one gives the broadcast address `192.168.10.127`. The ordinary usable range is `.65–.126`.

### Find subnet boundaries mentally

In the first mask octet below 255, subtract its value from 256 to find the increment. Round that address octet down to a multiple of the increment and zero every octet to its right to find the network. The broadcast is one address before the next block. For octet-aligned prefixes, the first host octet has mask zero and spans 0–255.

| Worked address or prefix | Increment | Network through broadcast | Ordinary usable range |
| --- | --- | --- | --- |
| `192.168.10.50/26` | 64 in octet 4 | `192.168.10.0–192.168.10.63` | `192.168.10.1–192.168.10.62` |
| `192.168.12.0/22` | 4 in octet 3 | `192.168.12.0–192.168.15.255` | `192.168.12.1–192.168.15.254` |
| `172.16.32.0/20` | 16 in octet 3 | `172.16.32.0–172.16.47.255` | `172.16.32.1–172.16.47.254` |

A `/22` spans four complete fourth-octet ranges. A `/20` has four host bits in the third octet and eight in the fourth, for 4,096 total addresses. In general, `2^(32 − prefix length)` gives the total. Ordinary LAN subnets reserve the first and last addresses for network and broadcast. A `/24` therefore has 256 total and 254 ordinary usable addresses.

### Address scope and routed VPNs

Public IPv4 unicast space can be globally routed when allocated and advertised. Private space (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) can be reused in separate networks. Special-purpose ranges include loopback (`127.0.0.0/8`), IPv4 link-local (`169.254.0.0/16`), multicast (`224.0.0.0/4`), and documentation space such as `192.0.2.0/24`. Check a prefix’s purpose before assigning it or advertising a route.

A routed site-to-site VPN joins routing domains. If both sites use the same prefix, a host may treat the remote address as local and ARP, or a router may select the local connected route. Encryption leaves this addressing ambiguity in place. Renumbering to unique prefixes resolves it. Where renumbering is impractical, coordinated VPN address translation can present non-overlapping prefixes and requires planning for both directions.

### Plan for capacity

Fixed-length subnet masking (FLSM) assigns equal-sized subnets. Variable-length subnet masking (VLSM) sizes each subnet to its endpoint, gateway, and growth requirements. Start with the largest blocks and place each on a valid boundary. An aligned `/27` starts on a multiple of 32 in the last octet. Preserve contiguous, aligned space for growth. Fragmented free space can have enough total addresses but still lack a single block of the required size.

### IPv6 preview

IPv6 uses 128 bits written in eight groups of hexadecimal digits. Drop leading zeros within each group and use `::` once to compress a run of zero groups. For example, `2001:0db8:0001:0000:0000:0000:0000:000a` becomes `2001:db8:1::a`. Prefix lengths still count network bits. A `/48` can supply 65,536 `/64` subnets by varying the fourth group, such as `2001:db8:1:10::/64`. IPv6 uses Neighbor Discovery for local address resolution and has no broadcast addresses. This session covered IPv6 conceptually.

## Lab A — Subnet boundaries

[Packet Tracer project](packet-tracer/lab-a-subnet-boundaries.pkt)

Two PCs share a Cisco 2960-24TT switch. There is no router or default gateway.

```mermaid
flowchart LR
    A["PC-A · 192.168.10.50/26<br/>Subnet .0–.63"] --- SW["SW1 · Cisco 2960-24TT"]
    SW --- B["PC-B · same physical port<br/>A1: .60/26 in .0–.63<br/>A2: .70/26 in .64–.127"]
```

| Scenario | PC-A’s routing decision | Observed result |
| --- | --- | --- |
| A1 · PC-B `192.168.10.60/26` | On-link via `192.168.10.0/26`. Resolve `.60` with ARP. | 4/4 replies, 0% loss, reply TTL 128. PC-A learned PC-B’s MAC. |
| A2 · PC-B `192.168.10.70/26` | Off-link. No matching route or default gateway. | 100% loss. PC-A retained the old `.60` ARP entry and learned no entry for `.70`. Simulation Mode showed the drop at PC-A before ARP or transmission. |

The switch still provides Layer 2 connectivity. Each host applies its own Layer 3 route lookup before deciding which next-hop IPv4 address to resolve. PC-A had no next hop in A2, so an existing ARP entry could not help.

![Lab A2 simulation shows PC-A dropping the packet without a route or gateway](evidence/lab-a/03-no-gateway-layer3-drop.webp)

## Lab B — VLSM implementation

[Packet Tracer project](packet-tracer/lab-b-vlsm-implementation.pkt)

R1 is a Router-PT-Empty fitted with four PT-ROUTER-NM-1CGE modules. Four Cisco 2960-24TT switches and eight PC-PT endpoints form four physical broadcast domains, connected with copper straight-through cables. Each LAN has its own routed interface. Guest Wi-Fi and Servers are logical roles represented by wired PCs. The lab uses no configured VLAN segmentation, trunking, static routing, or dynamic routing.

```mermaid
flowchart TD
    R["R1 · four routed GigabitEthernet interfaces"]
    R ---|"Gi6/0 · .1"| E["SW1 · Employees<br/>.0/25 · PC-A .10 and PC-B .20"]
    R ---|"Gi7/0 · .129"| G["SW2 · Guest Wi-Fi<br/>.128/26 · PC-C .130 and PC-D .140"]
    R ---|"Gi8/0 · .193"| S["Switch3 · Servers<br/>.192/27 · PC-E .200 and PC-F .210"]
    R ---|"Gi9/0 · .225"| M["SW4 · Management<br/>.224/28 · PC-G .230 and PC-H .231"]
    P["192.168.10.0/24 address plan"] -.-> R
    P -.-> U["Reserved .240/28<br/>Unallocated · no interface"]
```

All abbreviated addresses below and in the diagram use `192.168.10.x`.

| Network | Prefix / network address | Mask | Broadcast | Usable range | Gateway / interface | Endpoints |
| --- | --- | --- | --- | --- | --- | --- |
| Employees | `192.168.10.0/25` | `255.255.255.128` | .127 | .1–.126 | .1 / Gi6/0 | PC-A .10, PC-B .20 |
| Guest Wi-Fi | `192.168.10.128/26` | `255.255.255.192` | .191 | .129–.190 | .129 / Gi7/0 | PC-C .130, PC-D .140 |
| Servers | `192.168.10.192/27` | `255.255.255.224` | .223 | .193–.222 | .193 / Gi8/0 | PC-E .200, PC-F .210 |
| Management | `192.168.10.224/28` | `255.255.255.240` | .239 | .225–.238 | .225 / Gi9/0 | PC-G .230, PC-H .231 |
| Reserved | `192.168.10.240/28` | `255.255.255.240` | .255 | .241–.254 if deployed | — | Unallocated |

### Sizing and expansion

The handwritten exercise used `192.168.100.0/24`. The implemented lab uses `192.168.10.0/24`. The same sizing logic applies to either parent.

| Role | Endpoints + gateway | Prefix | Total addresses | Usable | Spare usable |
| --- | ---: | --- | ---: | ---: | ---: |
| Employees | 100 + 1 | /25 | 128 | 126 | 25 |
| Guest Wi-Fi | 50 + 1 | /26 | 64 | 62 | 11 |
| Servers | 20 + 1 | /27 | 32 | 30 | 9 |
| Management | 10 + 1 | /28 | 16 | 14 | 3 |
| Total allocated | 184 | — | 240 | 232 | 48 |

That leaves 16 unallocated addresses in the reserved block. The 48 spare usable addresses are measured against the design requirements and are spread across the four allocated subnets. A CCTV network needing 21 usable addresses requires a `/27` with 30 usable addresses. The reserved `/28` has only 14, and the aligned `.224/27` would overlap Management. An additional aligned, non-overlapping block, such as `192.168.11.0/27` if available across the organization and its VPN peers, would support that expansion.

### Routing and verification

All four routed interfaces were up/up. The captured routing table shows four `C` entries for the implemented prefixes and no gateway of last resort. Connected routes are installed for active, addressed interfaces and suffice here because R1 is directly attached to every implemented network. The parent `192.168.10.0/24` heading groups the displayed subnets and masks. It is not a forwarding entry.

![R1 routing table showing four connected prefixes with four masks and no default route](evidence/lab-b/07-connected-routing-table.webp)

| Check | Observed result |
| --- | --- |
| PC-A → PC-B (.20) | 4/4, reply TTL 128. |
| PC-A → PC-C (.130), PC-E (.200), PC-G (.230) | Initial attempts each had one timeout. Retests were 4/4 with 0% loss and reply TTL 127. ARP overhead is consistent with the pattern, and the cause was not independently verified. |
| PC-A → router interfaces | .129, .193, and .225 responded with TTL 255 in the captured output. PC-A → .1 was not captured directly. PC-A’s routed traffic and its ARP entry for .1 support gateway operation. |
| PC-C, PC-E, and PC-G → router interfaces | Each reached its own gateway and the other router interfaces. PC-C’s attempt to reach unassigned .226 timed out. The Management gateway is .225. |
| PC-A ARP cache | Contained .20 and .1 only. PC-A resolves the local neighbor directly and uses the gateway MAC for remote destinations. |

Ping reports the TTL of the received Echo Reply. For this lab, endpoint replies showed TTL 128 locally and 127 across R1. The router’s own replies started with a different TTL.

**Conceptual case.** A packet from PC-A to reserved `192.168.10.245` would go to gateway `.1` because the address is outside Employees’ `/25`. R1 would find no connected prefix covering `.245` and no default route, so it would drop the packet before attempting ARP on an outgoing link. Reserving address space in a plan installs no route. This case was not tested.

## Lab C — Subnet misconfiguration

[Packet Tracer project](packet-tracer/lab-c-subnet-troubleshooting.pkt)

PC-A was `192.168.10.50/24` and PC-B was `192.168.10.70/26` on the same switch with no gateways. PC-A treated PC-B as on-link. PC-B placed PC-A outside its connected `192.168.10.64/26`.

The initial prediction was that ARP would succeed, the Echo Request would reach PC-B, and the Echo Reply would fail for lack of a return route. Both pings instead showed 100% loss and empty ARP caches. In the inspected direction, the simulator discarded the forward traffic during ARP resolution.

```mermaid
sequenceDiagram
    participant A as PC-A .50/24
    participant SW as SW1
    participant B as PC-B .70/26
    Note over A: Prepare Echo Request and buffer it pending ARP
    A->>SW: Broadcast ARP request for 192.168.10.70
    SW->>B: Flood ARP broadcast to PC-B
    Note over B: Receive Ethernet frame and reject off-subnet sender IP
    Note over B: No ARP reply generated
    Note over A: ARP times out and buffered ICMP is dropped
```

Packet Tracer reported at PC-B: “The ARP request's sender IP address is in a different network than the receiving port.” It then reported: “The ARP process drops the frame.” At PC-A: “The ARP request times out. The ARP process drops this buffered packet.” The Echo Request never reached PC-B.

![PC-B rejects the received ARP request because its sender is outside the subnet](evidence/lab-c/05-pc-b-arp-rejection-layer2.webp)

![PC-A times out waiting for ARP and discards the buffered Echo Request](evidence/lab-c/06-pc-a-arp-timeout-buffered-icmp-drop.webp)

An ARP reply can ordinarily be sent directly on the local link without an IP gateway. Whether an off-subnet sender is accepted depends on the implementation and ARP policy. The reverse ping failure fits PC-B’s lack of a route to PC-A, but its exact drop point was not inspected in Simulation Mode.

**Recovery.** The learner restored PC-A to `192.168.10.50/26` and PC-B to `192.168.10.60/26`, leaving both gateways unset. The recovery capture shows an ARP entry for `.60` and 4/4 replies, 0% loss, reply TTL 128. Changing only PC-A’s mask to `/26` while leaving PC-B at `.70/26` would put both hosts in different `/26` networks with no router. [Recovery capture](evidence/lab-c/07-recovery-ping-and-arp.webp)

## Troubleshooting and assessment

| Case | Where forwarding stops | Evidence |
| --- | --- | --- |
| Lab A2 | PC-A has no route to the off-link destination, so it sends no ARP request for the packet. | Observed in Simulation Mode |
| Lab B reserved `.245` | PC-A selects its gateway, but R1 lacks a matching route or default route. | Conceptual only |
| Lab C mismatched masks | PC-A selects an on-link destination. Packet Tracer’s PC-B rejects the ARP request, and PC-A drops the buffered packet after timeout. | Observed forward direction in Simulation Mode |
| Final assessment, missing destination gateway | The request reaches the destination, which then lacks a route for the reply to the remote source. | Conceptual only |

- Each device makes its own forwarding decision, and each direction needs a valid path. Route lookup selects the next hop before ARP resolves its MAC.
- MAC addresses apply to the local Ethernet hop and are rebuilt at routed hops. IP endpoints remain end-to-end in ordinary forwarding without address translation.
- Equal masks can place hosts in different networks. Unequal masks may still allow communication if both hosts consider each other on-link and local delivery succeeds.
- An address allocation does not create a route. A successful ping verifies that exchange and can coexist with a configuration that departs from the intended design.
- Restore the intended addressing and use event details to locate the first observed failure before inferring its cause.

The learner passed the final assessment and subsequent conceptual reinforcement. The follow-up resolved the initial reasoning mistakes about boundaries, forward and return decisions, and the observed ARP failure.

## Reproduce the checks

Work on disposable copies of the Packet Tracer files. Compare interface addresses and masks to the tables above before changing a scenario. For Lab A, switch PC-B between `.60/26` and `.70/26` and compare ping and ARP. For Lab B, inspect `show ip interface brief` and `show ip route`, then compare a local and routed ping with PC-A’s ARP cache. For Lab C, filter Simulation Mode for ARP and ICMP, trace PC-A’s failed attempt, then restore both intended addresses and retest. Simulator caches may affect what appears on the first attempt.

[Evidence inventory](evidence/INDEX.md) · [Session progress](../../PROGRESS.md)
