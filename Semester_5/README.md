# Semester 5

This folder is an index only. The course work lives in each course's own folder at the repository root, and every status update and teach-back deck is in [`Status_Updates_and_Teachback/`](../Status_Updates_and_Teachback/).

Semester 5 completed the capstone's governance and response: a compliance program and audit, six connected incident response tasks, and CISO Assistant learned and adopted as the GRC system of record.

## Courses

| Course | Folder | What it holds |
|---|---|---|
| Compliance 1 | [`compliance_1/`](../compliance_1/) | Tasks 1-5 reports (fundamentals, program, audit, documentation, legal and ethical), compliance tracker, audit evidence (`audit-evidence/`, SHA-256 indexed) |
| Incident Response 1 | [`incident_response_1/`](../incident_response_1/) | Tasks 1-6 as one exercise in a shared lab (environment, log analysis, containment, evidence management, IR documentation, post-incident), lab files, evidence |
| CISO Assistant (new tool) | [`ciso-assistant-community/`](../ciso-assistant-community/) | Self-hosted GRC platform (run from this folder with `docker compose up -d`, https://localhost:8443), CISO exports and End-to-End GRC Documentation; learning documents and evidence in [`learning/evidence/`](../learning/evidence/) |

## Teach-backs

- [`GRC_Professional_Teach_Back.pptx`](../Status_Updates_and_Teachback/GRC_Professional_Teach_Back.pptx)

## Status updates

- [`Care_Access_Navigator_Sem5_Week1_Status_Update.pptx`](../Status_Updates_and_Teachback/Care_Access_Navigator_Sem5_Week1_Status_Update.pptx)
- [`Care_Access_Navigator_Sem5_Week3.pptx`](../Status_Updates_and_Teachback/Care_Access_Navigator_Sem5_Week3.pptx)

## What is planned this semester

CISO Assistant learning plan ([`learning/evidence/PLAN.md`](../learning/evidence/PLAN.md); tutorial, notes, README, reflection and evidence in [`learning/evidence/`](../learning/evidence/)):

| Week | Plan |
|---|---|
| Oct 28 - Nov 4 | Task 1: install CISO Assistant, load frameworks, model the CareAccess assets |
| Nov 5 - Nov 11 | Task 2: IAM risk register and applied controls |
| Nov 12 - Nov 18 | Task 3: HIPAA assessment, evidence, gaps, exports |
| Nov 19 - Nov 25 | Final exports, README and reflection, screenshots for the demo |

Status 2026-11-05: Tasks 1-3 content is loaded in CISO Assistant (risks R01-R05, 18 controls, 41 evidence items,
25 HIPAA and 15 NIST CSF 2.0 results, exceptions and corrective actions); exports in
[`Care_Access_Navigator/07_GRC/`](../Care_Access_Navigator/07_GRC/).

## Capstone (Care Access Navigator) - final weeks

GRC risk assessment, controls and compliance mapping, evidence/exceptions/remediation and the GRC dashboard (board
weeks 8-11) now run in CISO Assistant; end-to-end testing, portfolio and the 5-minute demo (board week 12, deadline
2026-11-05) are in [`Care_Access_Navigator/09_Portfolio/`](../Care_Access_Navigator/09_Portfolio/).

## Purpose

Proved the capstone works and can be shown to an auditor: incidents handled end to end, and every risk, control and piece of evidence traceable in one GRC system.

## Skills Demonstrated

- Building and auditing a compliance program with real evidence
- Incident handling to NIST SP 800-61, digital forensics and chain of custody
- Learning a new GRC platform on my own and using it as the system of record
- Linking risks, controls, evidence and HIPAA requirements
