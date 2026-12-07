# Learning progress

## Session 00 — Project Initialization

**Status:** Completed on December 2, 2026.

### Complete

- Initialized the local Git repository and created `docs/` and `projects/`.
- Set up `main` and configured the GitHub remote `origin` to use HTTPS for fetch and push.
- Added the project overview, repository instructions, this progress record, Git ignore rules, and directory placeholders.
- Documented the approved [Learning Network & Sysadmin Roadmap v1.0](ROADMAP.md).
- Recorded the learner-verified [lab environment baseline](docs/LAB_ENVIRONMENT.md) and the preparation of the dedicated external SSD lab directory.
- Created and pushed the initial commit (`546584f`). Verified that local `main`, its upstream `origin/main`, and GitHub’s `main` pointed to that commit. The working tree was clean before this progress update.

### Lab constraints and deferred checks

The [verified baseline](docs/LAB_ENVIRONMENT.md) records the ARM64 host, 8 GiB of RAM, 17 GiB of available internal storage at inspection, and the external SSD workspace. At the Session 00 baseline, Docker daemon availability was unverified and lab workloads had yet to be tested. See Session 01 below for the simulator used.

## Session 01 — Network Fundamentals

**Status:** Completed, including Git handover.

- Completed conceptual learning, Packet Tracer Labs A–D, verification, and troubleshooting on the Apple Silicon macOS host. VMware Fusion was available, and all hands-on work took place in Packet Tracer.
- Passed the learner’s final assessment. Follow-up discussion reinforced unknown unicast flooding and routing lookup before ARP resolution. The lab write-up explains how independent ARP and switch MAC table aging affects forwarding.
- Documented the [Session 01 labs](projects/01-network-fundamentals/README.md). All four Packet Tracer projects are present. Labs A–D have indexed screenshot evidence, including the Lab D browser recovery.
- Docker daemon availability remains unverified. VM workloads and guest operating systems remain untested for this session.
- Squash-merged into `main` as `d3866c0d53c8b9cf1a452e806435b0a13365298a`. [Pull request #1](https://github.com/Chronzon/learning-network-sysadmin/pull/1)

## Session 02 — IPv4 & Subnetting

**Status:** Completed, including Git handover.

- Completed conceptual learning and 3/3 hands-on labs in Cisco Packet Tracer. IPv6 remained conceptual.
- Passed the final assessment and subsequent conceptual reinforcement. Initial reasoning mistakes were resolved.
- Published the [Session 02 write-up](projects/02-ipv4-subnetting/README.md), three Packet Tracer projects, and [indexed evidence](projects/02-ipv4-subnetting/evidence/INDEX.md).
- Squash-merged into `main` as `00a53e5060617a0e3b4927fab1782c1d2010bc09`. [Pull request #2](https://github.com/Chronzon/learning-network-sysadmin/pull/2)

## Session 03 — Ethernet, MAC Addresses, ARP & Switching

**Status:** Not started. This is the next session in the [approved roadmap](ROADMAP.md).
