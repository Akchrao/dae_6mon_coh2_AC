# Incident Response 1

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

The course asked for six incident response tasks: building an IR environment, detecting and analysing incidents, containment, digital evidence management, IR documentation, and post-incident procedures. All six were done as one connected exercise in a single shared lab: a Debian 12 virtual machine standing in for Parrot OS (`parrot-vm`, run under QEMU because VirtualBox was not available on Apple silicon; see [exception EX-06](../journey/05_apple_silicon_lab.md)) with a Wazuh agent, a Wazuh manager, Wireshark, Volatility and macOS log collection. The same people (the joiner/mover/leaver users from the Entra ID / Keycloak cycle) and the same incident numbers (IR1-2026-001 to 003) run from setup in Task 1 to recovery in Task 6. The main case, IR1-2026-002 (SEV-1), is a mover's stale clinical access used to stage and upload a synthetic patient record.

## Included Components

| # | Rubric item | Document | What it covers |
|---|---|---|---|
| 1 | IR Environment Setup | [`Care_Access_Navigator_IR1_Task1_Environment_Setup.pdf`](task1_environment_setup/Care_Access_Navigator_IR1_Task1_Environment_Setup.pdf) | Wazuh manager and agent, Parrot stand-in VM (Debian 12), log collection, 3 custom rules, Wireshark, Volatility |
| 2 | Incident Detection and Analysis | [`Care_Access_Navigator_IR1_Task2_Log_Analysis.pdf`](task2_log_analysis/Care_Access_Navigator_IR1_Task2_Log_Analysis.pdf) | `parrot-vm` and macOS log analysis, suspicious-login correlation, severity classification |
| 3 | Incident Response and Containment | [`Care_Access_Navigator_IR1_Task3_Containment.pdf`](task3_containment/Care_Access_Navigator_IR1_Task3_Containment.pdf) | Network isolation, evidence preservation, tested containment playbook |
| 4 | Digital Evidence Management | [`Care_Access_Navigator_IR1_Task4_Evidence_Management.pdf`](task4_evidence_management/Care_Access_Navigator_IR1_Task4_Evidence_Management.pdf) | Live response, Volatility memory analysis, disk imaging, chain of custody, timeline |
| 5 | IR Documentation and Reporting | [`Care_Access_Navigator_IR1_Task5_Documentation_Reporting.pdf`](task5_ir_documentation/Care_Access_Navigator_IR1_Task5_Documentation_Reporting.pdf) | Host IR playbook, incident tracking system, incident report, Parrot OS tools guide |
| 6 | Post-Incident Procedures | [`Care_Access_Navigator_IR1_Task6_Post_Incident.pdf`](task6_post_incident/Care_Access_Navigator_IR1_Task6_Post_Incident.pdf) | Recovery, root cause analysis, recovery validation checklist, process improvements |

### 1. IR Environment Setup
Built the single lab used by all six tasks: a Wazuh 4.9.2 manager and a Wazuh 4.9.2 agent (agent 001, Active) on parrot-vm, a QEMU virtual machine built from a checksum-verified golden image. macOS logs from the analyst's Mac were collected with 500 of 500 sample lines received. Three custom rules turn the JML register into detections, with 6/6 rule tests passing. Wireshark has seven saved capture filters, and Volatility 3 walked 82 processes in a baseline memory image using a symbol table built for the exact kernel. Task folder: [README](task1_environment_setup/README.md).

### 2. Incident Detection and Analysis
Wazuh raised 1,683 alerts (268 from the Parrot agent, 1,225 from macOS), 23 of them at level 10 or higher, using 15 custom rules and 3 CDB lists. Three incidents were found, each mapped to a JML failure, and rated with the severity matrix: SEV-1 (IR1-2026-002), SEV-2 (IR1-2026-003) and SEV-3 (IR1-2026-001). The leaver's login attempts were correlated end to end across the Mac's SSH client, a packet capture, the Parrot sshd log and Wazuh. The macOS analysis also covered patch lag, an unconfirmed remote-access tool and a false-positive tuning proposal. Task folder: [README](task2_log_analysis/README.md).

### 3. Incident Response and Containment
Containment of IR1-2026-002 started from Wazuh rule 100221 (level 12) at 19:31:10 UTC and followed playbook CAN-IR-PB-02 RB-02. The egress block came 49 seconds after the alert, and nothing reached the drop site after it (10 uploads in total, 0 after). Memory, a full RAM image and file artifacts were preserved with matching hashes (29 evidence files hashed), and the host was isolated at the hypervisor while Wazuh monitoring continued. The two other incidents were contained in the same session, and all six Task 1 probes went from REACHABLE to BLOCKED on production paths. Task folder: [README](task3_containment/README.md).

