# Lab environment baseline

## Learner-verified environment

The learner inspected the host and storage on December 2, 2026.

| Host detail | Verified value |
| --- | --- |
| Model | MacBook Air M1 (MacBookAir10,1) |
| Operating system | macOS 26.5 (build 25F71) |
| CPU | ARM64, 8 cores |
| Physical RAM | 8 GiB |

| Storage | Nominal capacity | Filesystem | Partition scheme | Filesystem capacity | Used | Available | Reported utilization |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Internal | — | — | — | 228 GiB | 171 GiB | 17 GiB | 91% |
| External SSD | 1 TB | APFS | GPT | 931 GiB | 230 GiB | 701 GiB | 25% |

Storage figures are the values reported at inspection.

The learner prepared this directory structure on the external SSD, outside the Git repository. The volume name below is a placeholder.

```text
/Volumes/<external-ssd>/learning-network-sysadmin-lab/
├── iso/
├── vms/
├── appliances/
└── backups/
```

| CLI | Verified version |
| --- | --- |
| Git | 2.39.5 (Apple Git-154) |
| Homebrew | 7.0.16 |
| Docker CLI | 29.8.2 |
| Codex CLI | 0.173.0 |

## Capabilities at the Session 00 baseline

- Docker daemon availability is unverified.
- Hypervisors, network simulators, and guest operating systems are pending assessment and selection.
- VM workloads and network labs are untested.

## Session 01 tool use

The learner used Cisco Packet Tracer on the macOS host for the [Network Fundamentals labs](../projects/01-network-fundamentals/README.md). VMware Fusion was available. VM workloads and guest operating systems remain untested in this session.

## Proposed lab strategy

- Keep source-controlled documentation, scripts, and configuration in the repository. Store ISO images, VM files, virtual disks, appliance images, and lab backups on the external SSD to preserve internal storage space.
- Prefer lightweight Linux server environments and native ARM64 guests where possible. Evaluate emulation or remote labs for x86-64-only enterprise appliances.
- Size each lab for the host’s 8 GiB of RAM and limited internal storage. The external SSD provides disk capacity, and the host’s RAM still limits concurrent workloads.
- Select tools and allocate resources according to each session’s requirements.
