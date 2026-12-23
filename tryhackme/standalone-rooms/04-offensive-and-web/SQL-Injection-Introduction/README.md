<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-sql-injection-introduction.svg" alt="SQL Injection Introduction banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SQL Injection Introduction

**Path:** Stand-alone room (Web security)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/sqlinjectionintroduction"><img src="https://cdn-images.tryhackme.com/room-icons/6808d44047ac5684351c94da-1779110941603" width="110" alt="SQL Injection Introduction room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/sqlinjectionintroduction"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

SQL injection happens when user input is joined into a query and treated as code. The room covers the SQL features involved, the injection types, how each leaks information, a four-level lab and the fixes. Payload strings are intentionally not reproduced; the notes describe the method.

> **If input can change the structure of a query, the database no longer belongs only to the application.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-2 | Introduction, SQL essentials | Building blocks | ✔ |
| 3 | What is SQL Injection | Cause, types, detection | ✔ |
| 4 | In-band | Error and UNION | ✔ |
| 5 | Authentication bypass | Blind, login | ✔ |
| 6 | Boolean and time-based | Inference | ✔ |
| 7 | Out-of-band | Separate channel | ✔ |
| 8 | Remediation | Defences | ✔ |
| 9 | Practical | Four levels | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Comments, UNION, LIKE, LIMIT, aggregation functions
- `information_schema`
- In-band, blind and out-of-band
- Prepared statements and least privilege

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Input")
    n1("Query altered")
    n2("In-band: see results")
    n3("Blind: infer")
    n4("Out-of-band: other channel")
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
  root((SQL Injection Introduction))
    Introduction, SQL essentials
      Building blocks
    What is SQL Injection
      Cause, types, detection
    In-band
      Error and UNION
    Authentication bypass
      Blind, login
    Boolean and time-based
      Inference
    Out-of-band
      Separate channel
    Remediation
      Defences
    Practical
      Four levels
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Key Learning:** Part of OWASP's injection category; impact ranges from data theft and login bypass to server compromise.

---

### Why It Persists

The class is old and well understood, yet still behind large breaches, because any place that builds a query from input can reintroduce it.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: SQL Essentials for Injection

### Key Learning

| Feature | Normal use | Why it matters to security |
|---------|------------|----------------------------|
| Comments | Annotate | Can discard the rest of a query |
| UNION | Combine results (same column count) | Can append another table's data |
| LIKE with `%` and `_` | Pattern match | Allows guessing values piece by piece |
| LIMIT | Restrict rows | Selects a particular row |
| CONCAT / group_concat | Join values | Fits many values into one field |
| information_schema | Metadata | Describes every database, table and column |

---

### Database Differences

The room teaches MySQL syntax. Other engines use different comments, system tables and functions, so the concepts transfer but details do not.

---

### Q1: Statement combining two SELECT results?

UNION

### Q2: Built-in metadata database?

information_schema

---

## Task 3: What is SQL Injection?

### Key Learning

A value such as an article ID goes into a query; if concatenated, the value can rewrite it.

| Type | Feedback |
|------|----------|
| In-band (error, union) | Directly in the page |
| Blind (login, boolean, time) | Behaviour or timing |
| Out-of-band | Database makes an outbound request |

Inputs to test: URL parameters, forms, cookies and headers.

---

### Data Becoming Code

In a normal request the value only selects a row. When concatenated, the database cannot tell which characters came from the developer and which from the user. Database errors after unusual characters, or changes in behaviour, are the signs.

---

### Q1: Common first test character?

'

### Q2: Type returning results in the page?

In-band

---

## Task 4: In-Band SQL Injection

### Key Learning

Error messages reveal the engine and quoting style. The UNION method is a sequence: find the column count, find which columns are displayed, read the database name, list tables, list columns, then read rows.

---

### Logic of the Union Method

Each step exists for a reason: the combined queries need equal column counts, only some columns are displayed, an empty original result lets the added one show, and the metadata database supplies names that would otherwise be guesses. How far it reaches depends on the database account's permissions.

---

