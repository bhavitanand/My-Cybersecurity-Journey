# TryHackMe Room: Detecting Web Attacks

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Web Attack Detection)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
The target is the user's browser, not the server.

---

### Q2: What is the most common client-side attack?

`XSS`

**Explanation:**  
Any unfiltered input shown to other users can carry it.

---

### Insight

> No log entry does not mean nothing happened

---

### Common Struggles

- Looking for XSS execution in server logs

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

**Explanation:**  
The weakness is in the system rather than the user.

---

### Q2: Which server-side attack lets attackers abuse forms to dump database contents?

`SQLi`

**Explanation:**  
The injected text becomes part of the query.

---

### Insight

> Every one of these arrives as a request I can look for

---

### Common Struggles

- Confusing SQL injection with command injection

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

**Explanation:**  
FFUF is a web fuzzing tool and announces itself here.

---

### Q2: What is the name of the page on which the attacker performs a brute-force attack?

`/login.php`

**Explanation:**  
Repeated POST requests in quick succession.

---

### Q3: What is the complete, decoded SQLi payload the attacker uses on the /changeusername.php form?

`%' OR '1'='1`

**Explanation:**  
Found URL encoded in the log. The condition is always true.

---

### Insight

> The change from many 404s to a 200 is where the attacker found something

---

### Common Struggles

- Forgetting to URL decode payloads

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

**Explanation:**  
Read from the body of the login request that succeeded.

---

### Q2: What is the flag the attacker found in the database using SQLi?

`THM{dumped_the_db}`

**Explanation:**  
Visible in the server's response to the injection.

---

### Insight

> The response shows the impact, the request only shows the attempt

---

### Common Struggles

- Expecting to read HTTPS bodies without keys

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

**Explanation:**  
Each request is checked against the rules.

---

### Q2: Create a custom firewall rule to block any User-Agent that matches "BotTHM".

`IF User-Agent CONTAINS "BotTHM" THEN block`

**Explanation:**  
A match condition followed by an action.

---

### Insight

> A user agent is easy to change, so a rule on it stops careless tools and not a careful attacker

---

### Common Struggles

- Forgetting to URL decode payloads
- Assuming a `200` means the attack worked
- Looking for passwords in access logs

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

- Reset the compromised account and treat the database contents as exposed
- Record which data the responses returned for impact assessment
- A missing alert for client-side attacks does not mean none happened
