# Session 01 — Network Fundamentals

Four Cisco Packet Tracer labs trace Ethernet forwarding, IPv4 routing, TCP connection establishment, and HTTP service recovery. The goal is to explain each forwarding decision and locate a failure using evidence from the appropriate layer.

## Lab environment and evidence

The learner used Cisco Packet Tracer on an Apple Silicon Mac in Realtime and Simulation modes. VMware Fusion was available. All hands-on work for this session took place in Packet Tracer. See the [host baseline](../../docs/LAB_ENVIRONMENT.md).

The figures below are selected screenshots. The evidence indexes describe the full sets and their limits. Learner-confirmed outcomes are identified in the text. The Packet Tracer projects preserve the lab setups. Reproduce simulation events interactively because the projects do not provide persistent packet captures.

## Core concepts

| Concept | How it matters in practice |
| --- | --- |
| LAN and WAN | A LAN connects devices within a local area. A WAN connects networks over larger distances, commonly through provider infrastructure. |
| Physical and logical topology | Physical topology describes ports, cables, and device placement. Logical topology describes forwarding and communication boundaries such as subnets and broadcast domains. |
| Star, mesh, and tree | A star connects endpoints to a central device. A mesh supplies multiple paths at the cost of more links and complexity. A tree connects branching groups in a hierarchy for scale, with higher-level links carrying aggregated traffic. |
| Bandwidth, throughput, and latency | Bandwidth is the link’s data-rate capacity. Throughput is the rate actually delivered. Latency is the time traffic takes to travel, including any queuing or processing delays. |
| Interfaces and cabling | An interface sends and receives on a link. Copper Ethernet commonly uses twisted-pair cable. Traditionally, straight-through connects unlike interface types such as PC to switch, while crossover connects like types. Auto-MDI-X can correct the pair orientation on supported ports. |
| Auto-negotiation and speed | Compatible Ethernet peers negotiate common speed and duplex settings. FastEthernet supports 100 Mb/s and GigabitEthernet supports 1 Gb/s. The operating rate depends on the peers and link. |
| Switches and routers | A Layer 2 switch forwards within a broadcast domain using destination MAC addresses. An IP router connects networks, selects an outgoing path by destination IP, and builds a new link-layer frame for that hop. |
| Traffic delivery | Unicast addresses one destination, broadcast reaches the local broadcast domain, and multicast addresses a group. ARP requests for an unknown neighbor MAC use Ethernet broadcast. |
| Addresses and ports | MAC addresses identify interfaces for local Ethernet delivery. IP addresses identify endpoints across networks. TCP ports identify transport endpoints, such as a browser’s temporary port and a server’s port 80. |

### OSI and TCP/IP models

OSI provides seven layers for reasoning about network functions. The four-layer TCP/IP model groups those functions more broadly, so the mapping is approximate.

```mermaid
flowchart LR
    subgraph OSI["OSI model"]
        O7["7 Application"]
        O6["6 Presentation"]
        O5["5 Session"]
        O4["4 Transport"]
        O3["3 Network"]
        O2["2 Data Link"]
        O1["1 Physical"]
    end
    subgraph TCPIP["TCP/IP model"]
        APP["Application · HTTP"]
        TRANS["Transport · TCP"]
        IP["Internet · IPv4"]
        LINK["Link · Ethernet and media"]
    end
    O7 --> APP
    O6 --> APP
    O5 --> APP
    O4 --> TRANS
    O3 --> IP
    O2 --> LINK
    O1 --> LINK
```

OSI layers describe networking responsibilities within devices. An end host looks up a route, uses ARP to resolve the next hop on Ethernet, encapsulates the packet in a frame, and transmits it through its interface. The labels Layer 2 switch and Layer 3 router describe their primary forwarding roles. Both can also run higher-layer protocols such as SSH for management.

At the sender, encapsulation adds addressing and protocol information at each layer. At the receiver, decapsulation interprets that information and passes the payload to the next layer.

```mermaid
flowchart LR
    A["Application data<br/>HTTP bytes"] --> B["TCP segment<br/>TCP header + HTTP"]
    B --> C["IPv4 packet<br/>IP header + TCP segment"]
    C --> D["Ethernet frame<br/>MAC header + IPv4 packet + FCS"]
    D -->|"Transmit as signals"| E["Receiver Ethernet<br/>Check frame and extract IP"]
    E --> F["Receiver IPv4<br/>Deliver payload to TCP"]
    F --> G["Receiver TCP<br/>Deliver bytes to application"]
```

## Lab A — Local network communication

One Cisco 2960-24TT Layer 2 switch connects three PCs and a server in a physical star. All hosts are in `192.168.10.0/24`. Each can reach the others directly, so this lab needs no configured default gateway or router.

