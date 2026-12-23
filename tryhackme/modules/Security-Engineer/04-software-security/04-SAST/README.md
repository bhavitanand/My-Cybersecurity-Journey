<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-04-sast.svg" alt="SAST banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SAST

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Code Review, Psalm, Semgrep)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/sast"><img src="https://cdn-images.tryhackme.com/room-icons/9b89e67fb13cc41756d0e82146dc557c.png" width="110" alt="SAST room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/sast"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room finds vulnerabilities by reading code, first **by hand** and then with tools.

It covers:

- Manual against automated review
- Tracing user input to dangerous functions
- Analysis techniques
- Psalm taint analysis and Semgrep
- IDE and pipeline integration

> A finding needs a path from a **source** to a **sink** with nothing effective in between

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Code Review | Manual and automated | ✔ |
| 3 | Manual Code Review | grep and tracing | ✔ |
| 4 | Automated Code Review | Analysis types | ✔ |
| 5 | Rechecking with SAST Tools | Psalm | ✔ |
| 6 | SAST in the Development Cycle | IDE and CI/CD | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Sources, sinks and sanitisation
- False positives and false negatives
- Wrapper functions hiding sinks

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Source code")
    n1("Taint from source")
    n2("Passes sanitiser?")
    n3("Reaches sink")
    n4("Finding to triage")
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
  root((SAST))
    Introduction
      Objectives
    Code Review
      Manual and automated
    Manual Code Review
      grep and tracing
    Automated Code Review
      Analysis types
    Rechecking with SAST Tools
      Psalm
    SAST in the Development Cycle
      IDE and CI/CD
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Code Review

**Room Objective:**  
Compare the two ways of reviewing.

---

### Key Learning

- Manual and automated review complement each other
- Code review looks at source before it ships
- Automation scales, people judge context

---

Manual review is precise but slow and tiring; automated review is fast and consistent but only finds what its rules describe. Run tools early for common flaws and schedule manual review at milestones.

---

### Q1: Are automated code reviews a substitute for manual reviewing? (yea/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> Tools miss what they have no rules or context for.

---

### Q2: What type of code review will run faster? (Manual/Automated)

`Automated`

> [!NOTE]
> **Explanation:**  
> Tools analyse almost instantly.

---

### Q3: What type of code review will be more thorough? (Manual/Automated)

`Manual`

> [!NOTE]
> **Explanation:**  
> A human understands intent and context.

---

### Insight

> [!TIP]
> Tools find patterns, people find intent

---

### Common Struggles

> [!WARNING]
> - Expecting automation to understand business logic

---

## Task 3: Manual Code Review

**Room Objective:**  
Trace input into dangerous PHP functions.

---

### Key Learning

- Find dangerous functions, then trace their input
- Sinks such as `include()` matter when input reaches them
- `grep` is a fast first pass

---

Search for sinks, then follow where their input comes from:

```bash
grep -rn 'mysqli_query('
grep -rn 'db_query('
grep -rn 'include(' --include=*.php
```

`mysqli_query()` sat inside a wrapper, `db_query()`. Of the three calls: `guest_id` was concatenated raw (vulnerable); `log_id` was filtered and quoted (safe); `art_id` was filtered with `preg_replace(..., 1)`, whose limit of 1 removes only the first bad character (vulnerable).

---

Manual review starts by searching for **insecure functions**. For SQL injection in PHP with MySQL that means calls such as `mysqli_query()`, `mysql_query()`, `prepare()` and `query()`:

```bash
grep -r -n 'mysqli_query('
```

`-r` searches recursively and `-n` gives line numbers. A matching line is only a lead: whether it is vulnerable depends on where the data in the query comes from, which has to be traced back.

---

### Q1: Which of require(), include(), require_once() and include_once() is used in the project?

`include()`

> [!NOTE]
> **Explanation:**  
> The one the search returns.

---

### Q2: How many instances of that function exist in the project's code?

`9`

> [!NOTE]
> **Explanation:**  
> Counted from the grep output.

---

### Q3: Only one instance is vulnerable to LFI. What file contains it?

`view.php`

> [!NOTE]
> **Explanation:**  
> It is the one whose argument includes a request parameter.

---

### Q4: What line in that file is vulnerable to LFI?

`22`

> [!NOTE]
> **Explanation:**  
`include('./gallery-files/'.$_GET['img']);`

---

### Insight

> [!TIP]
> Follow data from source to sink

---

### Common Struggles

> [!WARNING]
> - Flagging a function without checking where its input comes from

---

## Task 4: Automated Code Review

**Room Objective:**  
Learn how SAST tools analyse code.

---

### Key Learning

- SAST uses several analysis types
- Data flow, control flow and configuration checks differ
- Rules decide what gets reported

---

SAST needs no running application, covers the whole codebase and points to the line, but needs source, is language specific and produces false positives. It turns code into a model (usually an abstract syntax tree) and analyses it:

| Analysis | Looks for |
|----------|-----------|
| Semantic | Risky calls in local context, like a smarter grep |
| Dataflow | Tainted data from source to sink |
| Control flow | Order of operations: race conditions, null use, leaks |
| Structural | Language practice: dead code, weak keys |
| Configuration | Settings such as `allow_url_include = On` |

