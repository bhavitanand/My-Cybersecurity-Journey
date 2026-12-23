<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-08-web-security-monitoring-04-detecting-web-ddos.svg" alt="Detecting Web DDoS banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Detecting Web DDoS

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Availability Attacks)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebddos"><img src="https://cdn-images.tryhackme.com/room-icons/616945d482ef350052080da1-1756793504842" width="110" alt="Detecting Web DDoS room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebddos"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers **application layer DoS and DDoS attacks**: how they work, why they happen, how to find them in logs and Splunk, and how to defend.

It covers:

- DoS and DDoS techniques
- Attacker motives
- Log indicators
- SIEM investigation
- CDN, WAF and application defences

> The goal is not to break in, but to make the service **unavailable**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | DoS and DDoS Attacks | Techniques | ✔ |
| 3 | Attack Motives | Why | ✔ |
| 4 | Log Analysis | Indicators | ✔ |
| 5 | Leveraging SIEMs | Splunk | ✔ |
| 6 | Defense | Mitigation | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Availability and Layer 7
- Botnets
- HTTP floods, Slowloris and cache bypass
- Rate limiting and challenges

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Botnet")
    n1("HTTP flood")
    n2("Slow connections")
    n3("Rate limits and challenges")
    n0 --> n1
    n0 --> n2
    n1 --> n3
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c2
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Detecting Web DDoS))
    Introduction
      Room goals
    DoS and DDoS Attacks
      Techniques
    Attack Motives
      Why
    Log Analysis
      Indicators
    Leveraging SIEMs
      Splunk
    Defense
      Mitigation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: DoS and DDoS Attacks

**Room Objective:**  
Understand how a web service is made unavailable.

---

### Key Learning

- **DoS** one source, **DDoS** many
- Layer 7 attacks use valid looking requests

---

A **DoS** attack comes from one machine and is limited by its resources. A **DDoS** attack uses a botnet of compromised computers, servers and IoT devices. A DoS does not always need volume: one badly handled request to a search form can hang an application.

| Type | Method |
|-----|--------|
| Slowloris | Many partial requests that hold connections open |
| HTTP flood | Very large number of requests |
| Cache bypass | Forcing the origin server to answer instead of the CDN |
| Oversized query | Requests that are expensive to process |
| Login or form abuse | Flooding authentication or password resets |
| Faulty input validation | Input that crashes or stalls the application |

---

### Q1: What class of attack relies on disrupting the availability of a web service?

`Denial-of-Service`

> [!NOTE]
> **Explanation:**  
> It targets the availability part of the CIA triad.

---

### Q2: What do we call the network of compromised machines that attackers use to launch DDoS attacks?

`Botnet`

> [!NOTE]
> **Explanation:**  
> The machines act on the attacker's instructions.

---

### Insight

> [!TIP]
> Availability is part of security too

---

### Common Struggles

> [!WARNING]
> - Assuming DoS always needs huge traffic

---

## Task 3: Attack Motives

**Room Objective:**  
Understand why attackers do it.

---

### Key Learning

- Money, extortion, activism, distraction, competition
- Extortion and activism are common
- Denial of wallet targets cost rather than uptime

---

| Motive | Example |
|-------|---------|
| Financial loss | Flooding a shop during peak sales |
| Extortion | Demanding payment to stop |
| Hacktivism | Targeting government sites during elections |
| Distraction | Covering another attack |
| Competition | Disrupting a rival's launch |
| Denial of wallet | Driving up the victim's cloud bill |
| Reputational damage | Servers failing on launch day |

Real cases: the BBC in 2015, and Microsoft services in 2023, claimed by Anonymous Sudan.

---

### Q1: Which attacker motive aims to make customers lose confidence in a company?

`Reputational Damage`

> [!NOTE]
> **Explanation:**  
> The harm is to trust more than to systems.

---

### Q2: Which motive most likely drove the 2023 DDoS attack against Microsoft?

`Hacktivism`

> [!NOTE]
> **Explanation:**  
> The group that claimed it presents itself as activist.

---

### Insight

> [!TIP]
> Motive hints at what else to watch for

---

### Common Struggles

> [!WARNING]
> - Ignoring that a flood can cover another attack

---

## Task 4: Log Analysis

**Room Objective:**  
Find a DoS attack on the shop in `access.log`.

---

### Key Learning

- Rate, user agent, geography, timing, 5xx errors, logic abuse
- Look for one page requested far more than others
- Watch for 503 responses to normal users

---

| Indicator | Example |
|----------|---------|
| High request rate | One IP sending a thousand `GET /login` |
| Odd user agents | `curl` or `Python-urllib` hitting one page |
| Geographic spread | Sources all over the world |
| Burst timestamps | 50 requests in one second |
| 5xx errors | Spike of `503 Service Unavailable` |
| Logic abuse | `/products?limit=999999` |

