<!-- viz:banner -->
<p align="center">
  <img src="../../../assets/banners/tryhackme-modules-security-engineer.svg" alt="Security Engineer — TryHackMe Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# Security Engineer — TryHackMe Journey

This section documents my structured progression through the **TryHackMe Security Engineer pathway**, covering governance, hardening, software security and incident management from a security engineering perspective.

The goal of this journey is to build a strong foundation for:

**Security Engineer → Secure Architecture & Development → Incident Response**

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityengineerintro"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574726440" width="40" alt="Security Engineer Intro" title="Security Engineer Intro"></a>
  <a href="https://tryhackme.com/room/securityprinciples"><img src="https://cdn-images.tryhackme.com/room-icons/securityprinciples-1785241452480.png" width="40" alt="Security Principles" title="Security Principles"></a>
  <a href="https://tryhackme.com/room/cryptographyintro"><img src="https://cdn-images.tryhackme.com/room-icons/2140d4d554b437c7fb2e7816c259b4fc.png" width="40" alt="Introduction to Cryptography" title="Introduction to Cryptography"></a>
  <a href="https://tryhackme.com/room/iaaaidm"><img src="https://cdn-images.tryhackme.com/room-icons/81b9e0e4d6507342d44ef87af5e3d480.png" width="40" alt="Identity and Access Management" title="Identity and Access Management"></a>
  <a href="https://tryhackme.com/room/cybergovernanceregulation"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573241625" width="40" alt="Governance &amp; Regulation" title="Governance &amp; Regulation"></a>
  <a href="https://tryhackme.com/room/threatmodelling"><img src="https://cdn-images.tryhackme.com/room-icons/46ad1a67e52a27e679bc0b65f9d6ed8c.png" width="40" alt="Threat Modelling" title="Threat Modelling"></a>
  <a href="https://tryhackme.com/room/seriskmanagement"><img src="https://cdn-images.tryhackme.com/room-icons/1a302ea6dd9e7f4caf267505fe243746.png" width="40" alt="Risk Management" title="Risk Management"></a>
  <a href="https://tryhackme.com/room/vulnerabilitymanagementkj"><img src="https://cdn-images.tryhackme.com/room-icons/92a8d86d38b51d49b38e8acc4cfa4f1a.png" width="40" alt="Vulnerability Management" title="Vulnerability Management"></a>
  <a href="https://tryhackme.com/room/introtosecurityarchitecture"><img src="https://cdn-images.tryhackme.com/room-icons/586c197ba07f9caf94b6ef056632f831.png" width="40" alt="Secure Network Architecture" title="Secure Network Architecture"></a>
  <a href="https://tryhackme.com/room/linuxsystemhardening"><img src="https://cdn-images.tryhackme.com/room-icons/68ab00dd034f022f110e1b2ed098bf7d.png" width="40" alt="Linux System Hardening" title="Linux System Hardening"></a>
  <a href="https://tryhackme.com/room/microsoftwindowshardening"><img src="https://cdn-images.tryhackme.com/room-icons/efef926dddd6aa1e30d6558cfa5968e6.png" width="40" alt="Microsoft Windows Hardening" title="Microsoft Windows Hardening"></a>
  <a href="https://tryhackme.com/room/activedirectoryhardening"><img src="https://cdn-images.tryhackme.com/room-icons/d434ef148eb66deb7fd91f25a685b9ec.png" width="40" alt="Active Directory Hardening" title="Active Directory Hardening"></a>
  <a href="https://tryhackme.com/room/networkdevicehardening"><img src="https://cdn-images.tryhackme.com/room-icons/5c89b6e357a2d77e2327ba5d1a0175af.png" width="40" alt="Network Device Hardening" title="Network Device Hardening"></a>
  <a href="https://tryhackme.com/room/networksecurityprotocols"><img src="https://cdn-images.tryhackme.com/room-icons/847a4406931cf36d675800e1a95eb08f.png" width="40" alt="Network Security Protocols" title="Network Security Protocols"></a>
  <a href="https://tryhackme.com/room/virtualizationandcontainers"><img src="https://cdn-images.tryhackme.com/room-icons/ad84791e77907798bf92424b643d0023.png" width="40" alt="Virtualization and Containers" title="Virtualization and Containers"></a>
  <a href="https://tryhackme.com/room/introductiontocloudsecurityc6"><img src="https://cdn-images.tryhackme.com/room-icons/2d08277a6c26c5d0976de96d0448ea28.png" width="40" alt="Intro to Cloud Security" title="Intro to Cloud Security"></a>
  <a href="https://tryhackme.com/room/auditingandmonitoringse"><img src="https://cdn-images.tryhackme.com/room-icons/ca550911acf37ebb20e32c68b39d00da.svg" width="40" alt="Auditing and Monitoring" title="Auditing and Monitoring"></a>
  <a href="https://tryhackme.com/room/owaspapisecuritytop105w"><img src="https://cdn-images.tryhackme.com/room-icons/74be0ffb2200053145ccadac85dd24c5.png" width="40" alt="OWASP API Security Top 10 - 1" title="OWASP API Security Top 10 - 1"></a>
  <a href="https://tryhackme.com/room/owaspapisecuritytop10d0"><img src="https://cdn-images.tryhackme.com/room-icons/7a45f6ff36f59b4874143d01faa98e41.png" width="40" alt="OWASP API Security Top 10 - 2" title="OWASP API Security Top 10 - 2"></a>
  <a href="https://tryhackme.com/room/securesdlc"><img src="https://cdn-images.tryhackme.com/room-icons/dc3dd894bab489096b17750748245e2d.png" width="40" alt="SSDLC" title="SSDLC"></a>
  <a href="https://tryhackme.com/room/sast"><img src="https://cdn-images.tryhackme.com/room-icons/9b89e67fb13cc41756d0e82146dc557c.png" width="40" alt="SAST" title="SAST"></a>
  <a href="https://tryhackme.com/room/dastzap"><img src="https://cdn-images.tryhackme.com/room-icons/0899da92c1cb051bd69fdd0d6a2b1c61.png" width="40" alt="DAST" title="DAST"></a>
  <a href="https://tryhackme.com/room/weaponizingvulnerabilities"><img src="https://cdn-images.tryhackme.com/room-icons/1f60416e9819c99a9ccd7256153e8278.png" width="40" alt="Weaponizing Vulnerabilities" title="Weaponizing Vulnerabilities"></a>
  <a href="https://tryhackme.com/room/introductiontodevsecops"><img src="https://cdn-images.tryhackme.com/room-icons/00050c31a2b84443dcc58d4513939515.png" width="40" alt="Introduction to DevSecOps" title="Introduction to DevSecOps"></a>
  <a href="https://tryhackme.com/room/codeanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/2e9eabce2b052b3da2df535ff2636225.png" width="40" alt="Mother&#x27;s Secret" title="Mother&#x27;s Secret"></a>
  <a href="https://tryhackme.com/room/traverse"><img src="https://cdn-images.tryhackme.com/room-icons/d2c1e819d8409b3bee8e15c688a3f088.png" width="40" alt="Traverse" title="Traverse"></a>
  <a href="https://tryhackme.com/room/noscoperce"><img src="https://cdn-images.tryhackme.com/room-icons/6989b1062386d3517f652edd-1782884000178" width="40" alt="NoScope: Finding RCE" title="NoScope: Finding RCE"></a>
  <a href="https://tryhackme.com/room/introtoirandim"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575356329" width="40" alt="Intro to IR and IM" title="Intro to IR and IM"></a>
  <a href="https://tryhackme.com/room/loggingforaccountability"><img src="https://cdn-images.tryhackme.com/room-icons/1e07bbed004efd8d5c601ebf74f989fa.png" width="40" alt="Logging for Accountability" title="Logging for Accountability"></a>
  <a href="https://tryhackme.com/room/becomingafirstresponder"><img src="https://cdn-images.tryhackme.com/room-icons/50af11745cfcedd8e37ab1cf1e1cb6b2.svg" width="40" alt="Becoming a First Responder" title="Becoming a First Responder"></a>
  <a href="https://tryhackme.com/room/cybercrisismanagement"><img src="https://cdn-images.tryhackme.com/room-icons/d6cf7fbc786f9b4b32863e1fcba28fc4.svg" width="40" alt="Cyber Crisis Management" title="Cyber Crisis Management"></a>
