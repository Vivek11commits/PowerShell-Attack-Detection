# PowerShell Attack Investigation Report

## Incident Summary

A suspicious PowerShell execution was detected during routine SOC monitoring. Multiple malicious PowerShell commands, including encoded commands, hidden window execution, and download cradle activity, were identified. The activity indicated an attempt to download and execute malicious payloads from external servers.

---

## Alert Details

- Alert Name: Suspicious PowerShell Activity
- Severity: Critical
- Detection Time: 2026-07-05
- Status: Investigated

---

## Indicators of Compromise (IOCs)

- Hostname: WIN-001
- Username: alice
- Process: powershell.exe
- Parent Process: explorer.exe
- Source IP: 10.0.0.5
- Destination IP: 185.244.25.33
- Destination Port: 443
- Technique: Encoded PowerShell Command

---

## Investigation Findings

- Encoded PowerShell command detected.
- Execution Policy Bypass used.
- Hidden PowerShell window observed.
- Download cradle activity identified.
- External network connection established.
- Malicious payload execution attempted.

---

## Actions Taken

- Process terminated.
- Network connection blocked.
- Endpoint isolated.
- IOC documented.
- Incident escalated to SOC Team.

---

## Recommendations

- Restrict PowerShell execution.
- Enable PowerShell logging.
- Monitor encoded commands.
- Block malicious IP addresses.
- Update endpoint protection policies.

---

## Conclusion

The malicious PowerShell activity was successfully detected, investigated, and contained before significant impact occurred.