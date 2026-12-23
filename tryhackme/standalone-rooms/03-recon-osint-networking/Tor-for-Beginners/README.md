<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-tor-for-beginners.svg" alt="Tor banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Tor

**Path:** Stand-alone room (Anonymity networks)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/torforbeginners"><img src="https://cdn-images.tryhackme.com/room-icons/477fa75b67495338f4eb12d9010b7b8e.png" width="110" alt="Tor room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/torforbeginners"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Installing and using Tor three ways: as a service, through proxychains for other applications, and as the Tor Browser.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Tor | Network and service | ✔ |
| 2 | Proxychains | Routing applications | ✔ |
| 3 | Tor Browser | Everyday use | ✔ |

---

# Key Concepts Covered (Module-Level)

- Relay-based anonymity
- SOCKS and HTTP proxies
- Chain modes
- DNS leaks
- Browser uniformity

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("You")
    n1("Entry relay")
    n2("Middle relay")
    n3("Exit relay")
    n4("Destination")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Tor))
    Tor
      Network and service
    Proxychains
      Routing applications
    Tor Browser
      Everyday use
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Tor

**Room Objective:**  
Run the service.

### Key Learning

Tor routes traffic through a volunteer network of several thousand relays so that observers cannot easily link a user to activity. The room notes testers may use it in black-box work; that is only appropriate where the engagement authorises it.

```bash
apt-get install tor
service tor start
service tor status
service tor stop
```

### Q1-Q4: Run the commands

No answer needed.

---

## Task 2: Proxychains

**Room Objective:**  
Force an application's TCP connections through a proxy.

### Key Learning

Proxychains works with Tor, SOCKS4, SOCKS5 and HTTP(S) proxies. In `/etc/proxychains.conf`, enable `dynamic_chain` (skips dead proxies), disable the other modes and enable `proxy_dns` to prevent DNS leaks. Then prefix commands, for example `proxychains firefox`, with other browser windows closed. Verify the IP and DNS server have changed.

It carries TCP only, so ICMP and UDP are not protected by it.

### Q1-Q5: Install, configure and verify

No answer needed.

---

## Task 3: Tor Browser

**Room Objective:**  
Browse privately.

### Key Learning

All traffic goes through Tor and users present the same browser fingerprint. It helps against tracking and censorship. Set the security level to Safer.

### Q1-Q2: Install and set Safer

No answer needed.

### Q3: Search engine at the given onion address?

DuckDuckGo

---

# Tools / Technologies Introduced

- Tor, proxychains, Tor Browser

---

# Cheat Sheet

| Check | How |
|-------|-----|
| Service running | `service tor status` |
| Route a tool | `proxychains <command>` |
| Leaks | IP and DNS leak test sites |

---

# Reflection

Anonymity depends on behaviour as much as software: logging into a personal account over Tor identifies you.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Connections to Tor entry nodes from servers or corporate hosts are worth alerting on
> - Block or monitor Tor exit node traffic to sensitive logins
