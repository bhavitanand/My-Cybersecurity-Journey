# TryHackMe Room: Introduction to Windows IR

**Path:** Stand-alone room (opening room of a Windows IR path)  
**Module Type:** Theory with simulated customer calls and lab setup  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

This room is about the organisational start of a Windows incident response engagement, not artefact analysis. As an external DFIR specialist hired by OpenDoor LTD, a UK real estate company with a compromised 2,500-user Active Directory network and exfiltrated data, I ran the intro call, set up a secure incident chat and looked over the DFIR lab (DefenseBox).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Welcome to Windows IR | Path overview | ✔ |
| 2 | Room Introduction | Objectives | ✔ |
| 3 | Meet OpenDoor LTD | Intro call | ✔ |
| 4 | Organize DFIR Chat | War room, OPSEC, verification | ✔ |
| 5 | Prepare DFIR Lab | Workstation and evidence storage | ✔ |
| 6 | What's Next | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Why Active Directory is the main ransomware battleground
- Scoping questions for a first customer call
- A small, dedicated DFIR team
- OPSEC for incident communications
- Verifying customer claims
- DFIR lab and evidence storage requirements

---

# Room Notes & Task Breakdown

---

## Task 1: Welcome to Windows IR

**Room Objective:**  
Understand what the path covers.

### Key Learning

Active Directory is used by the large majority of big enterprises, so most ransomware targets it, and responders need to know AD and Windows internals. The path is mapped to MITRE ATT&CK, covering around 100 techniques seen in real intrusions, and is aimed at DFIR staff, SOC analysts and engineers, certification candidates and red teamers wanting the defender's view.

---

### Why This Path Is AD Focused

A single compromised domain account can reach many systems, which is why ransomware operators aim for Active Directory and why responders need to understand both the attacker's view and the artefacts left behind.

---

### Q1: Let's go

No answer needed.

### Insight

Learning the attacker's technique and its artefacts together is what makes detection possible.

### Common Struggles

- Starting AD forensics without Windows and IR fundamentals

---

## Task 2: Room Introduction

**Room Objective:**  
Set expectations: preparation first (customer, access, artefact collection), then techniques from initial access to impact.

### Key Learning

Objectives: start IR on a Windows environment, communicate with the customer, prepare a lab with DefenseBox.

### Q1: Move on

No answer needed.

### Insight

External responders arrive with no network knowledge, so gathering context is the first technical step.

### Common Struggles

- Wanting to open event logs before knowing what happened

---

## Task 3: Meet OpenDoor LTD

**Room Objective:**  
Run the intro call and gather facts.

### Key Learning

The EDR raised no alerts, but IT noticed the attack and isolated the network before encryption.

- Build a small team: three dedicated experts beat twenty people splitting time with SOC shifts
- Hold the call as early as possible, with a technical person and ideally CEO, CISO or CTO
- Take notes
- If the customer has made evidence-damaging mistakes (such as deleting suspicious files), tell them at once what not to do

| Incident questions | Environment questions |
|--------------------|-----------------------|
| What happened and when? | What does the network look like? |
| Who detected it and how? | What entry points exist (VPN)? |
| Which systems and sites are affected? | What is internet-exposed? |
| What has been done already? | Which SIEM, EDR, IDS exist? |
| Any theory on the start? | What do you expect from us? |
| Any indicators found? | Who can support us? |

---

### Running the First Call

Introduce the team, record notes, and split questions into what happened and what the environment looks like. Ask what actions were already taken, because well-meant cleanup destroys evidence. An early call, even out of hours, limits further mistakes.

---

### Q1: Where is the affected data centre?

London

### Q2: Whom does OpenDoor suspect of starting the attack?

Ruby Evans

### Q3: Did OpenDoor find any indicators? (Indicator, Host)

hello.exe, DC-04

### Q4: What EDR is deployed across the network?

BitDefender

**Explanation:** This is what was claimed on the call; the next task shows it was wrong.

### Insight

A call produces leads and claims, not facts.

### Common Struggles

- Not everyone is on the call, so some answers have to be chased later