</p>
<!-- /viz:icons -->

---

# Overview

This pathway takes a learner from security engineering fundamentals through to managing a live crisis, covering:

- The security engineer role and core principles
- Cryptography and identity and access management
- Governance, threat modelling, risk and vulnerability management
- Network and system hardening across Linux, Windows, AD and cloud
- Secure software development, API security and testing
- Incident response, logging and crisis management

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Introduction to Security Engineering")
    n1("Threats and Risks")
    n2("Network and System Security")
    n3("Software Security")
    n4("Managing Incidents")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Introduction To Security Engineering
[`01-introduction-to-security-engineering`](./01-introduction-to-security-engineering)

- The engineer's role and responsibilities
- Security principles, CIA/DAD and security models
- Cryptography fundamentals
- Identity and access management

---

### 02 — Threats And Risks
[`02-threats-and-risks`](./02-threats-and-risks)

- Governance and regulation
- Threat modelling frameworks
- Risk management
- Vulnerability management

---

### 03 — Network And System Security
[`03-network-and-system-security`](./03-network-and-system-security)

- Secure network architecture
- Linux, Windows and Active Directory hardening
- Network device hardening and secure protocols
- Virtualization, cloud security, auditing and monitoring

---

### 04 — Software Security
[`04-software-security`](./04-software-security)

