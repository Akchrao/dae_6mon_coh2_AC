# Network Security 1

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · applied to the capstone
> **Care Access Navigator** for HealthLine Regional Medical Center (HRMC, a fictional hospital; synthetic data only).

## Overview

The course asked for seven network security rubric items, from topology design through monitoring and incident response. Tasks 1-5 are delivered as an implementation plan and progress report written at capstone Week 2, Day 1: designs are finalized for the topology and addressing, and the remaining controls are drafted and scheduled against the 12-week milestone plan. Tasks 6-7 are a live practical demonstration run on 2026-09-08 against a disposable single-host stand-in for the Keycloak token endpoint.

## Included Components

| # | Rubric item | Document | What it covers |
|---|---|---|---|
| 1 | Understand and Implement Network Topologies | [`CAN_Network_Security_tasks_1_to_5.pdf`](CAN_Network_Security_tasks_1_to_5.pdf) | Star-topology LAN with six functional VLANs |
| 2 | Design Network Protocols and Architectures | [`CAN_Network_Security_tasks_1_to_5.pdf`](CAN_Network_Security_tasks_1_to_5.pdf) | OSI/TCP-IP model for Keycloak, IAM subnetting, secure architecture |
| 3 | Implement Network Security Fundamentals | [`CAN_Network_Security_tasks_1_to_5.pdf`](CAN_Network_Security_tasks_1_to_5.pdf) | Draft iptables firewall rules and Suricata IDS/IPS signatures |
| 4 | Implement Access Control Measures | [`CAN_Network_Security_tasks_1_to_5.pdf`](CAN_Network_Security_tasks_1_to_5.pdf) | Inter-VLAN ACLs and Keycloak RBAC role model |
| 5 | Secure Wireless Networks | [`CAN_Network_Security_tasks_1_to_5.pdf`](CAN_Network_Security_tasks_1_to_5.pdf) | WPA3-Enterprise with 802.1X/EAP-TLS and WIPS |
| 6 | Utilize Network Security Tools | [`CAN_Network_Security_Assignment_task6_task7.pdf`](CAN_Network_Security_Assignment_task6_task7.pdf) | Live packet capture, Nmap scan and Hydra test |
| 7 | Monitor and Respond to Network Security Events | [`CAN_Network_Security_Assignment_task6_task7.pdf`](CAN_Network_Security_Assignment_task6_task7.pdf) | Brute-force detection rule and NIST IR lifecycle log |

### 1. Understand and Implement Network Topologies
A single simulated site is designed as a star-topology LAN: a core switch, an edge firewall/router, and one VLAN per zone (DMZ, Management, IAM, Applications, Monitoring, GRC/Reporting). The design is complete and the VLAN build-out was scheduled for Week 2, with five planned build-out tasks including a test syslog message to the Monitoring VLAN.

### 2. Design Network Protocols and Architectures
The Keycloak IAM server is mapped across the OSI 7-layer and TCP/IP 4-layer models (HTTPS, OIDC/SAML, LDAP(S), TLS 1.2/1.3, TCP 443/8443, 802.1Q, 802.1X). The IAM VLAN is subnetted to 10.10.20.0/27 (30 usable hosts, broadcast 10.10.20.31), with Keycloak planned at 10.10.20.10 and 10.10.20.32/27 reserved for growth. The target architecture adds IDS/IPS, IPsec/TLS VPN, a DMZ reverse proxy/WAF, MFA and mTLS at Keycloak, and encrypted syslog to the SIEM.

### 3. Implement Network Security Fundamentals
Planned for Weeks 5-6. Draft iptables rules allow only port 8443 from the App VLAN to Keycloak, then default-deny and log all other traffic into the IAM VLAN. A Suricata signature (sid 1000001) alerts on 5 HTTP 401 responses in 60 seconds, and an IPS drop rule (sid 1000002) with a 1800-second dynamic block is planned once IDS mode is validated.

### 4. Implement Access Control Measures
Planned for Week 3. A five-rule ACL table permits only required flows (OIDC/SAML callback, portal login redirect, syslog on 6514/tcp, admin access on 22/443 with 802.1X) and ends with a default deny and log to the IAM tier. RBAC in Keycloak uses seven roles (Clinician, Nurse, Billing, HR, IT Support, Security Analyst, Vendor), with RBAC chosen over DAC and MAC. The first test role, `can-clinician-standard`, gets EHR Simulator access only, MFA, and a 15-minute idle timeout.

### 5. Secure Wireless Networks
Planned for Week 5. The `CAN-Clinical-WiFi` network uses WPA3-Enterprise with 802.1X/EAP-TLS, management frame protection, and dynamic assignment to Application VLAN 30. A WIPS design alerts on rogue access points with unknown BSSIDs and on more than 10 deauthentication frames per client in five seconds.

### 6. Utilize Network Security Tools
A small Flask app imitated the Keycloak token endpoint on 127.0.0.1. tcpdump and tshark captured one valid (200 OK) and one invalid (401) login, showing the plaintext credential exposure that justifies TLS. Nmap with version detection and vuln scripts found no CVE matches but fingerprinted an exposed development server (Werkzeug/3.1.8 Python/3.11.15). Hydra recovered the test password from a 10-entry wordlist in under a second because the account had no lockout or MFA.

### 7. Monitor and Respond to Network Security Events
A correlation rule (`monitor.py`, a stand-in for a Wazuh/Sentinel rule) parsed 10 auth events and raised a HIGH brute-force alert for 5 failed logins within 30 seconds. The response is logged through the NIST IR lifecycle (identification, containment, eradication, recovery, lessons learned), ending with MFA and a lockout policy of 5 attempts with a 15-minute cool-down. An evidence map links each artifact to its rubric line item.

## Tools and Frameworks

- **Tools:** Keycloak, iptables, Suricata, hostapd-style configuration, tcpdump, tshark/Wireshark, Nmap, Hydra, Flask, a custom correlation script (`monitor.py`) standing in for Wazuh/Sentinel
- **Frameworks / standards:** OSI and TCP/IP models, RBAC (compared with DAC and MAC), least privilege, WPA3-Enterprise, IEEE 802.1X/EAP-TLS, 802.1Q, TLS 1.2/1.3, OIDC/SAML, NIST incident response lifecycle

## Skills Demonstrated

- Network topology and VLAN segmentation design
- IPv4 subnetting and protocol mapping across OSI layers
- Firewall, IDS and IPS rule writing
- ACL and role-based access control design
- Enterprise wireless security design
- Packet capture, vulnerability scanning and credential attack testing
- Detection rule logic and incident response documentation

## Purpose

This course defines the network foundation that the capstone's IAM and GRC work sits on, centered on protecting the Keycloak identity provider. It supports the IAM + GRC analyst goal by tying segmentation, access control and monitoring directly to identity controls such as MFA, RBAC and account lockout.

---

Supporting files: none. The folder contains only the two PDFs listed above.
