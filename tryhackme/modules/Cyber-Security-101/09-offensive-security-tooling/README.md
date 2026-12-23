<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-09-offensive-security-tooling.svg" alt="Offensive Security Tooling (Module 09) banner" width="100%">
</p>
<!-- /viz:banner -->

# Offensive Security Tooling (Module 09)

This section focuses on **practical offensive tools used in real-world attacks**, helping understand attacker techniques and workflows.

It supports building a **defensive mindset by understanding offensive capabilities**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/hydra"><img src="https://cdn-images.tryhackme.com/room-icons/69208399c3fe8b0416103c51e291e117.png" width="56" alt="Hydra" title="Hydra"></a>
  <a href="https://tryhackme.com/room/gobusterthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773339394962-gobusterthebasics.png" width="56" alt="Gobuster: The Basics" title="Gobuster: The Basics"></a>
  <a href="https://tryhackme.com/room/shellsoverview"><img src="https://cdn-images.tryhackme.com/room-icons/shellsoverview-1785241452680.png" width="56" alt="Shells Overview" title="Shells Overview"></a>
  <a href="https://tryhackme.com/room/sqlmapthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/sqlmapthebasics-1785241453342.png" width="56" alt="SQLMap: The Basics" title="SQLMap: The Basics"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Hydra")
    n1("Gobuster The Basics")
    n2("Shells Overview")
    n3("SQLMap — The Basics")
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

### 01 — Hydra  
[`01-Hydra`](./01-Hydra)

- Brute-force attacks  
- Credential spraying  
- Service-based authentication attacks  

---

### 02 — Gobuster: The Basics  
[`02-Gobuster-The-Basics`](./02-Gobuster-The-Basics)

- Directory and file enumeration  
- Subdomain discovery  
- Wordlist-based attacks  

---

### 03 — Shells Overview  
[`03-Shells-Overview`](./03-Shells-Overview)

- Reverse vs bind shells  
- Payload delivery  
- Shell stabilization  

---

### 04 — SQLMap: The Basics  
[`04-SQLMap-The-Basics`](./04-SQLMap-The-Basics)

- Automated SQL injection  
- Database enumeration  
- Data extraction  

---

# Key Skills Developed

- Brute-force attack techniques  
- Enumeration strategies  
- Shell handling and access control  
- Automated exploitation tools  
- Understanding attacker tooling  
