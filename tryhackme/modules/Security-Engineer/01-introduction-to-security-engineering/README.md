<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-security-engineer-01-introduction-to-security-engineering.svg" alt="Introduction to Security Engineering (Module 01) banner" width="100%">
</p>
<!-- /viz:banner -->

# Introduction to Security Engineering (Module 01)

This section covers **the foundations of security engineering**: the role, security principles, cryptography and identity and access management.

It is part of my structured **TryHackMe Security Engineer journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securityengineerintro"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574726440" width="56" alt="Security Engineer Intro" title="Security Engineer Intro"></a>
  <a href="https://tryhackme.com/room/securityprinciples"><img src="https://cdn-images.tryhackme.com/room-icons/securityprinciples-1785241452480.png" width="56" alt="Security Principles" title="Security Principles"></a>
  <a href="https://tryhackme.com/room/cryptographyintro"><img src="https://cdn-images.tryhackme.com/room-icons/2140d4d554b437c7fb2e7816c259b4fc.png" width="56" alt="Introduction to Cryptography" title="Introduction to Cryptography"></a>
  <a href="https://tryhackme.com/room/iaaaidm"><img src="https://cdn-images.tryhackme.com/room-icons/81b9e0e4d6507342d44ef87af5e3d480.png" width="56" alt="Identity and Access Management" title="Identity and Access Management"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Security Engineer Intro")
    n1("Security Principles")
    n2("Introduction to Cryptography")
    n3("Identity and Access Management")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Security Engineer Intro  
[`01-Security-Engineer-Intro`](./01-Security-Engineer-Intro)

- Role, responsibilities and continuous improvement  

---

### 02 — Security Principles  
[`02-Security-Principles`](./02-Security-Principles)

- CIA, DAD, security models and ISO/IEC 19249  

---

### 03 — Introduction to Cryptography  
[`03-Introduction-to-Cryptography`](./03-Introduction-to-Cryptography)

- Symmetric and asymmetric encryption, hashing, PKI and password storage  

---

### 04 — Identity and Access Management  
[`04-Identity-and-Access-Management`](./04-Identity-and-Access-Management)

- IAAA, access control models and single sign-on  

---

# Key Skills Developed

- Reasoning about risk and business trade-offs  
- Applying CIA and security models  
- Using gpg and openssl  
- Separating authentication from authorisation  
