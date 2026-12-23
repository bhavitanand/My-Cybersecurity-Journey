<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-web-application-security.svg" alt="Web Application Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Web Application Security

**Path:** Stand-alone room (Web security)  
**Module Type:** Theory with an IDOR exercise  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introwebapplicationsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574741077" width="110" alt="Web Application Security room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introwebapplicationsecurity"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

What a web application is, the main places it can be attacked while a user simply shops online, and a hands-on example of broken access control through an insecure direct object reference.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Web apps and bug bounties | ✔ |
| 2 | Security Risks | OWASP categories | ✔ |
| 3 | Practical | IDOR | ✔ |

---

# Key Concepts Covered (Module-Level)

- Browser, application server and database
- Identification and authentication failures
- Broken access control and IDOR
- Injection
- Cryptographic failures

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Browser")
    n1("Application server")
    n2("Database")
    n3("Access control")
    n4("Input handling")
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n1 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c5
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Web Application Security))
    Introduction
      Web apps and bug bounties
    Security Risks
      OWASP categories
    Practical
      IDOR
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:** Understand the pieces involved.

### Key Learning

A web application is a program on a remote server used through a browser. An online shop takes the search term, queries a database and formats the results; it may hold separate product, customer and sales data. Bug bounty programmes pay for in-scope vulnerability reports.

---

### Three Databases, One Page

A shop may keep products, customers and sales separately. A flaw in the page that talks to them can expose whichever the application's account can read.

---

### The Four Steps of a Search

The browser sends the keyword, the application queries the product database, the database returns matches and the application formats them into a page. Every arrow in that chain is a place where input is trusted or data can leak, although the shopper sees only the page. Bug bounty rewards apply only to findings within the programme's scope and rules.

---

### Q1: What do you need to access a web application?

Browser

### Insight

> [!TIP]
> The customer sees one page; the attacker sees every system behind it.

---

## Task 2: Web Application Security Risks

**Room Objective:** Map risks to user actions.

### Key Learning

| User action | Attack |
|-------------|--------|
| Log in | Password guessing |
| Search | Injected characters or code |
| Pay | Reading cleartext or weakly encrypted data |

| Category | Examples |
|----------|----------|
| Identification and authentication failure | No brute force limit, weak passwords, plaintext storage |
| Broken access control | Excess privileges, viewing another account by ID, pages open without login |
| Injection | Input not validated or sanitised |
| Cryptographic failures | HTTP for sensitive data, weak algorithms, default keys |

---

### Examples of Weak Cryptography

Plain HTTP exposes everything sent. A simple letter shift is trivially reversed. A strong algorithm with a key such as a short number is still weak. Identification says who you claim to be; authentication proves it.

---

### Access Control Questions

Least privilege means a customer may view prices but not change them. Three checks cover the examples: can a user do more than their role needs, can they reach another account by its identifier, and can an unauthenticated visitor open a page meant for logged-in users.

---

### Q1: Unlimited login attempts belong to which category?

Identification and Authentication Failure

### Q2: Credentials sent in cleartext?

Cryptographic Failures

---

## Task 3: Practical Example

**Room Objective:** Use IDOR to reverse sabotage in an inventory system.

### Key Learning

IDOR happens when the server uses a user-supplied identifier without checking permission. Sequential IDs make others easy to guess. Here the activity page trusted `user_id`; changing it showed other employees' actions, including the malicious changes to tyre shipments.

---

### Sequential Identifiers

If a user can see record 16, the neighbouring numbers are easy to try, whether they are users, products or files. The server must decide, for each request, whether this user may have that object. The exercise's inventory system let one employee's identifier be swapped for another and the sabotage be traced and reverted.

---

### Working the Exercise

The sabotage showed as wrong tyre types being sent to assembly lines. The activity page took the user number from the address bar, so stepping through nearby numbers showed what each employee had changed, which both identified the responsible account and showed what to revert.

---

### Q1: Flag after reverting the malicious changes?

THM{IDOR_EXPLORED}

### Insight

> [!TIP]
> Random IDs only make guessing harder. The fix is an authorisation check on every request.

### Common Struggles

> [!WARNING]
> - Confusing being logged in with being allowed

---

# Tools / Technologies Introduced

- Web browser, OWASP Top Ten

---

# Cheat Sheet

| Check | Question |
|-------|----------|
| Object access | Is ownership verified server side? |
| Login | Is there throttling and MFA? |
| Transport | Is HTTPS enforced? |

---

# Reflection

IDOR needs no special tool, which is why it is common and damaging.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - One account requesting many sequential IDs is a strong signal
> - Log the actor and the object for sensitive records
