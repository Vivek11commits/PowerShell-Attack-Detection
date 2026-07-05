# MITRE ATT&CK Mapping

| Tactic | Technique | MITRE ID |
|---------|-----------|-----------|
| Execution | PowerShell | T1059.001 |
| Execution | Command and Scripting Interpreter | T1059 |
| Defense Evasion | Obfuscated Files or Information | T1027 |
| Command and Control | Ingress Tool Transfer | T1105 |
| Command and Control | Application Layer Protocol | T1071 |
| Discovery | System Information Discovery | T1082 |
| Discovery | Account Discovery | T1087 |
| Persistence | Registry Run Keys | T1547.001 |
| Scheduled Task | Scheduled Task | T1053 |
| Credential Access | OS Credential Dumping | T1003 |
| Defense Evasion | Impair Defenses | T1562.001 |
| Indicator Removal | Clear Windows Event Logs | T1070.001 |

---

## Detection Coverage

- Encoded PowerShell Commands
- Hidden PowerShell Windows
- Download Cradle Activity
- Invoke-WebRequest
- Invoke-Expression (IEX)
- Suspicious Parent Processes
- Network Connections
- IOC Extraction
- Dashboard Monitoring

---

## Framework

MITRE ATT&CK Enterprise