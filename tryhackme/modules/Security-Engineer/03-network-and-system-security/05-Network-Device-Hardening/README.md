<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-05-network-device-hardening.svg" alt="Network Device Hardening banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Device Hardening

**Path:** Security Engineer  
**Module Type:** Concept + Practical (OpenVPN, OpenWrt)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networkdevicehardening"><img src="https://cdn-images.tryhackme.com/room-icons/5c89b6e357a2d77e2327ba5d1a0175af.png" width="110" alt="Network Device Hardening room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networkdevicehardening"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room hardens the devices that carry traffic: **VPN servers, routers, switches and firewalls**.

It covers:

- Threats against network devices
- General hardening and secure protocols
- OpenVPN configuration
- OpenWrt settings, rules and port forwards
- Monitoring tools

> A compromised network device can see and redirect **everything** behind it

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | Common Threats and Attack Vectors | What attackers do | ✔ |
| 3 | Common Hardening Techniques | Baseline measures | ✔ |
| 4 | Hardening VPNs | OpenVPN | ✔ |
| 5 | Hardening Routers, Switches and Firewalls | OpenWrt | ✔ |
| 6 | More Techniques | Rules and enterprise controls | ✔ |
| 7 | Network Monitoring Tools | Visibility | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Patching and removing unused services
- Replacing cleartext protocols
- Strong VPN cryptography
- Watching rules, port forwards and scheduled jobs

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Remove unused services")
    n1("Encrypted management")
    n2("Strong VPN")
    n3("Watch rules and jobs")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Network Device Hardening))
    Introduction
      Scope
    Common Threats and Attack Vectors
      What attackers do
    Common Hardening Techniques
      Baseline measures
    Hardening VPNs
      OpenVPN
    Hardening Routers, Switches and Firewalls
      OpenWrt
    More Techniques
      Rules and enterprise controls
    Network Monitoring Tools
      Visibility
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Common Threat and Attack Vectors

**Room Objective:**  
Know what the devices face.

---

### Key Learning

- Routers, switches and firewalls are targets too
- Attacks include default credentials, denial of service and unpatched firmware
- Devices are often monitored less than servers

---

| Threat | Typical vectors |
|--------|-----------------|
| Unauthorised access | Password attacks, exploits, phishing administrators |
| Denial of service | Floods, logic flaws, crafted packets |
| Man-in-the-middle | ARP or DNS spoofing, rogue access points |
| Privilege escalation | Reused passwords, flaws, misconfiguration |
| Bandwidth theft | Hotlinking, scraping, malware |

**Network devices** move and control traffic; **endpoint devices** create and consume it.

---

**Endpoints** create and consume data (laptops, phones, printers, servers, IoT). **Network devices** move and filter it (switches, routers, load balancers, VPN and IPS devices).

| Threat | Typical vectors |
|-------|----------------|
| Unauthorised access | Password attacks, exploits, phishing administrators |
| Denial of service | Floods, resource handling flaws, crafted packets |
| Man in the middle | ARP and DNS spoofing, rogue access points |
| Privilege escalation | Shared or weak admin passwords, flaws, misconfiguration |

---

### Q1: The device that is used to control and manage network resources is called?

`Network device`

> [!NOTE]
> **Explanation:**  
> As opposed to an endpoint that uses them.

---

### Q2: A threat vector that disrupts critical devices and services to make them unavailable is called?

`Denial of Service`

> [!NOTE]
> **Explanation:**  
> It targets availability.

---

### Insight

> [!TIP]
> A compromised device sees all the traffic through it

---

### Common Struggles

> [!WARNING]
> - Forgetting devices in patching

---

## Task 3: Common Hardening Techniques

**Room Objective:**  
Apply the baseline measures.

---

### Key Learning

- Change defaults, disable unused services, log centrally
- Remove defaults and unused features first
- Syslog keeps records off the device

---

Patch, disable unused services and ports, apply least privilege, change default passwords, use MFA, back up configurations and monitor logs. Block cleartext protocols (FTP, HTTP, Telnet) in favour of HTTPS, SSH, TLS and IPsec.

| Logging method | Gives |
|----------------|-------|
| Syslog | Central log messages |
| SNMP traps | Event notifications |
| NetFlow | Traffic flow records |
| Packet capture | Full traffic |

