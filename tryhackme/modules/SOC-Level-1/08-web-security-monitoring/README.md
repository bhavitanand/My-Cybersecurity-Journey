<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-08-web-security-monitoring.svg" alt="Web Security Monitoring (Module 08) banner" width="100%">
</p>
<!-- /viz:banner -->

# Web Security Monitoring (Module 08)

This section covers **monitoring web applications for attacks**: infrastructure and protections, web attacks, web shells and denial of service.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/websecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1754137091145" width="56" alt="Web Security Essentials" title="Web Security Essentials"></a>
  <a href="https://tryhackme.com/room/detectingwebattacks"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1755223770698" width="56" alt="Detecting Web Attacks" title="Detecting Web Attacks"></a>
  <a href="https://tryhackme.com/room/detectingwebshells"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753976128847" width="56" alt="Detecting Web Shells" title="Detecting Web Shells"></a>
  <a href="https://tryhackme.com/room/detectingwebddos"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1756793504842" width="56" alt="Detecting Web DDoS" title="Detecting Web DDoS"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Web Security Essentials")
    n1("Detecting Web Attacks")
    n2("Detecting Web Shells")
    n3("Detecting Web DDoS")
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

### 01 — Web Security Essentials  
[`01-Web-Security-Essentials`](./01-Web-Security-Essentials)

- Web service components and access logs  
- CDN, WAF and antivirus  

---

### 02 — Detecting Web Attacks  
[`02-Detecting-Web-Attacks`](./02-Detecting-Web-Attacks)

- Client-side and server-side attacks  
- Detection in logs and packet captures  

---

### 03 — Detecting Web Shells  
[`03-Detecting-Web-Shells`](./03-Detecting-Web-Shells)

- Web server and auditd logs  
- File system hunting and investigation  

---

### 04 — Detecting Web DDoS  
[`04-Detecting-Web-DDoS`](./04-Detecting-Web-DDoS)

- Application layer attacks  
- Splunk analysis and mitigation  

---

# Key Skills Developed

- Reading web access logs  
- Reconstructing an attack from logs and traffic  
- Hunting web shells  
- Triaging denial of service in a SIEM  
- Writing basic WAF rules  