```mermaid
flowchart LR
    A["PC-A · 192.168.10.2/24"] --- SW["SW1 · Cisco 2960-24TT"]
    B["PC-B · 192.168.10.3/24"] --- SW
    C["PC-C · 192.168.10.4/24"] --- SW
    S["SERVER-01 · 192.168.10.100/24"] --- SW
```

### ARP and switch learning

PC-A uses ARP to discover the MAC address for an on-link IPv4 neighbor. The switch learns or refreshes a dynamic MAC entry from each incoming frame’s **source** MAC and ingress port. It forwards a known unicast by looking up the **destination** MAC.

```mermaid
sequenceDiagram
    participant A as PC-A .2
    participant SW as SW1
    participant S as SERVER-01 .100
    A->>SW: ARP request for .100 to ff:ff:ff:ff:ff:ff
    Note over SW: Learn PC-A source MAC on ingress Fa0/1
    SW->>S: Broadcast flooded to Fa0/2–4 including server port
    S->>SW: Unicast ARP reply with server MAC
    Note over SW: Learn server source MAC and look up PC-A destination MAC
    SW->>A: Forward reply on Fa0/1
    Note over A: Cache server IP-to-MAC mapping
```

| Destination MAC | Switch action |
| --- | --- |
| Known unicast | Forward toward the learned port in that VLAN, or filter the frame if that port is the ingress port. |
| Unknown unicast | Immediately send copies of the original unicast frame out the other forwarding ports in that VLAN. The switch sends no discovery request and waits for no reply. |
| Broadcast | Send copies out the other forwarding ports in that VLAN because the frame is addressed to `ff:ff:ff:ff:ff:ff`. |

These examples use Lab A addresses to illustrate two cache states.

| Starting state | What happens when PC-A sends to SERVER-01 (`192.168.10.100`) |
| --- | --- |
| Valid PC-A ARP entry, empty SW1 MAC table | PC-A sends a data frame addressed to the server’s MAC. SW1 learns PC-A’s source MAC on ingress and floods copies of that original unicast frame because the server’s MAC is unknown to SW1. |
| Empty PC-A ARP cache, complete SW1 MAC table | PC-A sends a broadcast ARP request for `192.168.10.100`. SW1 floods the request even though it already has a port mapping for the server’s MAC. PC-A uses the server’s reply to populate its ARP cache. |

PC-A’s ARP cache and SW1’s MAC table were initially empty. The PC-A to PC-B ping produced four replies and zero loss. SW1’s dynamic entries grew from zero to two after that exchange, then to four as traffic involved the remaining hosts. PC-A ended with three ARP entries for PC-B, PC-C, and SERVER-01. The matched captures at SW1 show unchanged Ethernet source and destination addresses, IP addresses, and TTL 128. Ordinary Layer 2 forwarding does not consume an IP hop. The learner reported performing the remaining pairwise tests, and individual results are absent from the archive. [Lab A evidence index](evidence/lab-a/EVIDENCE_INDEX.md)

![Lab A ARP broadcast flooded from the ingress port to the other three ports](evidence/lab-a/08-arp-request-broadcast-at-sw1.webp)

## Lab B — Communication across networks

Two Cisco 2960 switches connect separate broadcast domains through a Cisco 2911 router. Labs C and D use this addressing plan.

| Device | IPv4 address | Default gateway |
| --- | --- | --- |
| PC-A | `192.168.10.2/24` | `192.168.10.1` |
| PC-B | `192.168.10.3/24` | `192.168.10.1` |
| PC-C | `192.168.20.2/24` | `192.168.20.1` |
| SERVER-01 | `192.168.20.100/24` | `192.168.20.1` |
| R1 Gi0/0 | `192.168.10.1/24` | — |
| R1 Gi0/1 | `192.168.20.1/24` | — |

```mermaid
flowchart LR
    subgraph A["Broadcast domain A · 192.168.10.0/24"]
        PA["PC-A · 192.168.10.2"] --- SW1["SW1 · 2960"]
        PB["PC-B · 192.168.10.3"] --- SW1
    end
    SW1 ---|"Gi0/0 · 192.168.10.1"| R["R1 · 2911"]
    R ---|"Gi0/1 · 192.168.20.1"| SW2
    subgraph B["Broadcast domain B · 192.168.20.0/24"]
        SW2["SW2 · 2960"] --- PC["PC-C · 192.168.20.2"]
        SW2 --- S["SERVER-01 · 192.168.20.100"]
    end
```

### Routing, ARP, and switch decisions

A reported inter-switch connection left remote pings failing. A physical link does not provide routing between IP subnets. Once both router interfaces were addressed and up/up, R1 installed connected routes for the two /24 networks and local /32 routes for its own interface IPs. No static routes were needed. Hosts still needed a route for remote destinations, supplied here by their default gateways.