---

- Patch operating systems and applications
- Disable unneeded services and ports
- Least privilege
- Monitor logs and back up configurations
- Replace default passwords; at least ten mixed characters
- MFA for administration
- Use HTTPS, SSH, TLS and IPsec, and block insecure protocols

---

### Q1: Which of the following could be considered an insecure protocol on a router: A: HTTPS, B: FTP, C: SSH, D: IPsec?

`B`

> [!NOTE]
> **Explanation:**  
> FTP sends credentials and data in cleartext.

---

### Q2: The protocol for sending log messages to a centralised server for storage and analysis is called?

`Syslog`

> [!NOTE]
> **Explanation:**  
> The standard for shipping device logs.

---

### Insight

> [!TIP]
> Default credentials are the first thing tried

---

### Common Struggles

> [!WARNING]
> - Keeping management open to the whole network

---

## Task 4: Hardening Virtual Private Networks

**Room Objective:**  
Secure an OpenVPN server.

---

### Key Learning

- Use strong ciphers and authentication on VPNs
- Weak ciphers undermine an otherwise working tunnel
- Add certificate or multi factor authentication

---

```bash
sudo nano /etc/openvpn/server/server.conf
sudo systemctl restart openvpn-server@server.service
```

| Directive | Purpose |
|-----------|---------|
| `cipher AES-256-CBC` | Data encryption algorithm |
| `auth SHA256` | Packet authentication hash |
| `tls-crypt my.key` | Encrypts and authenticates the control channel with a shared key |
| `tls-version-min 1.2` | Refuses old TLS |

Also keep the software updated and run it under a dedicated low-privilege account. **Perfect forward secrecy** means a stolen key does not open past sessions; it comes from the TLS key exchange producing fresh session keys, while `tls-crypt` adds protection around that handshake.

---

OpenVPN settings are in `/etc/openvpn/server/server.conf`:

```bash
sudo nano /etc/openvpn/server/server.conf
sudo systemctl restart openvpn-server@server.service
```

The `cipher` directive picks the encryption, for example `AES-256-CBC` (AES, 256 bit key, Cipher Block Chaining). The room groups hardening into strong encryption, secure authentication including MFA, and keeping the software updated.

---

### Q1: Update the config file to use cipher AES-128-CBC. What is the flag value linked with the cipher directive?

`THM{CIPHER_UPDATED_1101}`

> [!NOTE]
> **Explanation:**  
> Shown after the lab detects the change.

---

### Q2: Update the config file to use auth SHA512. What is the flag value linked with the auth directive?

`THM{AUTH_UPDATED_123}`

> [!NOTE]
> **Explanation:**  
> Shown after the lab detects the change.

---

### Q3: As per the config file, what is the port number for the OpenVPN server?

`1194`

> [!NOTE]
> **Explanation:**  
> The `port` directive; it is OpenVPN's default.

---

### Insight

> [!TIP]
> A VPN with weak settings gives false confidence

---

### Common Struggles

> [!WARNING]
> - Leaving old cipher options enabled

---

## Task 5: Hardening Routers, Switches & Firewalls

**Room Objective:**  
Secure an OpenWrt router.

---

### Key Learning

- Restrict management and set clear rules
- Management should use encrypted protocols
- Name and review each rule

---

In the web interface:

- **System:** hostname, time zone and sync (so logs line up), logging
- **Administration:** change the default password, configure SSH and keys
- **Startup:** remove unneeded scripts and watch for added ones
- **Wi-Fi:** WPA2 or WPA3, new passwords

---

On the OpenWrt router in the lab:

| Step | Where |
|-----|-------|
| Hostname, time zone, logging level | System → System |
| Change default password | System → Administration |
| Enable secure management protocols | HTTPS and SSH |

Correct time is what lets router logs be compared with other sources.

---

### Q1: What is the default SSH port configured for OpenWrt in the attached VM?

`22`

> [!NOTE]
> **Explanation:**  
> Shown under SSH Access.

---

### Q2: The administrator has left a message in the Notes section of General Settings. What is the flag value?

`THM{SYSTEM101}`

> [!NOTE]
> **Explanation:**  
> Read from the Notes field.

