# Incident / Test Report: RPC Enumeration

> Status: Pending verified evidence. Complete this report from actual terminal output and Wazuh events.

## Incident summary

[Describe the RPC endpoint/port enumeration and whether relevant telemetry or an alert was found.]

## Scope and test details

- Test source: `192.168.244.129` (verify)
- Target: `192.168.244.128` (verify)
- Commands: [paste exact commands]
- Test date: [date and timezone]
- Authorization: Isolated lab

## Timeline

| Time (with timezone) | Observation | Evidence |
|---|---|---|
| [time] | [RPC enumeration started/completed] | [reference] |
| [time] | [Wazuh event, if any] | [reference] |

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

[Explain the exact RPC/network telemetry observed. A discovered RPC endpoint is not proof of exploitation.]

## Impact assessment

[Describe the exposure supported by evidence.]

## Response and remediation

[Record actions actually taken.]

## Recommendations

[Review whether remote RPC access is required, restrict it to trusted management networks, and monitor relevant Windows/RPC activity.]

## Evidence

- RPC enumeration output: [relative path]
- Wazuh event screenshot/export: [relative path]

## Conclusion

[Detected / telemetry observed without alert / not observed / inconclusive.]
