# TryHackMe Room: OWASP API Security Top 10 - 2

**Path:** Security Engineer  
**Module Type:** Concept + Practical (API Testing)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room covers the remaining five risks of the **OWASP API Security Top 10 (2019)**.

Related web risks are in my [OWASP Top 10 (2025) writeups](../../../Cyber-Security-101/14-owasp-top-10-2025).

It covers:

- Mass Assignment
- Security Misconfiguration
- Injection
- Improper Assets Management
- Insufficient Logging and Monitoring

> Old versions, verbose errors and missing logs are what turn a small flaw into a **breach**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Quick Recap | Lab setup | ✔ |
| 2 | Mass Assignment | Unexpected fields | ✔ |
| 3 | Security Misconfiguration | Verbose errors | ✔ |
| 4 | Injection | Unfiltered input | ✔ |
| 5 | Improper Assets Management | Forgotten versions | ✔ |
| 6 | Insufficient Logging and Monitoring | Evidence | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Allow-list client-supplied fields
- Handle errors without leaking internals
- Parameterised queries
- API inventory

---

# Room Notes & Task Breakdown

---

## Task 2: Vulnerability VI - Mass Assignment

**Room Objective:**  
Set a field the form never offered.

---

### Key Learning

- Mass assignment: extra fields are bound to the object
- Use allow lists of writable fields
- Keep internal properties server controlled

---

Frameworks can bind all submitted data to the database model. The signup endpoint has a `credit` column defaulting to 50, and the vulnerable version accepts whatever the client sends. The fixed `apirule6/user_s` ignores it. In Laravel, use `fillable` and `guarded`.

---

If a request body is copied straight into a record, a user can set properties such as a role or credit. Accept an explicit list of fields.

---

### Q1: Is it a good practice to blindly insert or update user-provided data in the database (yea/nay)?

`nay`

**Explanation:**  
Users could set fields such as credit or role.

---

### Q2: What credit value is returned after inserting a record through /apirule6/user_s with credit 1000?

`50`

**Explanation:**  
The secure endpoint discards the supplied value and applies the default.

---

### Insight

> Name what may be written

---

### Common Struggles

- Binding the whole request body

---

## Task 3: Vulnerability VII - Security Misconfiguration

**Room Objective:**  
Learn what error messages give away.

---

### Key Learning

- Defaults, verbose errors and missing headers are misconfigurations
- Disable debug output in production
- Review headers and default settings

---

Defaults left on, open storage, loose CORS and verbose errors all count. `apirule7/ping_v` returns a full stack trace with file paths and routes; `ping_s` handles the error. Turn off debugging in production, disable default credentials and directory listing and restrict admin interfaces.

---

Detailed error messages tell an attacker about the stack and sometimes leak data.

---

Misconfiguration covers incomplete default settings, public cloud storage, permissive CORS and error messages that say too much. The lab's `apirule7/ping_v` has no error handling and returns a full **stack trace** with function names, controller and route details and file paths, which is reconnaissance handed over. `ping_s` handles the error and returns only what is needed. Documentation, endpoint lists and logs should not be public.

---

### Q1: Is it a good approach to show error logs from the stack trace to general visitors (yea/nay)?

`nay`

**Explanation:**  
It helps an attacker map the application.

---

### Q2: What is the HTTP response code from /apirule7/ping_s?

`500`

**Explanation:**  
A server error, returned without internal detail.

---

### Q3: What is the Error ID number in the HTTP response message?

`1401`

**Explanation:**  
A reference the developers can look up, instead of a stack trace.

---

### Insight

> Errors should help developers in logs, not attackers in responses

---

### Common Struggles

- Leaving debug on in production

---

## Task 4: Vulnerability VIII - Injection

**Room Objective:**  
Bypass a login with crafted input.

---

### Key Learning

- Untrusted input becomes part of a command or query
- Parameterise queries
- Validate type, length and format

---

In `apirule8/user/login_v` the password `' OR 1=1--` makes the condition always true. `login_s` uses parameterised queries. Validate input on the server; client-side validation and a WAF are extra layers, not the fix.

---

Parameterised queries and input validation keep data from being read as code.

---

