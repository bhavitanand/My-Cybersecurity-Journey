# TryHackMe Room: Tor

**Path:** Stand-alone room (Anonymity networks)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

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

- Connections to Tor entry nodes from servers or corporate hosts are worth alerting on
- Block or monitor Tor exit node traffic to sensitive logins
