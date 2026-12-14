# Incident / Test Report: Nmap Reconnaissance

> Status: Pending verified evidence. Complete this report from actual terminal output and Wazuh events. Do not invent missing values.

## Incident summary

[Describe the observed test activity and whether relevant telemetry or an alert was found.]

## Scope and test details

- Test activity: Nmap reconnaissance
- Test source: `192.168.244.129` (verify)
- Target: `192.168.244.128` (verify)
- Command: [paste exact command]
- Test date: [date and timezone]
- Authorization: Isolated lab

## Timeline

| Time (with timezone) | Observation | Evidence |
|---|---|---|
| [start] | [test started] | [screenshot/log reference] |
| [end] | [test ended] | [screenshot/log reference] |
| [event time] | [Wazuh event observed, if any] | [event reference] |

## Detection details

| Field | Verified value |
|---|---|
| Timestamp | [value / not present] |
| Source IP | [value / not present] |
| Destination IP | [value / not present] |
| Destination port | [value / not present] |
| Event ID | [value / not applicable] |
| Wazuh rule ID | [value / no alert generated] |
| Rule description | [exact value / no alert generated] |
| Severity / rule level | [exact value / not applicable] |
| MITRE ATT&CK | [verified mapping / not mapped] |

## Log analysis

[Explain what the event actually shows. Distinguish raw telemetry from a Wazuh alert.]

## Indicators / observables

- Source address: [verified value]
- Target address: [verified value]
- Ports/services: [verified values]
- Other observables: [verified values]

## Impact assessment

[Describe realistic exposure from the observed reconnaissance. Do not claim access or compromise unless demonstrated.]

## Response and remediation

[Record actions actually taken. If none, state that no response action was required/performed.]

## Recommendations

[Provide proportionate hardening and monitoring recommendations.]

## Evidence

- Attack output: [relative path]
- Wazuh search screenshot: [relative path]
- Expanded event details/export: [relative path]

## Conclusion

[Detected / telemetry observed without alert / not observed / inconclusive, with a short evidence-based explanation.]
