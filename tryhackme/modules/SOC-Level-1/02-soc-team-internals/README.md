<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-02-soc-team-internals.svg" alt="SOC Team Internals (Module 02) banner" width="100%">
</p>
<!-- /viz:banner -->

# SOC Team Internals (Module 02)

This section covers **how a SOC actually works**: handling alerts, reporting them, finding context and measuring performance.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/socl1alerttriage"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1744124438599" width="56" alt="SOC L1 Alert Triage" title="SOC L1 Alert Triage"></a>
  <a href="https://tryhackme.com/room/socl1alertreporting"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743518414935" width="56" alt="SOC L1 Alert Reporting" title="SOC L1 Alert Reporting"></a>
  <a href="https://tryhackme.com/room/socworkbookslookups"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743518808955" width="56" alt="SOC Workbooks and Lookups" title="SOC Workbooks and Lookups"></a>
  <a href="https://tryhackme.com/room/socmetricsobjectives"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1743519663017" width="56" alt="SOC Metrics and Objectives" title="SOC Metrics and Objectives"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("SOC L1 Alert Triage")
    n1("SOC L1 Alert Reporting")
    n2("SOC Workbooks and Lookups")
    n3("SOC Metrics and Objectives")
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

### 01 — SOC L1 Alert Triage  
[`01-SOC-L1-Alert-Triage`](./01-SOC-L1-Alert-Triage)

- Alert properties  
- Prioritisation  
- Triage workflow  

---

### 02 — SOC L1 Alert Reporting  
[`02-SOC-L1-Alert-Reporting`](./02-SOC-L1-Alert-Reporting)

- Five Ws reports  
- Escalation to L2  
- SOC communication  

---

### 03 — SOC Workbooks and Lookups  
[`03-SOC-Workbooks-and-Lookups`](./03-SOC-Workbooks-and-Lookups)

- Identity and asset inventories  
- Network diagrams  
- Investigation playbooks  

---

### 04 — SOC Metrics and Objectives  
[`04-SOC-Metrics-and-Objectives`](./04-SOC-Metrics-and-Objectives)

- False Positive and detection rates  
- MTTD, MTTA, MTTR  
- Improving SOC performance  

---

# Key Skills Developed

- Alert triage and prioritisation  
- Reporting and escalation  
- Context enrichment  
- Understanding SOC metrics  
