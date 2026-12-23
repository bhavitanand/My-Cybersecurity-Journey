<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-09-windows-security-monitoring.svg" alt="Windows Security Monitoring (Module 09) banner" width="100%">
</p>
<!-- /viz:banner -->

# Windows Security Monitoring (Module 09)

This section covers **detecting attacks on Windows**: the key logs, initial access, discovery and collection, and persistence.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowsloggingforsoc"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1748608724312" width="56" alt="Windows Logging for SOC" title="Windows Logging for SOC"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection1"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1748645184305" width="56" alt="Windows Threat Detection 1" title="Windows Threat Detection 1"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection2"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1749505713793" width="56" alt="Windows Threat Detection 2" title="Windows Threat Detection 2"></a>
  <a href="https://tryhackme.com/room/windowsthreatdetection3"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1750696925605" width="56" alt="Windows Threat Detection 3" title="Windows Threat Detection 3"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Windows Logging for SOC")
    n1("Windows Threat Detection 1")
    n2("Windows Threat Detection 2")
    n3("Windows Threat Detection 3")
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

### 01 — Windows Logging for SOC  
[`01-Windows-Logging-for-SOC`](./01-Windows-Logging-for-SOC)

- Security, Sysmon and PowerShell logs  

---

### 02 — Windows Threat Detection 1  
[`02-Windows-Threat-Detection-1`](./02-Windows-Threat-Detection-1)

- Initial access through RDP, phishing and USB  

---

### 03 — Windows Threat Detection 2  
[`03-Windows-Threat-Detection-2`](./03-Windows-Threat-Detection-2)

- Discovery, collection and tool transfer  

---

### 04 — Windows Threat Detection 3  
[`04-Windows-Threat-Detection-3`](./04-Windows-Threat-Detection-3)

- Command and control, persistence and impact  

---

# Key Skills Developed

- Reading Windows event logs  
- Correlating by Logon ID and Process ID  
- Rebuilding process trees  
- Finding persistence  
- Following an attack chain on a host  
