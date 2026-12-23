<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-01-secure-network-architecture.svg" alt="Secure Network Architecture banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Secure Network Architecture

**Path:** Security Engineer  
**Module Type:** Concept + Analysis (VLANs, ACLs, Zones)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtosecurityarchitecture"><img src="https://cdn-images.tryhackme.com/room-icons/586c197ba07f9caf94b6ef056632f831.png" width="110" alt="Secure Network Architecture room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtosecurityarchitecture"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room turns a network that merely works into one that **contains** a compromise.

It covers:

- VLANs, trunks and router on a stick
- Security zones
- ACLs, stateful firewalls and zone-pairs
- SSL/TLS inspection
- DHCP snooping and dynamic ARP inspection

> A route between two VLANs is **not** a security boundary

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Design goals | ✔ |
| 2 | Network Segmentation | VLANs and trunks | ✔ |
| 3 | Common Secure Network Architecture | Security zones | ✔ |
| 4 | Network Security Policies and Controls | ACLs | ✔ |
| 5 | Zone-Pair Policies and Filtering | Directional firewall rules | ✔ |
| 6 | Validating Network Traffic | SSL inspection | ✔ |
| 7 | Addressing Common Attacks | DHCP and ARP defences | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Layer 2 segmentation with 802.1Q
- Zones by trust level
- Stateless against stateful filtering
- Default drop, then explicit allows

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Internet")
    n1("Firewall")
    n2("DMZ")
    n3("Firewall rules")
    n4("Internal VLANs")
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
  root((Secure Network Architecture))
    Introduction
      Design goals
    Network Segmentation
      VLANs and trunks
    Common Secure Network Architecture
      Security zones
    Network Security Policies and Controls
      ACLs
    Zone-Pair Policies and Filtering
      Directional firewall rules
    Validating Network Traffic
      SSL inspection
    Addressing Common Attacks
      DHCP and ARP defences
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Network Segmentation

**Room Objective:**  
Separate devices at layer 2 with VLANs.

---

### Key Learning

- Segmentation (VLANs and subnets) limits who can reach what
- Separating systems contains a compromise
- Traffic between VLANs needs routing, where it can be filtered

---

Subnets alone do not restrict anything if routes exist, so an infected visitor laptop can reach servers. **VLANs** tag frames with 802.1Q, a vendor-neutral standard. Untagged traffic goes to the **native VLAN**.

```bash
ovs-vsctl show
ovs-vsctl set port eth1 tag=10
ovs-vsctl set port eth0 tag=10 vlan_mode=native-untagged
```

To route between VLANs, **router on a stick (ROAS)** uses one trunk from switch to router, with a virtual sub-interface per VLAN:

```text
set interfaces ethernet eth0 vif 10 address '192.168.100.1/24'
```

Routing makes the VLANs reachable to each other, so filtering is still needed.

---

### Why subnets are not enough

A visitor brings a laptop infected with a remote access trojan. With only subnetting, it can reach anything it has a route to, including sensitive servers. **VLANs** segment at layer 2 on the switch.

The **802.1Q (dot1q)** tag added to a frame records its VLAN, and being a standard it works between vendors. The room demonstrates with Open vSwitch:

```bash
ovs-vsctl show
ovs-vsctl set port <interface> tag=<id>
ovs-vsctl set port eth0 tag=10 vlan_mode=native-untagged
```

The last line sets a **native VLAN**, which catches untagged traffic. VLANs cannot talk to each other without routing. **Router on a Stick** does it over one **trunk** link between switch and router, instead of a physical link per VLAN.

---

### Q1: How many trunks are present in this configuration?

`4`

> [!NOTE]
> **Explanation:**  
> The lab configures trunks as bridges, and the output shows br0 to br3.

---

### Q2: What is the VLAN tag ID for interface eth12?

`30`

> [!NOTE]
> **Explanation:**  
> Shown as `tag: 30` under the eth12 port.

---

### Insight

> [!TIP]
> A flat network lets one foothold reach everything

---

### Common Struggles

> [!WARNING]
> - Thinking a VLAN alone filters traffic

---

## Task 3: Common Secure Network Architecture

**Room Objective:**  
Group assets into security zones.

---

### Key Learning

- Zones such as external, DMZ and restricted carry different trust
- The DMZ holds services that must be reachable from outside
- Restricted zones hold the most sensitive systems

---

| Zone | Holds | Examples |
|------|-------|----------|
| External | Everything outside our control | Internet clients |
| DMZ | Buffer between untrusted and internal | Public servers, guests, BYOD |
| Trusted | Internal devices without sensitive data | Workstations |
| Restricted | High-risk systems and data | Domain controllers, client data |
| Management | Infrastructure administration | Hypervisor management, backups |
| Audit | Security monitoring | SIEM, telemetry |

