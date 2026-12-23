<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis.svg" alt="Phishing Analysis (Module 05) banner" width="100%">
</p>
<!-- /viz:banner -->

# Phishing Analysis (Module 05)

This section covers **investigating and preventing phishing**, from reading headers to tracing a full campaign.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails1tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575404083" width="56" alt="Phishing Analysis Fundamentals" title="Phishing Analysis Fundamentals"></a>
  <a href="https://tryhackme.com/room/phishingemails2rytmuv"><img src="https://cdn-images.tryhackme.com/room-icons/dcee6ebae40a07669dbec48b3c7f0a61.png" width="56" alt="Phishing Emails in Action" title="Phishing Emails in Action"></a>
  <a href="https://tryhackme.com/room/phishingemails3tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/61adfe21eb3761975c4bc2e5090688cb.png" width="56" alt="Phishing Analysis Tools" title="Phishing Analysis Tools"></a>
  <a href="https://tryhackme.com/room/phishingemails4gkxh"><img src="https://cdn-images.tryhackme.com/room-icons/31b1029c54838c4a8dfc2e84057aac33.png" width="56" alt="Phishing Prevention" title="Phishing Prevention"></a>
  <a href="https://tryhackme.com/room/phishingemails5fgjlzxc"><img src="https://cdn-images.tryhackme.com/room-icons/808fb6095e5b1b6ead138077732c725d.png" width="56" alt="The Greenholt Phish" title="The Greenholt Phish"></a>
  <a href="https://tryhackme.com/room/snappedphishingline"><img src="https://cdn-images.tryhackme.com/room-icons/2744ff6e0642617d15b7e866a189531a.png" width="56" alt="Snapped Phish-ing Line" title="Snapped Phish-ing Line"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Phishing Analysis Fundamentals")
        n1("Phishing Emails in Action")
        n2("Phishing Analysis Tools")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Phishing Prevention")
        n4("The Greenholt Phish")
        n5("Snapped Phish-ing Line")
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

### 01 — Phishing Analysis Fundamentals  
[`01-Phishing-Analysis-Fundamentals`](./01-Phishing-Analysis-Fundamentals)

- Email delivery  
- Headers and bodies  

---

### 02 — Phishing Emails in Action  
[`02-Phishing-Emails-in-Action`](./02-Phishing-Emails-in-Action)

- Real samples and techniques  

---

### 03 — Phishing Analysis Tools  
[`03-Phishing-Analysis-Tools`](./03-Phishing-Analysis-Tools)

- Reputation tools and sandboxes  
- Case analysis  

---

### 04 — Phishing Prevention  
[`04-Phishing-Prevention`](./04-Phishing-Prevention)

- SPF, DKIM, DMARC, S/MIME  
- SMTP traffic  

---

### 05 — The Greenholt Phish  
[`05-The-Greenholt-Phish`](./05-The-Greenholt-Phish)

- Email investigation challenge  

---

### 06 — Snapped Phish-ing Line  
[`06-Snapped-Phishing-Line`](./06-Snapped-Phishing-Line)

- Campaign and phishing kit investigation  

---

# Key Skills Developed

- Header and body analysis  
- Indicator extraction and defanging  
- Sandbox report reading  
- Email authentication  
- Campaign scoping  
