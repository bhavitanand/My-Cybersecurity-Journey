<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-08-web-hacking-04-burp-suite-the-basics.svg" alt="Burp Suite — The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Burp Suite — The Basics

**Path:** Web Hacking  
**Module Type:** Theory + Hands-on (Web Application Testing)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/burpsuitebasics"><img src="https://cdn-images.tryhackme.com/room-icons/burpsuitebasics-1785241443798.png" width="110" alt="Burp Suite: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/burpsuitebasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Info-3b82f6?style=for-the-badge" alt="Difficulty: Info">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **Burp Suite**, the industry-standard tool for web application security testing.

It focuses on:
- Intercepting HTTP/HTTPS traffic  
- Understanding Burp modules  
- Configuring proxy and browser integration  
- Basic web attack workflow (XSS example)  

Burp Suite enables:
> **Full visibility and control over web traffic**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Overview of Burp Suite | ✔ |
| 2 | What is Burp Suite | Core concept & editions | ✔ |
| 3 | Features | Tools inside Burp | ✔ |
| 4 | Installation | Setup across OS | ✔ |
| 5 | Dashboard | Interface understanding | ✔ |
| 6 | Navigation | Tabs & shortcuts | ✔ |
| 7 | Options | Configuration settings | ✔ |
| 8 | Proxy | Traffic interception | ✔ |
| 9 | FoxyProxy | Browser integration | ✔ |
| 10 | Target Tab | Site mapping | ✔ |
| 11 | Burp Browser | Built-in browser | ✔ |
| 12 | Scoping | Traffic filtering | ✔ |
| 13 | HTTPS Proxying | Certificate handling | ✔ |
| 14 | Example Attack | XSS via Burp | ✔ |
| 15 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered (Module-Level)

- Proxy-based traffic interception  
- HTTP request/response manipulation  
- Web application mapping  
- Scope control  
- Client-side filter bypassing  
- XSS exploitation workflow  
- Browser–proxy integration  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Browser")
    n1("Burp proxy")
    n2("Intercept and modify")
    n3("Server")
    n4("Response back through proxy")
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
  root((Burp Suite — The Basics))
    Introduction
    What is Burp Suite
    Features
    Installation
    Dashboard
    Navigation
    Options
    Proxy
    FoxyProxy
    Target Tab
    Burp Browser
    Scoping
    HTTPS Proxying
    Example Attack
    Conclusion
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: What is Burp Suite

**Room Objective:**  
Understand Burp Suite and its editions.

---

### Key Learning

- Burp Suite = **web pentesting framework**  
- Intercepts:
  - HTTP  
  - HTTPS traffic  
- Allows:
  - Modify requests before sending  
  - Modify responses before browser receives  

---

### Editions Overview

| Edition | Purpose |
|--------|--------|
| Community | Free, manual testing |
| Professional | Advanced tools + automation |
| Enterprise | Continuous automated scanning |

---

### Q1: Which edition runs on a server?

Burp Suite Enterprise  

> [!NOTE]
> **Explanation:**  
> Enterprise performs **continuous automated scanning**.

---

### Q2: Burp used for web + ___ apps?

Mobile  

> [!NOTE]
> **Explanation:**  
> Supports mobile + API testing as well.

---

### Common Struggles

> [!WARNING]
> - Thinking Burp = scanner (it’s primarily manual)  
> - Confusing Community vs Pro capabilities  

---

## Task 3: Features of Burp Community

**Room Objective:**  
Understand key tools inside Burp.

---

### Key Learning

Core tools:

| Tool | Purpose |
|-----|--------|
| Proxy | Intercept traffic |
| Repeater | Modify & resend requests |
| Intruder | Brute-force / fuzz |
| Decoder | Encode/decode data |
| Comparer | Compare responses |
| Sequencer | Analyze randomness |

---

### Q1: Intercept requests tool?

Proxy  

> [!NOTE]
> **Explanation:**  
> Core component — everything flows through it.

---

### Q2: Brute-force tool?

Intruder  

> [!NOTE]
> **Explanation:**  
> Used for fuzzing & credential attacks.

---

### Common Struggles

> [!WARNING]
> - Not knowing when to use Repeater vs Intruder  
> - Ignoring Proxy logs (huge mistake)  

---

## Task 5: The Dashboard

**Room Objective:**  
Understand Burp interface.

---

### Key Learning

Dashboard sections:

| Section | Purpose |
|--------|--------|
| Tasks | Background processes |
| Event Log | Activity tracking |
| Issue Activity | Vulnerabilities (Pro only) |
| Advisory | Detailed vulnerability info |

---

### Q1: Which menu shows actions/logs?

Event Log  

> [!NOTE]
> **Explanation:**  
> Tracks proxy start, connections, etc.

---

### Common Struggles

> [!WARNING]
> - Ignoring logs (critical for debugging)  
> - Overwhelmed by UI initially  

---

## Task 6: Navigation

**Room Objective:**  
Understand movement inside Burp.

---

### Key Learning

- Top bar → modules  
- Second bar → sub-tabs  
- Supports tab detaching  

---

### Shortcuts

| Shortcut | Tab |
|---------|-----|
| Ctrl + Shift + D | Dashboard |
| Ctrl + Shift + P | Proxy |
| Ctrl + Shift + R | Repeater |