---

| Zone | What goes in it | Examples |
|-----|----------------|---------|
| External | Everything outside our control | Visitors to a web server |
| DMZ | Buffer between untrusted and internal | Public servers, guests, BYOD, remote users |
| Trusted | Internal, nothing highly sensitive | Workstations, B2B |
| Restricted | High risk servers and data | Domain controllers, client information |
| Management | Managing devices and services | Virtualisation management, backup servers |
| Audit | Security and monitoring | SIEM, telemetry |

Zones define who is in a VLAN and how traffic may enter and leave. Management and audit are often merged. Company policy and compliance decide the rules as much as technology does.

---

### Q1: What zone would a user connecting to a public web server be in?

`External`

> [!NOTE]
> **Explanation:**  
> The visitor is outside the organisation's control.

---

### Q2: What zone would a public web server be in?

`DMZ`

> [!NOTE]
> **Explanation:**  
> It must be reachable from outside but kept away from internal systems.

---

### Q3: What zone would a core domain controller be placed in?

`Restricted`

> [!NOTE]
> **Explanation:**  
> It is among the most sensitive assets.

---

### Insight

> [!TIP]
> Public services belong in the DMZ, not beside internal data

---

### Common Struggles

> [!WARNING]
> - Placing a database in the same zone as a public web server

---

## Task 4: Network Security Policies and Controls

**Room Objective:**  
Filter traffic with access control lists.

---

### Key Learning

- Policies and ACLs state what may pass
- Rules match on source, destination, protocol and port
- Anything not allowed should be dropped

---

An **ACL** is a list of **ACEs** (entries), each with an action and match criteria. In VyOS:

```text
set policy access-list 1 rule 1 action permit
set policy access-list 1 rule 1 source 10.10.212.209
```

ACLs on a router are **stateless** and cannot express much beyond addresses.

---

An **Access Control List (ACL)** is a ruleset made of **Access Control Entries**, each matching criteria such as source or destination and giving an action. On a router it decides whether to forward or drop.

```text
set policy access-list <acl_number> description <text>
set policy access-list <acl_number> rule <rule> action <permit|deny>
set policy access-list <acl_number> rule <rule> <source|destination> <any|host|inverse-mask|network>
```

This is the VyOS syntax the room uses.

---

### Q1: According to the corresponding ACL policy, will the first packet result in a drop or accept?

`accept`

> [!NOTE]
> **Explanation:**  
> Its source is inside the permitted 10.10.212.0/24 range.

---

### Q2: According to the corresponding ACL policy, will the second packet result in a drop or accept?

`drop`

> [!NOTE]
> **Explanation:**  
> The policy denies that destination address, and the packet is going to it.

---

### Insight

> [!TIP]
> Rule order decides the outcome

---

### Common Struggles

> [!WARNING]
> - Leaving a broad accept above specific drops

---

## Task 5: Zone-Pair Policies and Filtering

**Room Objective:**  
Enforce policy in each direction between zones.

---

### Key Learning

- Zone-pair policies control traffic by direction between zones
- Zones group interfaces by trust
- Policies are applied to a pair of zones

---

A **stateful** firewall tracks connections. A **zone-pair** is a one-way policy between two zones, so LAN to DMZ and DMZ to LAN are written separately.

```text
set zone-policy zone dmz default-action drop
set zone-policy zone dmz interface eth0.30
set zone-policy zone LAN from WAN firewall name lan-wan
```

Each ruleset starts by accepting established and related traffic and dropping invalid packets, then adds specific rules with logging. Anything not allowed hits the default drop. IPv6 needs its own rules.

---

A **stateless** filter judges each packet alone, which is how basic ACLs work. A **stateful** firewall follows the connection, so it can decide using the protocol, port and state.

A **zone pair** is a stateful policy for **one direction**, for example DMZ to LAN. Every zone needs a pair with every other zone in both directions, which gives the most visibility and control.

```text
set zone-policy zone dmz default-action drop
set zone-policy zone dmz interface eth0.30
```

`eth0.30` means VLAN 30 on a sub interface of `eth0`. Start from a default of drop and then allow what each direction needs.

---

### Q1: What is the flag found after filling in all blanks on the static site?