Unfiltered input is processed as part of a query or command (SQL, OS, XML). In the lab, `apirule8/user/login_v` accepts `' OR 1=1--` as the password and issues a token for the named user.

| Mitigation | Note |
|-----------|------|
| Parameterised queries | Used in `login_s`; keeps data separate from the query |
| Server side validation and sanitising | Client side checks can be bypassed |
| WAF rules | An extra layer, not the fix |

---

### Q1: Can injection attacks be carried out to extract data from the database (yea/nay)?

`yea`

**Explanation:**  
Crafted input can change what the query returns.

---

### Q2: Can injection attacks result in remote code execution (yea/nay)?

`yea`

**Explanation:**  
Command injection, and some database features, run code.

---

### Q3: What is the HTTP response code if a user enters an invalid username or password?

`403`

**Explanation:**  
The secure endpoint refuses the request.

---

### Insight

> Treat all input as hostile

---

### Common Struggles

- Filtering a few characters and calling it done

---

## Task 5: Vulnerability IX - Improper Assets Management

**Room Objective:**  
Find the old version still running.

---

### Key Learning

- Old and undocumented versions stay reachable
- Keep an inventory of versions and hosts
- Retire old versions deliberately

---

The company moved to v2 but left `apirule9/v1/user/login`, which returns balance and address that v2 does not. Keep an inventory, retire old versions, separate development, test and production, and document everything.

---

A retired version that is still online often lacks the fixes made in the current one.

---

Old API versions left running often lack newer protections while sharing the same database. In the lab `apirule9/v1/user/login` still returns more, such as balance and address, than `v2`. The defence is an accurate **inventory**: block deprecated calls, separate R&D, QA and production, and document versions, authentication, CORS and rate limits.

---

### Q1: Is it good practice to host all APIs on the same server (yea/nay)?

`nay`

**Explanation:**  
Environments and versions should be separated.

---

### Q2: What is the balance associated with user Alice (via /apirule9/v1/user/login)?

`100`

**Explanation:**  
Returned only by the old endpoint.

---

### Q3: What is the country of the user Alice?

`USA`

**Explanation:**  
Returned by the same old endpoint.

---

### Insight

> You cannot protect an API you forgot

---

### Common Struggles

- No inventory of endpoints

---

## Task 6: Vulnerability X - Insufficient Logging & Monitoring

**Room Objective:**  
Keep enough to trace an attacker.

---

### Key Learning

- Without logs, attacks go unnoticed
- Record authentication failures and access denials
- Alert on patterns, not only collect

---

Record timestamp, source IP, endpoint, input errors, denied access and failed logins, send them to a **SIEM**, protect their integrity and alert on suspicious patterns. `apirule10/logging` records caller metadata.

---

Without API level logging there is nothing to investigate after an attack, even if network and server logs exist. Record source address, endpoint, input, outcome and timestamp, especially denied access, failed authentication and validation errors, in a format a **SIEM** can import. Treat logs as sensitive, protect their integrity and add alerts.

---

### Q1: Should API logs be publicly accessible so the attacker knows they are being logged (yea/nay)?

`nay`

**Explanation:**  
Logs contain sensitive data.

---

### Q2: What is the HTTP response code in case of successful logging of user information?

`200`

**Explanation:**  
The request succeeded.

---

### Insight

> You cannot secure or monitor an endpoint you have forgotten exists

---

### Common Struggles

- Confusing mass assignment with injection
- Relying on a WAF instead of fixing queries
- Logging infrastructure but not API calls

---

# Tools / Technologies Introduced

- Talend API Tester
- Laravel (target application)
- SIEM

---

# API Security Cheat Sheet (6-10)

| Risk | Fix |
|------|-----|
| Mass assignment | Allow-list fields |
| Misconfiguration | Harden, generic errors |
| Injection | Parameterised queries |
| Old assets | Inventory and decommission |
| No logging | Log, forward, alert |

---

# Reflection

The v1 endpoint was the clearest lesson: the fixed version did not matter while the old one answered.

> **Allow-list → Harden → Parameterise → Retire → Log**

### From a SOC / DFIR POV

- Traffic to deprecated API paths should be reviewed
- A rise in 500 errors can mean probing
- SQL syntax in parameters is a strong detection
