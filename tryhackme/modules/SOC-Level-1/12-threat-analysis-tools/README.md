<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-12-threat-analysis-tools.svg" alt="Threat Analysis Tools (Module 12) banner" width="100%">
</p>
<!-- /viz:banner -->

# Threat Analysis Tools (Module 12)

This section covers **threat intelligence for triage**: CTI fundamentals, file and hash lookups, IP and domain enrichment, and a pivoting challenge.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cyberthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575216267" width="56" alt="Intro to Cyber Threat Intel" title="Intro to Cyber Threat Intel"></a>
  <a href="https://tryhackme.com/room/fileandhashthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1754051466692" width="56" alt="File and Hash Threat Intel" title="File and Hash Threat Intel"></a>
  <a href="https://tryhackme.com/room/ipanddomainthreatintel"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1780423439712" width="56" alt="IP and Domain Threat Intel" title="IP and Domain Threat Intel"></a>
  <a href="https://tryhackme.com/room/invite-only"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1757474827465" width="56" alt="Invite Only" title="Invite Only"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Intro to Cyber Threat Intel")
    n1("File and Hash Threat Intel")
    n2("IP and Domain Threat Intel")
    n3("Invite Only")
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

### 01 — Intro to Cyber Threat Intel  
[`01-Intro-to-Cyber-Threat-Intel`](./01-Intro-to-Cyber-Threat-Intel)

- CTI classes, lifecycle and standards  

---

### 02 — File and Hash Threat Intel  
[`02-File-and-Hash-Threat-Intel`](./02-File-and-Hash-Threat-Intel)

- Filename heuristics, hashes and sandboxes  

---

### 03 — IP and Domain Threat Intel  
[`03-IP-and-Domain-Threat-Intel`](./03-IP-and-Domain-Threat-Intel)

- DNS, ASN, exposed services and VPN detection  

---

### 04 — Invite Only  
[`04-Invite-Only`](./04-Invite-Only)

- Pivoting from indicators to a campaign  

---

# Key Skills Developed

- Enriching indicators  
- Reading sandbox and lookup reports  
- Profiling attacker infrastructure  
- Pivoting between related artefacts  
