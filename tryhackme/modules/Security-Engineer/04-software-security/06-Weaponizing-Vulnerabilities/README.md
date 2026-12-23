<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-06-weaponizing-vulnerabilities.svg" alt="Weaponizing Vulnerabilities banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Weaponizing Vulnerabilities

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Exploit Chaining)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/weaponizingvulnerabilities"><img src="https://cdn-images.tryhackme.com/room-icons/1f60416e9819c99a9ccd7256153e8278.png" width="110" alt="Weaponizing Vulnerabilities room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/weaponizingvulnerabilities"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Disclosure")
    n1("Patch window")
    n2("Exploit chain")
    n3("Remote code execution")
    n4("Patching and segmentation")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n4 --> n2
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
    class n4 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Weaponizing Vulnerabilities))
    Introduction
      Objectives
    What is an Exploit?
      Local and remote
    Vulnerability Lifecycle
      Discovery to patch
    Opportunity for Weaponizing
      Windows of exposure
    Exploit Chaining
      Stages
    Chaining Case Study
      SQLi to RCE
    Automating Common Tasks
      Scripts and SOAR
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> It works across a network without prior access to the machine.

---

### Insight

> [!TIP]
> A vulnerability is potential, an exploit is use

---

### Common Struggles

> [!WARNING]
> - Mixing up the two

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

> [!NOTE]
> **Explanation:**  
> Defenders have had no time to fix it.

---

### Q2: What is a commonly used term for a demonstration that proves the exploitability of a vulnerability?

`Proof of concept`

> [!NOTE]
> **Explanation:**  
> It shows the flaw is real.

---

### Q3: What does a product manufacturer typically release to prevent a known vulnerability being exploited?

`patch`

> [!NOTE]
> **Explanation:**  
> The fix customers install.

---

### Insight

> [!TIP]
> The window between patch and installation matters

---

### Common Struggles

> [!WARNING]
> - Thinking only zero-days are dangerous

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

> [!NOTE]
> **Explanation:**  
> It depends on the target and the research needed.

---

### Q2: An exploit developed once the vendor has released the patch is called?

`n-day`

> [!NOTE]
> **Explanation:**  
> n is the number of days since the patch.

---

### Insight

> [!TIP]
> n-days are cheap because many hosts stay unpatched

---

### Common Struggles

> [!WARNING]
> - Delaying patches for known flaws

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

> [!NOTE]
> **Explanation:**  
> Also called multi-stage exploitation.

---

### Q2: After initial access, the process for gaining higher access is called?

`Privilege escalation`

> [!NOTE]
> **Explanation:**  
> It raises the attacker's rights.

---

### Q3: The step where the adversary tries to keep long-term access is called?

`persistence`

> [!NOTE]
> **Explanation:**  
> Access survives a reboot or the first flaw being fixed.

---

### Insight

> [!TIP]
> Low severity findings can add up

---

### Common Struggles

> [!WARNING]
> - Rating each flaw in isolation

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

> [!NOTE]
> **Explanation:**  
> The malformed query breaks the application's normal response.

---

### Q2: Running a command on the resulting shell, what is the output of a "whoami" style command?

`nt authority\system`

> [!NOTE]
> **Explanation:**  
> The web server process already ran with the highest local privilege.

---

### Q3: A flag.txt file was left in the web root. What is its value?

`THM{010101_PAWNED}`

> [!NOTE]
> **Explanation:**  
> Read directly once file access was gained.

---

### Q4: How many files are available in the img folder under the web root?

`2`

> [!NOTE]
> **Explanation:**  
> Counted after browsing the directory through the gained access.

---

### Insight

> [!TIP]
> Breaking any link stops the chain

---

### Common Struggles

> [!WARNING]
> - Fixing only the final step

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

> [!NOTE]
> **Explanation:**  
> An untrusted script is itself a way to get compromised.

---

### Insight

> [!TIP]
> The web server account should never need system-level privilege for an ordinary login form

---

### Common Struggles

> [!WARNING]
> - Treating a single flaw as the whole attack rather than one link
> - Underestimating how much a weak upload or file-write control enables
> - Running untested automation against production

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

> [!IMPORTANT]
> - A service account running as the highest local privilege is a finding on its own
> - Unexpected files appearing in a web root are a strong indicator of compromise
> - Database error-based timing differences in logs can show injection attempts
