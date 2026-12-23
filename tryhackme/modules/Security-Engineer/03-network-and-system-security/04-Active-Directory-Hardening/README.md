<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-04-active-directory-hardening.svg" alt="Active Directory Hardening banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Active Directory Hardening

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Windows Server 2019)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/activedirectoryhardening"><img src="https://cdn-images.tryhackme.com/room-icons/d434ef148eb66deb7fd91f25a685b9ec.png" width="110" alt="Active Directory Hardening room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/activedirectoryhardening"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room hardens **Active Directory**, the identity system most attacks eventually target.

It covers:

- Domains, trees, forests and trusts
- LM hashes, SMB and LDAP signing, password policy
- Least privilege and the tiered access model
- Microsoft Security Compliance Toolkit
- Kerberoasting, weak passwords, RDP and open shares

> Privileged credentials should never **cross tiers** downwards

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | General AD Concepts | Domains and trusts | ✔ |
| 3 | Securing Authentication Methods | Group Policy settings | ✔ |
| 4 | Least Privilege Model | Accounts, tiers, audits | ✔ |
| 5 | Security Compliance Toolkit | Baselines | ✔ |
| 6 | Protecting Against Known Attacks | Common techniques | ✔ |
| 7 | Cheat Sheet | Summary | ✔ |

---

# Key Concepts Covered

- Group Policy as the hardening tool
- Signing to stop tampering
- Tiered administration
- Baselines and auditing

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Domain controller")
    n1("Group Policy")
    n2("Signing enforced")
    n3("Tiered admins")
    n4("Auditing")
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
  root((Active Directory Hardening))
    Introduction
      Lab setup
    General AD Concepts
      Domains and trusts
    Securing Authentication Methods
      Group Policy settings
    Least Privilege Model
      Accounts, tiers, audits
    Security Compliance Toolkit
      Baselines
    Protecting Against Known Attacks
      Common techniques
    Cheat Sheet
      Summary
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Understanding General Active Directory Concepts

**Room Objective:**  
Learn the structure.

---

### Key Learning

- Domains, domain controllers and policies centralise control
- Group Policy applies settings across the domain
- Trees and forests extend the structure

---

| Term | Meaning |
|------|---------|
| Domain | Core logical unit holding objects |
| Domain controller | Authenticates and authorises |
| Tree | Domains sharing a namespace, linked by trusts |
| Forest | Trees sharing schema and global catalogue |
| Trust | Allows one domain's identities to use another's resources; one-way or two-way, transitive or not |
| Container / leaf | Object that holds others, or does not |

---

| Term | Meaning |
|-----|--------|
| Domain | Core logical unit holding its objects |
| Domain controller | Authenticates users and authorises access for the domain |
| Tree | Domains sharing resources, with parent and child |
| Forest | Trees sharing a schema, global catalogue and configuration |
| Trust | Lets one domain's resources be shared with another |

Trusts can be **one way or two way**, and **transitive** or not. With transitivity, if A trusts B and B trusts C, then A trusts C.

---

### Q1: What is the root domain in the attached AD machine?

`tryhackme.loc`

> [!NOTE]
> **Explanation:**  
> Shown in the AD management console.

---

### Insight

> [!TIP]
> Controlling a domain controller means controlling the domain

---

### Common Struggles

> [!WARNING]
> - Treating a DC like an ordinary server

---

## Task 3: Securing Authentication Methods

**Room Objective:**  
Remove weak authentication behaviour.

---

### Key Learning

- Strengthen protocols: signing, no weak hashes, longer passwords
- Prefer Kerberos over NTLM where possible
- Signing protects LDAP and SMB against tampering

---

Set these in Group Policy Management Editor:

- **Do not store LM hash:** LM is much weaker than the NT hash and quick to brute force
- **SMB signing:** protects SMB traffic from tampering in transit
- **LDAP signing:** rejects unsigned LDAP binds, limiting replay and man-in-the-middle
- **Password rotation:** scripts, MFA with less frequent changes, or **gMSA** accounts that rotate automatically every 30 days
- **Password policy:** history of 10-15, minimum length 10-14, complexity

---

Configured through the Group Policy Management Editor:

| Setting | Why |
|--------|-----|
| Do not store LM hash on next password change | The LM hash is weak and quick to brute force |
| SMB signing | Detects tampering by a man in the middle |
| LDAP signing | Rejects unsigned requests, countering replay and tampering |

Windows can keep both LM and NT hashes for passwords shorter than 15 characters, which is why the LM setting matters.

---

### Q1: What is the default minimum password length in the attached VM?

`7`

> [!NOTE]
> **Explanation:**  
> Shown in the default password policy, below what the room recommends.

---

### Insight

> [!TIP]
> Legacy protocols kept for compatibility are common weak points

---

### Common Struggles

> [!WARNING]
> - Disabling a protocol without checking what uses it

---

## Task 4: Implementing Least Privilege Model

**Room Objective:**  
Separate accounts and tiers.

---

### Key Learning

