# TryHackMe Room: Weaponizing Vulnerabilities

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Exploit Chaining)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room explains how a vulnerability becomes a working **exploit**, and how small flaws are chained into full control.

It covers:

- Local and remote exploits
- Vulnerability lifecycle, 0-day and n-day
- Exploit chaining
- A SQL injection to remote code execution case study
- Automating security tasks

> Several modest flaws in the right order can equal one **critical** one

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is an Exploit? | Local and remote | ✔ |
| 3 | Vulnerability Lifecycle | Discovery to patch | ✔ |
| 4 | Opportunity for Weaponizing | Windows of exposure | ✔ |
| 5 | Exploit Chaining | Stages | ✔ |
| 6 | Chaining Case Study | SQLi to RCE | ✔ |
| 7 | Automating Common Tasks | Scripts and SOAR | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- The patch window
- Chaining for a complete RCE
- Patching and segmentation to break chains
- Safe automation

---

# Room Notes & Task Breakdown

---

## Task 2: What is an Exploit?

**Room Objective:**  
Define an exploit and its two kinds.

---

### Key Learning

- An exploit turns a weakness into an effect
- Local and remote exploits differ in required access
- Public exploits shorten the time to attack

---

An exploit is code or a method that takes advantage of a vulnerability. A **local** exploit needs existing access, often to raise privileges; a **remote** one works over a network. Developers include states, criminal groups and brokers.

---

### Q1: What is the term for an exploit that is used to gain control of a system remotely?

`remote exploit`

**Explanation:**  
It works across a network without prior access to the machine.

---

### Insight

> A vulnerability is potential, an exploit is use

---

### Common Struggles

- Mixing up the two

---

## Task 3: Vulnerability Lifecycle

**Room Objective:**  
Follow a flaw from release to installed patch.

---

### Key Learning

- Discovery, proof of concept, disclosure, patch
- Risk rises once proof of concept code is public
- Patching closes the window only when installed

---

Product launch, discovery, proof of concept, patch development, patch release and patch installation. Risk remains until the last step happens.

---

The room cites the US Department of Defense framework, with stages **discovery, coordination, mitigation, management and lessons learned**, and walks one flaw through them:

1. Product launched
2. Vulnerability discovered (a **0-day** if not yet public)
3. Proof of concept or exploit developed
4. Patch developed
5. Patch released
6. Patch installed

The last two steps are separate, and the gap between them is where many attacks happen.

---

### Q1: A vulnerability not patched by the vendor and unknown to most people is called a?

`0-day`

**Explanation:**  
Defenders have had no time to fix it.

---

### Q2: What is a commonly used term for a demonstration that proves the exploitability of a vulnerability?

`Proof of concept`

**Explanation:**  
It shows the flaw is real.

---

### Q3: What does a product manufacturer typically release to prevent a known vulnerability being exploited?

`patch`

**Explanation:**  
The fix customers install.

---

### Insight

> The window between patch and installation matters

---

### Common Struggles

- Thinking only zero-days are dangerous

---

## Task 4: Opportunity for Weaponizing Vulnerabilities

**Room Objective:**  
See when exploitation is most likely.

---

### Key Learning

- Zero-day and n-day offer different opportunities
- Zero-days have no patch yet
- n-days target the patch gap

---

A **0-day** can take days to years to find and develop and is usually targeted. An **n-day** exploits a flaw with a patch already out; attackers can reverse the patch, and the room notes most public exploits appear within the first week after release.

---

An **n-day** is an exploit for a flaw that already has a patch, n being days since release. Attackers can reverse engineer a patch to find the flaw, and the room notes most public exploits appear in the first week after release. Some vendors delay the CVE announcement to give customers time.

---

### Q1: Can it take days, months or even years to develop a 0-day exploit? (yea/nay)

`yea`

**Explanation:**  
It depends on the target and the research needed.

---

### Q2: An exploit developed once the vendor has released the patch is called?

`n-day`

**Explanation:**  
n is the number of days since the patch.

---

### Insight

> n-days are cheap because many hosts stay unpatched

---

### Common Struggles

- Delaying patches for known flaws

---

## Task 5: Exploit Chaining

**Room Objective:**  
Know the stages of a chain.

---

### Key Learning

- Chains combine smaller flaws into a serious impact
- Each step provides what the next needs
- Goals include privilege and persistence

---

Reconnaissance, initial exploit, privilege escalation, persistence, lateral movement and finally remote code execution at the level the attacker wants. Patching and segmentation can break the chain at any link.

---

| Stage | What the attacker does |
|------|-------------------------|
| Reconnaissance | Learn the target and its weaknesses |
| Initial exploit | First access |
| Privilege escalation | Gain higher rights |
| Persistence | Keep access after a patch |
| Lateral movement | Reach other systems |
| RCE | Run arbitrary code with the highest rights |

