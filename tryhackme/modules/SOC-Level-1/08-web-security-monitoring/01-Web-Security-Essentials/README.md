<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-08-web-security-monitoring-01-web-security-essentials.svg" alt="Web Security Essentials banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Web Security Essentials

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Web Hardening)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/websecurityessentials"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1754137091145" width="110" alt="Web Security Essentials room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/websecurityessentials"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explains **why the web is such a common target** and which protections belong at each layer of a web service.

It covers:

- The shift from desktop to web applications
- The three components of a web service
- Access logs
- CDN, WAF and antivirus
- Hardening a site before launch

> A web service is only as safe as its **weakest layer**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Why Web? | Risk | ✔ |
| 3 | Web Infrastructure | Components | ✔ |
| 4 | Protecting the Web | Best practices and logging | ✔ |
| 5 | Defense Systems | CDN, WAF, AV | ✔ |
| 6 | Practice Scenario | Hardening | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Request and response cycle
- Application, web server and host machine
- Mitigation and patch management
- WAF deployment and detection types
- Defence in depth

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Client request")
        n1("CDN")
        n2("WAF")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Web server")
        n4("Application")
        n5("Host")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Web Security Essentials))
    Introduction
      Room goals
    Why Web?
      Risk
    Web Infrastructure
      Components
    Protecting the Web
      Best practices and logging
    Defense Systems
      CDN, WAF, AV
    Practice Scenario
      Hardening
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Why Web?

**Room Objective:**  
Understand why web applications attract attackers.

---

### Key Learning

- Web apps are **always online and exposed**, usually with a database behind them
- Owners carry responsibility for user data

---

Applications moved from the desktop to the browser: static desktop software in the 1990s, dynamic web apps in the 2000s, cloud and SaaS in the 2010s. Web apps are easier to access and update, but they are **always online, publicly exposed and usually connected to databases**, so they are often the first step of a larger attack.

| Risk for the owner | Risk for the user |
|-------------------|------------------|
| Must be defended around the clock | Their data may be stored insecurely |
| Reachable by anyone, anywhere | A compromised browser exposes every account |
| New threats appear constantly | Breaches cause identity theft or financial loss |
| Responsible for users' data | Privacy can be lost permanently |

Real cases: Equifax in 2017 (an Apache vulnerability, close to 150 million people) and Capital One in 2019 (a misconfigured WAF, over 100 million customers).

---

### Q1: Have applications shifted from desktop to web over the past couple of decades (Yea/Nay)?

`Yea`

> [!NOTE]
> **Explanation:**  
> Most everyday tasks now happen in a browser.

---

### Q2: Who is ultimately responsible for ensuring the security of users' data within a web application?

`Web App Owner`

> [!NOTE]
> **Explanation:**  
> Whoever runs the service holds the data and the duty to protect it.

---

### Insight

> [!TIP]
> Convenience for users is also convenience for attackers

---

### Common Struggles

> [!WARNING]
> - Treating a small public site as low value

---

## Task 3: Web Infrastructure

**Room Objective:**  
Break a website into its parts.

---

### Key Learning

- Request, process, response
- Three parts: **application, web server, host machine**

---

The browser sends a **request**, the web server checks it and returns a **response**. Attackers abuse this cycle by flooding it, bypassing access checks or sending input that the server executes.

| Component | Role |
|----------|------|
| Application | Code, images and styles that make up the site |
| Web server | Hosts the application and answers requests |
| Host machine | The Linux or Windows system underneath |

| Web server | Typical use |
|-----------|------------|
| Apache | Simple sites and blogs, very often WordPress |
| Nginx | High performance applications |
| IIS | Microsoft's server, common in enterprises |

---

### Q1: What does your web browser send to a server to receive a web page?

`Request`

> [!NOTE]
> **Explanation:**  
> The server replies to it with a response.

---

### Q2: What web server is most commonly used to host WordPress websites?

`Apache`

> [!NOTE]
> **Explanation:**  
> It is the usual choice for blogs and small sites.

---

### Q3: What do we call the OS and environment that runs the web server and application?

`Host Machine`

> [!NOTE]
> **Explanation:**  
> It is the layer underneath the other two.

---

### Insight

> [!TIP]
> Knowing which part failed decides who fixes it

---

### Common Struggles

> [!WARNING]
> - Calling everything "the website"

---

## Task 4: Protecting the Web

**Room Objective:**  
Match protections to each layer and read an access log.

---

### Key Learning

- Each layer has its own protections
- Access logs record client, time, page, status and user agent

---