Expensive endpoints are the usual targets: `/login`, `/search`, `/register`, `/contact`, `/checkout` and APIs, because each request costs database or processing work.

---

### Q1: What is the attacker's IP address?

`203.12.23.195`

> [!NOTE]
> **Explanation:**  
> It sends far more requests than any normal user.

---

### Q2: Which page is repeatedly targeted by the attacker's requests?

`/login`

> [!NOTE]
> **Explanation:**  
> Authentication is costly to process.

---

### Q3: After the attack, what error code do legitimate users receive?

`503`

> [!NOTE]
> **Explanation:**  
> The service is unavailable.

---

### Insight

> [!TIP]
> Several weak signals together make the case

---

### Common Struggles

> [!WARNING]
> - Counting requests without looking at which page

---

## Task 5: Leveraging SIEMs

**Room Objective:**  
Investigate a DDoS attack in Splunk.

---

### Key Learning

- Aggregate by URI, client and user agent
- `timechart` shows the shape

---

```spl
index="main"
index="main" | stats count by uri | sort - count
index="main" uri="/search" | stats count by clientip | sort - count
index="main" uri="/search" | stats count by useragent | sort - count
index="main" | timechart span=1s count
```

The order that worked: find the targeted URI, then the sources and user agent hitting it, then plot the traffic over time.

---

A SIEM turns millions of lines into a few ranked lists. The target shows up as the most requested URI, the attackers as the clients behind it, and a shared user agent ties them together.

---

### Q1: What was the most frequently requested uri?

`/search`

> [!NOTE]
> **Explanation:**  
> Search forces a database query each time.

---

### Q2: Which clientip made the most requests to the target uri?

`203.0.113.7`

> [!NOTE]
> **Explanation:**  
> Top value when filtered on `/search`.

---

### Q3: How many IP addresses were part of the botnet that attacked your website?

`60`

> [!NOTE]
> **Explanation:**  
> Distinct sources showing the attack pattern.

---

### Q4: Which useragent was most commonly used by the attacking traffic?

`Java/1.8.0_181`

> [!NOTE]
> **Explanation:**  
> A script runtime rather than a browser.

---

### Q5: Use the timechart command to visualize the requests. What is the peak number of requests made per second during the attack?

`207`

> [!NOTE]
> **Explanation:**  
> The highest point with a one second span.

---

### Q6: Which legitimate (non-attacking) clientip received the first 503 response status post-attack?

`10.10.0.27`

> [!NOTE]
> **Explanation:**  
> The earliest 503 once attacker sources are excluded.

---

### Insight

> [!TIP]
> One shared attribute can unite dozens of sources

---

### Common Struggles

> [!WARNING]
> - Leaving the time range wider than the attack

---

## Task 6: Defense

**Room Objective:**  
Prevent and absorb denial of service.

---

### Key Learning

- Validate input, challenge bots, cache and balance, filter with a WAF
- Attackers try cache busting and rotating attributes

---

| Defence | What it does |
|--------|-------------|
| Input validation | Stops queries designed to overload |
| CAPTCHA and JavaScript challenges | Filter out automated clients |
| CDN | Serves cached content, balances load across servers |
| WAF | Blocks, challenges and rate limits |

A rate limit example: more than five requests a minute to `/login.php` from one IP gets blocked or challenged.

Attackers try to get round these. Adding random parameters such as `/products?a=abcd` defeats caching, and changing user agents, referrers and source regions evades simple WAF rules.

---

### Q1: What type of security challenge blocks bots by asking users to solve a simple puzzle?

`CAPTCHA`

> [!NOTE]
> **Explanation:**  
> Easy for people, difficult for simple bots.

---

### Q2: Which CDN feature spreads traffic across multiple servers to prevent overload?

`Load-balancing`

> [!NOTE]
> **Explanation:**  
> No single server takes the whole load.

---

### Insight

> [!TIP]
> With 60 sources, blocking one IP does very little, so the pattern is what needs blocking

---

### Common Struggles

> [!WARNING]
> - Counting legitimate users as part of the botnet
> - Mistaking a real traffic peak for an attack
> - Using a timechart span too wide to show the true peak

---

# Tools / Technologies Introduced

- Splunk
- CDN and WAF

---

# DDoS Triage Cheat Sheet

| Question | Check |
|---------|-------|
| What is targeted? | Count by URI |
| Who is sending? | Count by client IP |
| What do they share? | Count by user agent |
| How hard? | Timechart per second |
| Who is affected? | 503 responses to normal users |

---

# Reflection

The shared user agent and target page tied many IPs into one attack.

> **Target → Sources → Pattern → Impact**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Note when users first saw errors, for the impact timeline
> - Check for other activity at the same time, since a flood can be a distraction
> - Agree CDN and WAF response steps before an attack
