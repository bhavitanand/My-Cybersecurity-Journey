<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-dependency-management.svg" alt="Dependency Management banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Dependency Management

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/dependencymanagement"><img src="https://cdn-images.tryhackme.com/room-icons/317702e9ed406144f96699d72b09ef9c.png" width="110" alt="Dependency Management room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/dependencymanagement"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Most of an application is other people's code. This room covers what dependencies are, how external and internal ones are attacked differently, and two hands-on labs: tampering with a JavaScript library in a world-writable bucket, and a **dependency confusion** attack against a build server. Exploit code is deliberately left out of these notes.

It covers:

- Libraries, SDKs and dependency managers
- Public CVEs and nested dependencies
- Supply chain attacks on hosted code
- Dependency confusion and its defences

> You answer for everything your build pulls in, whether or not you have read it

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What are dependencies? | Scale and management | ✔ |
| 3 | Internal vs External | Ownership | ✔ |
| 4 | Securing External Dependencies | CVEs, supply chain lab | ✔ |
| 5 | Securing Internal Dependencies | Access and upkeep | ✔ |
| 6 | Theory of a Dependency Confusion | Version precedence | ✔ |
| 7 | Practical Exploitation | Build server lab | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Version pinning
- Central dependency management (for example JFrog Artifactory)
- Sub-resource Integrity
- Typosquatting, source injection, expired maintainer domains

---

# The Big Picture

```mermaid
flowchart LR
    APP["Your application"] --> INT["Internal libraries<br/>you maintain"]
    APP --> EXT["External packages<br/>someone else maintains"]
    EXT --> T["Their dependencies"]
    INT --> T
    ATT([Attacker]) -. tamper with hosting .-> EXT
    ATT -. publish same name, higher version .-> INT
    classDef you fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef them fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef bad fill:#d1242f,stroke:#82071e,color:#ffffff
    class APP,INT you
    class EXT,T them
    class ATT bad
```

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Dependency Management))
    Introduction
      Objectives
    What are dependencies?
      Scale and management
    Internal vs External
      Ownership
    Securing External Dependencies
      CVEs, supply chain lab
    Securing Internal Dependencies
      Access and upkeep
    Theory of a Dependency Confusion
      Version precedence
    Practical Exploitation
      Build server lab
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn the security principles of dependency management and see one issue exploited.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: What are Dependencies?

**Room Objective:**  
Grasp how much code a project really contains.

---

### Key Learning

Libraries and SDKs that an application imports are its **dependencies**. The room estimates that a single NumPy import runs around 8,000 lines, and that your own code may be a tiny fraction of the whole.

Managing them lets a team support the application, lock versions for stability, build golden images for faster deployment, set up new developers quickly and watch for security fixes. Large organisations use a central manager such as **JFrog Artifactory** that build servers request packages from.

---

### Q1: What are imported libraries and SDKs called?

Dependencies

---

### Insight

> [!TIP]
> Every import is a decision to trust its author, and their authors

---

### Common Struggles

> [!WARNING]
> - Tracking direct dependencies and forgetting the nested ones

---

## Task 3: Internal vs External

**Room Objective:**  
Classify dependencies by who maintains them.

---

### Key Learning

| | External | Internal |
|---|----------|----------|
| Written by | Outside the organisation | Your organisation |
| Examples | PyPI packages, jQuery and other npm libraries, reCAPTCHA SDK | Shared authentication, database connection and message translation libraries |
| Maintained by | Someone else | You |

Neither is safer by origin. They have different attack surfaces.

---

### Q1: An authentication library you wrote is?

Internal

### Q2: jQuery is?

External

---

## Task 4: Securing External Dependencies

**Room Objective:**  
Understand the risks of code you do not control, then exploit one.

---

### Public CVEs

A published CVE tells attackers which versions are vulnerable. Upgrading a pinned version may break things, and the flaw may sit in a dependency of your dependency. **Log4j** is the example: a remote code execution flaw in a Java logging library that reached more than a thousand products.

---

### Supply Chain Attacks

Instead of the hardened application, attack something it loads. The room's group is **MageCart**: card skimmers on payment pages, including British Airways, and malicious JavaScript planted in thousands of open S3 buckets.

> [!CAUTION]
> **Study note:** the room quotes a 230 million dollar fine for British Airways. That matches the amount first proposed by the UK regulator; the final fine was 20 million pounds.

---

### The Lab

A login page loads `auth.js` from a storage bucket. The bucket accepts uploads from anyone, so the library can be replaced with a copy that sends what users type to the attacker. Nothing on the web server itself is touched.

