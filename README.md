<p align="center">
  <img src="assets/nexisc2-banner.png" alt="NexisC2 Banner" width="800"/>
</p>

<h1 align="center">NexisC2</h1>

<p align="center">
  <strong>Enterprise-Grade Endpoint Detection & Response for SMBs</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-yellow?style=for-the-badge" alt="Status"/>
  <img src="https://img.shields.io/badge/version-0.1.0--alpha-blue?style=for-the-badge" alt="Version"/>
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge&logo=windows" alt="Platform"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-Detection%20Engine-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/Go-Agent-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>
  <img src="https://img.shields.io/badge/Python-Backend-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/React-Dashboard-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
</p>

---

## What is NexisC2?

**NexisC2** is a blue team security platform bringing enterprise-level endpoint detection and response (EDR) capabilities to small and medium businesses. Built from the ground up with modern threat detection in mind.

> **This project is under active development. Code will be released upon completion of the initial stable version.**

---

## Preview

<p align="center">
  <img src="assets/dashboard-preview.png" alt="Dashboard Preview" width="800"/>
  <br/>
  <em>Real-time security dashboard with threat visualization</em>
</p>

<p align="center">
  <img src="assets/alerts-preview.png" alt="Alerts View" width="800"/>
  <br/>
  <em>Alert management with MITRE ATT&CK mapping</em>
</p>

<p align="center">
  <img src="assets/agents-preview.png" alt="Agents View" width="800"/>
  <br/>
  <em>Endpoint monitoring and health tracking</em>
</p>

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    WINDOWS ENDPOINTS                         │
│  ┌────────────────┐      ┌─────────────────────────────┐   │
│  │   Go Agent     │◄────►│   C# Detection Engine       │   │
│  │  (Lightweight) │      │  • RCE Detector             │   │
│  └───────┬────────┘      │  • Credential Protector     │   │
│          │               │  • Post-Exploitation        │   │
│          │               │  • Anti-Forensics           │   │
│          │               └─────────────────────────────┘   │
└──────────┼──────────────────────────────────────────────────┘
           │ HTTPS (Alerts & Heartbeats)
           ▼
┌─────────────────────────────────────────────────────────────┐
│              PYTHON BACKEND (FastAPI)                        │
│  • Alert Ingestion    • Multi-tenant Support                │
│  • Agent Management   • User Authentication                 │
└──────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────┐
│              REACT DASHBOARD                                 │
│  • SOC Interface      • Real-time Monitoring                │
│  • Threat Analytics   • MITRE ATT&CK Mapping                │
└─────────────────────────────────────────────────────────────┘
```

---

## Detection Capabilities

### RCE Detector
Detects remote code execution attempts including:
- Suspicious process chains (Office → Shell, Browser → CMD)
- PowerShell attack patterns (encoded commands, download cradles)
- Living-off-the-land binaries (certutil, mshta, regsvr32)
- Reverse shell connections on suspicious ports

### Credential Protector
Protects against credential theft:
- Mimikatz and credential dumping tools
- LSASS memory access attempts
- Registry credential extraction (SAM, SYSTEM, SECURITY)
- Sensitive file access (SSH keys, cloud credentials, browser stores)

### Post-Exploitation Detector
Identifies attacker activity:
- Reconnaissance commands (whoami, net user, systeminfo)
- Lateral movement (PsExec, WinRM, SMB)
- Privilege escalation attempts
- Persistence mechanisms (registry, scheduled tasks, services)

### Anti-Forensics Detector
Catches evidence destruction:
- Event log clearing
- Timestomping attempts
- Secure file deletion tools
- Security tool evasion (Defender, firewall, AMSI bypass)
- Process injection techniques

---

## MITRE ATT&CK Coverage

| Tactic | Techniques |
|--------|------------|
| **Execution** | T1059, T1059.001, T1059.003 |
| **Persistence** | T1053, T1547, T1543 |
| **Privilege Escalation** | T1068 |
| **Defense Evasion** | T1070, T1070.001, T1070.004, T1562, T1027 |
| **Credential Access** | T1003, T1003.001, T1003.002, T1555, T1552 |
| **Discovery** | T1087, T1082 |
| **Lateral Movement** | T1021 |
| **Command & Control** | T1071, T1105 |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Detection Engine** | C# / .NET 8, WMI, Windows APIs |
| **Agent** | Go 1.21+, gopsutil |
| **Backend** | Python 3.11+, FastAPI, SQLAlchemy |
| **Dashboard** | React 18, TypeScript, Tailwind CSS |
| **Database** | SQLite / PostgreSQL |

---

## Roadmap

- [x] Core detection engine with 4 detectors
- [x] Go agent with engine lifecycle management
- [x] REST API with multi-tenancy support
- [x] Dashboard UI components
- [ ] Full API integration
- [ ] Alert response actions
- [ ] Email/Slack notifications
- [ ] Custom detection rules
- [ ] Linux agent support
- [ ] **Public release**

---

## Why NexisC2?

| Challenge | Solution |
|-----------|----------|
| Enterprise EDR is expensive | Built for SMB budgets |
| Complex deployment | Single lightweight agent |
| Alert fatigue | Smart detection with context |
| No visibility | Real-time dashboard |
| Missing context | Full MITRE ATT&CK mapping |

---

## Stay Updated

This project is under active development.

**Star this repo** to get notified when updates drop.

---

## Author

Built by **Roy** — Security enthusiast building practical blue team tools.

---

<p align="center">
  <strong>NexisC2</strong> — Defending endpoints, one detection at a time.
</p>
