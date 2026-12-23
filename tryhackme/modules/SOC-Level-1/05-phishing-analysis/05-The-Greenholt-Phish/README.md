<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-05-the-greenholt-phish.svg" alt="The Greenholt Phish banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: The Greenholt Phish

**Path:** SOC Level 1  
**Module Type:** Practical (Email Investigation Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails5fgjlzxc"><img src="https://cdn-images.tryhackme.com/room-icons/808fb6095e5b1b6ead138077732c725d.png" width="110" alt="The Greenholt Phish room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails5fgjlzxc"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A sales executive at **Greenholt PLC** reported an email from a "known customer" with a generic greeting, an unexpected money transfer topic and an unsolicited attachment. The task is to decide whether it is genuine.

It covers:

- Header analysis
- SPF and DMARC lookups
- Attachment hashing and file type

> Familiar name, **unfamiliar behaviour**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | A Message That Doesn't Add Up | Full email investigation | ✔ |

---

# Key Concepts Covered

- Sender and Reply-To mismatch
- Originating IP ownership
- DNS authentication records
- Disguised attachments

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Suspicious email")
        n1("Reply-To mismatch")
        n2("Originating IP")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("SPF and DMARC records")
        n4("Attachment type")
        n5("Verdict: phishing")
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

# Room Notes & Task Breakdown

---

## Task 1: A Message That Doesn't Add Up

**Room Objective:**  
Investigate `challenge.eml`.

---

### Key Learning

- A "known customer" with unusual behaviour: generic greeting, surprise money request, unexpected attachment
- Check headers, then the sender domain's records, then the file
- The extension and the real file type are separate things

---

The case comes from a sales executive at Greenholt PLC, escalated to the SOC. The point of the report is that the message did not match how this customer normally writes, which is exactly the signal automated checks cannot produce.

### Method

| Stage | What I looked at | Why |
|------|-----------------|-----|
| Headers | Subject, From, Reply-To, originating IP | Who it claims to be and where answers go |
| Origin | WHOIS of the IP | Whether it fits the claimed company |
| DNS | SPF and DMARC of the Return-Path domain | What the domain actually authorises |
| Attachment | Name, SHA256, VirusTotal size and type | What the file really is |

```bash
sha256sum <attachment>
file <attachment>
```

The Reply-To pointing at a free mail service means that even if the From address looked right, any answer about the payment would go to the attacker.

---

### Q1: What is the Transfer Reference Number in the subject?

`09674321`

> [!NOTE]
> **Explanation:**  
> Read from the Subject line.

---

### Q2: What is the sender's display name?

`Mr. James Jackson`

> [!NOTE]
> **Explanation:**  
> From the From header.

---

### Q3: What is the sender's email address?

`info@mutawamarine[.]com`

> [!NOTE]
> **Explanation:**  
> The address behind the name.

---

### Q4: Which address receives replies?

`info.mutawamarine@mail[.]com`

> [!NOTE]
> **Explanation:**  
> A free mail look-alike, so replies leave the claimed domain.

---

### Q5: What is the originating IP?

`192.119.71.157`

> [!NOTE]
> **Explanation:**  
> From the message source.

---

### Q6: Who owns that IP?

`HostPapa`

> [!NOTE]
> **Explanation:**  
> WHOIS lookup.

---

### Q7: What is the SPF record of the Return-Path domain?

`v=spf1 include:spf.protection.outlook.com -all`

> [!NOTE]
> **Explanation:**  
> Only Microsoft's servers are authorised.

---

### Q8: What is its DMARC record?

`v=DMARC1; p=quarantine; fo=1`

> [!NOTE]
> **Explanation:**  
> Failing mail should be quarantined.

---

### Q9: What is the attachment's file name?

`SWT_#09674321____PDF__.CAB`

> [!NOTE]
> **Explanation:**  
> It uses "PDF" in the name to mislead.

---

### Q10: What is the SHA256 of the attachment?

`2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f`

> [!NOTE]
> **Explanation:**  
> Generated with `sha256sum`.

---

### Q11: What is the file size?

`400.26 KB`

> [!NOTE]
> **Explanation:**  
> From VirusTotal.

---

### Q12: What is the actual file type?

`RAR`

> [!NOTE]
> **Explanation:**  
> The extension and name do not match the content.

---

### Insight

> [!TIP]
> Compare the sending IP with what the SPF record allows

---

### Common Struggles

> [!WARNING]
> - Missing the different Reply-To address
> - Believing the extension
> - Looking up the From domain when the question is about the Return-Path domain

---

# Tools / Technologies Introduced

- WHOIS
- SPF and DMARC lookup tools
- `sha256sum`
- VirusTotal

---

# Investigation Cheat Sheet

1. Subject and sender
2. Reply-To
3. Originating IP and WHOIS
4. SPF and DMARC
5. Hash and identify the attachment

---

# Reflection

Several small mismatches together make the case.

> **Name → Address → Origin → Attachment**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Warn the recipient not to reply or pay
> - Block the sender, IP and hash
