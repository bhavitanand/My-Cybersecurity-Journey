<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-01-blue-team-introduction-02-humans-as-attack-vectors.svg" alt="Humans as Attack Vectors banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Humans as Attack Vectors

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Social Engineering Defence)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/humansattackvectors"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753199356963" width="110" alt="Humans as Attack Vectors room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/humansattackvectors"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room shows why attackers so often target **people** instead of technology, and what a SOC analyst can do about it.

It covers:

- The human element in security
- Social engineering
- Common attacks on people
- Mitigation vs detection

> Why break the gate when you can **ask the gatekeeper to open it?**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | The Human Element | Why people are targeted | ✔ |
| 3 | Attacks on Humans | Social engineering methods | ✔ |
| 4 | Defending Humans | Mitigation and detection | ✔ |
| 5 | Practice | SOC dashboard scenario | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Humans as the weakest link
- Social engineering (trust + emotion)
- Phishing, malware downloads, deepfakes, impersonation
- Mitigation vs detection
- The SOC's role beyond alerts

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Attacker research")
    n1("Trusted-looking lure")
    n2("Emotion or urgency")
    n3("User acts")
    n4("SOC detects")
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
  root((Humans as Attack Vectors))
    Introduction
      Room goals
    The Human Element
      Why people are targeted
    Attacks on Humans
      Social engineering methods
    Defending Humans
      Mitigation and detection
    Practice
      SOC dashboard scenario
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what the SOC is protecting, starting with people.

---

### Key Learning

- The SOC protects people as well as machines
- Phishing and impersonation reach people directly
- Training and technical controls support each other

---

### Insight

> [!TIP]
> An attacker only needs one person to say yes

---

### Common Struggles

> [!WARNING]
> - Treating security as purely technical

---

## Task 2: The Human Element

**Room Objective:**  
Understand why people are such attractive targets.

---

### Key Learning

- People are targeted because they already have **access**
- Trust, hurry and helpfulness are what get abused

---

### The Attacker's Choice

Spend days exploiting vulnerabilities and bypassing a firewall, or send **one phishing email** to an IT administrator? The second is often far easier.

---

### What Attackers Want

People are targeted for the **access** they can provide.

| Attack | Attacker's next step |
|--------|---------------------|
| Breach an HR manager's Google account | Steal and sell the employee database |
| Trick a wealthy person into running malware | Hijack a banking session from their PC |
| Breach an IT admin's VPN account | Reach the heart of the corporate network |
| Trick a government worker into sharing secrets | Use them to ease the next attack |

Some attackers want one specific access; others breach as many accounts as possible and decide later how to use them.

---

### Q1: What or who is the weakest link in cyber security?

`Humans`

> [!NOTE]
> **Explanation:**  
> A person can be persuaded to bypass controls that would otherwise hold.

---

### Q2: What do attackers seek when targeting humans in a cyberattack?

`Access`

> [!NOTE]
> **Explanation:**  
> Access to websites, mailboxes, databases or networks.

---

### Insight

> [!TIP]
> One compromised person can be the entry point to the whole company

---

### Common Struggles

> [!WARNING]
> - Thinking only senior staff are targets
> - Underestimating what a single mailbox can expose

---

## Task 3: Attacks on Humans

**Room Objective:**  
Recognise the main social engineering techniques.

---

### Key Learning

- **Social engineering** manipulates psychology instead of software
- Impersonation and phishing are the everyday forms

---

### What is Social Engineering?

Manipulating a victim into helping the attacker, knowingly or not. It exploits **psychology, not technical flaws**.

To work, it needs to be:

- **Trustworthy:** the attacker appears legitimate
- **Emotional:** it triggers urgency, fear or curiosity

---

### Common Methods

| Method | How it works | Example |
|--------|-------------|---------|
| Phishing | Email leads to a fake login page | "Your account has been compromised. Click here" |
| Malware downloads | Victim installs malware themselves | Fake CAPTCHAs, malicious QR codes, SEO poisoning |
| Deepfakes | AI-generated voice or video | Finance worker tricked into wiring $25 million |
| Impersonation | Pretending to be someone else | Phone call posing as corporate IT |
| Others | Physical and insider routes | USB drops, fake job offers, insider threats |

Email phishing is the most common form; the room cites about 3.4 billion malicious emails a day.

---