| Table | Owner | Mapping |
| --- | --- | --- |
| Routing table | Sending host or router | Destination IP prefix → next hop and outgoing interface. For an on-link route, the destination itself is the next hop. |
| ARP cache | Host or router on an Ethernet link | Next-hop IPv4 address → MAC address on the selected interface. |
| MAC address table | Ethernet switch | VLAN and MAC address → switch port. |

ARP cache entries and dynamic switch MAC entries age independently. A host maintains its neighbor mappings, while a switch refreshes its dynamic port mappings from incoming source MACs. Either mapping can expire while the other remains valid.

```mermaid
flowchart TD
    IP["Host or router · L3 routing table<br/>Look up destination IPv4 address"] --> HOP["Choose egress and next-hop IP<br/>On-link destination or gateway"]
    HOP --> ARP["L2 neighbor resolution<br/>Look up next-hop IP in ARP cache"]
    ARP -->|"Cache miss"| REQ["Send ARP broadcast on selected link<br/>Use MAC from reply"]
    ARP -->|"Cache hit"| FRAME["Build and transmit Ethernet frame for next-hop MAC"]
    REQ --> FRAME
    FRAME --> LEARN["Switch MAC table<br/>Learn source MAC on ingress port"]
    LEARN --> LOOK["Look up unicast destination MAC"]
    LOOK -->|"Known"| PORT["Forward toward learned port"]
    LOOK -->|"Unknown"| FLOOD["Flood to other ports in broadcast domain"]
```

For PC-A to SERVER-01, PC-A resolves `192.168.10.1`, the selected gateway. R1 makes its own routing decision and resolves `192.168.20.100` on the server LAN. R1 does not forward ordinary ARP broadcasts between these LANs.

```mermaid
sequenceDiagram
    participant A as PC-A 192.168.10.2
    participant G as R1 Gi0/0 192.168.10.1
    participant R as R1 Gi0/1 192.168.20.1
    participant S as SERVER-01 192.168.20.100
    A->>G: LAN A ARP broadcast for 192.168.10.1 via SW1
    G->>A: Unicast reply with Gi0/0 MAC
    A->>G: IPv4 request for server in frame addressed to Gi0/0
    G->>R: Internal IP forwarding decision selects Gi0/1
    R->>S: Independent LAN B ARP broadcast for 192.168.20.100 via SW2
    S->>R: Unicast reply with server MAC
    R->>S: Same IPv4 endpoints in a new Ethernet frame
```

### Headers and return path

```mermaid
flowchart LR
    A["PC-A → SW1 → R1<br/>Ethernet: PC-A MAC → Gi0/0 MAC<br/>IPv4: 192.168.10.2 → 192.168.20.100<br/>TTL 128"]
    R["R1<br/>Remove ingress Ethernet header<br/>Route IPv4 and decrement TTL<br/>Build egress Ethernet header"]
    B["R1 → SW2 → SERVER-01<br/>Ethernet: Gi0/1 MAC → server MAC<br/>IPv4: 192.168.10.2 → 192.168.20.100<br/>TTL 127"]
    A --> R --> B
```

Each switch leaves the shown headers unchanged. The router rebuilds Ethernet addressing and decreases TTL by one. Ordinary routing without NAT preserves source and destination IPs and transport ports when present. TTL limits forwarding lifetime. A TTL displayed by ping belongs to the received **Echo Reply**.

```mermaid
flowchart LR
    A["PC-A · 192.168.10.2"] -->|"Echo Request via 192.168.10.1"| R["R1"]
    R -->|"Request delivered"| S["SERVER-01 · 192.168.20.100"]
    S -->|"Gateway absent"| F["Reply cannot leave server LAN"]
    S -->|"Gateway 192.168.20.1 restored"| RR["R1 routes Echo Reply"]
    RR --> A
```

The server received the request but dropped its reply because it lacked a default gateway. After the router was rebuilt and the gateway corrected, the captured remote pings show 3/4 replies followed by 4/4 with reply TTL 127. The initial loss is unexplained by the evidence.

The header diagram represents expected forwarding and the observed TTL pattern. The Lab B router and switch captures used for comparison include different ICMP identifiers and sequence numbers, so they do not form a single packet trace. Captures 12 and 13 form a matched SW2 pair. After an unexpected laptop shutdown, R1 was recreated with the same IPs and different interface MACs.

| R1 instance | Gi0/0 MAC | Gi0/1 MAC |
| --- | --- | --- |
| Original | `0010.119A.1101` | `0010.119A.1102` |
| Rebuilt | `0030.A372.6501` | `0030.A372.6502` |

The archive includes route, header, ARP, and recovery evidence. It lacks an individual result for every final acceptance test. [Lab B evidence index](evidence/lab-b/EVIDENCE_INDEX.md)

![Lab B server receives the request and drops the reply because its default gateway is missing](evidence/lab-b/14-server-missing-return-route.webp)

