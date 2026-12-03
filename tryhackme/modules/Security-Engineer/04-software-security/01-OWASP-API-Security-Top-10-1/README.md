# TryHackMe Room: OWASP API Security Top 10 - 1

**Path:** Security Engineer  
**Module Type:** Concept + Practical (API Testing)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room covers the first five risks of the **OWASP API Security Top 10 (2019)** against a deliberately weak Laravel API.

For the web application list, see my [OWASP Top 10 (2025) writeups](../../../Cyber-Security-101/14-owasp-top-10-2025).

It covers:

- Broken Object Level Authorisation
- Broken User Authentication
- Excessive Data Exposure
- Lack of Resources and Rate Limiting
- Broken Function Level Authorisation

> An API must check **every** request, because the client can send anything

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Understanding APIs | Role and breaches | ✔ |
| 3 | Broken Object Level Authorisation | IDOR in APIs | ✔ |
| 4 | Broken User Authentication | Login flaws | ✔ |
| 5 | Excessive Data Exposure | Over-sharing responses | ✔ |
| 6 | Lack of Resources and Rate Limiting | Abuse and DoS | ✔ |
| 7 | Broken Function Level Authorisation | Admin functions | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Server-side authorisation on every object and function
- Never rely on the client to filter or to declare its role
- Limits on request rate and size

---

# Room Notes & Task Breakdown

---

## Task 2: Understanding APIs - A refresher

**Room Objective:**  
See why API security matters.

---

### Key Learning

- APIs expose data and functions directly to clients
- Requests use methods such as GET, POST, PUT and DELETE
- Responses carry status codes and data

---

An **API** is the contract that lets two pieces of software exchange requests and responses, described in its documentation. API abuse has led to large leaks, including the scraping of LinkedIn data in 2021, Twitter's account lookup flaw in 2022 and PIXLR in 2021.

---

Because an API is meant to be called by programs, there is no user interface limiting what gets asked for. Any check that matters has to happen on the server, on every request.

---

### Q1: In the LinkedIn breach (Jun 2021), how many million records (sample) were posted by a hacker on the dark web?

`1`

**Explanation:**  
A one million record sample was published as proof.

---

### Q2: Is the API documentation a trivial item and not used after API development (yea/nay)?

`nay`

**Explanation:**  
It describes every request and response and is needed for maintenance and testing.

---

### Insight

> The client can send anything

---

### Common Struggles

- Relying on the front end to restrict requests

---

## Task 3: Vulnerability I - Broken Object Level Authorisation (BOLA)

**Room Objective:**  
Reach other people's records by changing an ID.

---

### Key Learning

- BOLA: changing an object ID reaches someone else's data
- Test by requesting another user's identifier
- Enforce ownership checks on the server

---

`GET /MHT/apirule1_v/user/1` returns a record without checking who is asking, so changing the number returns someone else. The fixed endpoint, `apirule1_s`, requires a valid `Authorization-Token` and returns 403 otherwise. Check ownership on every object and prefer unpredictable identifiers.

---

The user is authenticated, but the server never checks that the requested object belongs to them. The fix is an ownership check on each object access, not harder to guess IDs alone.

---

APIs commonly fetch and change data by **object identifier**. BOLA, the API form of IDOR, happens when the server never checks that the caller may have that particular object. The result ranges from data leaks to account takeover.

| Endpoint in the lab | Behaviour |
|--------------------|-----------|
| `/apirule1_v/user/1` | Returns any employee's record for the ID asked |
| `/apirule1_s/user/1` | Requires a valid `Authorization-Token`; invalid ones get 403 |

---

### Q1: Can you check through the vulnerable API endpoint the total number of employees in the company?

`3`

**Explanation:**  
Incrementing the ID returns records up to the third.

---

### Q2: What is the flag associated with employee ID 2?

`THM{838123}`

**Explanation:**  
Returned in that employee's record.

---

### Q3: What is the username of employee ID 3?

`Bob`

**Explanation:**  
Returned in that employee's record.

---

### Insight

> Logged in is not the same as allowed

---

### Common Struggles

- Confusing it with an authentication failure

---

## Task 4: Vulnerability II - Broken User Authentication (BUA)

**Room Objective:**  
Abuse a login that skips the password.

---

### Key Learning

- Weak authentication lets an attacker act as a user
- Verify tokens on every request
- Rate limit and monitor login attempts

---

The vulnerable `apirule2/user/login_v` looks up the user by email only, so anyone who knows an address receives a valid token, which `/apirule2/user/details` accepts. `login_s` checks both. Also use strong tokens, MFA, lockout and hashed passwords, and never put credentials in a URL.

---

Typical causes are tokens that are not verified, no limits on login attempts and credentials accepted without proper checking.

---

Broken authentication comes from a faulty implementation or missing protections. In the lab, `apirule2/user/login_v` checks only the **email** and ignores the password in its query, so knowing a victim's address is enough to get a token. That token then works on `apirule2/user/details`.

---

### Q1: Can you find the token of hr@mht.com?

`cOC%Aonyis%H)mZ&uJkuI?_W#4&m>Y`

**Explanation:**  
Returned by the vulnerable login for that email.

---

### Q2: To which country does sales@mht.com belong?

`China`

**Explanation:**  
Shown in the user details fetched with that token.

---

### Q3: Is it a good practice to send a username and password in a GET request (yea/nay)?

`nay`

**Explanation:**  
URLs end up in logs and history.

---

### Insight

> A token that is never validated is decoration

