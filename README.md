# DeepSOC

**Defense-in-Depth Home SOC with AI-Assisted Triage**

DeepSOC is a hands-on learning project: a small Security Operations Center built at home, layer by layer, from the network perimeter to malware analysis, with a local LLM that summarizes incidents for a human analyst.

The goal is to learn each tool in depth, not to ship a product. Every phase is documented here: what was built, how it works, what broke, and how it was fixed.

> Status: **Phase 0 — Planning.** See [PROJECT_STATUS.md](PROJECT_STATUS.md).

---

## Architecture

```
                 Internet
                    │
             ISP box (bridge / AP mode)
                    │
          ┌─────────┴─────────┐
          │  WAN NIC          │
          │  OPNsense (NGFW)  │  Suricata IDS/IPS · ET Open rules · Q-Feeds threat intel
          │  LAN NIC          │  Zeek (network metadata)
          └─────────┬─────────┘
                    │  syslog
                 Switch / AP ──── Endpoints (Wazuh agents, Sysmon)
                    │
          ┌─────────┴──────────────────────────────┐
          │  Wazuh manager + indexer + dashboard    │  SIEM / XDR · correlation · vuln detection
          └─────────┬──────────────────────────────┘
                    │  alert
          ┌─────────┴─────────┐
          │  Velociraptor     │  live triage · artifact collection · hunting
          │  Volatility       │  memory forensics
          └─────────┬─────────┘
                    │  suspicious file
          ┌─────────┴─────────┐   ISOLATED NETWORK
          │  CAPE sandbox     │  dynamic analysis (detonation)
          │  REMnux           │  static analysis · reverse engineering
          └─────────┬─────────┘
                    │
          ┌─────────┴─────────┐
          │  Local LLM        │  alert normalization → incident analysis
          │  (Ollama)         │
          └─────────┬─────────┘
                    │  proposed action
          ┌─────────┴─────────┐
          │  OpenClaw agent   │  prepares the response (block IP, isolate host...)
          │  Human approval   │  analyst approves or rejects → approved response
          └───────────────────┘
```

## Layers

| # | Layer | Tools | Purpose |
|---|---|---|---|
| 1 | Network perimeter | OPNsense, Suricata, ET Open, Q-Feeds, Zeek, Unbound DNS, ntopng, WireGuard | Filter, inspect and log all traffic in/out; secure DNS; traffic analysis; VPN access; device isolation |
| 2 | Endpoint | Wazuh agent, Sysmon | Process, file and vulnerability telemetry |
| 3 | SIEM / correlation | Wazuh (indexer based on OpenSearch) | Centralize logs, write rules, correlate alerts |
| 4 | DFIR | Velociraptor, Volatility | Investigate hosts and memory after an alert |
| 5 | Malware analysis | CAPE, REMnux | Sandbox and reverse suspicious files |
| 6 | AI triage | Alert normalization, Ollama (local LLM) | Turn alerts into one common format, then summarize evidence into an incident analysis |
| 7 | Response | OpenClaw (AI agent), human approval | Propose a response action; nothing runs until the analyst approves it |

## Roadmap

| Phase | Month | Focus |
|---|---|---|
| 1 | 1 | Hardware, network topology, OPNsense, Suricata (IDS mode), Zeek |
| 2 | 2 | Wazuh manager + agents, OPNsense syslog, custom decoders and rules |
| 3 | 3 | Attack simulation (Atomic Red Team, Caldera), detection engineering, Sigma, tuning |
| 4 | 4 | Velociraptor, Volatility, threat hunting |
| 5 | 5 | CAPE + REMnux on an isolated network |
| 6 | 6 | Correlation, LLM reports, Elastic comparison, final documentation |

## Principles

- **Strict rules, tuned on evidence.** Start strict, run in IDS mode first, tune false positives, then enable IPS only for rules that have been validated.
- **Every detection is tested.** Each rule is triggered on purpose and the alert is verified.
- **Malware never touches the home network.** Sandboxing runs on an isolated segment only.
- **A human makes the final call.** The LLM writes the report; the analyst decides.
- **No sensitive data in this repo.** Public IPs, passwords, keys and other people's device data are redacted from configs and screenshots.

## Repository structure

```
.
├── README.md
├── PROJECT_STATUS.md        # where the project stands, decisions, next step
├── docs/
│   ├── journal/             # session-by-session lab journal
│   └── phases/              # one write-up per phase
├── configs/                 # sanitized configs (OPNsense, Suricata, Wazuh...)
├── rules/
│   ├── suricata/
│   ├── wazuh/
│   └── sigma/
├── incidents/               # incident reports from simulated attacks
└── screenshots/             # redacted screenshots, grouped by phase
```

## Credits

Built by Badr Eddine Drider, cybersecurity engineering student at EMSI Marrakech, with guidance from a SOC mentor.