| Layer | Protections |
|------|------------|
| Application | Secure coding, input validation and sanitisation, access control |
| Web server | Access logging, WAF, CDN |
| Host machine | Least privilege, hardening (close unused ports and services), antivirus |
| All three | Strong authentication, patch management |

### Access Logs

Each entry records the client IP, timestamp, requested page, status code and user agent. `GET` retrieves a resource and `POST` submits data, so a normal login journey looks like this:

```text
GET  /index.html
GET  /login.html
POST /login.html
GET  /myaccount.html
```

Knowing what an ordinary sequence looks like is what makes an unusual one stand out.

---

### Q1: What cyber security concept involves stopping or limiting damage from threats?

`Mitigation`

> [!NOTE]
> **Explanation:**  
> Some controls give visibility, others mitigate.

---

### Q2: What security control involves ensuring all software and components are up to date?

`Patch Management`

> [!NOTE]
> **Explanation:**  
> It covers dependencies, the web server and the host.

---

### Insight

> [!TIP]
> A normal journey through a site is my baseline

---

### Common Struggles

> [!WARNING]
> - Enabling protections but not logging

---

## Task 5: Defense Systems

**Room Objective:**  
Understand CDN, WAF and antivirus.

---

### Key Learning

- **CDN** shields the origin, **WAF** filters requests, **antivirus** protects the host
- WAF detection: signature, heuristic, anomaly, reputation

---

### Content Delivery Network

Serves cached content from edge servers near the user. For security it **hides the origin IP**, absorbs large traffic volumes, enforces HTTPS and often includes a WAF.

### Web Application Firewall

Inspects HTTP requests and blocks or logs those that break its rules.

| WAF type | Where it sits |
|---------|--------------|
| Cloud based (reverse proxy) | In front of the server, easy to scale |
| Host based | Software on the web server itself |
| Network based | Appliance at the network perimeter |

| Detection method | Example |
|-----------------|---------|
| Signature based | User agent `sqlmap/1.8.1` |
| Heuristic based | Long query string full of special characters |
| Anomaly and behavioural | Many login attempts from one IP |
| Location and IP reputation | Request from an unexpected region |

### Antivirus

Protects the host from known malicious files, such as an uploaded web shell or post exploitation tool. It does not inspect web requests, so it is one layer and not the whole defence.

---

### Q1: Which type of Web Application Firewall operates by running on the same system as the application itself?

`Host-Based`

> [!NOTE]
> **Explanation:**  
> It is installed on the web server.

---

### Q2: Which common WAF detection technique works by matching incoming requests against known malicious patterns?

`Signature-Based`

> [!NOTE]
> **Explanation:**  
> Accurate for known attacks, blind to new ones.

---

### Insight

> [!TIP]
> Each defence sees a different thing

---

### Common Struggles

> [!WARNING]
> - Expecting one product to cover all three layers

---

## Task 6: Practice Scenario

**Room Objective:**  
Harden the three layers of Secure-A-Site before it goes live.

---

### Key Learning

- Apply the layered controls to one site before launch
- Secure code and input checks protect the application
- WAF, logging and hardening protect the rest

---

Applied the controls from Task 4 to the application, then the web server, then the host machine. Each completed layer gives a flag.

---

### Q1: What flag did you receive for securing the Web Application?

`THM{web_app_secured!}`

> [!NOTE]
> **Explanation:**  
> Awarded once the application controls are in place.

---

### Q2: What flag did you receive for securing the Web Server?

`THM{server_security_expert!}`

> [!NOTE]
> **Explanation:**  
> Awarded once the server controls are in place.

---

### Q3: What flag did you receive for securing the Host Machine?

`THM{the_final_security_layer!}`

> [!NOTE]
> **Explanation:**  
> Awarded once the host controls are in place.

---

### Insight

> [!TIP]
> Controls that only log are as important as controls that block, because they tell you what happened

---

### Common Struggles

> [!WARNING]
> - Mixing up which control protects which layer
> - Treating antivirus as web protection

---

# Tools / Technologies Introduced

- Apache, Nginx, IIS
- Web Application Firewall
- Content Delivery Network

---

# Web Security Cheat Sheet

| Layer | First checks |
|------|-------------|
| Application | Is input validated? Are errors hiding details? |
| Web server | Are access logs kept? Is a WAF in front? |
| Host | Are services low privilege? Are unused ports closed? |

---

# Reflection

Splitting a website into three layers gives me a simple way to ask where a control is missing and where evidence would be.

> **Application → Web Server → Host**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Access logs are usually the first evidence in a web incident
> - WAF blocks show what was attempted, not only what succeeded
> - A CDN changes which source IP appears in server logs, so check the forwarded address
