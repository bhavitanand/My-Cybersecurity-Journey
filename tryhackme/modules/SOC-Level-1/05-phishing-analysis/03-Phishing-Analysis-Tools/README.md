# TryHackMe Room: Phishing Analysis Tools

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Analysis Tooling)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room covers **what to collect** from a suspicious email and the tools that help analyse it, then applies them to three cases.

It covers:

- Header and body artifacts
- Reputation lookups
- Malware sandboxes
- PhishTool
- Case work

> Collect artifacts first, **judge them second**

Malicious indicators below are defanged. They hosted real malicious content.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Identifying Artifacts | What to collect | ✔ |
| 3 | Email Header Analysis | Header tools | ✔ |
| 4 | Email Body Analysis | Links and hashes | ✔ |
| 5 | Malware Sandboxes | Safe execution | ✔ |
| 6 | Using PhishTool | One platform | ✔ |
| 7 | Your Account Is on Hold | Case 1 | ✔ |
| 8 | Update Payment Details | Case 2 | ✔ |
| 9 | Excel Executable | Case 3 | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Email artifacts and IOCs
- IP, URL and hash reputation
- Dynamic analysis in a sandbox
- Case documentation

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Build on header and body analysis with tools.

---

## Task 2: Identifying Artifacts

**Room Objective:**  
Know what to record.

---

| Header | Body |
|-------|-----|
| Sender address and IP | URLs, expanded if shortened |
| Subject | Attachment names |
| Recipient (To/CC/BCC) | Attachment hashes |
| Reply-To | |
| Date and time | |

---

## Task 3: Email Header Analysis

**Room Objective:**  
Analyse headers and reputation.

---

| Tool | Use |
|-----|----|
| Google Messageheader | Sender IP, routing, misconfiguration |
| Message Header Analyzer | Same purpose |
| IPinfo | Location and owner of an IP |
| URLScan.io | Browse a URL safely and screenshot it |
| Talos Reputation Center | IP and domain reputation |

---

### Q1: What is the SPF result in the Messageheader analysis shown?

`pass`

**Explanation:**  
Read from the tool output. A pass alone does not prove the mail is safe.

---

## Task 4: Email Body Analysis

**Room Objective:**  
Extract links and hash attachments.

---

- Copy link address instead of clicking
- URL extractors or CyberChef pull all links
- Download attachments only in a lab or sandbox

```bash
sha256sum shady_attachment.pdf
```

Check the hash in Talos or VirusTotal.

---

### Q1: Which Linux command gets the SHA256 of an attachment?

`sha256sum`

**Explanation:**  
It prints the hash used for lookups.

---

## Task 5: Malware Sandboxes

**Room Objective:**  
Observe behaviour safely.

---

| Sandbox | Note |
|--------|-----|
| ANY.RUN | Interactive, real time |
| Hybrid Analysis | Behaviour reports |
| Joe Sandbox | Static and dynamic reports |

---

## Task 6: Using PhishTool

**Room Objective:**  
Use one platform for the whole analysis.

---

Shows rendered and raw views, authentication results, transmission path, URLs and attachments, with VirusTotal integration and case resolution notes.

---

### Q1: Which VirusTotal vendor categorised the URLs as phishing?

`SafeToOpen`

**Explanation:**  
Shown in the example analysis.

---

## Task 7: Your Account Is on Hold

**Room Objective:**  
Triage Phish3Case1.eml as an L1 analyst.

---

### Q1: Which brand is being impersonated?

`Netflix`

**Explanation:**  
The design copies its billing mail.

---

### Q2: Who is the intended recipient?

`redacted@yahoo.com`

**Explanation:**  
From the headers.

---

### Q3: What is the Received: from IP address?

`10.197.37.234`

**Explanation:**  
From the message source.

---

### Q4: Which domain of interest appears in the Return-Path?

`etekno[.]xyz`

**Explanation:**  
Unrelated to the claimed brand.

---

### Q5: What is the shortened URL behind UPDATE ACCOUNT NOW?

`hxxps://t[.]co/yuxfZm8KPg?amp=1`

**Explanation:**  
Copied from the button, not visited.

---

## Task 8: Update Payment Details

**Room Objective:**  
Read an ANY.RUN report on a PDF.

---

### Q1: How does ANY.RUN classify it?

`Suspicious activity`

**Explanation:**  
Shown as the report verdict.

---

### Q2: What is the name of the malicious PDF?

`Payment-updateid.pdf`

**Explanation:**  
The analysed object.

---

### Q3: What is its MD5 hash?

`4a2775eae2ebef41901a3f08d3b857c8`

**Explanation:**  
From the report's file details.

---

### Q4: What URL appears in the Processes tab?

`hxxps://lihi1[.]com/JqdmJ`

**Explanation:**  
Opened from within the PDF.

---

### Q5: Which IP does that domain resolve to?

`35.244.149.249`

**Explanation:**  
From the DNS and connection data.

---

## Task 9: Excel Executable

**Room Objective:**  
Trace an exploit from a spreadsheet.

---

### Q1: What is the Excel attachment's name?

`CBJ200620039539.xlsx`

**Explanation:**  
The analysed file.

---

### Q2: What suspicious process is created?

`EQNEDT32.EXE`

**Explanation:**  
Office's old Equation Editor should rarely run.

---

### Q3: What is its full path?

`C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE`

**Explanation:**  
From the process details.

---

### Q4: Which CVE does the file try to exploit?

`CVE-2017-11882`

**Explanation:**  
A memory corruption flaw in Equation Editor.

---

### Q5: Which domain served the next malware?

`biz9holdings[.]com`

**Explanation:**  
Seen in the network activity.

---

### Q6: What network threat is associated with the download?

`ET INFO Suspicious GET Request with Possible COVID-19 URI M1`

**Explanation:**  
The IDS signature that matched.

---

### Insight

> A document that starts Equation Editor is not just a document

---

### Common Struggles

- Treating one clean result as proof of safety
- Uploading sensitive files to public sandboxes

---

## Task 10: Conclusion

- A structured collection step makes tool results easier to use

---

# Tools / Technologies Introduced

- Messageheader, IPinfo, URLScan.io, Talos
- VirusTotal, ANY.RUN, Hybrid Analysis, Joe Sandbox
- PhishTool

---

# Analysis Cheat Sheet

1. Collect artifacts
2. Check reputation
3. Hash attachments
4. Detonate in a sandbox
5. Record IOCs and verdict

---

# Reflection

Tools speed up the work but the verdict is still the analyst's.

> **Artifact → Lookup → Behaviour → Verdict**

### From a SOC / DFIR POV

- Sandbox IOCs can be hunted across the estate
- Old exploits still show up in new campaigns
