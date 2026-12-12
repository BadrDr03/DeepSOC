# 2026-12-12 — First mentor session

## What was discussed
- Project idea: a home SOC built in layers (defense in depth), from the firewall to malware analysis, with a local LLM writing the final report.
- Hardware: a PC with **two network cards** (WAN + LAN) becomes the router/firewall; the ISP box goes to bridge/AP mode. USB and HDMI ports needed for installation and diagnostics.
- OPNsense (fork of pfSense) as NGFW, Suricata IDS/IPS with Hyperscan, ET Open rule categories, Q-Feeds threat intel, Live View logs.
- SIEM choice: Wazuh or Elastic/Kibana; Wazuh agents send JSON logs.
- Compliance topics: GDPR, PCI DSS, PII, HIPAA; Slack integration for alerts.
- DFIR: Velociraptor (live triage, artifact collection, threat hunting), Volatility (RAM analysis).
- Malware analysis: CAPE automated sandbox, REMnux static/dynamic analysis and reverse engineering, classify samples by impact, turn TTPs into rules.
- Final layer: a local LLM collects everything and produces a report; the analyst gives the verdict.
- Mentor's key advice: **rules must be strict from the start, not default**; keep drilling into details; build one place that collects, filters and makes everything clear instead of hunting through raw logs. Test detections yourself (e.g. browse and check whether an alert fires).

## Decisions
See [PROJECT_STATUS.md](../../PROJECT_STATUS.md#decisions).
