<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-03-core-soc-solutions.svg" alt="Core SOC Solutions (Module 03) banner" width="100%">
</p>
<!-- /viz:banner -->

# Core SOC Solutions (Module 03)

This section covers the **main technologies a SOC relies on**: EDR, SIEM and SOAR, with hands-on work in Splunk and the Elastic Stack.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introductiontoedrs"><img src="https://cdn-images.tryhackme.com/room-icons/f90bca871d79eae64a3ebebc4e68ab62989c77d93523f3871dc893a1d5706792.6645aa8c024f7893371eb7ac-1753204708163" width="56" alt="Introduction to EDR" title="Introduction to EDR"></a>
  <a href="https://tryhackme.com/room/introtosiem"><img src="https://cdn-images.tryhackme.com/room-icons/introtosiem-1785241446199.png" width="56" alt="Introduction to SIEM" title="Introduction to SIEM"></a>
  <a href="https://tryhackme.com/room/splunk101"><img src="https://cdn-images.tryhackme.com/room-icons/2cc38529b8c7c0fa0207c71dcb8f990c.png" width="56" alt="Splunk: The Basics" title="Splunk: The Basics"></a>
  <a href="https://tryhackme.com/room/investigatingwithelk101"><img src="https://cdn-images.tryhackme.com/room-icons/206122f33d716948bfb0ff1248467d95.png" width="56" alt="Elastic Stack: The Basics" title="Elastic Stack: The Basics"></a>
  <a href="https://tryhackme.com/room/soar"><img src="https://cdn-images.tryhackme.com/room-icons/6645aa8c024f7893371eb7ac-1761832433589" width="56" alt="Introduction to SOAR" title="Introduction to SOAR"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Introduction to EDR")
    n1("Introduction to SIEM")
    n2("Splunk The Basics")
    n3("Elastic Stack The Basics")
    n4("Introduction to SOAR")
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

### 01 — Introduction to EDR  
[`01-Introduction-to-EDR`](./01-Introduction-to-EDR)

- Endpoint telemetry  
- Detection and response  
- Alert investigation  

---

### 02 — Introduction to SIEM  
[`02-Introduction-to-SIEM`](./02-Introduction-to-SIEM)

- Log sources and ingestion  
- Correlation  
- Detection rules  

---

### 03 — Splunk: The Basics  
[`03-Splunk-The-Basics`](./03-Splunk-The-Basics)

- Splunk architecture  
- Data upload  
- SPL searches  

---

### 04 — Elastic Stack: The Basics  
[`04-Elastic-Stack-The-Basics`](./04-Elastic-Stack-The-Basics)

- ELK components  
- KQL  
- Visualisations and dashboards  

---

### 05 — Introduction to SOAR  
[`05-Introduction-to-SOAR`](./05-Introduction-to-SOAR)

- Orchestration and automation  
- Playbooks  
- Threat intelligence workflow  

---

# Key Skills Developed

- Endpoint alert investigation  
- SIEM querying  
- Log visualisation  
- Understanding SOC automation  
