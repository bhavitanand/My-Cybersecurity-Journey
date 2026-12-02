# TryHackMe Room: Man-in-the-Middle Detection

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (MITM Detection)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room investigates a chained attack at **Acme Corp**: ARP spoofing, then DNS spoofing, then SSL stripping to capture credentials.

It covers:

- How MITM works
- ARP spoofing indicators
- DNS spoofing indicators
- SSL stripping

> Intercept, redirect, **downgrade**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Lab Connection | Scenario | ✔ |
| 3 | MITM Overview | Concepts | ✔ |
| 4 | Detecting ARP Spoofing | Interception | ✔ |
| 5 | Unmasking DNS Spoofing | Redirection | ✔ |
| 6 | SSL Stripping | Credential capture | ✔ |

---

# Key Concepts Covered

- Interception and manipulation
- Gratuitous ARP
- Forged DNS responses
- HTTPS downgrade

---

# Room Notes & Task Breakdown

---

## Task 3: MITM Attacks: An Overview

**Room Objective:**  
Understand the types.

---

### Key Learning

- Types include sniffing, session hijacking, SSL stripping and DNS or IP spoofing
- Passive types read, active types alter
- Local network access is often needed

---

Sniffing, session hijacking, SSL stripping, DNS spoofing, IP spoofing, rogue Wi-Fi. The room places MITM mainly in the Exploitation and Installation stages of the Cyber Kill Chain.

---

Passive interception only reads. Active interception also changes what is sent, for example by answering with a false address or removing encryption.

---

### Insight

> Getting in the middle is the means, the data is the goal

---

### Common Struggles

- Mixing up spoofing and sniffing

---

## Task 4: Detecting ARP Spoofing

**Room Objective:**  
Find the interception.

---

### Key Learning

- Forged ARP replies map the gateway IP to the attacker's MAC
- **Gratuitous** ARP is a reply nobody asked for

---

ARP maps IPs to MACs and has **no authentication**, so an attacker can claim the gateway's IP.

Indicators: two MACs for one IP, unsolicited replies, high ARP volume.

```text
arp
arp.opcode == 1
arp.opcode == 2
```

---

```text
arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.10.1
arp.duplicate-address-detected
```

Comparing the MACs in these replies against the known gateway MAC identifies the impostor.

---

### Q1: How many ARP packets came from the gateway MAC?

`10`

**Explanation:**  
Filtered on the real gateway MAC.

---

### Q2: Which MAC impersonated the gateway?

`02:fe:fe:fe:55:55`

**Explanation:**  
A second MAC claiming the gateway IP.

---

### Q3: How many gratuitous replies for 192.168.10.1?

`2`

**Explanation:**  
Replies with no matching request.

---

### Q4: How many MACs claimed 192.168.10.1?

`2`

**Explanation:**  
The real one and the attacker.

---

### Q5: How many spoofing packets did the attacker send?

`14`

**Explanation:**  
Count of the attacker's ARP spoofing packets.

---

### Insight

> Know the real gateway MAC before an incident

---

### Common Struggles

- Not knowing the real gateway MAC beforehand
- Stopping after finding ARP spoofing

---

## Task 5: Unmasking DNS Spoofing

**Room Objective:**  
Find the redirection.

---

### Key Learning

- The attacker answers DNS before the real resolver
- Same query, different answers is the clue

---

The attacker answers the victim's query first with their own IP.

Indicators: multiple answers for one query, replies from an unexpected source, very short TTLs.

---

```text
dns.qry.name == "corp-login.acme-corp.local"
dns.flags.response == 1 && ip.src != 8.8.8.8
```

A corporate name resolving to an unexpected internal host sends the victim to the attacker's page.

---

### Q1: How many DNS responses were seen for corp-login.acme-corp.local?

`211`

**Explanation:**  
Filtered on the domain's responses.

---

### Q2: How many DNS requests were observed from IPs other than 8.8.8.8?

`2`

**Explanation:**  
Filtered by excluding the expected resolver.

---

### Q3: What IP did the forged response return?

`192.168.10.55`

**Explanation:**  
An internal address in place of the real server.

---

### Insight

> Check who answered, not only what the answer was

---

### Common Struggles

- Filtering queries and not responses

---

## Task 6: Spotting SSL Stripping

**Room Objective:**  
Confirm credential capture.

---

### Key Learning

- SSL stripping keeps the victim on **HTTP**
- A cleartext POST to a login page is the evidence

---

SSL stripping keeps the victim on plain HTTP, so form data can be read. A POST over HTTP to a login that should be HTTPS is the sign.

---

```text
http.request.method == "POST" && http.host contains "acme-corp"
```

The attacker can talk HTTPS to the real server while the victim talks HTTP to the attacker. HSTS is the usual protection, since the browser then refuses to downgrade.

---

### Q1: How many POST requests went to the domain?

`1`

**Explanation:**  
Filtered HTTP POSTs for the host.

---

### Q2: What password was exposed?

`Secret123!`

**Explanation:**  
Readable in the plaintext POST body.

---

### Insight

> A login page on HTTP is an incident, not a glitch

---

### Common Struggles

- Assuming a working login page means a secure one

---

# Tools / Technologies Introduced

- Wireshark
- Splunk (`index=network_logs`)

---

# MITM Cheat Sheet

| Stage | Check |
|------|------|
| ARP | Duplicate IP claims |
| DNS | Unexpected responder or answer |
| TLS | HTTP where HTTPS is expected |

---

# Reflection

Each stage only made sense once linked to the one before.

> **ARP → DNS → Credentials**

### From a SOC / DFIR POV

- Reset exposed credentials at once
- Switch protections such as dynamic ARP inspection help prevent this
