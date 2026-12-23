<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-intro-to-ssrf.svg" alt="Intro to SSRF banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to SSRF

**Path:** Stand-alone room (Web security)  
**Module Type:** Mixed  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/ssrfqi"><img src="https://cdn-images.tryhackme.com/room-icons/268e10b8ee0b53d1074b2a7fd5b1a789.png" width="110" alt="Intro to SSRF room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/ssrfqi"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Server-Side Request Forgery makes a server send requests to a destination chosen by the attacker, inheriting the server's network trust. The room covers its two forms, where to look for it, why common filters fail and a lab exercise. Exact payload strings are deliberately left out of these notes.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Types and impact | ✔ |
| 2 | Examples | Four input patterns | ✔ |
| 3 | Finding SSRF | Indicators and blind testing | ✔ |
| 4 | Defences | Deny, allow, redirect | ✔ |
| 5 | Practical | Acme IT Support | ✔ |

---

# Key Concepts Covered (Module-Level)

- Regular and blind SSRF
- Cloud metadata endpoint
- User-controlled URL parts
- Weak string validation
- Path normalisation

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("User-supplied URL")
    n1("Server fetches it")
    n2("Internal service or metadata")
    n3("Data returned")
    n0 --> n1
    n1 --> n2
    n2 --> n3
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
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to SSRF))
    Introduction
      Types and impact
    Examples
      Four input patterns
    Finding SSRF
      Indicators and blind testing
    Defences
      Deny, allow, redirect
    Practical
      Acme IT Support
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Internal services often trust requests from the application server without authentication.

| Type | Response visible? |
|------|-------------------|
| Regular | Yes |
| Blind | No, inferred by callbacks, timing or errors |

Impact: internal admin panels, data exposure, network mapping, theft of cloud credentials from `169.254.169.254`, token leakage.

---

### Inherited Trust

Back-end services often assume that anything arriving from the application server is legitimate. Controlling where that server sends requests borrows the assumption. The reachable services decide the impact.

---

### Q1: What does SSRF stand for?

Server-Side Request Forgery

### Q2: The other type?

Blind

---

## Task 2: SSRF Examples

**Room Objective:** Recognise how input reaches a server-side request.

### Key Learning

| Pattern | What is controlled |
|---------|--------------------|
| Full URL parameter | The whole destination |
| Partial URL | Hostname or path piece the server completes |
| Path traversal | Escaping the intended path |
| Hidden form field | A path the page sends without showing it |

In the exercise, redirecting the server parameter reached a different endpoint, with the rest of the built URL absorbed into an unused parameter.

---

### Assumptions That Fail

Accepting only a hostname or path can look safe to a developer, but a changed hostname redirects the whole request and a path segment may climb out of its folder. Hidden fields are not private: anyone can edit them in developer tools or a proxy.

---

### Q1: Flag from the examples site?

THM{SSRF_MASTER}

---

## Task 3: Finding an SSRF

### Key Learning

Risky features: webhooks, PDF generation, link previews, import by URL, integration settings. Confirm blind cases with an HTTP logger, Burp Collaborator, your own listener, timing differences or error differences.

---

### Proving a Blind Case

Without a visible response, a callback to a listener shows the request left the server. DNS callbacks work even where outbound HTTP is blocked. Consistent timing or error differences between existing and missing hosts allow internal mapping.

---

### Spotting Candidates

A complete URL in a query string is the clearest sign. Hidden fields, a host name parameter or a path parameter that the server completes are subtler. Partial inputs may need much trial before behaviour changes, so recognising the pattern comes first.

---

### Q1: Which of the listed URLs (1-4) is most likely vulnerable?

3

> [!NOTE]
> **Explanation:** It passes a file name, server and port, all of which shape a back-end request.

---

## Task 4: Defeating Common Defences

### Key Learning

| Control | Weakness |
|---------|----------|
| Deny list | Many equivalent forms of loopback and DNS names that resolve to blocked addresses |
| Allow list | Prefix matching can be fooled by look-alike hostnames or the userinfo part of a URL |
| Trusted domain only | An open redirect on that domain forwards elsewhere |

The root cause is checking the URL as text instead of parsing it and validating the resolved destination.

---

### Why Text Checks Lose

One address has many written forms, a domain name can resolve to an internal address, and a prefix match does not parse the URL. A redirect endpoint on a trusted site passes the filter and then moves the request elsewhere. Each feature looks harmless alone.

---

### Q1: Method to bypass strict rules?

Open redirect

### Q2: Cloud IP that may hold sensitive data?

169.254.169.254

### Q3: List permitting only certain input?

Allow list

### Q4: List stopping certain input?

Deny list

---

## Task 5: SSRF Practical

**Room Objective:** Read a page restricted to requests from the server itself, using the avatar feature of a new account page.

### Key Learning

The avatar value was a path the server fetched and embedded as base64 data in the page. A direct request for the private path was blocked by a deny list that checked the start of the string. Because validation happened before the server normalised the path, a traversal form passed the check and resolved to the private page. Decoding the embedded data revealed the flag.

---

### Order of Checks

The filter looked at the raw string, the server normalised it afterwards. Security checks must run on the same final form that will be used.

---

### Why the Avatar Feature Was Useful

It both fetched a server-side path and returned what it fetched inside the page, which turns a possible blind flaw into a readable one. The account feature had nothing to do with the restricted page, yet gave access to it, because the request came from the server.

---

### Q1: Flag from the /private directory?

THM{YOU_WORKED_OUT_THE_SSRF}

### Insight

> [!TIP]
> Validate after normalising, and compare the same thing the server will actually use.

---

# Tools / Technologies Introduced

- Browser developer tools, Burp Suite and Collaborator, request loggers

---

# Cheat Sheet

| Defence | Detail |
|---------|--------|
| Allow list | Parse the URL, check scheme, host and port |
| Resolution | Check the resolved address, including after redirects |
| Network | Restrict the app server's outbound access |
| Cloud | Require token-based metadata access |

---

# Reflection

The bypasses all exploit two components reading the same string differently.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on application servers calling metadata or internal admin addresses
> - Watch for unexpected outbound DNS lookups from web servers
