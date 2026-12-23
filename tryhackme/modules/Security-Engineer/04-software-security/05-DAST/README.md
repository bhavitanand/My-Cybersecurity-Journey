<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-05-dast.svg" alt="DAST banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: DAST

**Path:** Security Engineer  
**Module Type:** Concept + Practical (OWASP ZAP, Jenkins)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/dastzap"><img src="https://cdn-images.tryhackme.com/room-icons/0899da92c1cb051bd69fdd0d6a2b1c61.png" width="110" alt="DAST room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/dastzap"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Running application")
    n1("Crawl")
    n2("Active scan")
    n3("Findings")
    n4("Manual verification")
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
  root((DAST))
    Introduction
      Objectives
    Dynamic Application Security Testing
      Concept
    Spiders and Crawlers
      Mapping
    Scanning for Vulnerabilities
      Policies
    Authenticated Scans
      Logins
    Checking APIs with ZAP
      OpenAPI import
    DAST in the pipeline
      CI/CD
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> They find different things.

---

### Q2: What is the process of mapping an application's surface and parameters usually called?

`Spidering/Crawling`

> [!NOTE]
> **Explanation:**  
> The tool follows links and records inputs.

---

### Q3: Does DAST check the code of an application for vulnerabilities? (Yea/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> It only sees requests and responses.

---

### Insight

> [!TIP]
> It sees what an attacker would see

---

### Common Struggles

> [!WARNING]
> - Expecting line numbers from DAST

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

ZAP's ordinary **spider** (Tools → Spider) follows links found in the HTML, with options to recurse or stay within the subtree. It has no JavaScript engine, so a link built by script, like the lab's `/nospiders-gallery.php`, is missed. The **AJAX spider** drives a real browser and reads the rendered result.

---

### Q1: What are browsers without a Graphical User Interface called?

`Headless`

> [!NOTE]
> **Explanation:**  
> They run without a visible window.

---

### Q2: What HTTP parameters can be passed to login.php using POST? (alphabetical, comma separated)

`pass, user`

> [!NOTE]
> **Explanation:**  
> Shown in the Sites tree.

---

### Q3: What other .php resource, besides nospiders-gallery.php, was found only by the AJAX spider?

`/view.php`

> [!NOTE]
> **Explanation:**  
> It appears only after JavaScript runs.

---

### Insight

> [!TIP]
> What is not found is not scanned

---

### Common Struggles

> [!WARNING]
> - Relying on a basic spider for JavaScript heavy sites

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

A **scan policy** (Analyse → Scan Policy Manager) matches tests to the technology. The lab app is Linux, Apache 2.4 and plain PHP with no database, so SQL injection tests waste time.

| Setting | Controls | Trade off |
|--------|----------|-----------|
| Threshold | How sure ZAP must be to report | Low gives false positives, high gives false negatives |
| Strength | How many tests run | Higher finds more and takes longer |

---

### Q1: Will disabling some test categories help speed up the scanning phase? (Yea/Nay)

`Yea`

> [!NOTE]
> **Explanation:**  
> Fewer payloads are sent.

---

### Q2: One high-risk alert is Path Traversal. What is the other?

`Cross Site Scripting (Reflected)`

> [!NOTE]
> **Explanation:**  
> Listed in the alerts.

---

### Insight

> [!TIP]
> Scan only what I am authorised to

---

### Common Struggles

> [!WARNING]
> - Running active scans against production carelessly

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

Pages behind a login are invisible until ZAP can sign in and tell that it is still signed in. The room records the login as a **ZEST script** (a saved series of requests) while browsing through the proxy, then removes requests that are not part of authentication. The HUD should be off for this.

---

### Q1: Which type of script was used to record the authentication process in ZAP?

`ZEST scripts`

> [!NOTE]
> **Explanation:**  
> ZAP replays the recorded requests.

---

### Q2: What additional high-risk vulnerability was found after the authenticated scan?

`Remote OS Command Injection`

> [!NOTE]
> **Explanation:**  
> It sits behind the login, so earlier scans missed it.

---

### Insight

> [!TIP]
> Unauthenticated scans miss most of an app

---

### Common Struggles

> [!WARNING]
> - Not noticing the session expired mid scan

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

APIs cannot be spidered, because endpoints do not link to one another. Instead the developers supply a description, and ZAP can import **OpenAPI** (Swagger), **SOAP** or **GraphQL**. The `paths` section lists each endpoint, method and parameter, for example `GET /asciiart/{art_id}`.

---

### Q1: What high-risk vulnerability was found on the /asciiart/generate endpoint?

`Remote OS Command Injection`

> [!NOTE]
> **Explanation:**  
> Reported by the active scan.

---

### Q2: Based solely on the scanner's information, is the Path Traversal finding a false positive? (yea/nay)

`yea`

> [!NOTE]
> **Explanation:**  
> The evidence shown does not demonstrate file access.

---

### Insight

> [!TIP]
> A spec tells the scanner what a crawler cannot

---

### Common Struggles

> [!WARNING]
> - Crawling an API like a website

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

Three decisions to agree with developers: which **stage** runs scans, what **triggers** them (each commit or a schedule) and how **intense** they are. In the lab, code lives in Gitea, Jenkins builds a Docker instance on every commit, and `zap2docker` scans a subset of tests so the pipeline stays quick.

---

### Q1: Download the ZAP report for simple-webapp. How many medium-risk vulnerabilities were found?

`3`

> [!NOTE]
> **Explanation:**  
> From the report summary.

---

### Q2: One build of simple-api failed at "Build the Docker image". What is the number of that pre-existing failed build?

`4`

> [!NOTE]
> **Explanation:**  
> Shown in Jenkins build history.

---

### Q3: What high-risk vulnerability was found in the simple-api report?

`Remote OS Command Injection`

> [!NOTE]
> **Explanation:**  
> From the API scan report.

---

### Insight

> [!TIP]
> The worst finding appeared only after the scanner could log in

---

### Common Struggles

> [!WARNING]
> - Letting the scanner log itself out
> - Running every test and waiting far too long
> - Expecting a baseline scan to find injection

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

> [!IMPORTANT]
> - Authorised scan windows and source IPs should be known to the SOC
> - The same payloads in logs outside a window are an attack
> - Command injection findings deserve immediate log review