---

### Q1: Ctrl + Shift + P?

Proxy tab  

> [!NOTE]
> **Explanation:**  
> Quick access to interception.

---

### Common Struggles

> [!WARNING]
> - Slow navigation without shortcuts  
> - Not exploring sub-tabs  

---

## Task 7: Options

**Room Objective:**  
Understand configuration settings.

---

### Key Learning

- Two settings types:
  - User (global)  
  - Project (session-based)  

---

### Q1: Cookie jar location?

Sessions  

> [!NOTE]
> **Explanation:**  
> Session handling settings.

---

### Q2: Updates setting location?

User settings  

> [!NOTE]
> **Explanation:**  
> Global configuration.

---

### Q3: Change shortcuts?

`Hotkeys`  

> [!NOTE]
> **Explanation:**  
> Keyboard bindings section.

---

### Q4: Override TLS per project?

yea  

> [!NOTE]
> **Explanation:**  
> Project settings can override.

---

### Common Struggles

> [!WARNING]
> - Ignoring settings (limits control)  
> - Not using search feature  

---

## Task 8: Burp Proxy

**Room Objective:**  
Understand traffic interception.

---

### Key Learning

- Intercepts requests before server  
- Allows:
  - Forward  
  - Drop  
  - Modify  
- Logs everything  

---

### Features

- HTTP history  
- WebSocket capture  
- Match & Replace (regex)  

---

### Key Takeaway

> Proxy = **full control over web traffic**

---

### Common Struggles

> [!WARNING]
> - Forgetting to turn intercept off  
> - Not checking HTTP history  

---

## Task 9: FoxyProxy Setup

**Room Objective:**  
Route browser traffic through Burp.

---

### Key Learning

Proxy config:

IP

127.0.0.1  

Port

8080  

---

### Insight

> [!TIP]
> - Browser traffic → Burp → Server  
> - If intercept ON → browser hangs  

---

### Common Struggles

> [!WARNING]
> - Forgetting proxy is active  
> - Browser not loading (intercept issue)  

---

## Task 10: Site Map & Target

**Room Objective:**  
Understand application mapping.

---

### Key Learning

- Site map = auto-generated structure  
- Captures:
  - Pages  
  - Endpoints  
  - APIs  

---

### Q1: Flag from unusual endpoint?

`THM{NmNlZTliNGE1MWU1ZTQzMzgzNmFiNWVk}`

> [!NOTE]
> **Explanation:**  
> Enumerated through sitemap.

---

### Common Struggles

> [!WARNING]
> - Not exploring all endpoints  
> - Ignoring API calls  

---

## Task 11: Burp Browser

**Room Objective:**  
Use built-in browser.

---

### Key Learning

- Pre-configured Chromium  
- No manual proxy setup needed  

---

### Insight

> [!TIP]
> - Faster setup  
> - Useful in labs  

---

### Common Struggles

> [!WARNING]
> - Sandbox errors (Linux root)  
> - Not using built-in browser  

---

## Task 12: Scoping

**Room Objective:**  
Limit traffic to target.

---

### Key Learning

- Define scope → reduce noise  
- Add target → Target tab → Add to scope  

---

### Important Setting

Intercept only in-scope traffic  

---

### Key Takeaway

> Scoping = cleaner + focused analysis

---

### Common Struggles

> [!WARNING]
> - Too much noise in proxy  
> - Forgetting to set scope  

---

## Task 13: HTTPS Proxying

**Room Objective:**  
Handle TLS interception.

---

### Key Learning

- Need to trust Burp CA certificate  
- Without it → HTTPS errors  

---

### Steps

1. Download cert → http://burp/cert  
2. Import into browser  
3. Trust CA  

---

### Common Struggles

> [!WARNING]
> - HTTPS not working  
> - Certificate not trusted  

---

## Task 14: Example Attack (XSS)

**Room Objective:**  
Perform basic XSS attack.

---

### Key Learning

- Client-side filters are weak  
- Burp bypasses them easily  

---

### Payload

<script>alert("Succ3ssful XSS")</script>

---

### Workflow

1. Submit normal request  
2. Intercept in Proxy  
3. Replace input with payload  
4. URL encode (Ctrl + U)  
5. Forward  

---

### Result

Alert popup → successful XSS  

---

### Insight

> [!TIP]
> Burp bypasses frontend validation completely

---

### Common Struggles

> [!WARNING]
> - Forgetting to encode payload  
> - Testing only in browser (wrong approach)  

---

# Tools / Technologies Used in This Module

- Burp Suite Community Edition  
- HTTP / HTTPS protocols  
- FoxyProxy (Firefox extension)  
- Chromium (Burp browser)  

---

# Commands, Syntax & Patterns to Remember

Proxy

Intercept ON/OFF  
Forward / Drop  

Encoding

Ctrl + U (URL encode)  

Navigation

Ctrl + Shift + P (Proxy)  

Scope

Add to scope → Target tab  

---

# Reflection

This module introduces:

> **how attackers see web applications**

Key takeaways:

- Burp = visibility + control  
- Client-side validation is useless against attackers  
- Traffic manipulation = core web exploitation skill  
- Mapping endpoints = foundation of web attacks  

This directly connects to:

- XSS  
- SQL Injection  
- Authentication bypass  
- API exploitation  
