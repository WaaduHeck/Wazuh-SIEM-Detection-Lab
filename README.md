# Wazuh SIEM Detection & Monitoring Lab

A hands-on blue-team lab for validating endpoint telemetry, investigating security events, and documenting controlled attack simulations with Wazuh.

> **Status:** Initial repository scaffold. Attack evidence and detection results must be added only after they are verified in the lab. No detection, rule ID, severity, timestamp, or MITRE mapping is assumed in advance.

## Objectives

- Generate controlled security-relevant activity in an isolated lab.
- Review Windows and Sysmon telemetry collected by the Wazuh agent.
- Investigate source/destination details, event IDs, Wazuh rules, severity, and MITRE ATT&CK mappings where available.
- Document detections, telemetry gaps, and practical recommendations.
- Maintain reproducible evidence suitable for a technical portfolio.

## Lab environment

| Component | Role | Address |
|---|---|---|
| Kali Linux | Test workstation / simulation source | `192.168.244.129` |
| Windows 10 | Monitored endpoint | `192.168.244.128` |
| Wazuh manager/dashboard | SIEM and investigation platform | `192.168.244.131` |

These addresses reflect the lab details recorded during setup. Update this table if the environment changes. Keep the lab isolated and test only systems you own or are explicitly authorized to assess.

## Repository structure

```text
Wazuh-SIEM-Detection-Lab/
├── README.md
├── Architecture/
│   └── lab-architecture.md
├── Attack-Evidence/
│   ├── Nmap/
│   ├── SMB/
│   └── RPC/
├── Wazuh-Logs/
│   ├── Nmap/
│   ├── SMB/
│   └── RPC/
├── Incident-Reports/
│   ├── Nmap-Incident.md
│   ├── SMB-Incident.md
│   └── RPC-Incident.md
├── Configurations/
│   └── README.md
└── Final-Report/
    └── README.md
```

## Activities in scope

| Activity | Purpose | Evidence to collect |
|---|---|---|
| Nmap reconnaissance | Identify exposed ports/services on the lab endpoint | Terminal output and matching endpoint/network telemetry, if collected |
| SMB protocol/security enumeration | Review SMB protocol and security configuration exposure | Terminal output and relevant SMB/network events |
| SMB share enumeration | Review whether shares are disclosed to the test account/anonymous session | Terminal output and relevant share/authentication events, if logged |
| RPC enumeration | Identify exposed RPC endpoint information | Terminal output and relevant RPC/network telemetry, if collected |

These are controlled enumeration activities, not proof of compromise. A scan may not create a Wazuh alert by default. Record whether the relevant telemetry was present, absent, or inconclusive.

## Investigation fields

For each relevant event, record:

| Field | What to capture |
|---|---|
| Timestamp | Exact event timestamp and timezone |
| Source IP | Originating address, if present in the event |
| Destination IP | Target address, if present |
| Destination port | Port/service involved, if present |
| Event ID | Windows/Sysmon event ID, if applicable |
| Rule ID | Wazuh rule ID, only if an alert exists |
| Rule description | Exact Wazuh description |
| Severity | Exact Wazuh rule level |
| MITRE ATT&CK | Technique ID/name only when mapped by the event or independently justified |

Do not infer a field from the test command alone. Use `Not present in event` when the data is absent.

## Evidence naming

- `Screenshots/01-dashboard-overview.png`
- `Screenshots/02-agent-active.png`
- `Screenshots/03-sysmon-telemetry.png`
- `Attack-Evidence/Nmap/nmap-scan-output.png`
- `Wazuh-Logs/Nmap/relevant-events.json`
- Follow the same naming pattern for SMB and RPC.

For each activity, aim to preserve:
1. Attack/test command and terminal output.
2. Wazuh event search results with the selected agent and time range visible.
3. Expanded event JSON showing the actual fields used in the analysis.

## Current progress

- [x] Initial project structure created
- [ ] Confirm current Wazuh agent status and record evidence
- [ ] Nmap evidence and log analysis
- [ ] SMB protocol/security evidence and log analysis
- [ ] SMB share enumeration evidence and log analysis
- [ ] RPC enumeration evidence and log analysis
- [ ] Complete incident reports using verified findings
- [ ] Add sanitized configurations and final report

## Safety and data handling

- Use only an isolated lab and systems you own or are authorized to test.
- Do not commit passwords, tokens, private keys, VPN profiles, or other credentials.
- Sanitize usernames, hostnames, public IPs, and sensitive internal details before publishing.
- Review exported logs for personal or confidential information before committing.
- Never describe an activity as “detected” unless the corresponding evidence supports that statement.

## How to publish

Create an empty GitHub repository named `Wazuh-SIEM-Detection-Lab`, then from this project directory run:

```bash
git init
git add .
git commit -m "Initialize Wazuh SIEM detection lab"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/Wazuh-SIEM-Detection-Lab.git
git push -u origin main
```

Replace `<YOUR-USERNAME>` with your GitHub username. If the repository already has a README or other initial commit, pull/reconcile it before pushing.
