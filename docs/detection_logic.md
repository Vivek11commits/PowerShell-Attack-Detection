# Detection Logic

## Objective

Detect malicious PowerShell activity using Splunk by identifying encoded commands, hidden execution, download cradles, suspicious parent processes, and abnormal network connections.

---

## Detection Conditions

- EncodedCommand detected
- Hidden Window execution
- ExecutionPolicy Bypass
- Invoke-WebRequest
- DownloadString
- Invoke-Expression (IEX)
- DownloadFile
- Start-BitsTransfer
- Suspicious Parent Process
- External Network Connection

---

## Detection Workflow

PowerShell Execution

↓

Command Line Analysis

↓

Encoded Command Detection

↓

Hidden Window Detection

↓

Download Cradle Detection

↓

Network Connection Analysis

↓

IOC Extraction

↓

Severity Classification

↓

SOC Investigation

↓

Containment

---

## Splunk Queries

- encoded_commands.spl
- hidden_window.spl
- download_cradle.spl
- suspicious_execution.spl
- parent_child_process.spl
- network_activity.spl
- ioc_extraction.spl
- powershell_statistics.spl
- severity_dashboard.spl
- dashboard_summary.spl

---

## Severity Levels

| Severity | Description |
|----------|-------------|
| Critical | Immediate Response Required |
| High | Malicious Activity Detected |
| Medium | Investigation Required |
| Low | Benign Activity |

---

## Response Workflow

- Detect
- Investigate
- Block
- Isolate Endpoint
- Extract IOCs
- Document Incident