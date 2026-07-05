# ⚡ PowerShell Attack Detection

![Splunk](https://img.shields.io/badge/Splunk-SIEM-green)
![SOC](https://img.shields.io/badge/SOC-Blue%20Team-red)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

## 📌 Project Overview

PowerShell is one of the most commonly abused tools in Windows environments. This project demonstrates how malicious PowerShell activity can be detected using Splunk by monitoring encoded commands, hidden execution, download cradles, suspicious parent processes, and network connections.

The project simulates real-world attacker techniques and provides hands-on experience in PowerShell detection engineering and SOC investigations.

---

# 🎯 Objectives

- Detect Encoded PowerShell Commands
- Detect Hidden Window Execution
- Detect Download Cradle Attacks
- Monitor Invoke-WebRequest Activity
- Detect IEX (Invoke-Expression)
- Monitor Suspicious Parent Processes
- Extract Indicators of Compromise (IOCs)
- Build Splunk Dashboards
- Map detections to MITRE ATT&CK

---

# 🛠 Technologies Used

- Splunk Enterprise
- SPL (Search Processing Language)
- Windows
- PowerShell
- MITRE ATT&CK
- Git & GitHub

---

# 📂 Project Structure

```text
PowerShell-Attack-Detection/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── dataset/
│   └── powershell_events.csv
│
├── queries/
│
├── docs/
│
└── screenshots/
```

---

# 📊 Features

- Encoded Command Detection
- Hidden PowerShell Detection
- Download Cradle Detection
- IOC Extraction
- Network Activity Monitoring
- Detection Engineering
- SOC Investigation
- Dashboard Visualization
- MITRE ATT&CK Mapping

---

# 📸 Screenshots

- Dashboard
- Encoded Commands
- Hidden Window
- Download Cradle
- Parent Process Analysis
- PowerShell Statistics
- Severity Dashboard
- IOC Extraction

---

# 🛡 MITRE ATT&CK Techniques

- T1059.001 – PowerShell
- T1105 – Ingress Tool Transfer
- T1027 – Obfuscated Files
- T1071 – Application Layer Protocol
- T1547.001 – Registry Run Keys
- T1562.001 – Impair Defenses

---

# 📚 Learning Outcomes

- PowerShell Threat Detection
- Threat Hunting
- IOC Analysis
- Splunk Dashboard Development
- Incident Investigation
- Detection Engineering

---

# 📄 License

MIT License

---

## 👨‍💻 Author

**Vivek Kandpal**

GitHub: https://github.com/Vivek11commits

LinkedIn: https://www.linkedin.com/in/vivekkandpal/