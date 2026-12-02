# TryHackMe Room: Phishing Prevention

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Email Security Controls)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room covers the **controls that stop phishing** and has a hands-on look at SMTP traffic.

It covers:

- SPF, DKIM, DMARC
- S/MIME
- SMTP response codes
- Inspecting email in Wireshark
- Technical and user defences

> Authentication proves the **sender's domain**, not good intent

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | SPF | Authorised senders | ✔ |
| 3 | DKIM | Signatures | ✔ |
| 4 | DMARC | Policy | ✔ |
| 5 | S/MIME | Signing and encryption | ✔ |
| 6 | SMTP Responses | PCAP analysis | ✔ |
| 7 | Inspecting Emails | IMF and attachments | ✔ |
| 8 | How Organizations Stop Phishing | Layered defence | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- DNS based email authentication
- Public key cryptography for mail
- SMTP status codes
- Email gateways and sandboxing

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn how organisations reduce phishing risk.

---

## Task 2: Sender Policy Framework (SPF)

**Room Objective:**  
Understand which servers may send for a domain.

---

An SPF record is a DNS TXT record.

```text
v=spf1 ip4:127.0.0.1 include:_spf.google.com -all
```

| Part | Meaning |
|-----|--------|
| `v=spf1` | Start of record |
| `ip4:` | Allowed IP |
| `include:` | Allowed domain |
| `-all` | Reject everyone else |

| Result | Intended action |
|-------|----------------|
| Pass, Neutral, None | Accept |
| SoftFail, PermError | Flag |
| Fail, TempError | Reject |

---

### Q1: How many domains may send email for TryHackMe in the record shown?

`3`

**Explanation:**  
Three `include` domains are listed.

---

### Q2: What is the intended action for SoftFail?

`Flag`

**Explanation:**  
Accept but mark as suspicious.

---

## Task 3: DKIM

**Room Objective:**  
Understand message signing.

---

The sending server signs with a private key; the receiver checks with the public key in DNS. DKIM survives forwarding.

```text
v=DKIM1; k=rsa; p=<public_key>
```

---

### Q1: What is the reason for the permerror in the sample header?

`no key for signature`

**Explanation:**  
The public key could not be found.

---

## Task 4: DMARC

**Room Objective:**  
Understand alignment and policy.

---

DMARC requires the visible sender domain to align with SPF or DKIM and states what to do on failure.

```text
v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com
```

| Policy | Effect |
|-------|-------|
| `p=none` | Monitor |
| `p=quarantine` | Send to spam |
| `p=reject` | Block |

---

### Q1: Which policy gives the most protection?

`p=reject`

**Explanation:**  
Failing mail is not delivered.

---

## Task 5: S/MIME

**Room Objective:**  
Understand signing and encryption of messages.

---

| Component | Uses | Provides |
|----------|-----|---------|
| Digital signature | Sender's private key | Authentication, integrity, non-repudiation |
| Encryption | Recipient's public key | Confidentiality |

---

### Q1: Which component ensures only the intended recipient can read the message?

`Encryption`

**Explanation:**  
Only the recipient's private key can decrypt it.

---

### Common Struggles

- Mixing up which key signs and which encrypts

---

## Task 6: Analyzing SMTP Responses

**Room Objective:**  
Filter SMTP codes in `traffic.pcap`.

---

```text
smtp.response.code
smtp.response.code == 220
smtp.response.code == 552
```

---

### Q1: Which filter narrows results by SMTP response code?

`smtp.response.code`

**Explanation:**  
The Wireshark field for status codes.

---

### Q2: How many packets contain 220 Service ready?

`19`

**Explanation:**  
Count after filtering on 220.

---

### Q3: Which code was returned for the email blocked by spamhaus.org?

`553`

**Explanation:**  
Found in the response text.

---

### Q4: What is the full response message?

`Requested action not taken: mailbox name not allowed (553)`

**Explanation:**  
From the packet details.

---

### Q5: How many messages were blocked with code 552?

`6`

**Explanation:**  
Count after filtering on 552.

---

## Task 7: Inspecting Emails and Attachments

**Room Objective:**  
Look inside messages using IMF.

---

```text
smtp
imf
```

IMF (Internet Message Format) exposes sender, recipient, content type and attachments.

---

### Q1: How many SMTP packets are available?

`512`

**Explanation:**  
Count with the `smtp` filter.

---

### Q2: What is the attachment name in packet 270?

`document.zip`

**Explanation:**  
From the packet contents.

---

### Q3: Which host IP is not responding according to packet 270?

`212.253.25.152`

**Explanation:**  
Stated in the undeliverable message.

---

### Q4: Which email client sent attachment.scr?

`Microsoft Outlook Express 6.00.2600.0000`

**Explanation:**  
Shown in the headers with the `imf` filter.

---

### Q5: What encoding does that attachment use?

`base64`

**Explanation:**  
From its transfer encoding header.

---

### Insight

> A .scr attachment is an executable

---

## Task 8: How Organizations Stop Phishing

**Room Objective:**  
Combine technical and human controls.

---

| Technical | User facing |
|----------|------------|
| Email filtering | Warning banners |
| Secure Email Gateways | Report phishing button |
| Link rewriting | Awareness training |
| Sandboxing | Simulations |

---

### Q1: Which technique lets a team observe a file's behaviour safely?

`Sandboxing`

**Explanation:**  
The file runs isolated from real systems.

---

## Task 9: Conclusion

- Authentication, analysis and user reporting work together

---

# Tools / Technologies Introduced

- dmarcian tools
- Google Messageheader
- Wireshark

---

# Email Security Cheat Sheet

| Control | Question it answers |
|--------|--------------------|
| SPF | May this server send? |
| DKIM | Was it signed and unchanged? |
| DMARC | Do they align, and what if not? |
| S/MIME | Who signed, who can read? |

---

# Reflection

Reading authentication results is now part of how I judge a message.

> **SPF + DKIM + DMARC, then still look**

### From a SOC / DFIR POV

- A compromised real account passes all three checks
- SMTP captures show what was blocked and why
