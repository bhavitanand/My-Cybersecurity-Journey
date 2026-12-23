<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks.svg" alt="Cyber Defence Frameworks (Module 04) banner" width="100%">
</p>
<!-- /viz:banner -->

# Cyber Defence Frameworks (Module 04)

This section covers the **frameworks defenders use to describe, detect and disrupt attacks**, with two challenges that apply them.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/pyramidofpainax"><img src="https://cdn-images.tryhackme.com/room-icons/ec7948465f169b0a00f13fda2711c909.png" width="56" alt="Pyramid Of Pain" title="Pyramid Of Pain"></a>
  <a href="https://tryhackme.com/room/cyberkillchainzmt"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735573085552" width="56" alt="Cyber Kill Chain" title="Cyber Kill Chain"></a>
  <a href="https://tryhackme.com/room/unifiedkillchain"><img src="https://cdn-images.tryhackme.com/room-icons/f41ca18ac58ffaae35cc78ba615f238d.png" width="56" alt="Unified Kill Chain" title="Unified Kill Chain"></a>
  <a href="https://tryhackme.com/room/mitre"><img src="https://cdn-images.tryhackme.com/room-icons/2aade89334d1b77f209834edba7853dc.png" width="56" alt="MITRE" title="MITRE"></a>
  <a href="https://tryhackme.com/room/summit"><img src="https://cdn-images.tryhackme.com/room-icons/fb90373dc2178d4f9488137963e64dab.png" width="56" alt="Summit" title="Summit"></a>
  <a href="https://tryhackme.com/room/eviction"><img src="https://cdn-images.tryhackme.com/room-icons/3876cf0f59c5cf8a0b2aca32aef074da.png" width="56" alt="Eviction" title="Eviction"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Pyramid Of Pain")
        n1("Cyber Kill Chain")
        n2("Unified Kill Chain")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("MITRE")
        n4("Summit")
        n5("Eviction")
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

### 01 — Pyramid Of Pain  
[`01-Pyramid-Of-Pain`](./01-Pyramid-Of-Pain)

- Indicator types  
- Attacker cost  
- TTP based detection  

---

### 02 — Cyber Kill Chain  
[`02-Cyber-Kill-Chain`](./02-Cyber-Kill-Chain)

- Seven attack stages  
- Countermeasures per stage  

---

### 03 — Unified Kill Chain  
[`03-Unified-Kill-Chain`](./03-Unified-Kill-Chain)

- 18 phase model  
- In, Through, Out  

---

### 04 — MITRE  
[`04-MITRE`](./04-MITRE)

- ATT&CK, CAR, D3FEND  
- Group profiling  

---

### 05 — Summit  
[`05-Summit`](./05-Summit)

- Detection engineering challenge  

---

### 06 — Eviction  
[`06-Eviction`](./06-Eviction)

- Threat intelligence challenge using ATT&CK Navigator  

---

# Key Skills Developed

- Mapping activity to frameworks  
- Judging detection strength  
- Profiling threat groups  
- Choosing countermeasures  
