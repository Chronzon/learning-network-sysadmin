# Learning Network and System Administration

This repository documents hands-on training for a Technical / Post-Sales Implementation Engineer. It builds on practical experience with Linux, Docker, Kubernetes, Azure, CI/CD, VPS administration, and web application deployment.

## Learning objectives

- Plan, configure, and verify enterprise networking, Linux systems, and server infrastructure.
- Understand how storage, virtualization, and hyperconverged infrastructure (HCI) fit together in enterprise deployments.
- Apply infrastructure security practices and troubleshoot failures systematically across layers.
- Document implementation decisions, verification evidence, and handovers.

## Roadmap

After Session 00, the [approved roadmap](ROADMAP.md) covers six technical phases in order.

1. Networking Fundamentals
2. Enterprise Networking
3. Server & Linux Administration
4. Storage, Virtualization & HCI
5. Security & Reliability
6. Final Enterprise Infrastructure Project

## Lab environment

The lab uses an Apple Silicon Mac as the host and an external SSD for virtual machines, ISO images, and virtual disks. Learning starts with Linux and introduces Windows infrastructure later. Hypervisors, operating systems, and networking tools are selected according to each session’s requirements. See the [lab environment baseline](docs/LAB_ENVIRONMENT.md) for verified specifications, storage layout, and compatibility considerations.

## Learning workflow

Each technical session follows these steps at a pace guided by the learner’s understanding.

1. Refresh relevant knowledge.
2. Build conceptual understanding and mental models.
3. Discuss concepts and resolve questions.
4. Plan the implementation.
5. Have the learner implement the plan hands-on.
6. Verify behavior, troubleshoot problems, and test failure scenarios.
7. Assess understanding.
8. Document the results and prepare the session handover.

ChatGPT leads tutoring and discussion. The learner owns planning, configuration, implementation, and troubleshooting. Codex maintains the repository, documents work, reviews configuration, and assists with implementation when explicitly requested.

After setup, each technical session uses a descriptive feature branch for learning and implementation, followed by verification, documentation, a pull request, and merge. Use meaningful commit messages.

## Featured labs

- [Session 01 — Network Fundamentals](projects/01-network-fundamentals/README.md) traces local Ethernet delivery, routed traffic, TCP and HTTP, and service troubleshooting in Cisco Packet Tracer.
- [Session 02 — IPv4 & Subnetting](projects/02-ipv4-subnetting/README.md) covers subnet boundaries, VLSM implementation, and troubleshooting a mask mismatch.

## Repository structure

| Path | Purpose |
| --- | --- |
| [ROADMAP.md](ROADMAP.md) | Approved phases, objectives, and session topics |
| [PROGRESS.md](PROGRESS.md) | Current session status and continuity between sessions |
| [AGENTS.md](AGENTS.md) | Instructions for repository and learning assistance |
| [docs/](docs/) | Learning notes, verification evidence, and handovers |
| [projects/](projects/) | Hands-on project files and shareable lab configurations |
