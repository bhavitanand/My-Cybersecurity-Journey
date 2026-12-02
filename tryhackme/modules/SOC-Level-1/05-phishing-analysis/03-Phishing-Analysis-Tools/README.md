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

### Key Learning

- Moves from reading source by hand to using tools
- Ends with three real cases to investigate

---

Manual analysis from the earlier rooms still sits underneath. The tools mainly save time and add outside knowledge, such as whether other people have already seen an IP, URL or file.

---

### Insight

> A tool answers faster, but I still have to know what to ask it

---

### Common Struggles

- Jumping to tools before collecting the artefacts

---

## Task 2: Identifying Artifacts

**Room Objective:**  
Know what to record.

---

### Key Learning

- Collect artefacts **before** judging
- Split them into header and body artefacts
- A hash lets me look up a file without sharing it

---

| Header | Body |
|-------|-----|
| Sender address and IP | URLs, expanded if shortened |
| Subject | Attachment names |
| Recipient (To/CC/BCC) | Attachment hashes |
| Reply-To | |
| Date and time | |

---

Writing these down first gives the same starting point for every case, and the list becomes the indicator section of the ticket. The sender IP is worth a reverse lookup, and a shortened URL should be recorded both as seen and as expanded.

---

### Insight

> What I collect now is what the detection rule will be built from later

---

### Common Struggles

- Forgetting Reply-To, date or recipients

---

## Task 3: Email Header Analysis

**Room Objective:**  
Analyse headers and reputation.

---

### Key Learning

- Header analysers pull out route, sender IP and authentication results
- Reputation services say whether an indicator is already known
- URLScan visits the site so I do not have to

---

| Tool | Use |
|-----|----|
| Google Messageheader | Sender IP, routing, misconfiguration |
| Message Header Analyzer | Same purpose |
| IPinfo | Location and owner of an IP |
| URLScan.io | Browse a URL safely and screenshot it |
| Talos Reputation Center | IP and domain reputation |

---

Pasting a full header into Messageheader shows the hops and delays, plus SPF and related results. Anything it reports still needs reading in context: a clean reputation can simply mean the infrastructure is new. Headers and URLs can contain a user's address or tokens, so I think about what I am submitting to a public service.

---

### Q1: What is the SPF result in the Messageheader analysis shown?

`pass`

**Explanation:**  
Read from the tool output. A pass alone does not prove the mail is safe.

---

### Insight

> Not listed is different from safe

---

### Common Struggles

- Stopping at the SPF result
- Pasting sensitive data into public tools

---

## Task 4: Email Body Analysis

**Room Objective:**  
Extract links and hash attachments.

---

### Key Learning

- Copy link addresses, never follow them
- Extractors catch links hidden in the HTML
- Hash attachments in a controlled environment

---

- Copy link address instead of clicking
- URL extractors or CyberChef pull all links
- Download attachments only in a lab or sandbox

```bash
sha256sum shady_attachment.pdf
```

Check the hash in Talos or VirusTotal.

---

The visible text of a mail may show one link while the HTML holds several. Extracting them all avoids missing an image or button link. For files, the SHA256 is the identifier I search in Talos or VirusTotal. A changed byte gives a different hash, so no result does not clear a file.

---

### Q1: Which Linux command gets the SHA256 of an attachment?

`sha256sum`

**Explanation:**  
It prints the hash used for lookups.

---

### Insight

> The hash is the safest thing about an attachment to share

---

### Common Struggles

- Saving attachments from the mail client onto my own machine

---

## Task 5: Malware Sandboxes

**Room Objective:**  
Observe behaviour safely.

---

### Key Learning

- A sandbox runs the file and records behaviour
- It gives IOCs without me reverse engineering the sample
- Public submissions may be visible to others

---

| Sandbox | Note |
|--------|-----|
| ANY.RUN | Interactive, real time |
| Hybrid Analysis | Behaviour reports |
| Joe Sandbox | Static and dynamic reports |

---

From a report I want the process tree, files written, domains and IPs contacted, and any further payloads. ANY.RUN lets the analyst click inside the session, which helps when malware waits for interaction. Reports from different sandboxes can disagree, so an uneventful run is weak evidence.

---

### Insight

> Behaviour is harder to disguise than a file name

---

### Common Struggles

- Reading only the verdict badge and not the processes

---

## Task 6: Using PhishTool

**Room Objective:**  
Use one platform for the whole analysis.

---

### Key Learning

- PhishTool brings headers, URLs, attachments and intelligence together
- Findings can be flagged and the case **resolved** with notes

---

Shows rendered and raw views, authentication results, transmission path, URLs and attachments, with VirusTotal integration and case resolution notes.

---

The panel shows the rendered mail beside the raw HTML and source, with tabs for authentication, transmission and URLs. Marking the artefacts and writing notes before resolving mirrors how a SOC closes a ticket, so the next analyst can see why it was judged malicious.

---

### Q1: Which VirusTotal vendor categorised the URLs as phishing?

`SafeToOpen`

**Explanation:**  
Shown in the example analysis.

---

### Insight

> A resolved case without notes helps nobody later

---

### Common Struggles

- Treating the tool's classification as my conclusion

---

## Task 7: Your Account Is on Hold

**Room Objective:**  
Triage Phish3Case1.eml as an L1 analyst.

---

### Key Learning

- Reported mail is triaged like any other alert
- Extract artefacts that can drive detection rules
- The indicators in these cases may still be live

---

The lab file is `Phish3Case1.eml`. I viewed the source for the sender, recipient, `Received` and `Return-Path` values, then copied the button's link without opening it and defanged what I recorded.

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

### Insight

> Return-Path and the displayed brand rarely agree in a lazy campaign

---

### Common Struggles

- Reading only the first `Received` line without understanding the order of hops

---

## Task 8: Update Payment Details

**Room Objective:**  
Read an ANY.RUN report on a PDF.

---

### Key Learning

- The sandbox report answers what the PDF is and what it does
- Processes, DNS and connections give the network indicators

---

I worked through the report's verdict, the file details for the name and hash, then the processes and network sections. The PDF itself is mostly a carrier for the link, so the interesting indicators come from what happens after it is opened.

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

### Insight

> The attachment is often only the first hop

---

### Common Struggles

- Recording the PDF hash and missing the URL it leads to

---

## Task 9: Excel Executable

**Room Objective:**  
Trace an exploit from a spreadsheet.

---

### Key Learning

- Excel starting **Equation Editor** points to exploitation
- `CVE-2017-11882` needs no macros
- The IDS signature names the network behaviour

---

`EQNEDT32.EXE` is a legacy component for equations. It runs as its own process and has a memory corruption flaw that lets a crafted document execute code. That is why it stands out in a process tree, and why disabling macros alone would not have stopped this file. The later domain contacted shows the next stage being fetched.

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

### Key Learning

- Collect, enrich, detonate, record
- Sandbox when lookups are not enough
- Defang indicators in the report

---

- A structured collection step makes tool results easier to use

---

The order matters: gather artefacts, check reputation, observe behaviour if needed, then write it up with indicators defanged.

---

### Insight

> A repeatable process matters more than any single tool

---

### Common Struggles

- Using a different order for every email and missing steps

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
