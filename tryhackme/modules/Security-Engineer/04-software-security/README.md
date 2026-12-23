<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security.svg" alt="Software Security (Module 04) banner" width="100%">
</p>
<!-- /viz:banner -->

# Software Security (Module 04)

This section covers **building and testing secure software**: API security, secure development, testing, exploitation and DevSecOps.

It is part of my structured **TryHackMe Security Engineer journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/owaspapisecuritytop105w"><img src="https://cdn-images.tryhackme.com/room-icons/74be0ffb2200053145ccadac85dd24c5.png" width="56" alt="OWASP API Security Top 10 - 1" title="OWASP API Security Top 10 - 1"></a>
  <a href="https://tryhackme.com/room/owaspapisecuritytop10d0"><img src="https://cdn-images.tryhackme.com/room-icons/7a45f6ff36f59b4874143d01faa98e41.png" width="56" alt="OWASP API Security Top 10 - 2" title="OWASP API Security Top 10 - 2"></a>
  <a href="https://tryhackme.com/room/securesdlc"><img src="https://cdn-images.tryhackme.com/room-icons/dc3dd894bab489096b17750748245e2d.png" width="56" alt="SSDLC" title="SSDLC"></a>
  <a href="https://tryhackme.com/room/sast"><img src="https://cdn-images.tryhackme.com/room-icons/9b89e67fb13cc41756d0e82146dc557c.png" width="56" alt="SAST" title="SAST"></a>
  <a href="https://tryhackme.com/room/dastzap"><img src="https://cdn-images.tryhackme.com/room-icons/0899da92c1cb051bd69fdd0d6a2b1c61.png" width="56" alt="DAST" title="DAST"></a>
  <a href="https://tryhackme.com/room/weaponizingvulnerabilities"><img src="https://cdn-images.tryhackme.com/room-icons/1f60416e9819c99a9ccd7256153e8278.png" width="56" alt="Weaponizing Vulnerabilities" title="Weaponizing Vulnerabilities"></a>
  <a href="https://tryhackme.com/room/introductiontodevsecops"><img src="https://cdn-images.tryhackme.com/room-icons/00050c31a2b84443dcc58d4513939515.png" width="56" alt="Introduction to DevSecOps" title="Introduction to DevSecOps"></a>
  <a href="https://tryhackme.com/room/codeanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/2e9eabce2b052b3da2df535ff2636225.png" width="56" alt="Mother&#x27;s Secret" title="Mother&#x27;s Secret"></a>
  <a href="https://tryhackme.com/room/traverse"><img src="https://cdn-images.tryhackme.com/room-icons/d2c1e819d8409b3bee8e15c688a3f088.png" width="56" alt="Traverse" title="Traverse"></a>
  <a href="https://tryhackme.com/room/noscoperce"><img src="https://cdn-images.tryhackme.com/room-icons/6989b1062386d3517f652edd-1782884000178" width="56" alt="NoScope: Finding RCE" title="NoScope: Finding RCE"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("OWASP API Security Top 10 - 1")
        n1("OWASP API Security Top 10 - 2")
        n2("SSDLC")
        n3("SAST")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("DAST")
        n5("Weaponizing Vulnerabilities")
        n6("Introduction to DevSecOps")
        n7("Mother's Secret")
        n4 --> n5
        n5 --> n6
        n6 --> n7
    end
    subgraph r2[" "]
        direction LR
        n8("Traverse")
        n9("NoScope Finding RCE")
        n8 --> n9
    end
    r0 --> r1
    r1 --> r2
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    style r2 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c1
    class n3 c2
    class n4 c2
    class n5 c3
    class n6 c3
    class n7 c4
    class n8 c4
    class n9 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — OWASP API Security Top 10 - 1  
[`01-OWASP-API-Security-Top-10-1`](./01-OWASP-API-Security-Top-10-1)

- BOLA, broken authentication, data exposure, rate limiting, BFLA  

---

### 02 — OWASP API Security Top 10 - 2  
[`02-OWASP-API-Security-Top-10-2`](./02-OWASP-API-Security-Top-10-2)

- Mass assignment, misconfiguration, injection, assets, logging  

---

### 03 — SSDLC  
[`03-SSDLC`](./03-SSDLC)

- Risk assessment, threat modelling, testing tools and maturity models  

---

### 04 — SAST  
[`04-SAST`](./04-SAST)

- Manual and automated code review with Psalm and Semgrep  

---

### 05 — DAST  
[`05-DAST`](./05-DAST)

- Testing running applications and APIs with ZAP  

---

### 06 — Weaponizing Vulnerabilities  
[`06-Weaponizing-Vulnerabilities`](./06-Weaponizing-Vulnerabilities)

- Exploit lifecycle and exploit chaining  

---

### 07 — Introduction to DevSecOps  
[`07-Introduction-to-DevSecOps`](./07-Introduction-to-DevSecOps)

- From Waterfall to DevSecOps culture  

---

### 08 — Mother's Secret  
[`08-Mothers-Secret`](./08-Mothers-Secret)

- Challenge: code analysis of an application  

---

### 09 — Traverse  
[`09-Traverse`](./09-Traverse)

- Challenge: investigate and restore a defaced website  

---

### 10 — NoScope: Finding RCE  
[`10-NoScope-Finding-RCE`](./10-NoScope-Finding-RCE)

- Vendor walkthrough of an automated pentest finding a sandbox escape  

---

# Key Skills Developed

- Testing APIs for the OWASP API Top 10  
- Reviewing code with SAST and attacking a running app with DAST  
- Chaining vulnerabilities and automating security tasks  
- Reasoning about DevSecOps culture and pipeline security  
