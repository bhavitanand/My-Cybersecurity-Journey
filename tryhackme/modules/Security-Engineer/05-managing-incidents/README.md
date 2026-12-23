<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-security-engineer-05-managing-incidents.svg" alt="Managing Incidents (Module 05) banner" width="100%">
</p>
<!-- /viz:banner -->

# Managing Incidents (Module 05)

This section covers **responding to and managing incidents**: incident response versus management, logging for accountability, first response and crisis management.

It is part of my structured **TryHackMe Security Engineer journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtoirandim"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575356329" width="56" alt="Intro to IR and IM" title="Intro to IR and IM"></a>
  <a href="https://tryhackme.com/room/loggingforaccountability"><img src="https://cdn-images.tryhackme.com/room-icons/1e07bbed004efd8d5c601ebf74f989fa.png" width="56" alt="Logging for Accountability" title="Logging for Accountability"></a>
  <a href="https://tryhackme.com/room/becomingafirstresponder"><img src="https://cdn-images.tryhackme.com/room-icons/50af11745cfcedd8e37ab1cf1e1cb6b2.svg" width="56" alt="Becoming a First Responder" title="Becoming a First Responder"></a>
  <a href="https://tryhackme.com/room/cybercrisismanagement"><img src="https://cdn-images.tryhackme.com/room-icons/d6cf7fbc786f9b4b32863e1fcba28fc4.svg" width="56" alt="Cyber Crisis Management" title="Cyber Crisis Management"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Intro to IR and IM")
    n1("Logging for Accountability")
    n2("Becoming a First Responder")
    n3("Cyber Crisis Management")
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

### 01 — Intro to IR and IM  
[`01-Intro-to-IR-and-IM`](./01-Intro-to-IR-and-IM)

- Incident response vs incident management, levels, roles and the NIST lifecycle  

---

### 02 — Logging for Accountability  
[`02-Logging-for-Accountability`](./02-Logging-for-Accountability)

- Non-repudiation, SIEM ingestion, storage and correlation  

---

### 03 — Becoming a First Responder  
[`03-Becoming-a-First-Responder`](./03-Becoming-a-First-Responder)

- Evidence preservation, escalation, containment and BCP  

---

### 04 — Cyber Crisis Management  
[`04-Cyber-Crisis-Management`](./04-Cyber-Crisis-Management)

- CMT roles, the Golden Hour and the crisis process  

---

# Key Skills Developed

- Separating incident response from incident management  
- Correlating log sources for accountability  
- Preserving evidence by order of volatility  
- Running the Golden Hour and the CMT cycle  
