<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security.svg" alt="Network and System Security (Module 03) banner" width="100%">
</p>
<!-- /viz:banner -->

# Network and System Security (Module 03)

This section covers **securing networks and systems**: architecture, hardening, secure protocols, virtualization, cloud and auditing.

It is part of my structured **TryHackMe Security Engineer journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtosecurityarchitecture"><img src="https://cdn-images.tryhackme.com/room-icons/586c197ba07f9caf94b6ef056632f831.png" width="56" alt="Secure Network Architecture" title="Secure Network Architecture"></a>
  <a href="https://tryhackme.com/room/linuxsystemhardening"><img src="https://cdn-images.tryhackme.com/room-icons/68ab00dd034f022f110e1b2ed098bf7d.png" width="56" alt="Linux System Hardening" title="Linux System Hardening"></a>
  <a href="https://tryhackme.com/room/microsoftwindowshardening"><img src="https://cdn-images.tryhackme.com/room-icons/efef926dddd6aa1e30d6558cfa5968e6.png" width="56" alt="Microsoft Windows Hardening" title="Microsoft Windows Hardening"></a>
  <a href="https://tryhackme.com/room/activedirectoryhardening"><img src="https://cdn-images.tryhackme.com/room-icons/d434ef148eb66deb7fd91f25a685b9ec.png" width="56" alt="Active Directory Hardening" title="Active Directory Hardening"></a>
  <a href="https://tryhackme.com/room/networkdevicehardening"><img src="https://cdn-images.tryhackme.com/room-icons/5c89b6e357a2d77e2327ba5d1a0175af.png" width="56" alt="Network Device Hardening" title="Network Device Hardening"></a>
  <a href="https://tryhackme.com/room/networksecurityprotocols"><img src="https://cdn-images.tryhackme.com/room-icons/847a4406931cf36d675800e1a95eb08f.png" width="56" alt="Network Security Protocols" title="Network Security Protocols"></a>
  <a href="https://tryhackme.com/room/virtualizationandcontainers"><img src="https://cdn-images.tryhackme.com/room-icons/ad84791e77907798bf92424b643d0023.png" width="56" alt="Virtualization and Containers" title="Virtualization and Containers"></a>
  <a href="https://tryhackme.com/room/introductiontocloudsecurityc6"><img src="https://cdn-images.tryhackme.com/room-icons/2d08277a6c26c5d0976de96d0448ea28.png" width="56" alt="Intro to Cloud Security" title="Intro to Cloud Security"></a>
  <a href="https://tryhackme.com/room/auditingandmonitoringse"><img src="https://cdn-images.tryhackme.com/room-icons/ca550911acf37ebb20e32c68b39d00da.svg" width="56" alt="Auditing and Monitoring" title="Auditing and Monitoring"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Secure Network Architecture")
        n1("Linux System Hardening")
        n2("Microsoft Windows Hardening")
        n3("Active Directory Hardening")
        n0 --> n1
        n1 --> n2
        n2 --> n3
    end
    subgraph r1[" "]
        direction LR
        n4("Network Device Hardening")
        n5("Network Security Protocols")
        n6("Virtualization and Containers")
        n7("Intro to Cloud Security")
        n4 --> n5
        n5 --> n6
        n6 --> n7
    end
    subgraph r2[" "]
        direction LR
        n8("Auditing and Monitoring")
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
    class n6 c4
    class n7 c4
    class n8 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Secure Network Architecture  
[`01-Secure-Network-Architecture`](./01-Secure-Network-Architecture)

- VLANs, zones, ACLs and layer 2 defences  

---

### 02 — Linux System Hardening  
[`02-Linux-System-Hardening`](./02-Linux-System-Hardening)

- Boot, disk, firewall, SSH, accounts, updates and logs  

---

### 03 — Microsoft Windows Hardening  
[`03-Microsoft-Windows-Hardening`](./03-Microsoft-Windows-Hardening)

- Accounts, network, applications, storage and updates  

---

### 04 — Active Directory Hardening  
[`04-Active-Directory-Hardening`](./04-Active-Directory-Hardening)

- Authentication, tiering, baselines and known attacks  

---

### 05 — Network Device Hardening  
[`05-Network-Device-Hardening`](./05-Network-Device-Hardening)

- VPN, router, switch and firewall hardening  

---

### 06 — Network Security Protocols  
[`06-Network-Security-Protocols`](./06-Network-Security-Protocols)

- Secure protocols layer by layer  

---

### 07 — Virtualization and Containers  
[`07-Virtualization-and-Containers`](./07-Virtualization-and-Containers)

- Hypervisors, Docker and Kubernetes  

---

### 08 — Intro to Cloud Security  
[`08-Intro-to-Cloud-Security`](./08-Intro-to-Cloud-Security)

- Cloud models, risks and AWS controls  

---

### 09 — Auditing and Monitoring  
[`09-Auditing-and-Monitoring`](./09-Auditing-and-Monitoring)

- Audit types, frameworks and log review  

---

# Key Skills Developed

- Designing segmented networks  
- Hardening Linux, Windows, Active Directory and network devices  
- Choosing secure protocols  
- Reading audit and logon records  