- OWASP API Security Top 10
- Secure SDLC, SAST and DAST
- Exploit weaponization and DevSecOps
- Applied code analysis challenges

---

### 05 — Managing Incidents
[`05-managing-incidents`](./05-managing-incidents)

- Incident response vs incident management
- Logging for accountability
- Becoming a first responder
- Cyber crisis management

---

### 06 — OWASP Top 10 (2025)
Already written up under Cyber Security 101:

- [OWASP Top 10 2025 writeups](../Cyber-Security-101/14-owasp-top-10-2025)

---

# Key Skills Developed

### Security Engineering Fundamentals

- Applying CIA, DAD and formal security models
- Symmetric/asymmetric cryptography, hashing and PKI
- Identity, authentication, authorisation and access control models

---

### Governance & Risk

- Mapping controls to GRC frameworks and standards
- Modelling threats with ATT&CK, DREAD, STRIDE and PASTA
- Quantifying and responding to risk
- Running a vulnerability management lifecycle

---

### Network & System Hardening

- Designing segmented, zoned network architecture
- Hardening Linux, Windows, Active Directory and network devices
- Securing virtualization, containers and cloud deployments
- Auditing and monitoring for compliance

---

### Software Security

- Testing APIs against the OWASP API Security Top 10
- Building security into the SDLC
- Static and dynamic application security testing
- Chaining vulnerabilities and DevSecOps culture

---

### Incident Management

- Running the NIST incident response lifecycle
- Logging and correlating evidence for accountability
- Preserving evidence as a first responder
- Participating in cyber crisis management

---

# Tools & Technologies

- OpenSSL, GnuPG
- iptables, nftables, ufw, VyOS
- Greenbone/OpenVAS, MITRE ATT&CK Navigator
- Talend API Tester, Psalm, Semgrep, OWASP ZAP
- Docker, Kubernetes
- Splunk, auditd, Windows Event Viewer

---

# Learning Approach

This journey is built around:

- **Concept → Practice → Documentation**
- Hands-on labs (TryHackMe)
- Structured GitHub writeups
- Focus on **real-world relevance**

---

# Career Alignment

This pathway is intentionally aligned with:

- **Security Engineer**
- **Application & Infrastructure Security**
- **Incident Response & Crisis Management**