## Lab C — TCP, HTTP, and packet inspection

PC-A opened an HTTP connection to SERVER-01 on TCP port 80. The simulator selected ephemeral client port 1025 for this connection. An explicit R1 next-hop ARP miss caused the simulator to drop the initial packet and resolve the neighbor. PC-A then retransmitted SYN. That behavior was captured for this attempt. Implementations may instead queue packets pending neighbor resolution.

```mermaid
sequenceDiagram
    participant C as PC-A 192.168.10.2:1025
    participant S as SERVER-01 192.168.20.100:80
    C->>S: SYN
    Note over S: SYN_RECEIVED
    S->>C: SYN-ACK
    Note over C: ESTABLISHED
    C->>S: ACK
    Note over S: ESTABLISHED
    C->>S: HTTP request in TCP data · 1025 → 80
    S->>C: HTTP response in TCP data · 80 → 1025
```

The three-way handshake establishes transport state before the application request. The capture shows the final ACK followed by the HTTP event. Packet Tracer displays TCP and HTTP events separately to expose layer processing. HTTP bytes still travel within TCP. The learner confirmed browser rendering. The supplied Lab C screenshots document the exchange and do not show the rendered page or establish a specific HTTP status code. [Lab C evidence index](evidence/lab-c/EVIDENCE_INDEX.md)

![Lab C event list showing the final TCP ACK followed by an HTTP request](evidence/lab-c/06-tcp-http-event-sequence.webp)

## Lab D — Internal website unavailable

| Troubleshooting step | Session result |
| --- | --- |
| Symptom | The internal website failed to load. The browser displayed “Server Reset Connection.” |
| Connectivity verification | PC-A received four ICMP replies from `192.168.20.100` with zero packet loss and reply TTL 127. |
| Root cause | The learner identified that the simulated HTTP service on SERVER-01 was disabled. |
| Corrective action | Re-enabled the HTTP service. |
| Post-fix verification | The same URL rendered the default Cisco Packet Tracer web page in the recovery screenshot. |

ICMP tests whether an endpoint responds to Echo Requests over the IP path. HTTP also requires a reachable TCP listener and a functioning application. A successful ping leaves both of those checks open. The screenshots show the browser error and recovery. The HTTP service toggle comes from the learner’s account, and a TCP RST flag was not captured. [Lab D evidence index](evidence/lab-d/EVIDENCE_INDEX.md)

![Lab D browser rendering the site after the HTTP service was restored](evidence/lab-d/03-http-service-restored.webp)

### Linux inspection reference

These are real-world Linux examples for a comparable HTTP failure. The learner used Packet Tracer’s simulated tools for the lab.

| Command | What it checks |
| --- | --- |
| `ss -tuln` | List TCP and UDP listening sockets using numeric addresses and ports. |
| `sudo ss -ltnp 'sport = :80'` | Check for a TCP listener on port 80 and identify its process. |
| `systemctl status nginx` | Inspect service state on a systemd host running Nginx. |
| `curl -v http://localhost:80` | Inspect a local HTTP connection and response. A client-side check is still needed to verify the remote path. |

## Key takeaways

- Read forwarding decisions in order. Route lookup selects the next hop, ARP maps it to a MAC, and the switch uses the frame’s destination MAC.
- Check both directions of a routed exchange. Delivery of a request alone leaves the reply’s path unverified.
- Verify the service at its own layer. An ICMP response confirms basic IP connectivity while a browser or HTTP client tests the application path.

## Reproduce the labs

| Project | Representative verification |
| --- | --- |
| [Lab A project](packet-tracer/lab-a-local-network.pkt) | Open the project and verify the addressing against the topology. Ping PC-B from PC-A and inspect `arp -a` and SW1’s `show mac address-table`. In Simulation mode, filter for ARP and ICMP and inspect ingress and egress fields. Dynamic state may already exist. Use a fresh copy with empty caches to observe initial resolution. |
| [Lab B project](packet-tracer/lab-b-inter-network-communication.pkt) | Confirm both router interfaces are up with `show ip interface brief`, verify connected and local routes with `show ip route`, and inspect `show ip arp`. In a disposable copy, remove the server gateway, step through a remote ping, then restore it and retry. |
| [Lab C project](packet-tracer/lab-c-tcp-http.pkt) | Confirm HTTP is enabled under the server’s Services tab. Filter Simulation events for ARP, TCP, and HTTP. Browse to `http://192.168.20.100` and inspect connection setup and the request/response ports. A subsequent connection may use another client port or start with a populated ARP cache. |
| [Lab D project](packet-tracer/lab-d-network-troubleshooting.pkt) | In a disposable copy, disable the server’s HTTP service, verify ICMP reachability, then attempt browser access. Re-enable HTTP and reload from the client. |

For continuity and assessment status, see the [progress record](../../PROGRESS.md).