---

### Q3: What is the default system log buffer size value?

`64`

> [!NOTE]
> **Explanation:**  
> Shown in the logging settings.

---

### Q4: What is the start priority for the script uhttpd?

`50`

> [!NOTE]
> **Explanation:**  
> Listed on the Startup page.

---

### Insight

> [!TIP]
> Management access should come from known addresses only

---

### Common Struggles

> [!WARNING]
> - Locking myself out by applying rules in the wrong order

---

## Task 6: Hardening Routers, Switches & Firewalls - More Techniques

**Room Objective:**  
Review rules and add enterprise controls.

---

### Key Learning

- Traffic rules and further restrictions tighten the device
- Port forwarding and traffic rules should be narrow
- Block by default between zones

---

- **Traffic rules:** for example block a known command and control address
- **Traffic graphs:** unexplained uploads can mean exfiltration
- **Port forwards:** each one exposes an internal service
- **Scheduled tasks:** check cron for added jobs
- **Firmware and packages:** keep updated
- **Enterprise:** port security (MAC limits), ARP spoofing defences, rogue DHCP prevention

---

| Technique | Use |
|----------|-----|
| Traffic rules | For example block a known C2 destination (Network → Firewall → Traffic Rules) |
| Monitor traffic | Realtime graphs; unexplained large uploads are a warning |
| Port forwarding | Expose only what is needed; attackers can add rules for C2 |
| Scheduled tasks | Check cron entries for additions |
| Firmware updates | Apply regularly |

---

### Q1: What is the name of the rule that accepts ICMP traffic from source zone WAN to this device?

`Allow-Ping`

> [!NOTE]
> **Explanation:**  
> Listed under traffic rules.

---

### Q2: What is the name of the rule that forwards data from WAN port 9001 to LAN port 9002?

`THM_PORT`

> [!NOTE]
> **Explanation:**  
> Listed under port forwards.

---

### Q3: What is the version number for the available apk package?

`2.12.2-1`

> [!NOTE]
> **Explanation:**  
> Shown in the Software page's package list.

---

### Insight

> [!TIP]
> Every allowed path should have a reason

---

### Common Struggles

> [!WARNING]
> - Never removing old rules

---

## Task 7: Important Tools for Network Monitoring

**Room Objective:**  
Know the common monitoring tools.

---

### Key Learning

- Monitoring tools show what devices are doing
- Monitoring tools reveal availability and unusual traffic
- Baselines make anomalies visible

---

Nagios, SolarWinds Network Performance Monitor, PRTG and Zabbix give real-time performance and availability views with alerting, which also surfaces security problems.

---

| Tool | Use |
|-----|----|
| Nagios | Open source monitoring and alerting |
| SolarWinds NPM | Performance, mapping and discovery |
| PRTG | All in one monitoring with traffic analysis |
| Zabbix | Open source real time monitoring |

---

### Q1: Are network monitoring tools capable of detecting bandwidth bottlenecks? (yea/nay)

`yea`

> [!NOTE]
> **Explanation:**  
> Traffic and performance monitoring is their purpose.

---

### Insight

> [!TIP]
> An unexplained port forward or cron job on a router is persistence until proven otherwise

---

### Common Struggles

> [!WARNING]
> - Leaving default credentials on management interfaces
> - Choosing weaker ciphers or hashes for compatibility and forgetting
> - Not synchronising time

---

# Tools / Technologies Introduced

- OpenVPN, OpenWrt
- Syslog, SNMP, NetFlow, Wireshark
- Nagios, PRTG, Zabbix, SolarWinds NPM

---

# Network Device Cheat Sheet

| Item | Action |
|------|--------|
| Management | New credentials, SSH or HTTPS only |
| VPN | AES, SHA-2, TLS 1.2+, MFA |
| Exposure | Review port forwards |
| Integrity | Check startup scripts and cron |
| Visibility | Syslog and time sync |

---

# Reflection

Hardening was mostly reading the configuration carefully and questioning each entry.

> **Update → Restrict → Encrypt → Log → Review**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Include network device logs in the SIEM, not only endpoints
> - Compare running configuration against a backup to spot changes
> - VPN logins from unusual places deserve review
