# TryHackMe Room: Systems as Attack Vectors

**Path:** SOC Level 1  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

Systems (laptops, servers, cloud platforms) can be attacked directly, with no help from a user.

---

## Task 2: Definition of System

**Q:** Can cyber attacks happen without victim intervention (Yea/Nay)?  
**Answer:** `Yea`  
**Why:** Insecure systems can be attacked directly.

**Q:** Can a breach of just a single system lead to disastrous consequences (Yea/Nay)?  
**Answer:** `Yea`  
**Why:** One breached mail server exposes every mailbox on it.

---

## Task 3: Attacks on Systems

- Human-led: malicious USB, pirated software, reused passwords
- Vulnerabilities: flaws in software
- Supply chain: a trusted app or library ships malware (SolarWinds, 3CX)

**Q:** What is the term for a security flaw that can be exploited to breach a system?  
**Answer:** `Vulnerability`  
**Why:** A weakness an attacker can use.

**Q:** What is the attack when malware comes from a trusted app or library?  
**Answer:** `Supply Chain`  
**Why:** The compromise arrives through a trusted update.

---

## Task 4: Vulnerabilities

- Zero-day: found by attackers before defenders know about it
- Public flaws get a CVE number; the fix is a patch
- While waiting: restrict access, apply vendor workarounds, block patterns on IPS/WAF

**Q:** What is the CVE for the critical SharePoint vulnerability dubbed "ToolShell"?  
**Answer:** `CVE-2025-53770`  
**Why:** The identifier assigned to ToolShell.

**Q:** How would you respond to a detected vulnerability on your system?  
**Answer:** `Patch`  
**Why:** The vendor update removes the flaw.

---

## Task 5: Misconfigurations

- A setup mistake, not a software bug (weak passwords, open cloud storage)
- Found through penetration tests, vulnerability scans and configuration audits (CIS)

**Q:** Can a system patch or software update fix misconfigurations (Yea/Nay)?  
**Answer:** `Nay`  
**Why:** The configuration itself has to change.

**Q:** Which activity involves an authorized cyber attack to detect misconfigurations?  
**Answer:** `Penetration Testing`  
**Why:** Ethical hackers simulate an attack and report what they find.

---

## Task 6: Practice

Triaged at-risk systems and chose a remediation plan. Key measures: patch management, IT training, network restrictions, antivirus.

**Q:** What flag did you receive after the "Systems at Risk" challenge?  
**Answer:** `THM{patch_or_reconfigure?}`  
**Why:** Awarded for deciding how to treat each system.

**Q:** What flag did you receive after the "Remediation Plan" challenge?  
**Answer:** `THM{best_systems_defender!}`  
**Why:** Awarded for choosing the right protections.