---

### Common Struggles

- Checking a token exists but not that it is valid

---

## Task 5: Vulnerability III - Excessive Data Exposure

**Room Objective:**  
Read what the front end hides.

---

### Key Learning

- The API returns more fields than the screen needs
- Responses should be shaped for the client
- Never rely on the interface to hide fields

---

`apirule3/comment_v/{id}` returns every column and expects the front end to filter. `comment_s` returns only what is needed. Review responses and avoid generic serialisers that dump whole objects.

---

Hiding fields in the interface does not remove them from the response. Return only what the caller needs.

---

The API returns every property of an object and trusts the front end to hide what it should not show. Anyone reading the raw response sees it all. Scanners can flag it but cannot tell which fields were meant to be returned.

| Endpoint | Returns |
|---------|---------|
| `apirule3/comment_v/{id}` | Everything stored about the comment, including location and device data |
| `apirule3/comment_s/{id}` | Only the fields the page needs |

Mitigation: filter on the server and review responses periodically.

---

### Q1: What is the device ID value for post-ID 2?

`iOS15.411`

**Explanation:**  
Present in the raw API response.

---

### Q2: What is the username value for post-ID 3?

`hacker#!`

**Explanation:**  
Present in the raw API response.

---

### Q3: Should we use network-level devices to control excessive data exposure instead of managing it through APIs (yea/nay)?

`nay`

**Explanation:**  
Only the application knows which fields are sensitive.

---

### Insight

> Read the raw response, not the page

---

### Common Struggles

- Filtering on the client side

---

## Task 6: Vulnerability IV - Lack of Resources & Rate Limiting

**Room Objective:**  
Abuse an endpoint with no limits.

---

### Key Learning

- No limits allow brute force and exhaustion
- Limit requests per user and per resource
- Return 429 when a limit is hit

---

`apirule4/sendOTP_v` sends a code on every call, so a script can burn the company's email quota or deny service. `sendOTP_s` makes the user wait two minutes. Limit request rate and payload size, and use CAPTCHA against automation.

---

Rate limits, size limits and quotas protect both availability and secrets such as one time codes.

---

Without limits on request rate or size, a client can exhaust network, storage and compute, so the main casualty is **availability**. There can also be a direct bill: the room's `sendOTP_v` endpoint sends a 4 digit code with no limit, which can burn through a 20,000 email monthly plan. The fixed `sendOTP_s` makes the user wait 2 minutes. A CAPTCHA also slows automated requests.

---

### Q1: Can rate limiting be carried out at the network level through a firewall etc. (yea/nay)?

`yea`

**Explanation:**  
Firewalls and gateways can throttle requests.

---

### Q2: What is the HTTP response code when you send a POST request to /apirule4/sendOTP_s using hr@mht.com?

`200`

**Explanation:**  
The request was accepted.

---

### Q3: What is the "msg key" value after a POST to /apirule4/sendOTP_s using sale@mht.com?

`Invalid Email`

**Explanation:**  
The message returned for that address.

---

### Insight

> Without a limit, small secrets can be guessed

---

### Common Struggles

- Limiting by a value the client controls

---

## Task 7: Vulnerability V - Broken Function Level Authorisation

**Room Objective:**  
Call admin functions as a normal user.

---

### Key Learning

- Function level checks stop normal users calling admin actions
- Check the caller's role for every operation
- Changing the HTTP method or path should not grant admin actions

---

`apirule5/users_v` trusts an `isAdmin` header, so the HR user Alice can set `isAdmin=1` and list everyone. `users_s` checks the role stored in the database. Deny by default and decide roles on the server.

---

Here the problem is **which functions** a role may call, not which objects. `apirule5/users_v` trusts a client supplied `isAdmin` header, so the HR user Alice sets it to `1` and reads every employee. `users_s` checks the caller's role in the database. Anything the client sends about its own privileges has to be treated as untrusted.

| | BOLA | BFLA |
|-|------|------|
| Failure | Access to another user's object | Access to a function above your role |
| Example | Change the ID | Call the admin endpoint or flag |

---

### Q1: What is the mobile number for the username Alice?

`+1235322323`

**Explanation:**  
Returned by the all-users response.

---

### Q2: Is it a good practice to send the isAdmin value through hidden fields in form requests (yea/nay)?

`nay`

**Explanation:**  
The user controls everything the client sends.

---

### Q3: What is the address flag of username admin?

`THM{3432$@#2!}`

**Explanation:**  
Found in the admin record.

---

### Insight

> Three of these five are authorisation or authentication failures, not clever exploits

---

### Common Struggles

- Telling BOLA (which object) from BFLA (which function)
- Assuming a token proves permission
- Checking only what the web page shows

---

# Tools / Technologies Introduced

- Talend API Tester
- Laravel (target application)

---

# API Security Cheat Sheet (1-5)

| Risk | Test | Fix |
|------|------|-----|
| BOLA | Change the ID | Ownership check |
| Broken authentication | Omit or alter the password | Verify credentials properly |
| Data exposure | Read the raw response | Return only needed fields |
| No rate limit | Repeat quickly | Throttle |
| BFLA | Call admin routes | Server-side role check |

---

# Reflection

Seeing each flaw next to its fixed endpoint showed how small the missing check usually is.

> **Authenticate → Authorise → Filter → Limit**

### From a SOC / DFIR POV

- Sequential ID requests from one token suggest object enumeration
- Log the identity and object ID, not only the URL
- Bursts to OTP or login endpoints should alert
