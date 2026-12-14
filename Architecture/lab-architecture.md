# Lab Architecture

```text
[Kali Linux]
Test source
192.168.244.129
       |
       | Controlled lab traffic
       v
[Windows 10]
Monitored endpoint
192.168.244.128
Wazuh Agent + Sysmon (if configured)
       |
       | Agent telemetry
       v
[Wazuh Manager / Dashboard]
192.168.244.131
Alert review and investigation
```

## Notes

- Confirm the actual IP addresses and agent name before each test.
- Sysmon network connection events (Event ID 3) are available only when the relevant Sysmon configuration enables them.
- Windows Security events and Sysmon events are different telemetry sources.
- Wazuh may ingest events without generating a security alert for every event.