### 4. Digital Evidence Management
All 29 Task 3 acquisitions were re-hashed at intake, and 24 live-response commands were collected in order of volatility with logged SHA-256 hashes (24/24 re-verified). Volatility 3 found the uploader process (PID 1534), its socket to the drop site and the patient record in its heap, with no rootkit indicators. The disk was imaged with dc3dd from a read-only source, and The Sleuth Kit recovered the three planted files byte-identical. The chain-of-custody register tracks 13 items through 54 custody events, and the super-timeline merges 187 events from 11 macOS and Parrot sources. Task folder: [README](task4_evidence_management/README.md).

### 5. IR Documentation and Reporting
Turned Tasks 1 to 4 and 6 into usable documents: playbook CAN-IR-PB-02 with severities, roles, a first-15-minutes checklist and six runbooks (RB-01 to RB-06) with Parrot OS commands and evidence steps. The incident tracking system is a SQLite database with a command-line interface (irtrack.py) that enforces a forward-only status workflow, measures response times against severity targets and holds 4 incidents. The incident report for IR1-2026-002 follows the NIST SP 800-61r2 layout and includes a HIPAA breach risk assessment. A Parrot OS IR tools guide documents each tool with its exact command and pitfalls. Task folder: [README](task5_ir_documentation/README.md).

### 6. Post-Incident Procedures
Recovery restored the VM to the clean pre-incident snapshot instead of cleaning the compromised host, then fixed the root cause on the restored system and restored network and services. Validation passed a 34-item checklist (34/34 twice) and six network probes (6/6 twice), with a reboot between runs. The root cause analysis, using 5 Whys and technical findings from Volatility, The Sleuth Kit, auditd and tcpdump, traces the incident to a JML process that covered the identity provider but not local hosts. Five contributing factors and twelve improvements are listed, each with an owner and a due date. Task folder: [README](task6_post_incident/README.md).

## Tools and Frameworks

- **Tools:** Wazuh 4.9.2 (manager and agent), Parrot OS (Debian 12 VM stand-in), QEMU, Wireshark, TShark, tcpdump, Volatility 3, dc3dd, The Sleuth Kit, ewf-tools, auditd, iptables, SQLite, Entra ID / Keycloak (source of the JML users)
- **Frameworks / standards:** NIST SP 800-61r2, NIST SP 800-86, HIPAA (breach risk assessment), MITRE ATT&CK, 5 Whys root cause analysis

## Skills Demonstrated

- Building and configuring a SIEM lab with custom detection rules and rule tests
- Correlating host and network logs across macOS and Linux to investigate a suspicious login
- Classifying incidents with a severity matrix
- Containing an incident through network isolation while preserving evidence
- Live response, memory forensics and forensic disk imaging with chain of custody
- Writing an IR playbook, incident report and tracking system
- Recovery, validation testing and root cause analysis with process improvements

## Purpose

The course ties incident response to identity governance: every incident traces back to a joiner/mover/leaver failure, which supports the capstone and an IAM + GRC analyst career path.

---

Supporting files:

- [`lab/`](lab/) - the shared lab used by all six tasks: build and provisioning scripts, Dockerfiles, Wazuh configuration and rules ([`lab/wazuh/`](lab/wazuh/)), Volatility kernel symbols ([`lab/symbols/`](lab/symbols/)), live-response, recovery and validation scripts. See the [lab README](lab/README.md).
- [`task1_environment_setup/`](task1_environment_setup/) - Task 1 PDF, `evidence/`, `pdf-build/`, `run_task1.sh`
- [`task2_log_analysis/`](task2_log_analysis/) - Task 2 PDF, `analysis/`, `evidence/`, `pdf-build/`, `run_task2.sh`
- [`task3_containment/`](task3_containment/) - Task 3 PDF, `evidence/`, `pdf-build/`, `run_task3.sh`
- [`task4_evidence_management/`](task4_evidence_management/) - Task 4 PDF, `analysis/`, `evidence/`, `pdf-build/`, `run_task4.sh`
- [`task5_ir_documentation/`](task5_ir_documentation/) - Task 5 PDF, `playbook/`, `tracker/`, `tools/`, `pdf-build/`
- [`task6_post_incident/`](task6_post_incident/) - Task 6 PDF, `evidence/`, `pdf-build/`, `run_task6.sh`
- [`archive/submitted_v1/`](archive/submitted_v1/) - earlier submitted versions of Tasks 1 and 2, replaced by the current versions.
