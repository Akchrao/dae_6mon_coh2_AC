# Compliance 1 — Care Access Navigator

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

Compliance 1 asked for five tasks covering compliance fundamentals, program development, auditing, documentation and reporting, and legal and ethical implementation. Each task was delivered as a PDF for HRMC's Care Access Navigator, with real read-only audit evidence collected on 2026-10-13 and a compliance tracker workbook.

| Task | Deliverable |
|---|---|
| 1 Compliance Fundamentals | `Care_Access_Navigator_Compliance1_Task1_Compliance_Fundamentals.pdf` |
| 2 Compliance Program Development | `Care_Access_Navigator_Compliance1_Task2_Compliance_Program_Development.pdf` |
| 3 Compliance Auditing Basics | `Care_Access_Navigator_Compliance1_Task3_Compliance_Auditing.pdf` + `audit-evidence/` |
| 4 Documentation & Reporting | `Care_Access_Navigator_Compliance1_Task4_Documentation_Reporting.pdf` + `Care_Access_Navigator_Compliance1_Tracker.xlsx` |
| 5 Legal & Ethical Implementation | `Care_Access_Navigator_Compliance1_Task5_Legal_Ethical_Implementation.pdf` |

Frameworks: **HIPAA** (Privacy, Security, Breach Notification Rules) and **PCI DSS v4.0.1** (Billing App card payments).

- `audit-evidence/` — real evidence collected 2026-10-13 (read-only / validate-only, no Azure cost) with a SHA-256 index.
- `pdf-build/` — generators. Rebuild with the venv in `cloud_security_1/pdf-build/.venv`:
  `cd pdf-build && ../../cloud_security_1/pdf-build/.venv/bin/python build_task1.py` (… `build_task5.py`, `build_tracker.py`).
  Shared facts live in `org.py`; diagrams in `diagrams.py`; style in `style.py`.

## Tools and Frameworks

- **Tools:** Keycloak, Microsoft Entra ID, Azure Policy, Python (PDF and tracker generators), Excel tracker (`.xlsx`), SHA-256 evidence index
- **Frameworks / standards:** HIPAA (Privacy, Security and Breach Notification Rules), PCI DSS v4.0.1, NIST SP 800-30, NIST SP 800-66, NIST SP 800-88

## Skills Demonstrated

- Mapping HIPAA and PCI DSS v4.0.1 requirements to capstone controls
- Designing a compliance program with roles, monitoring and reporting
- Collecting and hashing audit evidence without changing the environment
- Writing compliance reports and maintaining a findings tracker
- Applying legal and ethical requirements to identity and data handling
- Tying access control evidence (Keycloak, Entra ID) to audit findings

## Purpose

This course applies to the capstone **Care Access Navigator** and builds evidence-based skills toward an IAM and GRC analyst role.
