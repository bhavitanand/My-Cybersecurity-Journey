# TryHackMe Room: The Greenholt Phish

**Path:** SOC Level 1  
**Module Type:** Practical (Email Investigation Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
Read from the Subject line.

---

### Q2: What is the sender's display name?

`Mr. James Jackson`

**Explanation:**  
From the From header.

---

### Q3: What is the sender's email address?

`info@mutawamarine[.]com`

**Explanation:**  
The address behind the name.

---

### Q4: Which address receives replies?

`info.mutawamarine@mail[.]com`

**Explanation:**  
A free mail look-alike, so replies leave the claimed domain.

---

### Q5: What is the originating IP?

`192.119.71.157`

**Explanation:**  
From the message source.

---

### Q6: Who owns that IP?

`HostPapa`

**Explanation:**  
WHOIS lookup.

---

### Q7: What is the SPF record of the Return-Path domain?

`v=spf1 include:spf.protection.outlook.com -all`

**Explanation:**  
Only Microsoft's servers are authorised.

---

### Q8: What is its DMARC record?

`v=DMARC1; p=quarantine; fo=1`

**Explanation:**  
Failing mail should be quarantined.

---

### Q9: What is the attachment's file name?

`SWT_#09674321____PDF__.CAB`

**Explanation:**  
It uses "PDF" in the name to mislead.

---

### Q10: What is the SHA256 of the attachment?

`2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f`

**Explanation:**  
Generated with `sha256sum`.

---

### Q11: What is the file size?

`400.26 KB`

**Explanation:**  
From VirusTotal.

---

### Q12: What is the actual file type?

`RAR`

**Explanation:**  
The extension and name do not match the content.

---

### Insight

> Compare the sending IP with what the SPF record allows

---

### Common Struggles

- Missing the different Reply-To address
- Believing the extension
- Looking up the From domain when the question is about the Return-Path domain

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

- Warn the recipient not to reply or pay
- Block the sender, IP and hash
