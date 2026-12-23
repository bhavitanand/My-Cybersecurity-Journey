<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-07-network-security-monitoring.svg" alt="Network Security Monitoring (Module 07) banner" width="100%">
</p>
<!-- /viz:banner -->

# Network Security Monitoring (Module 07)

This section covers **monitoring a network for attacks**: perimeter logs, scanning, exfiltration, MITM and IDS.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networksecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1758766484482" width="56" alt="Network Security Essentials" title="Network Security Essentials"></a>
  <a href="https://tryhackme.com/room/networkdiscoverydetection"><img src="https://cdn-images.tryhackme.com/room-icons/61306d87a330ed00419e22e7-1757355846285" width="56" alt="Network Discovery Detection" title="Network Discovery Detection"></a>
  <a href="https://tryhackme.com/room/dataexfildetection"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1759389377011" width="56" alt="Data Exfiltration Detection" title="Data Exfiltration Detection"></a>
  <a href="https://tryhackme.com/room/mitmdetection"><img src="https://cdn-images.tryhackme.com/room-icons/5e8dd9a4a45e18443162feab-1759866279169" width="56" alt="Man-in-the-Middle Detection" title="Man-in-the-Middle Detection"></a>
  <a href="https://tryhackme.com/room/idsfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/1773417036283-idsfundamentals.png" width="56" alt="IDS Fundamentals" title="IDS Fundamentals"></a>
  <a href="https://tryhackme.com/room/snort"><img src="https://cdn-images.tryhackme.com/room-icons/232979a675e1dd0f567ea004d1996e84.png" width="56" alt="Snort" title="Snort"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Network Security Essentials")
        n1("Network Discovery Detection")
        n2("Data Exfiltration Detection")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Man-in-the-Middle Detection")
        n4("IDS Fundamentals")
        n5("Snort")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Network Security Essentials  
[`01-Network-Security-Essentials`](./01-Network-Security-Essentials)

- Perimeter monitoring and breach investigation  

---

### 02 — Network Discovery Detection  
[`02-Network-Discovery-Detection`](./02-Network-Discovery-Detection)

- Scan detection  

---

### 03 — Data Exfiltration Detection  
[`03-Data-Exfiltration-Detection`](./03-Data-Exfiltration-Detection)

- DNS, FTP, HTTP and ICMP exfiltration  

---

### 04 — Man-in-the-Middle Detection  
[`04-Man-in-the-Middle-Detection`](./04-Man-in-the-Middle-Detection)

- ARP, DNS spoofing and SSL stripping  

---

### 05 — IDS Fundamentals  
[`05-IDS-Fundamentals`](./05-IDS-Fundamentals)

- IDS types and Snort basics  

---

### 06 — Snort  
[`06-Snort`](./06-Snort)

- Snort modes and rules  

---

# Key Skills Developed

- Log correlation across perimeter sources  
- Detecting reconnaissance and exfiltration  
- Packet based attack detection  
- Writing IDS rules  
