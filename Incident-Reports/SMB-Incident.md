# Incident / Test Report: SMB Enumeration

> Status: Pending verified evidence. Complete this report from actual terminal output and Wazuh events.

## Incident summary

[Describe the SMB protocol/security enumeration and share enumeration separately. State whether telemetry or alerts were found.]

## Scope and test details

- Test source: `192.168.244.129` (verify)
- Target: `192.168.244.128` (verify)
- Commands: [paste exact commands]
- Test date: [date and timezone]
- Authorization: Isolated lab

## Timeline

| Time (with timezone) | Observation | Evidence |
|---|---|---|
| [time] | [protocol/security enumeration] | [reference] |
| [time] | [share enumeration] | [reference] |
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

[Explain the exact events and fields observed. Do not treat a port scan result as proof that a share was accessed.]

## Impact assessment

[Describe exposure supported by the evidence. Do not claim unauthorized access unless demonstrated.]

## Response and remediation

[Record actions actually taken.]

## Recommendations

[Examples: restrict SMB exposure to trusted networks, disable SMBv1 if present and not required, review share and NTFS permissions, and monitor authentication/share-access events.]

## Evidence

- SMB protocol/security output: [relative path]
- Share enumeration output: [relative path]
- Wazuh event screenshot/export: [relative path]

## Conclusion

[Detected / telemetry observed without alert / not observed / inconclusive.]
