# TryHackMe Room: SAST

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Code Review, Psalm, Semgrep)  
**Difficulty:** Intermediate  
**Status:** Completed  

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

**Explanation:**  
Tools miss what they have no rules or context for.

---

### Q2: What type of code review will run faster? (Manual/Automated)

`Automated`

**Explanation:**  
Tools analyse almost instantly.

---

### Q3: What type of code review will be more thorough? (Manual/Automated)

`Manual`

**Explanation:**  
A human understands intent and context.

---

### Insight

> Tools find patterns, people find intent

---

### Common Struggles

- Expecting automation to understand business logic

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

**Explanation:**  
The one the search returns.

---

### Q2: How many instances of that function exist in the project's code?

`9`

**Explanation:**  
Counted from the grep output.

---

### Q3: Only one instance is vulnerable to LFI. What file contains it?

`view.php`

**Explanation:**  
It is the one whose argument includes a request parameter.

---

### Q4: What line in that file is vulnerable to LFI?

`22`

**Explanation:**  
`include('./gallery-files/'.$_GET['img']);`

---

### Insight

> Follow data from source to sink

---

### Common Struggles

- Flagging a function without checking where its input comes from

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

**Explanation:**  
It reads the code.

---

### Q2: What kind of analysis would likely flag dead code segments?

`structural analysis`

**Explanation:**  
It examines code structure.

---

### Q3: What kind of analysis would likely detect flaws in configuration files?

`configuration analysis`

**Explanation:**  
It reads settings rather than code.

---

### Q4: What kind of analysis is similar to grepping the code for flaws?

`semantic analysis`

**Explanation:**  
It inspects potentially unsafe calls where they appear.

---

### Insight

> Different analyses catch different flaws

---

### Common Struggles

- Trusting one tool's result as complete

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

**Explanation:**  
An alarm with no real flaw.

---

### Q2: How many errors are reported after annotating the code and re-running Psalm?

`9`

**Explanation:**  
The total in the new output.

---

### Insight

> False positives and false negatives both happen

---

### Common Struggles

- Reporting unverified output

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

**Explanation:**  
Shown in the Problems panel.

---

### Q2: How many problems are detected in showrecipe.inc.php?

`8`

**Explanation:**  
Count for that file.

---

### Q3: Besides tainted-sql-string, what other problem id does Semgrep report in this file?

`echoed-request`

**Explanation:**  
The rule id shown inline.

---

### Q4: What type of vulnerability is associated with that identifier?

`cross-site scripting`

**Explanation:**  
Request data is printed into the page unescaped.

---

### Insight

> The filter that looked safe at a glance failed on its fourth argument

---

### Common Struggles

- Trusting any `preg_replace` as sanitisation
- Missing sinks hidden behind wrappers
- Accepting a tool's results without checking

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

- Knowing the vulnerable file and parameter turns directly into a log search
- `../` in a parameter feeding an include is a clear detection
- Findings accepted as risks should be monitored
