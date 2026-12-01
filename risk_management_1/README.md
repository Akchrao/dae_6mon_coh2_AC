# Risk Management 1

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

Risk Management 1 asked for a full risk-management lifecycle: fundamentals, assessment, evaluation, mitigation, communication and implementation. Each of the six rubric criteria was applied to Care Access Navigator, with a focus on identity and access management (IAM) risks around Keycloak, RBAC roles, joiner-mover-leaver (JML) processes, vendor access, monitoring and simulated ePHI. The result is a connected set of documents that share one risk register and one framework vocabulary based on NIST.

## Included Components

| # | Rubric item | Document | What it covers |
|---|---|---|---|
| 1 | Risk Management Fundamentals | [`Care_Access_Navigator_RiskMgmt_1_Criterion_1_Risk_Management_Fundamentals.pdf`](Care_Access_Navigator_RiskMgmt_1_Criterion_1_Risk_Management_Fundamentals.pdf) | Framework choice, applied terminology, governance and HIPAA compliance matrix |
| 2 | Risk Assessment Techniques | [`Care_Access_Navigator_RiskMgmt_1_Criterion_2_Risk_Assessment_Techniques.pdf`](Care_Access_Navigator_RiskMgmt_1_Criterion_2_Risk_Assessment_Techniques.pdf) | Risk identification, 5 x 5 scoring, ALE/EMV and the risk register |
| 3 | Risk Evaluation Methods | [`Care_Access_Navigator_RiskMgmt_1_Criterion_3_Risk_Evaluation_Methods.pdf`](Care_Access_Navigator_RiskMgmt_1_Criterion_3_Risk_Evaluation_Methods.pdf) | Weighted multi-criteria scoring and Business Impact Analysis |
| 4 | Risk Mitigation Planning | [`Care_Access_Navigator_RiskMgmt_1_Criterion_4_Risk_Mitigation_Planning.pdf`](Care_Access_Navigator_RiskMgmt_1_Criterion_4_Risk_Mitigation_Planning.pdf) | Control selection, four treatment strategies, cost-benefit analysis |
| 5 | Risk Communication | [`Care_Access_Navigator_RiskMgmt_1Criterion_5_Risk_Communication.pdf`](Care_Access_Navigator_RiskMgmt_1Criterion_5_Risk_Communication.pdf) | Executive report, stakeholder plan, dashboard, alerting and KPIs |
| 6 | Risk Management Implementation | [`Care_Access_Navigator_RiskMgmt_Criterion_6_Risk_Management_Implementation.pdf`](Care_Access_Navigator_RiskMgmt_Criterion_6_Risk_Management_Implementation.pdf) | Phased program plan, timeline, resources and framework customization |

### 1. Risk Management Fundamentals
The NIST Risk Management Framework (RMF) was selected over ISO 31000 so the course work uses the same vocabulary as the capstone's Week 8 risk assessment and Week 9 compliance mapping. Core terms (asset, threat, vulnerability, control) are grounded in real project elements such as the EHR Simulator, Keycloak and the 7 RBAC roles. A governance table defines roles from IAM Analyst to Program Sponsor with an escalation path for residual High risks, and a HIPAA Security Rule matrix maps safeguards (for example 164.308(a)(1), 164.312(a)(1)) to NIST CSF functions and project evidence.

### 2. Risk Assessment Techniques
A 10-step process defines scope, lists 10 assets and processes (A01-A10), and identifies risks through brainstorming, an IAM/security checklist and SWOT analysis. Risks are scored on a 5 x 5 likelihood-impact matrix with written rationale, and quantitative analysis is shown with ALE (example: $30,000 SLE x 0.5 ARO = $15,000) and EMV. Results go into a master risk register with inherent and residual scores and historical tracking.

### 3. Risk Evaluation Methods
Major risks are re-scored with a weighted model: Financial 20%, Operational 25%, Compliance 35%, Reputation 20%. R04 Privileged account misuse scores highest at 4.80, followed by R03 Credential compromise at 4.55. A Business Impact Analysis sets RTO, RPO and MTD for critical assets; Keycloak IAM (4 hrs RTO, 8 hrs MTD, $25,000) and the EHR Simulator (4 hrs RTO, 8 hrs MTD, $30,000) are the most time-sensitive.

### 4. Risk Mitigation Planning
Controls for risks R01-R05 are selected using the NIST Cybersecurity Framework as the primary structure, with ISO/IEC 27001 concepts as supporting references. All four treatment strategies are shown: mitigate (MFA, least privilege, access reviews), avoid (no real patient data), transfer (hosted platform availability) and accept (low-impact lab limitations). A cost-benefit table rates controls such as privileged-user MFA and quarterly access review as low-cost, high-benefit, and residual risk and control monitoring are defined.

### 5. Risk Communication
An executive risk report summarizes top findings, such as privileged account misuse and credential compromise (Critical inherent, High starter residual), with recommended actions and BIA financial impact. A stakeholder communication plan tailors format, schedule and owner for leadership, managers, IAM, security and HR audiences. The criterion also covers a Tableau dashboard design with drill-downs, Microsoft Sentinel-style threshold alerting and escalation, and a KPI framework with leading and lagging indicators.

### 6. Risk Management Implementation
The earlier work is combined into one program built on a risk register, control matrix, evidence index, exceptions/remediation log and management reporting. Deployment runs in five phases: Foundation, Control Implementation, Assessment and Testing, Remediation, and Monitoring and Reporting, sized for the 12-week project. Activities are assigned to owners, timing and resources, and NIST concepts are customized to the simulated healthcare environment with gap analysis and continuous monitoring.

## Tools and Frameworks

- **Tools:** Keycloak, Microsoft Sentinel (or equivalent SIEM simulation), Tableau, Excel/Word, Monday.com
- **Frameworks / standards:** NIST Risk Management Framework (RMF), NIST Cybersecurity Framework (CSF), NIST control references (for example IA-2(1)), HIPAA Security Rule, ISO/IEC 27001 (supporting), ISO 31000 (considered, not adopted)

## Skills Demonstrated

- Selecting and justifying a risk management framework
- Qualitative (5 x 5 matrix) and quantitative (ALE, EMV) risk analysis
- Building and maintaining a risk register with inherent, residual and historical scores
- Business Impact Analysis (RTO, RPO, MTD) and weighted multi-criteria evaluation
- Control selection, treatment strategy and cost-benefit analysis
- Executive and stakeholder risk communication, dashboard and KPI design
- Phased risk program planning with owners, timelines and resources

## Purpose

This course produced the risk register, evaluation and treatment work that feeds the capstone's risk assessment and compliance mapping milestones. It builds core GRC analyst skills while keeping IAM risks, such as privileged access, stale accounts and vendor access, at the center.

---

Supporting files: none. The folder contains only the six criterion PDFs listed above.
