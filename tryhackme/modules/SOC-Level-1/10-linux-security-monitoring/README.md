<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-10-linux-security-monitoring.svg" alt="Linux Security Monitoring (Module 10) banner" width="100%">
</p>
<!-- /viz:banner -->

# Linux Security Monitoring (Module 10)

This section covers **detecting attacks on Linux**: logging, initial access, discovery and cryptomining, and persistence.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757000500308" width="56" alt="Linux Logging for SOC" title="Linux Logging for SOC"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection1"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085920858" width="56" alt="Linux Threat Detection 1" title="Linux Threat Detection 1"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection2"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757085948571" width="56" alt="Linux Threat Detection 2" title="Linux Threat Detection 2"></a>
  <a href="https://tryhackme.com/room/linuxthreatdetection3"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1757950688763" width="56" alt="Linux Threat Detection 3" title="Linux Threat Detection 3"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Linux Logging for SOC")
    n1("Linux Threat Detection 1")
    n2("Linux Threat Detection 2")
    n3("Linux Threat Detection 3")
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

### 01 — Linux Logging for SOC  
[`01-Linux-Logging-for-SOC`](./01-Linux-Logging-for-SOC)

- Text logs, authentication logs and auditd  

---

### 02 — Linux Threat Detection 1  
[`02-Linux-Threat-Detection-1`](./02-Linux-Threat-Detection-1)

- Initial access and process trees  

---

### 03 — Linux Threat Detection 2  
[`03-Linux-Threat-Detection-2`](./03-Linux-Threat-Detection-2)

- Discovery, tool transfer and the Dota3 chain  

---

### 04 — Linux Threat Detection 3  
[`04-Linux-Threat-Detection-3`](./04-Linux-Threat-Detection-3)

- Reverse shells, privilege escalation and persistence  

---

# Key Skills Developed

- Filtering Linux logs  
- Using `ausearch`  
- Building process trees  
- Recognising cryptominer infections  
- Finding persistence  