### Q1: What is the name of an attack tactic that manipulates human psychology?

`Social Engineering`

> [!NOTE]
> **Explanation:**  
> It is the common idea behind phishing, impersonation and the rest.

---

### Q2: Which social engineering method is about pretending to be someone else?

`Impersonation`

> [!NOTE]
> **Explanation:**  
> Many recent ransomware cases began with a simple call from a fake IT department.

---

### Insight

> [!TIP]
> Urgency is the attacker's favourite tool

---

### Common Struggles

> [!WARNING]
> - Thinking social engineering only means email
> - Trusting voice or video as proof of identity
> - Missing the emotional trigger in a message

---

## Task 4: Defending Humans

**Room Objective:**  
Understand how mitigation and detection work together.

---

### Key Learning

- **Mitigation** lowers the chance, **detection** catches what gets through
- Training and technical controls work together

---

### Two Sides of Defence

| Side | Goal |
|------|------|
| Mitigation | Prevent attacks or reduce their chance and impact |
| Detection | Catch and investigate what gets past mitigation |

Mitigation will eventually be bypassed, which is where SOC skills matter.

---

### Mitigation Measures

| Mitigation | How it helps |
|-----------|-------------|
| Anti-phishing solution | Blocks phishing mail before users see it |
| Antivirus / EDR | Stops users from running malware |
| "Trust but verify" | Verify suspicious requests from the "CEO" or "IT" |
| Security awareness training | Teaches staff to spot phishing, reinforced by simulations |

Good mitigation also **reduces the SOC's alert workload**.

---

### Q1: Which process is aimed at preventing or reducing the chance of an attack?

`Mitigation`

> [!NOTE]
> **Explanation:**  
> It acts before the attack succeeds.

---

### Q2: Which mitigation measure is about training employees in cyber security?

`Security Awareness Training`

> [!NOTE]
> **Explanation:**  
> Trained users recognise and report attacks instead of falling for them.

---

### Insight

> [!TIP]
> Mitigation lowers the noise, detection catches what slips through

---

### Common Struggles

> [!WARNING]
> - Mixing up mitigation and detection
> - Believing training alone is enough
> - Not proposing improvements after seeing repeated incidents

---

## Task 5: Practice

**Room Objective:**  
Protect employees from a SOC security dashboard.

---

### Key Learning

- Apply controls to specific people and risks, not only as policy text
- Match each control to the risk shown
- Prefer controls that do not rely on memory alone

---

### Scenario

As a SOC analyst at TryHackMe: handle **Employees at Risk**, then strengthen the company under **Security Policy**.

In some teams analysts only monitor alerts. In others they also:

- Work closely with IT and HR
- Propose security improvements and run training
- Answer calls from employees who suspect an attack

---

### Q1: What flag did you receive after completing the "Employees at Risk" challenge?

`THM{anyone_else_at_risk?}`

> [!NOTE]
> **Explanation:**  
> Awarded after dealing with the at-risk employees correctly.

---

### Q2: What flag did you receive after completing the "Security Policy" challenge?

`THM{human_protection_expert!}`

> [!NOTE]
> **Explanation:**  
> Awarded after choosing the right security policies.

---

### Insight

> [!TIP]
> A control only helps if it fits how people actually work

---

### Common Struggles

> [!WARNING]
> - Choosing training for a problem that needs a technical control

---

## Task 6: Conclusion

### Key Learning

- Expect human error and design for it
- Verification through a second channel defeats impersonation
- Easy reporting turns mistakes into alerts

---

Threats keep changing, so follow the news:

- Krebs on Security
- The Hacker News
- BleepingComputer

---

### Insight

> [!TIP]
> Reporting without blame gets mistakes to the SOC sooner

---

### Common Struggles

> [!WARNING]
> - Blaming users instead of improving controls

---

# Tools / Technologies Introduced

- Anti-phishing solutions
- Antivirus / EDR
- Security awareness platforms

---

# Response Cheat Sheet

1. Identify the target and what access they hold
2. Identify the method (phishing, call, download)
3. Contain: reset or protect the access
4. Check whether others were targeted
5. Improve mitigation and tell users

---

# Reflection

Many incidents start with a person, so investigating an alert means thinking about the **user** as much as the machine.

> **People → Access → Impact**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Reported emails and calls are early warning signals
> - One victim usually means checking for more
> - Email and login logs are key evidence