`THM{M05tly_53cure}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the zone-pair table.

---

### Insight

> [!TIP]
> Each direction needs its own decision

---

### Common Struggles

> [!WARNING]
> - Assuming a rule covers return and reverse traffic

---

## Task 6: Validating Network Traffic

**Room Objective:**  
Understand what SSL/TLS inspection gives and costs.

---

### Key Learning

- Test that the policy behaves as designed
- Firewalls and UTM devices inspect what passes
- Logs show whether traffic matched the intended rule

---

A phishing implant beaconing over HTTPS looks like normal web traffic. **SSL/TLS inspection** has a proxy decrypt it and hand it to a **UTM** platform for web filtering and IPS. The cost is that the proxy is a deliberate man-in-the-middle that can see passwords, and attackers can still hide behind trusted cloud services.

---

The firewall allows HTTPS from the DMZ, so an implant on an internal machine that beacons over HTTPS looks like normal traffic. **SSL/TLS inspection** places a proxy that decrypts, passes the content to a **Unified Threat Management** platform (web filtering, IPS) and re-encrypts.

The cost is that it is a man in the middle by design, able to see passwords and private data, so the organisation has to weigh it against the risk. It can also be sidestepped by routing through a cloud provider or a trusted domain that is exempted.

---

### Q1: Does SSL inspection require a man-in-the-middle proxy? (Y/N)

`Y`

> [!NOTE]
> **Explanation:**  
> Traffic cannot be inspected without being decrypted in the middle.

---

### Q2: What platform processes data sent from an SSL proxy?

`Unified Threat Management`

> [!NOTE]
> **Explanation:**  
> The UTM runs the inspection services on the decrypted traffic.

---

### Insight

> [!TIP]
> An untested rule set is an assumption

---

### Common Struggles

> [!WARNING]
> - Only testing what should be allowed

---

## Task 7: Addressing Common Attacks

**Room Objective:**  
Stop rogue DHCP and ARP spoofing at the switch.

---

### Key Learning

- DHCP snooping and ARP inspection stop common layer 2 attacks
- DHCP snooping keeps a binding table of valid leases
- Dynamic ARP inspection checks ARP against that table

---

**DHCP snooping** treats untrusted ports with suspicion and records their leases in the **DHCP binding database**. It drops DHCP server traffic from untrusted places, mismatched MAC and client hardware addresses, DHCPRELEASE or DECLINE from the wrong interface and unexpected relay addresses.

**Dynamic ARP inspection** compares the MAC and IP in each ARP packet with that database and drops and logs mismatches.

```text
show ip dhcp snooping binding
```

---

### DHCP snooping

Runs on the switch and acts like a firewall between untrusted hosts and trusted DHCP servers, which stops rogue servers. It records leases in a **DHCP binding database** and drops, for example, messages where the source MAC does not match the client hardware address, releases or declines on the wrong interface and packets with an unexpected relay agent address.

### Dynamic ARP Inspection

Compares the sender's IP and MAC in an ARP packet with that binding database and drops and logs mismatches. This is why the two are used together.

```text
show ip dhcp snoop bind
```

---

### Q1: Where does DHCP snooping store leased IP addresses from untrusted hosts?

`DHCP Binding Database`

> [!NOTE]
> **Explanation:**  
> The switch keeps the lease information there for validation.

---

### Q2: Will a switch drop or accept a DHCPRELEASE packet?

`Drop`

> [!NOTE]
> **Explanation:**  
> In the case described, it arrives on an untrusted interface that does not match the registered one.

---

### Q3: Does dynamic ARP inspection use the DHCP binding database? (Y/N)

`Y`

> [!NOTE]
> **Explanation:**  
> It is the source of truth for address pairs.

---

### Q4: Dynamic ARP inspection will match an IP address and what other packet detail?

`MAC Address`

> [!NOTE]
> **Explanation:**  
> ARP links the two, so both are checked.

---

### Insight

> [!TIP]
> Segmentation decides how far an attacker can go after the first host

---

### Common Struggles

> [!WARNING]
> - Assuming a VLAN isolates traffic even when routes exist
> - Writing one direction of a zone-pair and forgetting the other
> - Confusing DHCP snooping with ARP inspection

---

# Tools / Technologies Introduced

- Open vSwitch
- VyOS
- UTM and SSL proxy

---

# Network Architecture Cheat Sheet

| Threat | Control |
|--------|---------|
| Flat network | VLANs and zones |
| Unwanted inter-zone traffic | Zone-pairs, default drop |
| Hidden HTTPS beacon | TLS inspection |
| Rogue DHCP | DHCP snooping |
| ARP spoofing | Dynamic ARP inspection |

---

# Reflection

The point that stuck was that routing undoes segmentation unless the firewall policy puts it back.

> **Segment → Zone → Filter → Inspect**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Dropped inter-zone traffic with logging is a good source of lateral movement alerts
> - The DHCP binding table helps tie an IP to a device at a point in time
> - A visibility gap exists wherever traffic is not decrypted or logged