---

### Defences

- Patch regularly, with an emergency route for serious flaws
- Host copies of libraries internally where practical
- Use **Sub-resource Integrity**: put the file's hash in the HTML so the browser refuses a changed one

---

### Q1: APT group known for these attacks?

MageCart

### Q2: Password of the intercepted credentials?

*(redacted: intercepted lab password)*

### Q3: Flag after logging in?

THM{Supply.Chain.Attacks.Are.Super.Powerful}

---

### Insight

> [!TIP]
> A script tag without an integrity hash trusts the host forever

---

### Common Struggles

> [!WARNING]
> - Securing the server and leaving the bucket that feeds it writable

---

## Task 5: Securing Internal Dependencies

**Room Objective:**  
Protect the libraries you own.

---

### Key Learning

- One flaw in a shared library affects every application using it, so test before release
- Libraries go stale when their author moves on, especially without documentation
- Developers need to **read** them, very few should be able to **write** them
- A private package index or a dependency manager holds them, and compromising it is serious

---

### Q1: A dependency you wrote and maintain is?

Internal dependency

---

### Insight

> [!TIP]
> Write access to a shared library is write access to every application that imports it

---

### Common Struggles

> [!WARNING]
> - Letting every developer publish to the internal repository

---

## Task 6: Theory of a Dependency Confusion

**Room Objective:**  
Understand why the wrong package can win.

---

### Key Learning

Alex Birsan described **dependency confusion** in 2021. If pip is told to use an internal index **in addition to** the public one, it collects candidates from both and installs the **highest version**, wherever it came from.

```mermaid
sequenceDiagram
    participant B as Build server
    participant I as Internal index
    participant P as Public index
    B->>I: any datadbconnect?
    I-->>B: version 0.x
    B->>P: any datadbconnect?
    P-->>B: version 9000 (attacker's)
    Note over B: highest version wins
    B->>B: installs and runs attacker's setup code
```

The attacker only needs the internal package's name, which leaks through forum questions or files shipped with compiled applications.

---

### Related Attacks

| Attack | Method |
|--------|--------|
| Typosquatting | A package with a misspelt name waits for a typing mistake |
| Source injection | A pull request that hides a vulnerability |
| Domain expiry | Buying a maintainer's lapsed email domain to reset their account |

---

### Q1: Attack relying on mistyped package names?

Typosquatting

### Q2: Dependency confusion relies on a race condition of which package attribute?

Version

---

### Insight

> [!TIP]
> "Also look here" is not the same as "only look here"

---

### Common Struggles

> [!WARNING]
> - Assuming an internal package name is secret

---

## Task 7: Practical Exploitation of Dependency Confusion

**Room Objective:**  
Get code execution on a build server through a package name.

---

### Key Learning

A forum post in the lab reveals the internal package `datadbconnect`. A package with that name and a much higher version is published to a simulated public index, with code in `setup.py` that runs **at install time**. The build rebuilds every five minutes and installs it. The application then fails, but the code has already run.

The public index is simulated because uploading malicious packages to the real one breaks its terms of service.

---

### Defences

- Point at **one** index (`--index-url`) instead of adding a second (`--extra-index-url`)
- Use controlled scopes or namespaces
- Pin versions and verify hashes
- Register your internal names on the public index so nobody else can
- Keep the hosting secured and the libraries maintained

---

### Q1: Attack that creates the internal against external race?

Dependency Confusion

### Q2: Flag in `/root/` on the build container?

THM{RCE.Through.Dependency.Confusion}

---

### Insight

> [!TIP]
> Installing a package can execute it, before a single line of your application runs

---

### Common Struggles

> [!WARNING]
> - Reading a failed build as a harmless error when the install step already ran

---

## Task 8: Conclusion

### Key Learning

Know your dependencies and theirs, keep them updated, configure the dependency manager carefully and count all of it as attack surface.

---

### Q1: I understand

No answer needed.

---

# Tools / Technologies Introduced

- pip, PyPI, twine, setuptools
- JFrog Artifactory
- Sub-resource Integrity

---

# Cheat Sheet

| Risk | Control |
|------|---------|
| Known CVE | Inventory and patching |
| Tampered file | Integrity hashes |
| Dependency confusion | Single index, scopes, reserved names |
| Typosquatting | Pinned and reviewed package list |

---

# Reflection

Both labs compromised a system without attacking it directly, which makes the build log and the package list evidence.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on build servers making unexpected outbound connections
> - Record which versions went into each build
> - Watch for internal package names appearing on public indexes
> - Monitor writes to any storage that serves code
