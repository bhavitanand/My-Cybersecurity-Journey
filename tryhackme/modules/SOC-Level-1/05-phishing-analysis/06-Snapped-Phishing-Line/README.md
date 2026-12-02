# TryHackMe Room: Snapped Phish-ing Line

**Path:** SOC Level 1  
**Module Type:** Practical (Incident Investigation Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: A Series of Suspicious Emails

**Room Objective:**  
Investigate the emails, the site and the kit inside the lab VM.

---

### Q1: Who received the "Quote for Services Rendered" email?

`William McClean`

**Explanation:**  
Found in the phish-emails folder.

---

### Q2: Which address sent the phishing emails?

`Accounts.Payable@groupmarketingonline[.]icu`

**Explanation:**  
From the sender header.

---

### Q3: What is the root domain of the redirect in Zoe Duncan's attachment?

`kennaroads[.]buzz`

**Explanation:**  
Found inside the attached file.

---

### Q4: Which company does the login page imitate?

`Microsoft`

**Explanation:**  
Seen when opened in the VM browser.

---

### Q5: What archive is exposed in `/data`?

`Update365.zip`

**Explanation:**  
The attacker left the kit downloadable.

---

### Q6: What is the SHA256 of the kit?

`ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686`

**Explanation:**  
Generated with `sha256sum`.

---

### Q7: Besides phishing, what threat category is assigned?

`Trojan`

**Explanation:**  
From VirusTotal.

---

### Q8: How many files does the archive contain?

`49`

**Explanation:**  
From the VirusTotal details page.

---

### Q9: Which user submitted credentials more than once?

`michael.ascot@swiftspend[.]finance`

**Explanation:**  
Read from the log under `/data/Update365/`.

---

### Q10: Which address collects the credentials?

`m3npat@yandex[.]com`

**Explanation:**  
Found in `submit.php`.

---

### Q11: Decode flag.txt. What is the value?

`THM{pL4y_w1Th_tH3_URL}`

**Explanation:**  
Decoded with CyberChef.

---

### Insight

> Attackers make configuration mistakes too

---

### Common Struggles

- Stopping at the first email
- Forgetting to check which users submitted data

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

- The credential log defines who needs a reset first
- Kit contents give indicators to hunt for
