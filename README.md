# Networking for Cybersecurity

<p align="center">
  <b>A structured, beginner-friendly networking knowledge base</b><br/>
  Building the foundations for cybersecurity, SOC analysis, and blue-team learning.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Computer%20Networking-0f172a?style=for-the-badge" alt="Computer networking"/>
  <img src="https://img.shields.io/badge/Focus-Defensive%20Security-0f766e?style=for-the-badge" alt="Defensive security"/>
  <img src="https://img.shields.io/badge/Level-Beginner%20friendly-2563eb?style=for-the-badge" alt="Beginner friendly"/>
  <img src="https://img.shields.io/badge/Status-Continuously%20improving-7c3aed?style=for-the-badge" alt="Continuously improving"/>
</p>

## Overview

This repository is my organized set of networking notes for cybersecurity learning. It covers core networking concepts, the OSI and TCP/IP models, common protocols, IP addressing, subnetting, ports and services, network security, Wireshark, and practical Linux networking commands.

The goal is to understand how networks communicate and how that knowledge supports defensive monitoring, troubleshooting, and security investigations.

## Learning map

| Section | Topics |
|---|---|
| [01 — Networking Fundamentals](01-networking-fundamentals/) | Network concepts, devices, types, and applications |
| [02 — OSI & TCP/IP Models](02-osi-and-tcp-ip-model/) | The seven OSI layers and TCP/IP architecture |
| [03 — Network Protocols](02-network-protocols/) | [TCP](02-network-protocols/TCP-Protocol.md), [UDP](02-network-protocols/UDP-Protocol.md), [TCP vs UDP](02-network-protocols/TCP-vs-UDP.md), [ARP](02-network-protocols/ARP.md), [DNS](02-network-protocols/DNS.md), [DHCP/DORA](02-network-protocols/DHCP-and-DORA.md) |
| [04 — IP Addressing](03-ip-addressing/) | IPv4, binary conversion, subnetting, and VLSM |
| [05 — Ports & Services](04-ports-and-services/) | Common ports, transport protocols, and services |
| [06 — Practical Labs](06-practical-labs/) | Safe Linux networking commands and exercises |
| [07 — Network Security](08-network-security/) | Firewalls, VPNs, IDS/IPS, NAT, and proxies |
| [08 — Wireshark](09-wireshark/) | Packet capture and introductory traffic analysis |

## Suggested study sequence

1. Learn network types, devices, and basic architectures.
2. Understand the OSI and TCP/IP models.
3. Practise MAC addressing, IPv4, binary conversion, and subnetting.
4. Study Ethernet, ARP, DNS, DHCP, TCP, and UDP.
5. Learn common ports and network security concepts.
6. Use Linux tools to inspect your own system and network.
7. Capture and interpret traffic from an authorized lab using Wireshark.
8. Relate network behaviour to defensive monitoring and SOC investigations.

## Repository structure

```text
.
├── 01-networking-fundamentals/
├── 02-osi-and-tcp-ip-model/
├── 02-network-protocols/
├── 03-ip-addressing/
├── 04-ports-and-services/
├── 06-practical-labs/
├── 08-network-security/
├── 09-wireshark/
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Learning principles

- Prefer clear explanations and reproducible examples.
- Verify technical details against reliable documentation.
- Treat port numbers as conventions, not definitive proof of an application.
- Interpret packet captures in context and protect any data they contain.
- Keep notes updated as understanding improves.

## Responsible practice

All practical work is intended for systems and networks that I own or have explicit permission to test. Do not scan, capture, access, or interfere with other systems without authorization. Packet captures and logs may contain private information; handle them carefully.

## Project status

This is a personal learning project and will grow as I study networking and defensive cybersecurity. Suggestions and corrections are welcome.

## License

Released under the MIT License. See [LICENSE](LICENSE).

---

<p align="center">
  <sub>Learn the protocols. Understand the traffic. Strengthen the defence.</sub>
</p>
