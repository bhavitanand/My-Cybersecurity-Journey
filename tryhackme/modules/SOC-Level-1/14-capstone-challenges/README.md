<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-14-capstone-challenges.svg" alt="SOC Level 1 Capstone Challenges (Module 14) banner" width="100%">
</p>
<!-- /viz:banner -->

# SOC Level 1 Capstone Challenges (Module 14)

This section covers **end to end incident investigations** that combine the whole path.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/tempestincident"><img src="https://cdn-images.tryhackme.com/room-icons/ccd979ea52c4ba31ff75fd941a7c988e.png" width="56" alt="Tempest" title="Tempest"></a>
  <a href="https://tryhackme.com/room/boogeyman1"><img src="https://cdn-images.tryhackme.com/room-icons/5deeb1b1d851a202791d199d56778720.png" width="56" alt="Boogeyman 1" title="Boogeyman 1"></a>
  <a href="https://tryhackme.com/room/boogeyman2"><img src="https://cdn-images.tryhackme.com/room-icons/2fb0a9b7f813718a338cbc765071c7e7.png" width="56" alt="Boogeyman 2" title="Boogeyman 2"></a>
  <a href="https://tryhackme.com/room/boogeyman3"><img src="https://cdn-images.tryhackme.com/room-icons/fcaf0ba32b5d1904a428fbc17d297a65.png" width="56" alt="Boogeyman 3" title="Boogeyman 3"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Tempest")
    n1("Boogeyman 1")
    n2("Boogeyman 2")
    n3("Boogeyman 3")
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

### 01 — Tempest  
[`01-Tempest`](./01-Tempest)

- Malicious document through to persistence on a host  

---

### 02 — Boogeyman 1  
[`02-Boogeyman-1`](./02-Boogeyman-1)

- Phishing, PowerShell logs and DNS exfiltration  

---

### 03 — Boogeyman 2  
[`03-Boogeyman-2`](./03-Boogeyman-2)

- Malicious macro and memory forensics  

---

### 04 — Boogeyman 3  
[`04-Boogeyman-3`](./04-Boogeyman-3)

- Domain compromise ending in ransomware staging  

---

# Key Skills Developed

- Correlating email, endpoint, network and memory evidence  
- Rebuilding attack timelines  
- Decoding attacker commands  
- Assessing impact  
