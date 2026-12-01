# Cloud Security 1

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

Cloud Security 1 asked for hands-on proof of cloud security across six rubric criteria: fundamentals and shared responsibility, secure network architecture, infrastructure and container protection, identity federation, compliance governance, and security operations with incident response. Everything was built on Microsoft Azure (resource group `rg-cloudsec1-can`) as a cloud extension of the Care Access Navigator capstone. Where the rubric named AWS services, the native Azure equivalent was implemented and mapped. Each criterion is delivered as one evidence PDF with screenshots, test results and a HIPAA Security Rule / NIST CSF 2.0 mapping.

## Included Components

| # | Rubric item | Document | What it covers |
|---|---|---|---|
| 1 | Cloud Security Fundamentals & Shared Responsibility | [`Care_Access_Navigator_Cloudsecurity1_Criterion_1_Cloudsecurity_Fundamentals_Shared_Responsibilities.pdf`](Care_Access_Navigator_Cloudsecurity1_Criterion_1_Cloudsecurity_Fundamentals_Shared_Responsibilities.pdf) | Data classification tiers, shared responsibility model, five-risk cloud risk assessment |
| 2 | Cloud Architecture Design & Security Patterns | [`Care_Access_Navigator_Cloudsecurity1_Criterion_2_Cloud_Architecture_Design_Security_Patterns.pdf`](Care_Access_Navigator_Cloudsecurity1_Criterion_2_Cloud_Architecture_Design_Security_Patterns.pdf) | Three-tier VNet, Bastion host, zero-trust NSG micro-segmentation |
| 3 | Cloud Infrastructure Security & Container Protection | [`Care_Access_Navigator_CloudSec1_Criterion_3_Infrastructure_Container_Security.pdf`](Care_Access_Navigator_CloudSec1_Criterion_3_Infrastructure_Container_Security.pdf) | VM hardening, Docker + Trivy container security, serverless function isolation |
| 4 | Identity & Access Management Implementation | [`Care_Access_Navigator_CloudSec1_Criterion_4_IAM_Implementation.pdf`](Care_Access_Navigator_CloudSec1_Criterion_4_IAM_Implementation.pdf) | Keycloak to Microsoft Entra ID OIDC federation with RBAC role mapping |
| 5 | Cloud Compliance & Governance Controls | [`Care_Access_Navigator_CloudSec1_Criterion_5_Compliance_Governance.pdf`](Care_Access_Navigator_CloudSec1_Criterion_5_Compliance_Governance.pdf) | HIPAA checklist and gap analysis, management groups, Deny policies, mandatory tagging |
| 6 | Cloud Security Operations & Incident Response | [`Care_Access_Navigator_CloudSec1_Criterion_6_Security_Operations_Incident_Response.pdf`](Care_Access_Navigator_CloudSec1_Criterion_6_Security_Operations_Incident_Response.pdf) | Centralized logging, flow logs, alerting, Defender for Cloud, dashboard, tested IR playbook |

### 1. Cloud Security Fundamentals & Shared Responsibility
Defines a four-tier data classification model (Public, Internal, Confidential, Restricted/simulated ePHI) mapped to real CAN data, with the Azure Blob container `cloudsec1-evidence` held at the Restricted tier (private access, versioning, soft delete, encryption). Applies the shared responsibility model to an IaaS VM, PaaS Azure Functions and SaaS tools from the project. Includes a five-risk cloud risk assessment (CR-01 to CR-05) scored Likelihood x Impact, also delivered as a spreadsheet.

### 2. Cloud Architecture Design & Security Patterns
Built `can-vnet-cloudsec1` (10.20.0.0/16) in East US with public, app and data subnets plus `AzureBastionSubnet`, each with its own NSG and an allow-chain of 443 to 8080 to 5432. Two patterns were implemented: Azure Bastion (Basic tier) and zero-trust NSG micro-segmentation. A private Azure Container Instance (10.20.2.4, no public IP) proved the design end to end. Genuine issues (a single-VNet adaptation, an availability-zone validation error, VM quota) are documented.

### 3. Cloud Infrastructure Security & Container Protection
Hardened an Ubuntu 24.04 Trusted Launch VM with Azure-managed patching, unattended-upgrades, NSG + ufw, key-only SSH and fail2ban. Rebuilt the CAN EHR simulator container on a digest-pinned Chainguard base running as non-root, with hardened Docker runtime settings; Trivy vulnerabilities went from 172 to 0 with 0 misconfigurations. An Azure Function (Flex Consumption) uses a user-assigned managed identity with one least-privilege role, no shared keys, VNet integration and IP restrictions. Every control has a passing negative test.

