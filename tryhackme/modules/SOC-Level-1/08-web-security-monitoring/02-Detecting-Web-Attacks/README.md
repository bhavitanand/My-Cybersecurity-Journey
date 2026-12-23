<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-08-web-security-monitoring-02-detecting-web-attacks.svg" alt="Detecting Web Attacks banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Detecting Web Attacks

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Web Attack Detection)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebattacks"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1755223770698" width="110" alt="Detecting Web Attacks room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebattacks"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room is about **spotting web attacks** in access logs and packet captures, then blocking them with WAF rules.

It covers:

- Client-side and server-side attacks
- Log based detection
- Network based detection
- WAF rules
- Reconstructing a breach at TryBankMe

> Logs show that it happened, packets show **what was said**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Client-Side Attacks | XSS, CSRF, clickjacking | ✔ |
| 3 | Server-Side Attacks | Brute force, SQLi, command injection | ✔ |
| 4 | Log-Based Detection | Access logs | ✔ |
| 5 | Network-Based Detection | Wireshark | ✔ |
| 6 | Web Application Firewall | Rules | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Limits of server-side visibility
- Directory fuzzing, brute force and SQL injection patterns
- Access log fields and what they hide
- Custom rules, challenges and threat intelligence

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Access logs")
    n1("Spot fuzzing and brute force")
    n2("Spot injection strings")
    n3("WAF rule")
    n4("Block or challenge")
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
  root((Detecting Web Attacks))
    Introduction
      Room goals
    Client-Side Attacks
      XSS, CSRF, clickjacking
    Server-Side Attacks
      Brute force, SQLi, command injection
    Log-Based Detection
      Access logs
    Network-Based Detection
      Wireshark
    Web Application Firewall
      Rules
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Client-Side Attacks

**Room Objective:**  
Understand attacks that run on the user's side.

---

### Key Learning

- Client-side attacks run in the **victim's browser**
- Server side evidence may be missing entirely

---

These abuse the browser or the user. Because the activity happens on the user's device, server logs and captures often show **little or nothing**, so detection needs browser controls or endpoint monitoring.

| Attack | What happens |
|-------|-------------|
| Cross-Site Scripting (XSS) | A malicious script runs inside a trusted site |
| Cross-Site Request Forgery (CSRF) | The browser is tricked into sending a request as the user |
| Clickjacking | Invisible elements capture the user's clicks |

```text
Hello <script>alert('You have been hacked');</script>
```

A comment box that does not filter input would run this for every visitor. A real payload would steal session cookies.

---

### Q1: What class of attacks relies on exploiting the user's behavior or device?

`Client-Side`

> [!NOTE]
> **Explanation:**  
> The target is the user's browser, not the server.

---

### Q2: What is the most common client-side attack?

`XSS`

> [!NOTE]
> **Explanation:**  
> Any unfiltered input shown to other users can carry it.

---

### Insight

> [!TIP]
> No log entry does not mean nothing happened

---

### Common Struggles

> [!WARNING]
> - Looking for XSS execution in server logs

---

## Task 3: Server-Side Attacks

**Room Objective:**  
Understand attacks against the server and its backend.

---

### Key Learning

- Server-side attacks target the application and backend
- Brute force, SQL injection, command injection

---

These exploit the server, application logic, configuration or input handling. They do leave evidence in logs and traffic.

| Attack | What happens | Real case |
|-------|-------------|-----------|
| Brute force | Repeated login guesses, usually automated | T-Mobile, 2021 |
| SQL injection | Input changes the database query | MOVEit, 2023 |
| Command injection | Input is passed to the operating system | |

SQL injection happens when queries are built by joining strings. Parameterised queries prevent it.

---

### Q1: What class of attacks relies on exploiting vulnerabilities within web servers?

`Server-Side`

> [!NOTE]
> **Explanation:**  
> The weakness is in the system rather than the user.

---

### Q2: Which server-side attack lets attackers abuse forms to dump database contents?

`SQLi`

> [!NOTE]
> **Explanation:**  
> The injected text becomes part of the query.

---

### Insight

> [!TIP]
> Every one of these arrives as a request I can look for

---

### Common Struggles

> [!WARNING]
> - Confusing SQL injection with command injection

---

## Task 4: Log-Based Detection

**Room Objective:**  
Retrace the TryBankMe breach from `access.log`.

---

### Key Learning

- Read status codes in sequence, not one at a time
- `POST` bodies are not in access logs

---

| Field | Worth noticing |
|------|---------------|
| Client IP | Known bad or unexpected location |
| Timestamp and page | Odd hours, rapid repeats |
| Status code | Many 404s in a row |
| Response size | Much larger or smaller than usual |
| Referrer | Does not fit normal navigation |
| User agent | Outdated browser or a tool such as `sqlmap` or `wpscan` |

### The Attack Chain in Logs

