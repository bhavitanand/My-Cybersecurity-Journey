# TryHackMe Room: Benign

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Host Investigation in Splunk)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

An IDS reports suspicious process execution on an **HR host**. Only process creation events (4688) are available, in the index `win_eventlogs`.

It covers:

- Using the department list as context
- Spotting a look-alike account
- Scheduled task activity
- A LOLBin download

> Knowing **who should do what** is half the investigation

Indicators are defanged.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Scenario | Infected host | ✔ |

---

# Key Concepts Covered

- Event ID 4688
- Departments: IT (James, Moin, Katrina), HR (Haroon, Chris, Diana), Marketing (Bell, Amelia, Deepak)
- Command line analysis

---

# Room Notes & Task Breakdown

---

## Task 2: Identify and Investigate an Infected Host

**Room Objective:**  
Find the compromised host and what it downloaded.

---

### Key Learning

- Compare users and commands with what each department should do
- Look for look-alike usernames
- Follow the download command to the site

---

```spl
index=win_eventlogs
index=win_eventlogs | stats count by UserName
index=win_eventlogs schtasks
index=win_eventlogs CommandLine="*http*"
```

---

### Q1: How many logs are ingested from March 2022?

`13959`

**Explanation:**  
Event count for the month.

---

### Q2: What is the name of the imposter account?

`Amel1a`

**Explanation:**  
A digit 1 replaces the letter i in Amelia.

---

### Q3: Which HR user was observed running scheduled tasks?

`Chris.fort`

**Explanation:**  
Seen in the `schtasks` events.

---

### Q4: Which HR user executed a LOLBin to download a payload from a file sharing host?

`haroon`

**Explanation:**  
The command line includes a web address.

---

### Q5: Which executable was used to download the payload?

`certutil.exe`

**Explanation:**  
A certificate tool used as a downloader.

---

### Q6: What date was this binary executed?

`2022-03-04`

**Explanation:**  
Event timestamp.

---

### Q7: Which third party site did the host contact?

`controlc[.]com`

**Explanation:**  
Host in the command line.

---

### Q8: What is the name of the file saved on the host?

`benign.exe`

**Explanation:**  
Output name in the command. The name is chosen to look harmless.

---

### Q9: What pattern did the downloaded file contain?

`THM{KJ&*H^B0}`

**Explanation:**  
Found in the content at the address.

---

### Q10: What full URL did the infected host connect to?

`hxxps://controlc[.]com/e4d11035`

**Explanation:**  
Taken from the command line.

---

### Insight

> `Amel1a` hides in a user list unless the list is compared with who really works there

---

### Common Struggles

- Missing the look-alike username
- Searching for PowerShell only
- Trusting a file because of its name

---

# Tools / Technologies Introduced

- Splunk
- certutil, schtasks (as abused)

---

# Process Log Hunting Cheat Sheet

| Look for | Search idea |
|---------|-------------|
| Odd accounts | Count by user |
| Persistence | `schtasks` |
| Downloads | `http` in command lines |
| LOLBins | `certutil`, `bitsadmin` |

---

# Reflection

One event type was enough once I used the department list to judge it.

> **Users → Commands → Download → Impact**

### From a SOC / DFIR POV

- Disable the imposter account and find out who created it
- Isolate the host and collect the downloaded file