---

| Pros | Cons |
|------|------|
| No running application needed | Source is not always available |
| Broad coverage, fast | False positives |
| Points to the exact line | Misses problems that only appear at run time |
| Easy to put in CI/CD | Mostly language specific |

Tools usually do two things: turn the source into an abstract model, commonly an **Abstract Syntax Tree**, then analyse that model. Anything the tool cannot translate into the model is unlikely to be checked. SAST sits beside DAST and Software Composition Analysis.

---

### Q1: Does SAST require a running instance of the application? (yea/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> It reads the code.

---

### Q2: What kind of analysis would likely flag dead code segments?

`structural analysis`

> [!NOTE]
> **Explanation:**  
> It examines code structure.

---

### Q3: What kind of analysis would likely detect flaws in configuration files?

`configuration analysis`

> [!NOTE]
> **Explanation:**  
> It reads settings rather than code.

---

### Q4: What kind of analysis is similar to grepping the code for flaws?

`semantic analysis`

> [!NOTE]
> **Explanation:**  
> It inspects potentially unsafe calls where they appear.

---

### Insight

> [!TIP]
> Different analyses catch different flaws

---

### Common Struggles

> [!WARNING]
> - Trusting one tool's result as complete

---

## Task 5: Rechecking our Application with SAST Tools

**Room Objective:**  
Run Psalm and correct its blind spot.

---

### Key Learning

- Verify tool findings against the code
- Compare tool output with manual findings
- Tune out confirmed false positives

---

```bash
./vendor/bin/psalm --no-cache
./vendor/bin/psalm --no-cache --taint-analysis
```

Psalm first reported only one SQL injection because it treated the wrapper line as the single sink. Annotating the wrapper separates each caller:

```php
/**
 * @psalm-taint-sink sql $query
 * @psalm-taint-specialize
 */
```

Compared with manual review, `$sql2` was a **false positive** and `$sql3` a **false negative**.

---

**Psalm** is configured in `psalm.xml`: `projectFiles` chooses what is scanned (`html`, ignoring `vendor`), and `errorLevel` sets strictness, where a **lower** number reports more.

```bash
./vendor/bin/psalm --no-cache
```

A default run reports structural errors, such as an `if` that assigns with `=` where a comparison was meant. Security findings need its further analysis, so an empty first run is not a clean bill of health.

---

### Q1: What type of error occurs when the tool reports a vulnerability that isn't present in the code?

`false positive`

> [!NOTE]
> **Explanation:**  
> An alarm with no real flaw.

---

### Q2: How many errors are reported after annotating the code and re-running Psalm?

`9`

> [!NOTE]
> **Explanation:**  
> The total in the new output.

---

### Insight

> [!TIP]
> False positives and false negatives both happen

---

### Common Struggles

> [!WARNING]
> - Reporting unverified output

---

## Task 6: SAST in the Development Cycle

**Room Objective:**  
Put the tools where developers work.

---

### Key Learning

- Run it early, in the IDE and pipeline
- Developers get feedback while the code is fresh
- Pipeline gates stop serious issues merging

---

Run quick checks in the IDE and heavier taint analysis in CI/CD on pull requests or merges. The task uses the Psalm and Semgrep VS Code plugins on an old version of ReciPHP.

---

| Placement | Gives |
|----------|-------|
| IDE plugin | Feedback while typing |
| CI/CD on pull request or merge | A gate before code is merged or released |

Scanning only at merges avoids making every developer wait. Using both is reasonable: quick structural checks in the editor and slower dataflow or taint analysis in the pipeline. Findings still need manual validation.

---

### Q1: How many problems in total are detected by Semgrep in this project?

`27`

> [!NOTE]
> **Explanation:**  
> Shown in the Problems panel.

---

### Q2: How many problems are detected in showrecipe.inc.php?

`8`

> [!NOTE]
> **Explanation:**  
> Count for that file.

---

### Q3: Besides tainted-sql-string, what other problem id does Semgrep report in this file?

`echoed-request`

> [!NOTE]
> **Explanation:**  
> The rule id shown inline.

---

### Q4: What type of vulnerability is associated with that identifier?

`cross-site scripting`

> [!NOTE]
> **Explanation:**  
> Request data is printed into the page unescaped.

---

### Insight

> [!TIP]
> The filter that looked safe at a glance failed on its fourth argument

---

### Common Struggles

> [!WARNING]
> - Trusting any `preg_replace` as sanitisation
> - Missing sinks hidden behind wrappers
> - Accepting a tool's results without checking

---

# Tools / Technologies Introduced

- grep
- Psalm
- Semgrep, VS Code

---

# SAST Cheat Sheet

| Flaw | Look for |
|------|----------|
| SQL injection | Query functions with request data |
| LFI | include/require with request data |
| XSS | echo of request data |
| Weak crypto | Small key sizes |

---

# Reflection

Doing the review by hand first made it possible to judge where the tools were wrong in both directions.

> **Find the sink → Trace the source → Check the filter**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Knowing the vulnerable file and parameter turns directly into a log search
> - `../` in a parameter feeding an include is a clear detection
> - Findings accepted as risks should be monitored
