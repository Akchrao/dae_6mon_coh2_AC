# Akhila Chennamaneni
### Cybersecurity Portfolio | Aspiring IAM & GRC Analyst | Identity, Risk and Compliance
[GitHub](https://github.com/Akchrao) | [Portfolio](https://akchrao.github.io/dae_6mon_coh2_AC/) | [LinkedIn](https://www.linkedin.com/in/akhila-chennamaneni-228651236)

---

# DAE Final Learning Summary
### DAE 6-Month Cybersecurity Program · Cohort 2 · Capstone: Care Access Navigator

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Repository Structure Overview](#2-repository-structure-overview)
3. [Technologies and Tools](#3-technologies-and-tools)
4. [Capstone Highlights: Care Access Navigator](#4-capstone-highlights-care-access-navigator)
5. [Identity and Access Management](#5-identity-and-access-management)
6. [Governance, Risk and Compliance](#6-governance-risk-and-compliance)
7. [Security Monitoring, SOC and Incident Response](#7-security-monitoring-soc-and-incident-response)
8. [Cloud and Network Security](#8-cloud-and-network-security)
9. [Threat Analysis and Vulnerability Management](#9-threat-analysis-and-vulnerability-management)
10. [Foundations: Programming, Logic and Design](#10-foundations-programming-logic-and-design)
11. [Unix/Linux](#11-unixlinux)
12. [Prompt Engineering and AI](#12-prompt-engineering-and-ai)
13. [Open-Source Contribution](#13-open-source-contribution)
14. [Continuous Learning and Career Development](#14-continuous-learning-and-career-development)
15. [Core Technical Competencies](#15-core-technical-competencies)
16. [Professional Methodologies](#16-professional-methodologies)
17. [Learning Outcomes Summary](#17-learning-outcomes-summary)
18. [Career Readiness](#18-career-readiness)
19. [Competency Metrics](#19-competency-metrics)
20. [Conclusion](#20-conclusion)
21. [Contact](#21-contact)
22. [Repository History](#22-repository-history)

---

## 1. Executive Summary

I came into this program with Salesforce experience, where a big part of my work was deciding who could see which records,
and almost no cybersecurity background. Six months later I have built **Care Access Navigator**: identity and access
management plus governance, risk and compliance for a fictional hospital, HealthLine Regional Medical Center (HRMC).

The project answers one question: **who can access patient data, and can we prove it?** People are managed once in
Microsoft Entra ID, Keycloak turns their job role into access for four healthcare apps, sign-ins are logged and watched,
and every risk, control and piece of evidence is tracked in CISO Assistant. Each course in this repository added one
building block to that capstone, and every claim links to evidence. All people and records are synthetic.

---

## 2. Repository Structure Overview

```
├── Capstone
│   ├── Care_Access_Navigator/                # Capstone workspace (01_Docs … 10_Scripts)
│   └── journey/                              # Real problems solved during the build
│
├── Governance, Risk and Compliance
│   ├── risk_management_1/                    # Risk lifecycle, 6 criteria
│   ├── compliance_1/                         # Compliance program, 5 tasks
│   ├── compliance_2/                         # Advanced compliance, Monte Carlo risk model
│   └── learning/                             # CISO Assistant self-learning project
│
├── Security Operations
│   ├── incident_response_1/                  # 6 IR tasks, one shared lab
│   ├── security_operations_center_1/        # Wazuh SIEM and SOC operations
│   ├── security_monitoring_1/                # Monitoring environment and reporting
│   └── cybersecurity_basics_2/               # Defense, IR, SOC, policy, documentation
│
├── Cloud, Network and Threats
│   ├── cloud_security_1/                     # Microsoft Azure, 6 criteria
│   ├── network_security_1/                   # Network design to incident response, 7 tasks
│   └── cyber_threats_and_vulnerabilities_1/  # Malware, phishing, threat intelligence
│
├── Foundations
│   ├── python_1/                             # MoodBuddy and first programs
│   ├── logic_1/                              # Algorithm and flowchart
│   ├── design_1/   figma_1/                  # Design and Figma
│   ├── design_documentation_1/               # Capstone design document
│   ├── prompt_engineering_1/                 # Prompt engineering with ChatGPT
│   ├── version_control_1/  markdown_activity/  project_moodbuddy/
│   └── unix_1/   unix_2/                     # Linux
│
├── Professional Development
│   ├── contribution/                         # First open-source contribution (merged)
│   ├── Career_Resources/                     # Job description activity, mock interview
│   └── Status_Updates_and_Teachback/         # Every status update and teach-back
│
└── Documentation
    ├── docs/                                 # GitHub Pages portfolio site and ADRs
    └── Semester_2/ … Semester_5/             # What each semester covered
```

---

## 3. Technologies and Tools

### Identity and Access
- Microsoft Entra ID, Keycloak, OpenID Connect federation, MFA (one-time codes), RBAC

### Security Operations
- Wazuh SIEM, MailHog, Volatility 3, dc3dd, tshark / Wireshark, Kali Linux, Nmap, VirusTotal, Social-Engineer Toolkit (SET)

### Governance, Risk and Compliance
- CISO Assistant (risk register, controls, evidence, HIPAA and NIST CSF audits, exceptions, findings)

### Cloud and Infrastructure
- Microsoft Azure (virtual network, network security groups, Bastion, alerts), Docker, Docker Compose, Linux, QEMU

### Development and Documentation
- Python, Bash, JSON, SQLite, Git and GitHub, Markdown, Jekyll / GitHub Pages, Mermaid, Lucidchart, Figma, Monday.com, ChatGPT

### Frameworks and Standards
- HIPAA Security Rule (NIST SP 800-66), NIST CSF 2.0, NIST SP 800-61, NIST RMF, ISO 27005 risk method, MITRE ATT&CK, Zero Trust, defense in depth

---

## 4. Capstone Highlights: Care Access Navigator

[`Care_Access_Navigator/`](Care_Access_Navigator/) · 12 weeks, Aug 17 – Nov 5, 2026

| Area | Result |
|---|---|
| End-to-end tests | **10 / 10** passed, joiner to leaver |
| Access review | **16 / 16** accounts reviewed and signed |
| Sign-in hardening | Control tests passing **57% → 86%** |
| Incident response | Patient-record misuse **detected in 1.3 s, contained 49 s later** |
| HIPAA | 25 access requirements: **17 compliant, 7 partial, 1 non-compliant** |
| GRC record | 5 risks · 18 controls · 43 evidence files with SHA-256 hashes · 19 findings and corrective actions |

**The gap I found:** 12 minutes after a leaver was disabled in Entra ID, the Keycloak copy still worked. I fixed it and
tracked it openly as a High risk ([story](journey/01_leaver_gap.md)).

---

## 5. Identity and Access Management

- **Federation:** Entra ID → Keycloak over OpenID Connect; the job role travels with the sign-in
- **Least privilege:** 7 job roles and groups; each app admits only its approved roles
- **Joiner, mover, leaver:** tested across both systems and automated with `can_iam.py`
- **Sign-in hardening:** MFA for privileged roles, lockout after 10 failures, 12-character passwords
- Evidence: [`Care_Access_Navigator/03_IAM_Lab/`](Care_Access_Navigator/03_IAM_Lab/), [`cloud_security_1/`](cloud_security_1/) (Criterion 4: IAM implementation)

---

## 6. Governance, Risk and Compliance

| Course | Highlights |
|---|---|
| [Risk Management 1](risk_management_1/) | Full risk lifecycle on the capstone's IAM risks with NIST RMF: assessment, qualitative and quantitative evaluation, mitigation, communication, implementation |
| [Compliance 1](compliance_1/) | Compliance fundamentals, program, audit with real read-only evidence, documentation, legal and ethical implementation |
| [Compliance 2](compliance_2/) | HRMC as a multinational group: unified control map, live CISO Assistant sync, audit analytics, **100,000-run Monte Carlo** risk model, KPIs |
| [CISO Assistant learning](learning/) | Self-taught GRC platform: plan, tutorial, notes, reflection and evidence; now the capstone's system of record |

---

## 7. Security Monitoring, SOC and Incident Response

| Course | Highlights |
|---|---|
| [Incident Response 1](incident_response_1/) | Six tasks as one exercise in a shared lab; 3 incidents (IR1-2026-001 to 003); forensics with Volatility 3; chain of custody |
| [Security Operations Center 1](security_operations_center_1/) | Wazuh 4.9.2 SIEM in Docker fed with capstone logs; scenario investigated to a recorded case |
| [Security Monitoring 1](security_monitoring_1/) | Live Linux agent plus synthetic Windows events: **9/9** attack steps detected, **0** false positives at level 10+, median **1.5 s** to alert |
| [Cybersecurity Basics 2](cybersecurity_basics_2/) | Zero Trust and defense in depth, real alerts resolved, SSH hardening, security policy, playbooks and knowledge base |

---

## 8. Cloud and Network Security

| Course | Highlights |
|---|---|
| [Cloud Security 1](cloud_security_1/) | Microsoft Azure: secure network architecture, container image **172 → 0** vulnerabilities, identity federation, HIPAA / NIST CSF mapping, security operations |
| [Network Security 1](network_security_1/) | Star topology with six VLANs, firewall and IDS rules, access rules, then a live capture, scan, attack simulation, alert and response |

---

## 9. Threat Analysis and Vulnerability Management

- [Cyber Threats and Vulnerabilities 1](cyber_threats_and_vulnerabilities_1/): malware analysis of a real AgentTesla sample with VirusTotal and MITRE ATT&CK mapping, a phishing simulation with SET, threat-group research (SilverTerrier, Orangeworm) and a threat intelligence plan

---

## 10. Foundations: Programming, Logic and Design

| Course | Highlights |
|---|---|
| [Python 1](python_1/) | MoodBuddy, my first program: a mood tracker that saves each user's check-ins |
| [Logic 1](logic_1/) | MoodBuddy algorithm and flowchart |
| [Design 1](design_1/) · [Figma 1](figma_1/) | Design work and the MoodBuddy flowchart in Figma |
| [Design Documentation 1](design_documentation_1/) | The capstone design document: problem, goals, algorithm, flowchart, timeline, risks, evaluation |
| [Version Control 1](version_control_1/) · [Markdown](markdown_activity/) · [MoodBuddy deck](project_moodbuddy/) | Git, Markdown and presenting a project |

---

## 11. Unix/Linux

- [Unix 1](unix_1/) and [Unix 2](unix_2/): Linux command line and administration, later used for every lab in this repository

---

## 12. Prompt Engineering and AI

- [Prompt Engineering 1](prompt_engineering_1/): prompt design and iteration with ChatGPT, token counting, catching and correcting an AI hallucination, and verifying sources

---

## 13. Open-Source Contribution

- [`contribution/`](contribution/): my first open-source contribution, a documentation fix for AiEnsured agentest (Issue #174). **Pull request #498 was merged.**

---

## 14. Continuous Learning and Career Development

- [`journey/`](journey/): seven real problems I solved and what each taught me
- [`learning/`](learning/): learning a new GRC tool on my own, start to finish
- [`Career_Resources/`](Career_Resources/): IAM Analyst job description activity and mock interview
- [`Status_Updates_and_Teachback/`](Status_Updates_and_Teachback/): every weekly status update and teach-back (OSI/TCP-IP, Linux, session token hijacking, workload federation, the GRC professional)

---

## 15. Core Technical Competencies

| Domain | Demonstrated Skills |
|---|---|
| Identity and Access Management | Federation, RBAC, least privilege, joiner-mover-leaver, MFA and lockout, access reviews |
| Governance, Risk and Compliance | Risk registers and 5 × 5 scoring, quantitative risk, control mapping, HIPAA and NIST CSF audits, exceptions and corrective actions |
| Security Operations | SIEM setup, detection rules, log analysis, incident handling, digital forensics, chain of custody |
| Cloud and Network Security | Azure network security, segmentation, container hardening, firewall and IDS rules |
| Automation | Python scripts for identity lifecycle, testing, log export and GRC data |

---

## 16. Professional Methodologies

- **Evidence first:** every "done" points to a file, a screenshot or a test result
- **Test the person who should be stopped,** not just the one who should get in
- **Govern gaps openly** as exceptions and findings with owners and due dates
- **Project management:** weekly status updates and a Monday.com board; everything versioned in GitHub

---

## 17. Learning Outcomes Summary

- Access is a lifecycle: it has to follow people when they join, move and leave
- Set up is not the same as working: test it
- If you can't prove it, it isn't protected
- **I learned how to learn:** break a big new topic into small steps, try it hands-on, and keep asking until it makes sense

---

## 18. Career Readiness

- Target role: **IAM Analyst or GRC Analyst**, in any sector
- A complete, evidence-backed capstone that connects identity, monitoring and governance
- My Salesforce background in permissions and requirements, now grounded in security practice
- A merged open-source contribution and a public portfolio

---

## 19. Competency Metrics

| Category | Achievement |
|---|---|
| Courses | 20+ course projects across 5 semesters, each with its own folder and README |
| Capstone | 12 weeks, 10/10 end-to-end tests, 43 evidence files |
| Documentation | About 100 PDF deliverables and 100 Markdown files |
| Framework alignment | HIPAA, NIST CSF 2.0, NIST SP 800-61, NIST RMF, ISO 27005, MITRE ATT&CK |

---

## 20. Conclusion

This repository is the record of six months of going from almost no security background to a working, tested and
documented identity and governance program for a hospital. The common thread is simple: control who has access, test
that the controls really work, and prove it with evidence.

---

## 21. Contact

**Author:** Akhila Chennamaneni
**GitHub:** [Akchrao](https://github.com/Akchrao)
**LinkedIn:** [akhila-chennamaneni](https://www.linkedin.com/in/akhila-chennamaneni-228651236)
**Portfolio:** [akchrao.github.io/dae_6mon_coh2_AC](https://akchrao.github.io/dae_6mon_coh2_AC/)

With thanks to the DAE instructors, mentors and my Cohort 2 classmates.

---

## 22. Repository History

Every course has its own lower-case folder at the top level. `Semester_2/` … `Semester_5/` hold only a README describing
what that semester covered and planned. On 2026-11-03 the courses were grouped under `Semester_N/` folders
([`reorganize_repo.py`](Care_Access_Navigator/10_Scripts/01_Setup/reorganize_repo.py)). On 2026-11-05 they were moved back
to the top level and the status updates and teach-backs were gathered in one folder
([`revert_course_layout.py`](Care_Access_Navigator/10_Scripts/01_Setup/revert_course_layout.py)). Capstone-only folders from
before 2026-11-03 (`capstone_next_steps/`, `Claude outputs/`, `extra/`, `keycloak_EntraID/`,
`care-access-navigator-iam-lab/`) still hold a README pointing to where their files now live in `Care_Access_Navigator/`.
[`CONTINUE_ON_WINDOWS.md`](CONTINUE_ON_WINDOWS.md) explains how to continue this work on the Windows laptop.

---

*This document is the main summary of my DAE Cybersecurity Program portfolio.*
