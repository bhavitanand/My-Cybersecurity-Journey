# TryHackMe Room: Secure Network Architecture

**Path:** Security Engineer  
**Module Type:** Concept + Analysis (VLANs, ACLs, Zones)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

**Explanation:**  
The lab configures trunks as bridges, and the output shows br0 to br3.

---

### Q2: What is the VLAN tag ID for interface eth12?

`30`

**Explanation:**  
Shown as `tag: 30` under the eth12 port.

---

### Insight

> A flat network lets one foothold reach everything

---

### Common Struggles

- Thinking a VLAN alone filters traffic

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

**Explanation:**  
The visitor is outside the organisation's control.

---

### Q2: What zone would a public web server be in?

`DMZ`

**Explanation:**  
It must be reachable from outside but kept away from internal systems.

---

### Q3: What zone would a core domain controller be placed in?

`Restricted`

**Explanation:**  
It is among the most sensitive assets.

---

### Insight

> Public services belong in the DMZ, not beside internal data

---

### Common Struggles

- Placing a database in the same zone as a public web server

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

**Explanation:**  
Its source is inside the permitted 10.10.212.0/24 range.

---

### Q2: According to the corresponding ACL policy, will the second packet result in a drop or accept?

`drop`

**Explanation:**  
The policy denies that destination address, and the packet is going to it.

---

### Insight

> Rule order decides the outcome

---

### Common Struggles

- Leaving a broad accept above specific drops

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

**Explanation:**  
Shown after completing the zone-pair table.

---

### Insight

> Each direction needs its own decision

---

### Common Struggles

- Assuming a rule covers return and reverse traffic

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

**Explanation:**  
Traffic cannot be inspected without being decrypted in the middle.

---

### Q2: What platform processes data sent from an SSL proxy?

`Unified Threat Management`

**Explanation:**  
The UTM runs the inspection services on the decrypted traffic.

---

### Insight

> An untested rule set is an assumption

---

### Common Struggles

- Only testing what should be allowed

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

**Explanation:**  
The switch keeps the lease information there for validation.

---

### Q2: Will a switch drop or accept a DHCPRELEASE packet?

`Drop`

**Explanation:**  
In the case described, it arrives on an untrusted interface that does not match the registered one.

---

### Q3: Does dynamic ARP inspection use the DHCP binding database? (Y/N)

`Y`

**Explanation:**  
It is the source of truth for address pairs.

---

### Q4: Dynamic ARP inspection will match an IP address and what other packet detail?

`MAC Address`

**Explanation:**  
ARP links the two, so both are checked.

---

### Insight

> Segmentation decides how far an attacker can go after the first host

---

### Common Struggles

- Assuming a VLAN isolates traffic even when routes exist
- Writing one direction of a zone-pair and forgetting the other
- Confusing DHCP snooping with ARP inspection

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

- Dropped inter-zone traffic with logging is a good source of lateral movement alerts
- The DHCP binding table helps tie an IP to a device at a point in time
- A visibility gap exists wherever traffic is not decrypted or logged