Individually minor flaws can matter greatly once chained.

---

### Q1: What is the technique called to string together multiple exploits?

`Exploit chaining`

**Explanation:**  
Also called multi-stage exploitation.

---

### Q2: After initial access, the process for gaining higher access is called?

`Privilege escalation`

**Explanation:**  
It raises the attacker's rights.

---

### Q3: The step where the adversary tries to keep long-term access is called?

`persistence`

**Explanation:**  
Access survives a reboot or the first flaw being fixed.

---

### Insight

> Low severity findings can add up

---

### Common Struggles

- Rating each flaw in isolation

---

## Task 6: Chaining Multiple Vulnerabilities - A Case Study

**Room Objective:**  
Turn SQL injection into remote code execution.

---

### Key Learning

- A case study shows chaining step by step
- Review each flaw's role in the chain
- Fix the root causes, not one symptom

---

The target web app's login form responded differently to a plain email than to one carrying a single quote, a classic sign of **SQL injection**. From there, an automated SQL injection tool was pointed at the vulnerable parameter; once the injection was confirmed, the tool used the database's own file-write features to drop a small helper file onto the web server, giving a basic command-execution foothold. From that foothold, the room has you place a second, attacker-controlled script in the web root that accepts a command parameter and runs it, turning a one-off injection into a standing backdoor. The lesson is the chain itself: one input-validation flaw led to file write access, which led to persistent code execution, each step only possible because the one before it worked.

---

The case study is a ChatAI web app where the chain is **SQL injection → arbitrary file upload → remote code execution**. The first clue is a differing response when a quote is added to a valid email on the login form, compared with the plain address.

---

### Q1: What is the response when test@chatai.com' is entered as the email, with password 123?

`undefined`

**Explanation:**  
The malformed query breaks the application's normal response.

---

### Q2: Running a command on the resulting shell, what is the output of a "whoami" style command?

`nt authority\system`

**Explanation:**  
The web server process already ran with the highest local privilege.

---

### Q3: A flag.txt file was left in the web root. What is its value?

`THM{010101_PAWNED}`

**Explanation:**  
Read directly once file access was gained.

---

### Q4: How many files are available in the img folder under the web root?

`2`

**Explanation:**  
Counted after browsing the directory through the gained access.

---

### Insight

> Breaking any link stops the chain

---

### Common Struggles

- Fixing only the final step

---

## Task 7: Automating Common Tasks

**Room Objective:**  
Use scripts and platforms to scale security work.

---

### Key Learning

- Scripts make exploitation repeatable
- Automation handles repeated requests and decoding
- Understand a script before running it

---

- **Scripts** (Python, PowerShell, Bash) automate repetitive checks such as scanning logs for suspicious keywords
- **Scheduling tools** (cron, Task Scheduler) run scans, backups and updates on a timetable
- **SOAR platforms** (such as Shuffler.io, Splunk) centralise and automate incident response and integrate with firewalls, IDS and SIEM

Good practice: test in a controlled environment first, document scripts, log what runs, review regularly and keep tools patched.

---

| Means | Use |
|------|-----|
| Scripts (Python, PowerShell, Bash, PHP) | Log searching, scanning, data collection |
| Schedulers (cron, Task Scheduler) | Run scans, backups and updates on time |
| SOAR | Orchestrate and automate response |

Automation reduces time and human error. The room's example reads an error log for suspicious words; test such scripts, since a variable name mismatch silently finds nothing.

---

### Q1: Is it important to ensure automated scripts being executed are acquired from legitimate sources? (yea/nay)

`yea`

**Explanation:**  
An untrusted script is itself a way to get compromised.

---

### Insight

> The web server account should never need system-level privilege for an ordinary login form

---

### Common Struggles

- Treating a single flaw as the whole attack rather than one link
- Underestimating how much a weak upload or file-write control enables
- Running untested automation against production

---

# Tools / Technologies Introduced

- sqlmap
- Burp Suite / browser developer tools

---

# Exploit Chaining Cheat Sheet

| Stage | Defence |
|-------|---------|
| Recon | Minimise exposed information |
| Initial exploit | Patch, validate input |
| Privilege escalation | Least privilege, no excess service rights |
| Persistence | File integrity monitoring |
| Lateral movement | Segmentation |

---

# Reflection

Watching one injection point turn into full server control made patch timing and least privilege feel concrete rather than abstract.

> **Find → Chain → Escalate → Persist**

### From a SOC / DFIR POV

- A service account running as the highest local privilege is a finding on its own
- Unexpected files appearing in a web root are a strong indicator of compromise
- Database error-based timing differences in logs can show injection attempts
