# Cyber Threats and Vulnerabilities 1

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

The course asked for malware analysis with MITRE ATT&CK mapping, a phishing simulation, threat group research, and threat intelligence work. The submission is a cyber threat analysis report built around a simulated HRMC incident (INC-W2-001), using real VirusTotal data for a publicly catalogued AgentTesla sample, plus a separate report on IOC analysis and an OpenCTI integration plan. Hospital, asset and incident details are simulated; the sample hash and detection data are real.

## Included Components

| # | Rubric item | Document | What it covers |
|---|---|---|---|
| 1 | Malware Analysis and MITRE ATT&CK Mapping | [`CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf`](CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf) | AgentTesla sample analysis, IOCs, impact, response and ATT&CK mapping |
| 2 | Phishing Simulation | [`CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf`](CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf) | SEToolkit credential harvester exercise |
| 3 | APT Campaign / Threat Group Mapping | [`CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf`](CAN_Cyber_Threats_and_Vulnerabilities_Assignment1.pdf) | SilverTerrier (G0083) and Orangeworm (G0071) |
| 4 | Earlier version of the same report | [`CAN_Cyber_threats_and_vulnerabilities.pdf`](CAN_Cyber_threats_and_vulnerabilities.pdf) | Same sections 1-10 and appendix, with some template placeholders still present |
| 5 | Criterion 3: Implement Threat Intelligence Principles | [`CAN_Cyber_Threat_Vulnerabilities_Assignment_task3.pdf`](CAN_Cyber_Threat_Vulnerabilities_Assignment_task3.pdf) | IOC analysis and OpenCTI integration plan |

### 1. Malware Analysis and MITRE ATT&CK Mapping
Sample `aKQE.exe` (AgentTesla, SHA256 `1c72369e...ff73cb736`) was flagged by 34/70 engines on VirusTotal and is mapped to a simulated Billing/Patient Registration workstation (AST-03). Behavior findings include process injection into LSASS (T1055, observed 8 times), registry Run-key persistence, an ip-api.com lookup, and SMTP exfiltration to smtp.hostinger.com on port 587. Twelve techniques confirmed by VirusTotal are mapped to ATT&CK, plus Phishing (T1566) and Exfiltration Over Alternative Protocol (T1048) from the delivery chain. Four response actions are planned, starting with VLAN 30 quarantine and credential resets.

### 2. Phishing Simulation
The Social-Engineer Toolkit credential harvester served a built-in Google-styled template on port 80 from a Kali VM to a simulated HRMC workstation (10.11.2.130). A POST to `/ServiceLoginAuth` captured the synthetic username and password in plaintext, then redirected with HTTP 302. It is mapped to T1566.002, T1204.001 and T1555.

### 3. APT Campaign / Threat Group Mapping
SilverTerrier (G0083) is the only group MITRE ATT&CK lists for AgentTesla (S0331), a Nigeria-based BEC cluster active since at least 2014. Orangeworm (G0071) is included for its healthcare targeting (Kwampirs backdoor S0236, about 40% of victims healthcare providers, techniques T1071.001 and T1021.002). Eight evidence screenshots (EVID-Week2-Day4-001 to 008) are listed in Appendix A.

### 4. Earlier version of the same report
This file contains the same malware, phishing and threat group content as Assignment 1, but still includes template placeholders such as "fill from your test timeline" and "adjust to match your asset inventory". It appears to be the earlier draft of the finished report.

### 5. Implement Threat Intelligence Principles
Two IOCs are analyzed: the SHA256 file hash (host-based detection, 34/70 engines) and the smtp.hostinger.com domain (network detection of exfiltration over port 587). OpenCTI is documented as a STIX2-based platform that is not part of the CAN tech stack. Per instructor guidance, documentation satisfies this stage, and live Docker deployment is planned future work. The plan maps CAN artifacts to OpenCTI objects and proposes the two required connectors: MITRE ATT&CK and AlienVault OTX.

## Tools and Frameworks

- **Tools:** VirusTotal (CAPE Sandbox, Yomi Hunter, C2AE verdicts; Sigma and Proofpoint Emerging Threats Open rules), Kali Linux, Social-Engineer Toolkit (SET), OpenCTI (planned), AlienVault OTX (proposed connector)
- **Frameworks / standards:** MITRE ATT&CK (Enterprise techniques, Groups and Software), STIX2

## Skills Demonstrated

- Malware behavior analysis from sandbox data
- MITRE ATT&CK technique mapping
- IOC extraction and detection planning
- Phishing simulation in a lab environment
- Threat actor research and sector relevance assessment
- Threat intelligence platform planning
- Linking incidents to risk register and control objectives

## Purpose

This course shows how a phishing-to-credential-theft chain threatens HRMC and why IAM controls such as MFA and RBAC matter. It supports the IAM + GRC analyst goal by feeding threat findings into the risk register and control objectives.

---

Supporting files: none. The folder contains only the three PDFs listed above.