- Tiered administration and least privilege
- Separate accounts for admin and daily work
- Tiers stop high privilege credentials reaching low trust hosts

---

Use normal accounts for daily work, separate privileged accounts for administration and avoid shared accounts. Role-based access control scopes rights, for example to a DNS zone.

| Tier | Contains |
|------|----------|
| 0 | Domain controllers, domain admins and what controls them |
| 1 | Member servers and applications |
| 2 | End-user devices and staff |

Audit accounts for usage, privilege and changes.

---

| Account type | Use |
|-------------|-----|
| User | Normal duties, for most people |
| Privileged | Administration only |
| Shared | Limited, temporary access; not recommended |

**Role based access control** grants rights by role at levels such as DNS zone, server or record. The **Tiered Access Model** separates assets into boundaries so that the most valuable identities (Tier 0) are not exposed on ordinary machines used for email and browsing.

---

### Q1: Computers and Printers must be added to Tier 0 (yea/nay)?

`nay`

> [!NOTE]
> **Explanation:**  
> Tier 0 is reserved for what controls the domain.

---

### Q2: A vendor arrives for a 2-week task. Should you create a high privilege account for them (yea/nay)?

`nay`

> [!NOTE]
> **Explanation:**  
> Give only the access the task needs, for the time it needs.

---

### Insight

> [!TIP]
> A domain admin logging into a workstation leaves credentials there

---

### Common Struggles

> [!WARNING]
> - Using one admin account everywhere

---

## Task 5: Microsoft Security Compliance Toolkit

**Room Objective:**  
Apply and compare baselines.

---

### Key Learning

- Microsoft's toolkit compares settings with recommended baselines
- Baselines are published by Microsoft
- Policy Analyzer compares them with current settings

---

The toolkit provides ready-made **security baselines** as GPO backups and a **Policy Analyser** that finds conflicting or redundant settings across GPOs. Download only from Microsoft.

---

The **Microsoft Security Compliance Toolkit** gives ready made **security baselines** as Group Policy backups, and **Policy Analyzer** to compare policies and find conflicts and redundant settings. Download it only from Microsoft's site.

---

### Q1: Find and open the BaselineLocalInstall script in PowerShell editor. Can you find the flag?

`THM{00001}`

> [!NOTE]
> **Explanation:**  
> Written inside the script.

---

### Q2: Find and open the MergePolicyRule script (Policy Analyser). Can you find the flag?

`{THM00191}`

> [!NOTE]
> **Explanation:**  
> Written inside the script.

---

### Insight

> [!TIP]
> A baseline shows drift that is hard to spot by hand

---

### Common Struggles

> [!WARNING]
> - Applying a baseline without testing

---

## Task 6: Protecting Against Known Attacks

**Room Objective:**  
Know the common routes and their defences.

---

### Key Learning

- Defend against Kerberoasting, RDP brute force and public shares
- Strong service account passwords blunt Kerberoasting
- RDP should not be exposed directly to the internet

---

- **Kerberoasting:** any domain user can request a service ticket and crack it offline to recover the service account's password. Long random passwords, gMSAs and AES encryption are the main defences, together with watching for unusual ticket requests
- **Weak passwords:** audit them; the VM has a report
- **RDP brute force:** do not expose RDP to the internet without more controls
- **Open shares:** find and restrict unauthenticated or over-shared folders

---

| Attack | What happens | Protection |
|-------|-------------|------------|
| Kerberoasting | A service ticket is requested and cracked offline, looking like normal traffic | MFA, and regular resets of service account and KDC related passwords; long passwords |
| Weak passwords | Guessed easily | Strong, unused passwords and password auditing |
| RDP brute force | Exposed RDP guessed, then escalation and persistence | Never expose RDP directly; audit and add controls |

---

### Q1: Does Kerberoasting use an offline attack scheme for cracking encrypted passwords (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> The ticket is taken away and cracked without further contact with the domain.

---

### Q2: As per the generated report, how many users have the same password as aaron.booth?

`186`

> [!NOTE]
> **Explanation:**  
> Read from the password audit report on the Desktop.

---

### Insight

> [!TIP]
> One shared password across 186 accounts means cracking one cracks them all

---

### Common Struggles

> [!WARNING]
> - Mixing up SMB signing and encryption
> - Putting ordinary computers in Tier 0
> - Applying baselines without checking for conflicts

---

# Tools / Technologies Introduced

- Group Policy Management Editor
- Microsoft Security Compliance Toolkit, Policy Analyser

---

# AD Hardening Cheat Sheet

| Risk | Control |
|------|---------|
| LM hash cracking | Do not store LM hashes |
| SMB or LDAP tampering | Signing |
| Privilege spread | Tiered model |
| Kerberoasting | Strong service passwords, gMSA |
| Shared passwords | Password auditing |

---

# Reflection

Most of the hardening is configuration that already exists in Group Policy and just has to be turned on.

> **Authenticate → Restrict → Baseline → Audit**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Many service ticket requests from one user are worth investigating (event 4769)
> - A Tier 0 account logging on to a workstation should raise an alert
> - Group membership changes need to be monitored
