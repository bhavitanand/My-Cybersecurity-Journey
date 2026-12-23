<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-03-phishing-analysis-tools.svg" alt="Phishing Analysis Tools banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Phishing Analysis Tools

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Analysis Tooling)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails3tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/61adfe21eb3761975c4bc2e5090688cb.png" width="110" alt="Phishing Analysis Tools room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails3tryoe"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Email")
    n1("Header analysis")
    n2("Reputation checks")
    n3("Sandbox detonation")
    n4("Case notes")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Phishing Analysis Tools))
    Introduction
      Room goals
    Identifying Artifacts
      What to collect
    Email Header Analysis
      Header tools
    Email Body Analysis
      Links and hashes
    Malware Sandboxes
      Safe execution
    Using PhishTool
      One platform
    Your Account Is on Hold
      Case 1
    Update Payment Details
      Case 2
    Excel Executable
      Case 3
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!TIP]
> A tool answers faster, but I still have to know what to ask it

---

### Common Struggles

> [!WARNING]
> - Jumping to tools before collecting the artefacts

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

> [!TIP]
> What I collect now is what the detection rule will be built from later

---

### Common Struggles

> [!WARNING]
> - Forgetting Reply-To, date or recipients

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

> [!NOTE]
> **Explanation:**  
> Read from the tool output. A pass alone does not prove the mail is safe.

---

### Insight

> [!TIP]
> Not listed is different from safe

---

### Common Struggles

> [!WARNING]
> - Stopping at the SPF result
> - Pasting sensitive data into public tools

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

> [!NOTE]
> **Explanation:**  
> It prints the hash used for lookups.

---

### Insight

> [!TIP]
> The hash is the safest thing about an attachment to share

---

### Common Struggles

> [!WARNING]
> - Saving attachments from the mail client onto my own machine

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

> [!TIP]
> Behaviour is harder to disguise than a file name

---

### Common Struggles

> [!WARNING]
> - Reading only the verdict badge and not the processes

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

> [!NOTE]
> **Explanation:**  
> Shown in the example analysis.

---

### Insight

> [!TIP]
> A resolved case without notes helps nobody later

---

### Common Struggles

> [!WARNING]
> - Treating the tool's classification as my conclusion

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

> [!NOTE]
> **Explanation:**  
> The design copies its billing mail.

---

### Q2: Who is the intended recipient?

`redacted@yahoo.com`

> [!NOTE]
> **Explanation:**  
> From the headers.

---

### Q3: What is the Received: from IP address?

`10.197.37.234`

> [!NOTE]
> **Explanation:**  
> From the message source.

---

### Q4: Which domain of interest appears in the Return-Path?

`etekno[.]xyz`

> [!NOTE]
> **Explanation:**  
> Unrelated to the claimed brand.

---

### Q5: What is the shortened URL behind UPDATE ACCOUNT NOW?

`hxxps://t[.]co/yuxfZm8KPg?amp=1`

> [!NOTE]
> **Explanation:**  
> Copied from the button, not visited.

---

### Insight

> [!TIP]
> Return-Path and the displayed brand rarely agree in a lazy campaign

---

### Common Struggles

> [!WARNING]
> - Reading only the first `Received` line without understanding the order of hops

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

> [!NOTE]
> **Explanation:**  
> Shown as the report verdict.

---

### Q2: What is the name of the malicious PDF?

`Payment-updateid.pdf`

> [!NOTE]
> **Explanation:**  
> The analysed object.

---

### Q3: What is its MD5 hash?

`4a2775eae2ebef41901a3f08d3b857c8`

> [!NOTE]
> **Explanation:**  
> From the report's file details.

---

### Q4: What URL appears in the Processes tab?

`hxxps://lihi1[.]com/JqdmJ`

> [!NOTE]
> **Explanation:**  
> Opened from within the PDF.

---

### Q5: Which IP does that domain resolve to?

`35.244.149.249`

> [!NOTE]
> **Explanation:**  
> From the DNS and connection data.

---

### Insight

> [!TIP]
> The attachment is often only the first hop

---

### Common Struggles

> [!WARNING]
> - Recording the PDF hash and missing the URL it leads to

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

> [!NOTE]
> **Explanation:**  
> The analysed file.

---

### Q2: What suspicious process is created?

`EQNEDT32.EXE`

> [!NOTE]
> **Explanation:**  
> Office's old Equation Editor should rarely run.

---

### Q3: What is its full path?

`C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE`

> [!NOTE]
> **Explanation:**  
> From the process details.

---

### Q4: Which CVE does the file try to exploit?

`CVE-2017-11882`

> [!NOTE]
> **Explanation:**  
> A memory corruption flaw in Equation Editor.

---

### Q5: Which domain served the next malware?

`biz9holdings[.]com`

> [!NOTE]
> **Explanation:**  
> Seen in the network activity.

---

### Q6: What network threat is associated with the download?

`ET INFO Suspicious GET Request with Possible COVID-19 URI M1`

> [!NOTE]
> **Explanation:**  
> The IDS signature that matched.

---

### Insight

> [!TIP]
> A document that starts Equation Editor is not just a document

---

### Common Struggles

> [!WARNING]
> - Treating one clean result as proof of safety
> - Uploading sensitive files to public sandboxes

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

> [!TIP]
> A repeatable process matters more than any single tool

---

### Common Struggles

> [!WARNING]
> - Using a different order for every email and missing steps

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

> [!IMPORTANT]
> - Sandbox IOCs can be hunted across the estate
> - Old exploits still show up in new campaigns
