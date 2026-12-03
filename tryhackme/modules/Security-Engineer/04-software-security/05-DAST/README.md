# TryHackMe Room: DAST

**Path:** Security Engineer  
**Module Type:** Concept + Practical (OWASP ZAP, Jenkins)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room tests a **running** application as an outsider would, using ZAP.

It covers:

- DAST against SAST
- Spider and AJAX spider
- Scan policies
- Authenticated and API scans
- ZAP in a Jenkins pipeline

> A scanner can only attack what it managed to **find**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Dynamic Application Security Testing | Concept | ✔ |
| 3 | Spiders and Crawlers | Mapping | ✔ |
| 4 | Scanning for Vulnerabilities | Policies | ✔ |
| 5 | Authenticated Scans | Logins | ✔ |
| 6 | Checking APIs with ZAP | OpenAPI import | ✔ |
| 7 | DAST in the pipeline | CI/CD | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Black-box testing
- Coverage decides results
- Scan policy tuning
- Verifying scanner findings

---

# Room Notes & Task Breakdown

---

## Task 2: Dynamic Application Security Testing (DAST)

**Room Objective:**  
Know what DAST does and does not do.

---

### Key Learning

- DAST tests a **running** application from outside
- No source code is needed
- Findings reflect real behaviour

---

DAST attacks a running instance, so it is language independent and finds deployment issues such as request smuggling, but has weaker coverage, needs a working app and cannot point to the code. It has two stages: **spidering** to map pages and parameters, then **scanning** them with payloads.

---

### Q1: Is DAST a replacement for SAST or SCA? (Yea/Nay)

`Nay`

**Explanation:**  
They find different things.

---

### Q2: What is the process of mapping an application's surface and parameters usually called?

`Spidering/Crawling`

**Explanation:**  
The tool follows links and records inputs.

---

### Q3: Does DAST check the code of an application for vulnerabilities? (Yea/Nay)

`Nay`

**Explanation:**  
It only sees requests and responses.

---

### Insight

> It sees what an attacker would see

---

### Common Struggles

- Expecting line numbers from DAST

---

## Task 3: Spiders and Crawlers

**Room Objective:**  
Map pages, including those built by JavaScript.

---

### Key Learning

- Crawling builds the list of pages to test
- A headless browser reaches JavaScript built pages
- Review the site tree for missed areas

---

ZAP's ordinary spider parses HTML and misses links that scripts create. The **AJAX spider** drives a real browser, optionally headless, and found `/nospiders-gallery.php`.

---

### Q1: What are browsers without a Graphical User Interface called?

`Headless`

**Explanation:**  
They run without a visible window.

---

### Q2: What HTTP parameters can be passed to login.php using POST? (alphabetical, comma separated)

`pass, user`

**Explanation:**  
Shown in the Sites tree.

---

### Q3: What other .php resource, besides nospiders-gallery.php, was found only by the AJAX spider?

`/view.php`

**Explanation:**  
It appears only after JavaScript runs.

---

### Insight

> What is not found is not scanned

---

### Common Struggles

- Relying on a basic spider for JavaScript heavy sites

---

## Task 4: Scanning for Vulnerabilities

**Room Objective:**  
Tune the scan to the application.

---

### Key Learning

- Active scanning sends attack payloads
- Passive scanning observes, active scanning attacks
- Review alerts before reporting

---

In Scan Policy Manager, **threshold** sets how sure ZAP must be (lower means more false positives) and **strength** how many tests it runs. The target uses Linux, Apache and PHP with no database, so SQL and XML tests can be turned off. Then Tools > Active Scan.

---

### Q1: Will disabling some test categories help speed up the scanning phase? (Yea/Nay)

`Yea`

**Explanation:**  
Fewer payloads are sent.

---

### Q2: One high-risk alert is Path Traversal. What is the other?

`Cross Site Scripting (Reflected)`

**Explanation:**  
Listed in the alerts.

---

### Insight

> Scan only what I am authorised to

---

### Common Struggles

- Running active scans against production carelessly

---

## Task 5: Authenticated Scans

**Room Objective:**  
Let ZAP scan behind the login.

---

### Key Learning

- Authentication opens the areas behind login
- Sessions can be recorded or scripted
- Confirm the scanner stays logged in

---

Record the login as a **ZEST script**, create a context, attach the script and a user, re-spider, exclude `logout.php` and set logged-in and logged-out indicators so ZAP notices a lost session.

---

### Q1: Which type of script was used to record the authentication process in ZAP?

`ZEST scripts`

**Explanation:**  
ZAP replays the recorded requests.

---

### Q2: What additional high-risk vulnerability was found after the authenticated scan?

`Remote OS Command Injection`

**Explanation:**  
It sits behind the login, so earlier scans missed it.

---

### Insight

> Unauthenticated scans miss most of an app

---

### Common Struggles

- Not noticing the session expired mid scan

---

## Task 6: Checking APIs with ZAP

**Room Objective:**  
Scan an API from its description.

---

### Key Learning

- APIs can be scanned from their definition
- Import an OpenAPI definition to list endpoints
- Authentication may need configuring

---

APIs cannot be spidered well, so import the **OpenAPI** (Swagger), SOAP or GraphQL definition (here `/swagger.json`) and active scan it.

---

### Q1: What high-risk vulnerability was found on the /asciiart/generate endpoint?

`Remote OS Command Injection`

**Explanation:**  
Reported by the active scan.

---

### Q2: Based solely on the scanner's information, is the Path Traversal finding a false positive? (yea/nay)

`yea`

**Explanation:**  
The evidence shown does not demonstrate file access.

---

### Insight

> A spec tells the scanner what a crawler cannot

---

### Common Struggles

- Crawling an API like a website

---

## Task 7: Integrating DAST into the development pipeline

**Room Objective:**  
Run ZAP on every commit.

---

### Key Learning

- Automate scans in the pipeline
- Run baseline scans on each build
- Fail builds on agreed severity only

---

Gitea holds the code and Jenkins builds Docker images. A third stage runs ZAP's container:

```bash
zap-baseline.py -t <url>                      # short spider, passive only
zap-full-scan.py -t <url>                     # spider plus active scan
zap-api-scan.py -t <url>/swagger.json -f openapi
```

The baseline scan is quick enough for each commit but sends no attacks, so it will not show injection flaws.

---

### Q1: Download the ZAP report for simple-webapp. How many medium-risk vulnerabilities were found?

`3`

**Explanation:**  
From the report summary.

---

### Q2: One build of simple-api failed at "Build the Docker image". What is the number of that pre-existing failed build?

`4`

**Explanation:**  
Shown in Jenkins build history.

---

### Q3: What high-risk vulnerability was found in the simple-api report?

`Remote OS Command Injection`

**Explanation:**  
From the API scan report.

---

### Insight

> The worst finding appeared only after the scanner could log in

---

### Common Struggles

- Letting the scanner log itself out
- Running every test and waiting far too long
- Expecting a baseline scan to find injection

---

# Tools / Technologies Introduced

- OWASP ZAP
- Gitea, Jenkins, Docker

---

# DAST Cheat Sheet

| Need | ZAP feature |
|------|-------------|
| Static links | Spider |
| JavaScript links | AJAX spider |
| Login | ZEST script plus context |
| API | Import OpenAPI |
| Pipeline | Baseline scan |

---

# Reflection

Most of the work was giving ZAP enough knowledge of the application for its results to mean anything.

> **Spider → Authenticate → Scan → Verify**

### From a SOC / DFIR POV

- Authorised scan windows and source IPs should be known to the SOC
- The same payloads in logs outside a window are an attack
- Command injection findings deserve immediate log review