| Stage | Pattern |
|------|---------|
| Directory fuzzing | Many requests, mostly 404, with some 200 hits |
| Brute force | Rapid `POST` to the login page, ending in a `302` |
| SQL injection | Quotes and always true conditions in the query string |

### Limitation

Access logs do not record `POST` bodies:

```text
10.10.10.100 [12/Aug/2025:14:32:10] "POST /login HTTP/1.1" 200 532 "/home.html" "Mozilla/5.0"
```

The request is visible but the submitted credentials are not.

---

### Q1: What is the attacker's User-Agent while performing the directory fuzz?

`FFUF v2.1.0`

> [!NOTE]
> **Explanation:**  
> FFUF is a web fuzzing tool and announces itself here.

---

### Q2: What is the name of the page on which the attacker performs a brute-force attack?

`/login.php`

> [!NOTE]
> **Explanation:**  
> Repeated POST requests in quick succession.

---

### Q3: What is the complete, decoded SQLi payload the attacker uses on the /changeusername.php form?

`%' OR '1'='1`

> [!NOTE]
> **Explanation:**  
> Found URL encoded in the log. The condition is always true.

---

### Insight

> [!TIP]
> The change from many 404s to a 200 is where the attacker found something

---

### Common Struggles

> [!WARNING]
> - Forgetting to URL decode payloads

---

## Task 5: Network-Based Detection

**Room Objective:**  
Use `traffic.pcap` to find what the logs could not show.

---

### Key Learning

- Packets show bodies, cookies and responses
- Follow the HTTP stream

---

A capture contains headers, POST bodies, cookies and transferred files. This only works directly on unencrypted traffic such as HTTP. HTTPS needs the decryption keys.

```text
http
http.user_agent
```

Right click a packet and choose Follow → HTTP Stream to read the request and response together.

---

The log analysis in the previous task gave the order of events. The capture answers what the log could not: which password worked and what the database returned. Packet 13 in the room's example is the successful login, recognisable because the server's reply differs from the failed attempts.

```text
http.request.method == "POST"
http.response.code == 302
```

---

### Q1: What password does the attacker successfully identify in the brute-force attack?

`astrongpassword123`

> [!NOTE]
> **Explanation:**  
> Read from the body of the login request that succeeded.

---

### Q2: What is the flag the attacker found in the database using SQLi?

`THM{dumped_the_db}`

> [!NOTE]
> **Explanation:**  
> Visible in the server's response to the injection.

---

### Insight

> [!TIP]
> The response shows the impact, the request only shows the attempt

---

### Common Struggles

> [!WARNING]
> - Expecting to read HTTPS bodies without keys

---

## Task 6: Web Application Firewall

**Room Objective:**  
Write rules that stop the attacks seen earlier.

---

### Key Learning

- A WAF inspects the full request before the server gets it
- Block, challenge or rate limit

---

A WAF sees the full request, can decrypt TLS and filters before the server receives it.

| Rule type | Example |
|----------|---------|
| Common attack patterns | Block user agent `sqlmap` |
| Known bad sources | Block IPs from recent botnet campaigns |
| Custom | Allow only GET and POST to `/login` |
| Rate limiting | Five login attempts per minute per IP |

```text
If User-Agent contains "sqlmap"
then BLOCK
```

When a rule risks blocking real users, a **CAPTCHA challenge** is gentler than a block. Managed rule sets also cover the OWASP Top 10 and threat intelligence feeds.

---

### Q1: What do WAFs inspect and filter?

`Web Requests`

> [!NOTE]
> **Explanation:**  
> Each request is checked against the rules.

---

### Q2: Create a custom firewall rule to block any User-Agent that matches "BotTHM".

`IF User-Agent CONTAINS "BotTHM" THEN block`

> [!NOTE]
> **Explanation:**  
> A match condition followed by an action.

---

### Insight

> [!TIP]
> A user agent is easy to change, so a rule on it stops careless tools and not a careful attacker

---

### Common Struggles

> [!WARNING]
> - Forgetting to URL decode payloads
> - Assuming a `200` means the attack worked
> - Looking for passwords in access logs

---

# Tools / Technologies Introduced

- Wireshark
- FFUF, SQLMap
- Web Application Firewall

---

# Web Attack Detection Cheat Sheet

| Attack | Log signal | Packet check |
|-------|-----------|--------------|
| Fuzzing | Burst of 404s | `http.user_agent` |
| Brute force | Repeated POSTs, then 302 | POST body |
| SQLi | `'`, `OR`, `UNION` in queries | Response content |

---

# Reflection

The log analysis gave the order of events, and the capture filled in the password and the data taken. I needed both.

> **Fuzz → Brute Force → Inject → Dump**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Reset the compromised account and treat the database contents as exposed
> - Record which data the responses returned for impact assessment
> - A missing alert for client-side attacks does not mean none happened