---

## Task 4: Organize DFIR Chat

**Room Objective:**  
Set up safe communication and test the customer's statements.

### Key Learning

One dedicated war room of about five to ten trusted people: IT, security, a CTO or CISO, and legal or DevOps where needed. It gives searchable history and asynchronous questions.

Attackers may be reading corporate chat, and victims' IR chats have been leaked:

| OPSEC rule | Reason |
|------------|--------|
| Avoid corporate channels | Compromised IT accounts can monitor Teams or Slack |
| Use end-to-end encrypted messengers (Signal, WhatsApp) | Sessions are harder to replay elsewhere |
| Check members' devices first | An infected device can export the chat |

The main pitfall is over-trusting statements:

| Claim | Possible reality |
|-------|------------------|
| "The network is segmented" | All traffic allowed between subnets |
| "MFA is enabled" | Not enforced, unused |
| "Public RDP is disabled" | It was open during the incident |

---

### Why Keep the War Room Small

Every extra member is another account or device that might be compromised and another source of noise. A searchable history helps later reporting. Treating the members' own machines as priority checks follows from the same concern.

### Verifying Statements

| Statement | How to verify |
|-----------|---------------|
| Segmented | Review rules between subnets, test reachability |
| MFA enabled | Check enforcement and sign-in records |
| RDP closed | Check exposure now and logs from the incident period |
| EDR deployed | Compare console agent count with asset list |

---

### Q1: What EDR is really in use?

TrendMicro

### Q2: How many hosts are actually protected?

15

### Q3: What chat invitation code did you get?

56-08-32

**Explanation:** Only 15 protected hosts in a 2,500-user estate explains the silence from the EDR.

### Insight

Ask for evidence of a control (console export, host count), not confirmation that it exists.

### Common Struggles

- Using the same word with different meanings
- Planning the response inside the compromised tenant

---

## Task 5: Prepare DFIR Lab

**Room Objective:**  
Have somewhere safe to analyse and exchange evidence.

### Key Learning

Minimum: a Windows analysis machine with DFIR tools, plus evidence storage that is private (many cloud providers scan uploads), fast, audit-logged and does not block files flagged as malware.

For large cases add a Linux VM, a SIEM for large log sets with GeoIP and reputation enrichment, an air-gapped sandbox, a syslog receiver for firewall and VPN appliances, and Velociraptor or EDR agents.

---

### Why Storage Requirements Are Unusual

Ordinary cloud storage may scan, block or silently quarantine samples, and may not record who altered a file. Forensic exchange storage needs privacy, speed near both parties, audit logging and tolerance of malicious files.

---

### Q1: Which tool was recommended for analysing large amounts of logs?

SIEM

### Q2: What flag is at the bottom of the DefenseBox Usage Guide?

THM{happy_investigation!}

### Q3: First tool in the Artifact Collection folder?

DumpIt

**Explanation:** DumpIt captures memory, which fits the order of volatility.

### Insight

Evidence storage that silently quarantines samples can destroy the exhibit you were sent.

### Common Struggles

- Building the lab only after artefacts start arriving

---

## Task 6: What's Next

**Room Objective:**  
Recap.

### Key Learning

Communication and lab preparation are done; the next room covers access to the network and artefact collection.

### Q1: Complete the room

No answer needed.

---

# Tools / Technologies Introduced

- DefenseBox, DumpIt
- Signal / WhatsApp for out-of-band communication
- SIEM, Velociraptor, sandbox VM, syslog receiver

---

# Cheat Sheet

| First day | Action |
|-----------|--------|
| 1 | Intro call with technical and leadership contacts |
| 2 | Stop evidence-damaging actions |
| 3 | Out-of-band war room |
| 4 | Verify tooling coverage |
| 5 | Lab and evidence storage ready |

---

# Reflection

The EDR twist was the most useful part: a confident answer was wrong about both product and coverage.

### From a SOC / DFIR POV

- Know your real sensor coverage as a number
- Agree an out-of-band channel before an incident
- Log customer statements as unverified until checked
