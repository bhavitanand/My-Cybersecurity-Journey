# TryHackMe Room: Detecting Web DDoS

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Availability Attacks)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
It targets the availability part of the CIA triad.

---

### Q2: What do we call the network of compromised machines that attackers use to launch DDoS attacks?

`Botnet`

**Explanation:**  
The machines act on the attacker's instructions.

---

### Insight

> Availability is part of security too

---

### Common Struggles

- Assuming DoS always needs huge traffic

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

**Explanation:**  
The harm is to trust more than to systems.

---

### Q2: Which motive most likely drove the 2023 DDoS attack against Microsoft?

`Hacktivism`

**Explanation:**  
The group that claimed it presents itself as activist.

---

### Insight

> Motive hints at what else to watch for

---

### Common Struggles

- Ignoring that a flood can cover another attack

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

**Explanation:**  
It sends far more requests than any normal user.

---

### Q2: Which page is repeatedly targeted by the attacker's requests?

`/login`

**Explanation:**  
Authentication is costly to process.

---

### Q3: After the attack, what error code do legitimate users receive?

`503`

**Explanation:**  
The service is unavailable.

---

### Insight

> Several weak signals together make the case

---

### Common Struggles

- Counting requests without looking at which page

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

**Explanation:**  
Search forces a database query each time.

---

### Q2: Which clientip made the most requests to the target uri?

`203.0.113.7`

**Explanation:**  
Top value when filtered on `/search`.

---

### Q3: How many IP addresses were part of the botnet that attacked your website?

`60`

**Explanation:**  
Distinct sources showing the attack pattern.

---

### Q4: Which useragent was most commonly used by the attacking traffic?

`Java/1.8.0_181`

**Explanation:**  
A script runtime rather than a browser.

---

### Q5: Use the timechart command to visualize the requests. What is the peak number of requests made per second during the attack?

`207`

**Explanation:**  
The highest point with a one second span.

---

### Q6: Which legitimate (non-attacking) clientip received the first 503 response status post-attack?

`10.10.0.27`

**Explanation:**  
The earliest 503 once attacker sources are excluded.

---

### Insight

> One shared attribute can unite dozens of sources

---

### Common Struggles

- Leaving the time range wider than the attack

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

**Explanation:**  
Easy for people, difficult for simple bots.

---

### Q2: Which CDN feature spreads traffic across multiple servers to prevent overload?

`Load-balancing`

**Explanation:**  
No single server takes the whole load.

---

### Insight

> With 60 sources, blocking one IP does very little, so the pattern is what needs blocking

---

### Common Struggles

- Counting legitimate users as part of the botnet
- Mistaking a real traffic peak for an attack
- Using a timechart span too wide to show the true peak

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

- Note when users first saw errors, for the impact timeline
- Check for other activity at the same time, since a flood can be a distraction
- Agree CDN and WAF response steps before an attack
