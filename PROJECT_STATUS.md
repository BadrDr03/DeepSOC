# Project Status

_Last updated: 2026-12-12_

## Current phase

**Phase 0 — Planning.** Architecture and roadmap defined. No hardware set up yet.

## Next step

**Phase 1 — Network perimeter.**
1. Build the OPNsense PC from parts (at least 2 Ethernet ports: WAN + LAN, ideally Intel NICs).
2. Design the topology: ISP box in bridge/AP mode → OPNsense WAN → OPNsense LAN → switch/AP → devices.
3. Install OPNsense, enable Suricata in **IDS mode** (alert only) with ET Open rulesets and the Hyperscan pattern matcher.
4. Verify traffic in Firewall → Log Files → Live View, and trigger a first test alert.

## How we work

- **Guide, don't solve.** For each step: goal and concepts first, then Badr tries. Hints when stuck; full solution with explanation only if he still can't get it.
- **Every technical term is explained** the first time it appears, directly and technically.
- **Claude handles Git, GitHub and documentation.** Badr focuses on building and learning.
- **Screenshots:** Claude asks with "📸 Screenshot: <what to capture>". Public IPs, passwords, keys and other people's devices are blurred before sharing.
- **One conversation per phase** (or half-phase). Each new conversation starts by reading this file.
- **Language:** conversations in Darija; repository docs in English.

## Decisions

| Date | Decision | Reason |
|---|---|---|
| 2026-12-12 | Wazuh as the main SIEM; Elastic added later for comparison | Wazuh covers endpoint agents, vulnerability detection, FIM and compliance out of the box, and writing its decoders/rules teaches how a SIEM works internally |
| 2026-12-12 | Suricata in IDS mode first, IPS later | Strict rules in IPS mode from day one would block legitimate traffic before tuning |
| 2026-12-12 | Malware analysis (CAPE, REMnux) only on an isolated network | Prevent detonated samples from reaching real devices |
| 2026-12-12 | Learning project, 6-month timeline | Goal is deep understanding of each tool, not a CV deliverable or a product |
| 2026-12-12 | Real hardware, not a virtual lab: a self-assembled desktop PC becomes the OPNsense router on the real network | Learn by doing in real conditions, including building the PC from parts. The laptop (Zenbook Pro Duo, 16 GB, no Ethernet port) stays the daily machine |
| 2026-12-12 | Add a response layer: OpenClaw prepares actions, a human approves each one | Mentor's design. OpenClaw has many reported security issues, so it runs with least privilege, isolated, with a short whitelist of allowed actions, and never acts without approval |
| 2026-12-12 | Add Zeek next to Suricata | Full connection/DNS/HTTP/TLS metadata for threat hunting, not only signature alerts |

## Mentor's reference pipeline

```
OPNsense → Suricata + Q-Feeds → Wazuh Manager → Alert Normalization
→ Local AI (Ollama) → Incident Analysis → OpenClaw → Human Approval → Approved Response
```

Mentor's target home network also includes: ISP box/router in AP mode with DHCP off, Unbound DNS,
ntopng, bogon/private network blocking, malware & botnet blocklists (Q-Feeds, DNSBL), IPS,
family/IoT device isolation, WireGuard VPN, encrypted config backups, Slack notifications.

## Open questions

- Hardware: components, budget and whether one machine runs OPNsense only or more services. To be settled in the PC build conversation.
- Exact name of the "limited edition, 3 devices" threat-intel/blocking product mentioned by the mentor.
- Monitoring other people's traffic on the shared network requires their consent.

## Glossary (from the first mentor session)

| Term | Meaning |
|---|---|
| NAT / PAT | Translating private IPs (and ports) to a public IP |
| NGFW | Next-generation firewall: inspects applications and content, not only IP/port |
| IDS / IPS | Intrusion detection (alerts) / prevention (blocks) — Suricata in OPNsense |
| Hyperscan | Intel regex engine used by Suricata to match rules fast |
| ET Open | Emerging Threats free rulesets (emerging-exploit, emerging-netbios, ...) |
| Q-Feeds | Threat intelligence plugin for OPNsense (malicious IP/domain lists) |
| Defense in Depth | Several independent security layers |
| NSM | Network Security Monitoring |
| XDR | Extended Detection & Response: endpoint + network + cloud telemetry |
| DFIR | Digital Forensics & Incident Response |
| Velociraptor | Endpoint DFIR: live triage, artifact collection, hunting |
| Volatility | Memory (RAM) forensics |
| CAPE | Automated malware sandbox (dynamic analysis) |
| REMnux | Linux distro for malware analysis and reverse engineering |
| TTPs | Tactics, Techniques & Procedures (MITRE ATT&CK) |
| Sigma | Generic YAML detection-rule format, converted to any SIEM's query language |
| Tuning | Adjusting rules to cut false positives without losing true positives |
| Fork | Independent project created from a copy of another project's source (OpenSearch from Elasticsearch 7.10.2) |
