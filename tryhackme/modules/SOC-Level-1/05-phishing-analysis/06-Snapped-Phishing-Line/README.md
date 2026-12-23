<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-06-snapped-phishing-line.svg" alt="Snapped Phish-ing Line banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Snapped Phish-ing Line

**Path:** SOC Level 1  
**Module Type:** Practical (Incident Investigation Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/snappedphishingline"><img src="https://cdn-images.tryhackme.com/room-icons/2744ff6e0642617d15b7e866a189531a.png" width="110" alt="Snapped Phish-ing Line room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/snappedphishingline"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

At **SwiftSpend Financial**, several staff received a suspicious email and some had already entered their passwords and lost access. The task is to find the scope and how the attacker operated.

It covers:

- Reviewing multiple reported emails
- Following a redirect
- Retrieving and examining a phishing kit
- Threat intelligence on the kit

> The attacker's **kit tells their story**

Indicators below are defanged.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | A Series of Suspicious Emails | Full campaign investigation | ✔ |

---

# Key Concepts Covered

- Campaign scoping
- Phishing kits
- Exposed directories and logs
- Exfiltration address in kit source

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Phishing email")
    n1("Fake login page")
    n2("Kit on server")
    n3("Stolen credentials")
    n4("Attacker mailbox")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: A Series of Suspicious Emails

**Room Objective:**  
Investigate the emails, the site and the kit inside the lab VM.

---

### Key Learning

- Several departments received mail and some users already submitted credentials
- Follow the chain: email, attachment, page, kit, collection log
- Phishing kits left on the server expose how the campaign works

---

The scenario is at SwiftSpend Financial. Because accounts are already affected, this is both phishing analysis and the start of incident response: the questions are who received it, who gave away a password and where it went.

### Investigation Flow

1. Open the messages in the `phish-emails` folder and note sender and recipients
2. Inspect the attachment to find where it redirects, using the lab browser only
3. Browse the exposed `/data` path on the site and collect the kit
4. Hash the kit and check it on VirusTotal
5. Read the log for submitted credentials and `submit.php` for the destination address

A phishing kit is the packaged fake site. Its server side script shows where stolen data is sent, which gives an indicator that is not visible in the email at all. All of this was done inside the isolated lab machine.

---

### Q1: Who received the "Quote for Services Rendered" email?

`William McClean`

> [!NOTE]
> **Explanation:**  
> Found in the phish-emails folder.

---

### Q2: Which address sent the phishing emails?

`Accounts.Payable@groupmarketingonline[.]icu`

> [!NOTE]
> **Explanation:**  
> From the sender header.

---

### Q3: What is the root domain of the redirect in Zoe Duncan's attachment?

`kennaroads[.]buzz`

> [!NOTE]
> **Explanation:**  
> Found inside the attached file.

---

### Q4: Which company does the login page imitate?

`Microsoft`

> [!NOTE]
> **Explanation:**  
> Seen when opened in the VM browser.

---

### Q5: What archive is exposed in `/data`?

`Update365.zip`

> [!NOTE]
> **Explanation:**  
> The attacker left the kit downloadable.

---

### Q6: What is the SHA256 of the kit?

`ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686`

> [!NOTE]
> **Explanation:**  
> Generated with `sha256sum`.

---

### Q7: Besides phishing, what threat category is assigned?

`Trojan`

> [!NOTE]
> **Explanation:**  
> From VirusTotal.

---

### Q8: How many files does the archive contain?

`49`

> [!NOTE]
> **Explanation:**  
> From the VirusTotal details page.

---

### Q9: Which user submitted credentials more than once?

`michael.ascot@swiftspend[.]finance`

> [!NOTE]
> **Explanation:**  
> Read from the log under `/data/Update365/`.

---

### Q10: Which address collects the credentials?

`m3npat@yandex[.]com`

> [!NOTE]
> **Explanation:**  
> Found in `submit.php`.

---

### Q11: Decode flag.txt. What is the value?

`THM{pL4y_w1Th_tH3_URL}`

> [!NOTE]
> **Explanation:**  
> Decoded with CyberChef.

---

### Insight

> [!TIP]
> Attackers make configuration mistakes too

---

### Common Struggles

> [!WARNING]
> - Stopping at the first email
> - Forgetting to check which users submitted data
> - Recording only the email indicators and not the collection address

---

# Tools / Technologies Introduced

- CyberChef
- VirusTotal
- `sha256sum`

---

# Campaign Investigation Cheat Sheet

1. List all recipients
2. Extract links and attachments
3. Identify the impersonated service
4. Analyse the kit if lawfully available in the lab
5. Find affected users
6. Reset credentials, revoke sessions, block indicators

---

# Reflection

This felt closest to a full incident: scope, evidence and impact.

> **Email → Site → Kit → Victims**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - The credential log defines who needs a reset first
> - Kit contents give indicators to hunt for