### 4. Identity & Access Management Implementation
Configured Microsoft Entra ID as an OpenID Connect identity provider (alias `entra-id`) in the Keycloak 26.0 realm `care-access-navigator`. Federated login was tested end to end, attribute mappers were confirmed, and a Hardcoded Role mapper (Force sync) assigns the `security-analyst` CAN role on login. A genuine mapper configuration error was found, fixed and re-tested.

### 5. Cloud Compliance & Governance Controls
Mapped 22 HIPAA Security Rule controls to CAN's real configuration with a NIST CSF 2.0 crosswalk (7 Met, 8 Partial, 7 Gap) and a 13-action remediation plan. Built a management-group hierarchy (`mg-can`, `mg-can-workloads`, `mg-can-sandbox`) with 7 Deny guardrails (7 of 7 violations blocked) and mandatory Owner, Environment and DataClassification tags (24/24 assets remediated). The built-in HITRUST/HIPAA initiative runs audit-only for automated compliance checking; all controls used free Azure features.

### 6. Cloud Security Operations & Incident Response
Streamed all eight Activity Log categories and VM auth syslog into Log Analytics, enabled VNet flow logs with Traffic Analytics on both VNets, and set 7 activity-log alerts plus an SSH brute-force alert to email. Microsoft Defender for Cloud (Servers P2, Resource Manager, Storage) detected a real malware upload in about 20 seconds. An Azure Workbook dashboard shows key metrics, and a NIST 800-61-aligned playbook was tested on live incident INC-20261008-01: contained in 11 min 45 s and recovered in 14 min.

## Tools and Frameworks

- **Tools:** Microsoft Azure (VNets, NSGs, Azure Bastion, Container Instances, Virtual Machines, Azure Functions, Blob Storage, Azure Policy, Management Groups, Log Analytics, Azure Monitor and Azure Monitor Agent, Network Watcher, Azure Workbooks, Microsoft Defender for Cloud), Microsoft Entra ID, Keycloak, Docker, Trivy, Chainguard/Wolfi base image, gunicorn, ufw, fail2ban, unattended-upgrades
- **Frameworks / standards:** HIPAA Security Rule (45 CFR 164.308-164.312), NIST CSF 2.0, HITRUST/HIPAA built-in initiative, NIST SP 800-61, OpenID Connect, CycloneDX SBOM

## Skills Demonstrated

- Data classification and shared responsibility analysis for a healthcare workload
- Secure network design with segmentation, Bastion access and private-only resources
- VM, container and serverless hardening verified with negative tests
- Identity federation (OIDC) and automatic least-privilege role assignment
- Policy-as-code governance, mandatory tagging and HIPAA gap analysis
- Centralized logging, alerting, threat detection and live incident response
- Working under a strict cost constraint and documenting real issues openly

## Purpose

This course extends the Care Access Navigator IAM and GRC design into the cloud, producing controls, risks and compliance mappings that feed the capstone's IAM, risk assessment and Week 9 Controls & Compliance Mapping work, in support of an IAM + GRC analyst career goal.

Note: the Azure resources were deleted and the subscription cancelled on 2026-12-01 after the course; the PDFs and screenshots here are the record of the build.

---

Supporting files:

- [`can-ehr-container/`](can-ehr-container/) - EHR simulator app with baseline and hardened Dockerfiles, secure compose file and Trivy reports (Criterion 3)
- [`can-ehr-serverless/`](can-ehr-serverless/) - Azure Function code and security test evidence (Criterion 3)
- [`can-vm-hardening/`](can-vm-hardening/) - `harden.sh` and before/after, patching and SSH negative-test evidence (Criterion 3)
- [`keycloak-entra-role-fix/`](keycloak-entra-role-fix/) - backups of the Keycloak Entra mappers and federated user taken during the role-mapper fix (Criterion 4)
- [`can-governance/`](can-governance/) - Azure Policy definitions, HIPAA checklist data and enforcement/tagging evidence (Criterion 5)
- [`can-secops/`](can-secops/) - IR playbook, data collection rule and workbook config, and incident evidence logs (Criterion 6)
- [`pdf-build/`](pdf-build/) - Python scripts and data used to regenerate the evidence PDFs
- [`Care_Access_Navigator_Cloud_Risk_Assessment.xlsx`](Care_Access_Navigator_Cloud_Risk_Assessment.xlsx) - five-risk cloud risk assessment with live formulas (Criterion 1)
- [`Care_Access_Navigator_CloudSec1_Criterion_5_HIPAA_Compliance_Checklist.xlsx`](Care_Access_Navigator_CloudSec1_Criterion_5_HIPAA_Compliance_Checklist.xlsx) - HIPAA compliance checklist and gap analysis (Criterion 5)
- 46 `.png` screenshots in this folder - Azure portal, Keycloak and test evidence embedded in the criterion PDFs
