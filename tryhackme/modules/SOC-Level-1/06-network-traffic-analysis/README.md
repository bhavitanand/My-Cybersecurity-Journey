<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-06-network-traffic-analysis.svg" alt="Network Traffic Analysis (Module 06) banner" width="100%">
</p>
<!-- /viz:banner -->

# Network Traffic Analysis (Module 06)

This section covers **capturing and analysing network traffic** to spot attacks and extract evidence.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networktrafficbasics"><img src="https://cdn-images.tryhackme.com/room-icons/66c44fd9733427ea1181ad58-1759484406222" width="56" alt="Network Traffic Basics" title="Network Traffic Basics"></a>
  <a href="https://tryhackme.com/room/wiresharkthebasics"><img src="https://cdn-images.tryhackme.com/room-icons/wiresharkthebasics-1785241455534.png" width="56" alt="Wireshark: The Basics" title="Wireshark: The Basics"></a>
  <a href="https://tryhackme.com/room/wiresharkpacketoperations"><img src="https://cdn-images.tryhackme.com/room-icons/bb24ef2ae686b98e2866cd72feac969b.png" width="56" alt="Wireshark: Packet Operations" title="Wireshark: Packet Operations"></a>
  <a href="https://tryhackme.com/room/wiresharktrafficanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/ec22eb00622388bc863f9c19e8606f0e.png" width="56" alt="Wireshark: Traffic Analysis" title="Wireshark: Traffic Analysis"></a>
  <a href="https://tryhackme.com/room/networkminer"><img src="https://cdn-images.tryhackme.com/room-icons/12c08a0eb8d125e22e5f93f59fdb01ea.png" width="56" alt="NetworkMiner" title="NetworkMiner"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Network Traffic Basics")
    n1("Wireshark The Basics")
    n2("Wireshark Packet Operations")
    n3("Wireshark Traffic Analysis")
    n4("NetworkMiner")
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

### 01 — Network Traffic Basics  
[`01-Network-Traffic-Basics`](./01-Network-Traffic-Basics)

- What to observe and how to collect it  

---

### 02 — Wireshark: The Basics  
[`02-Wireshark-The-Basics`](./02-Wireshark-The-Basics)

- Interface, dissection, navigation  

---

### 03 — Wireshark: Packet Operations  
[`03-Wireshark-Packet-Operations`](./03-Wireshark-Packet-Operations)

- Statistics and display filters  

---

### 04 — Wireshark: Traffic Analysis  
[`04-Wireshark-Traffic-Analysis`](./04-Wireshark-Traffic-Analysis)

- Detecting scans, MITM, tunneling and cleartext abuse  

---

### 05 — NetworkMiner  
[`05-NetworkMiner`](./05-NetworkMiner)

- Quick triage and extraction  

---

# Key Skills Developed

- Packet capture analysis  
- Wireshark filtering  
- Attack pattern recognition  
- Network forensics triage  
