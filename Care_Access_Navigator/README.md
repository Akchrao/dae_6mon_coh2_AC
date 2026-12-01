# Care Access Navigator: IAM + GRC Capstone

> DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · 12 weeks, Aug 17 – Nov 5, 2026
> HealthLine Regional Medical Center (HRMC) is a fictional hospital; every person and record is synthetic.
> Mapped to HIPAA and NIST concepts; no certification is claimed.

## Overview

Care Access Navigator answers one question for a hospital: **who can access patient data, and can we prove it?**
It combines Identity and Access Management (IAM) with Governance, Risk and Compliance (GRC): people are managed once in
Microsoft Entra ID, Keycloak turns their job role into access for four healthcare apps, sign-ins are logged and watched,
and every risk, control and piece of evidence is tracked in CISO Assistant.

![Care Access Navigator network and security architecture](02_Diagrams/01_Architecture/CAN_DGM_Network_Security_Architecture_v1.0.png)

## The Problem

Access goes wrong in hospitals in five common ways:

1. People get **more access** than their job needs
2. **Movers** keep the access of their old job
3. Temporary access, like a vendor's, **never ends**
4. **Leavers** can still sign in
5. Nobody can **prove** any of it is controlled

## Architecture

| Layer | What it does |
|---|---|
| **Microsoft Entra ID** | Workforce identities and app roles; MFA through Security defaults |
| **Keycloak** | Identity broker: 7 job roles and groups, MFA for privileged roles, lockout, a sign-in gate per app |
| **4 healthcare apps** | EHR, Patient Portal, Billing, HR (simulated) |
| **Logs and detection** | Sign-in and admin events exported and hashed; 7 identity detection rules; Wazuh SIEM in the incident lab |
| **CISO Assistant** | GRC system: risks, controls, evidence, HIPAA and NIST CSF audits, exceptions, corrective actions |
| **Automation** | `can_iam.py` (Python) runs joiners, movers, leavers, access reviews and checks, logging every action |

## Key Results

| Area | Result |
|---|---|
| End-to-end tests | **10 / 10** passed (joiner to leaver, lockout, privileged change, vendor expiry, access review) |
| Access review | **16 / 16** accounts reviewed and signed (AR-2026-Q4) |
| Sign-in hardening | Control tests passing **57% → 86%** (Oct 13 audit → Nov 3 after hardening) |
| Incident response | Patient-record misuse **detected in 1.3 s, contained 49 s later** |
| HIPAA (NIST SP 800-66) | 25 access requirements: **17 compliant, 7 partial, 1 non-compliant** |
| GRC record | 5 risks · 18 controls (12 active) · 43 evidence files with SHA-256 hashes · 8 exceptions · 19 findings and corrective actions |

**The gap I found:** 12 minutes after a leaver was disabled in Entra ID (18:13 → 18:25), the Keycloak copy was still enabled
with the billing role. Verification caught it; it was fixed and is tracked as finding CAN-FIND-001 and a High risk until
automatic deprovisioning is built.

## Workspace Layout

The workspace follows `CAN_DOC_Workspace_Structure_v0.1`; file names follow `CAN_STD_Naming_Standards_v0.1`.

| Folder | Contents |
|---|---|
| [`01_Docs/`](01_Docs/) | Project planning (Week 1–2 daily docs, 12-week plan, design documentation), naming standards, lab boundaries, RBAC model |
| [`02_Diagrams/`](02_Diagrams/) | Architecture (original network topology, final network and security architecture) and workflows (access request) |
| [`03_IAM_Lab/`](03_IAM_Lab/) | Keycloak configuration and realm exports, Entra ID identity governance design, build log, RBAC / SoD / access request workbook |
| [`04_Applications/`](04_Applications/) | Application inventory |
| [`05_Logs/`](05_Logs/) | Authentication, access and test logs with a SHA-256 evidence index |
| [`06_Evidence/`](06_Evidence/) | Screenshots, tickets, approvals, test results, access reviews, sanitized portfolio evidence, joiner-mover-leaver lifecycle |
| [`07_GRC/`](07_GRC/) | Risks, controls, compliance and remediation exports from CISO Assistant |
| [`08_Reporting/`](08_Reporting/) | Weekly status and dashboards |
| [`09_Portfolio/`](09_Portfolio/) | Portfolio documents, diagrams, screenshots and the 5-minute demo script |
| [`10_Scripts/`](10_Scripts/) | Setup, IAM automation (`can_iam.py`, `e2e_tests.py`, `export_logs.py`), GRC builders, CISO Assistant loaders, document style tools |

## Start Here

- [End-to-end test report](06_Evidence/04_Test_Results/CAN_DOC_End_to_End_Test_Report_v1.0.pdf)
- [Joiner-mover-leaver lifecycle evidence](06_Evidence/07_JML_Lifecycle/Care_Access_Navigator_JML_Lifecycle_Evidence.pdf)
- [Entra ID identity governance design](03_IAM_Lab/CAN_DOC_Entra_ID_Identity_Governance_Design_v1.0.pdf)
- [RBAC, separation of duties and access requests](03_IAM_Lab/CAN_DOC_RBAC_SoD_Access_Request_v1.0.pdf)
- [Authentication and privileged access](07_GRC/02_Controls/CAN_DOC_Authentication_and_Privileged_Access_v1.0.pdf)
- [Portfolio index and lessons learned](09_Portfolio/01_Documents/CAN_DOC_Portfolio_Index_and_Lessons_Learned_v1.1.pdf)

## Tools and Frameworks

- **Tools:** Microsoft Entra ID, Keycloak (OpenID Connect), Python, Docker, Wazuh, Microsoft Azure, CISO Assistant, GitHub, Monday.com, Lucidchart
- **Frameworks / standards:** HIPAA Security Rule (NIST SP 800-66), NIST CSF 2.0, NIST SP 800-61, ISO 27005 risk method, MITRE ATT&CK, RBAC and separation of duties

## Skills Demonstrated

- Identity federation and role-based access control across two identity systems
- Joiner, mover and leaver processes, tested and automated
- Sign-in hardening (MFA, lockout, password policy) proven before and after
- Identity detection rules and incident handling to NIST SP 800-61
- Risk assessment on a 5 × 5 matrix and quantitative evaluation
- Compliance auditing with traceable evidence: test → risk → control → evidence → requirement → finding → action

## Lessons Learned

- **Verify status, don't trust it:** every "done" points to evidence
- **Configured is not working:** test the person who should be stopped
- **Federation copies identities:** each copy needs its own control
- **Cost limits shape compliance:** govern the gap openly as an exception
