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
- Recording only the email indicators and not the collection address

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