### Q1: Subtype relying on error messages?

Error-based

### Q2: MySQL function returning the current database?

database()

---

## Task 5: Authentication Bypass

### Key Learning

A login that only checks whether a query returns a row can be satisfied by changing the condition or commenting out the password check.

---

### Why No Output Is Needed

The application reveals only success or failure. That single bit is enough to bypass a login, because success was the goal. Whether the username or password field is vulnerable depends on which is placed into the query.

---

### Q1: Boolean condition commonly injected to make WHERE always true?

An always-true OR condition (the exact string is not reproduced here).

---

## Task 6: Boolean and Time-Based Blind

### Key Learning

**Boolean:** a two-state response (for example "username taken") answers yes or no questions, one character at a time. **Time-based:** identical pages, so a conditional delay is the signal. Network jitter can mislead.

---

### Cost of Blind Extraction

Each answer is one bit and each character needs several requests, so recovery is slow and leaves many similar log lines. Automation tools speed it up and make the pattern even more regular.

---

### Q1: MySQL function causing a delay?

SLEEP

---

## Task 7: Out-of-Band

### Key Learning

Used when nothing comes back in the response but the database server can connect out. Data is carried in DNS or HTTP requests; MySQL on Windows and MSSQL have engine-specific ways. Blocking database egress removes the channel.

---

### Requirements and Limits

The database host must be able to make outbound connections. Techniques differ by engine, DNS labels are length limited, and delivery is less reliable than a direct response.

---

### Q1: Protocol commonly used to exfiltrate?

DNS

### Q2: MSSQL procedure that triggers DNS lookups?

xp_dirtree

---

## Task 8: Remediation and Prevention

### Key Learning

| Defence | Role |
|---------|------|
| Prepared statements | The actual fix: code and data are sent separately |
| Allow-list validation | Second layer |
| Escaping | Fragile last resort for legacy code |
| Least privilege | Limits damage; never connect as root or sa |
| WAF | Extra filter, can be bypassed |

```python
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

---

### Defence in Layers

Parameterised queries remove the cause. Validation narrows input, least privilege limits what a mistake exposes, and a firewall filters common patterns without being relied on.

---

### Q1: Primary defence?

Prepared statements

---

## Task 9: Practical

**Room Objective:** One lab level per technique, with the live query shown.

### Key Learning

- Level 1: UNION against a blog article ID
- Level 2: login bypass
- Level 3: boolean inference through a username check
- Level 4: time-based inference through a request header, with no visible difference

---

### Reading the Four Levels Together

The levels remove feedback step by step: first the data is shown, then only login success, then only a true or false answer, then only time. Each removal makes the attack slower but does not make the application safe. The live query box in the lab is the best teaching aid, because it shows how input changes the statement the database receives.

---

### Q1: Flag after Level 1?

THM{SQL_INJECTION_3840}

### Q2: Flag after Level 2?

THM{SQL_INJECTION_9581}

### Q3: Flag after Level 3?

THM{SQL_INJECTION_1093}

### Q4: Flag after Level 4?

THM{SQL_INJECTION_MASTER}

### Insight

> [!TIP]
> The final level showed credentials can be recovered without the application ever returning data. Headers are inputs too.

---

## Task 10: Conclusion

---

### Capability Gained

Recognise the cause, test for it, identify which feedback channel exists and, above all, recommend parameterised queries with least privilege.

---

### Q1: Completed

No answer needed.

---

# Tools / Technologies Introduced

- MySQL, SQLMap (mentioned for automation), Burp Collaborator, Interactsh

---

# Cheat Sheet

| Symptom in logs | Possible technique |
|-----------------|--------------------|
| Database errors after quote characters | Probing |
| Requests with incrementing column counts | UNION setup |
| Many near-identical requests | Boolean inference |
| Regular multi-second responses | Time-based |

---

# Reflection

Blind techniques are slow and noisy, which gives defenders time if anyone is looking.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on database errors, request bursts and unusual latency from one client
> - Monitor outbound connections from database servers
> - Scope an incident by what the application's database account could read
