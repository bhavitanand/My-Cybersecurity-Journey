<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-08-web-hacking-02-javascript-essentials.svg" alt="JavaScript Essentials banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: JavaScript Essentials

**Path:** Web Hacking  
**Module Type:** Theory + Practical (Client-Side Fundamentals)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/javascriptessentials"><img src="https://cdn-images.tryhackme.com/room-icons/javascriptessentials-1785241446451.png" width="110" alt="JavaScript Essentials room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/javascriptessentials"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **JavaScript (JS)** from a cybersecurity perspective, focusing on:

- Core programming concepts (variables, functions, loops)  
- Integration of JS within HTML  
- Client-side execution and browser interaction  
- Abuse of JS features (dialogue functions, control flow)  
- Understanding minified and obfuscated code  

It emphasizes how **legitimate JS functionality can be abused by attackers**, forming a critical base for understanding:
- XSS (Cross-Site Scripting)  
- Client-side bypasses  
- Malicious script behavior  

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | JS fundamentals overview | ✔ |
| 2 | Essential Concepts | Variables, loops, functions | ✔ |
| 3 | JavaScript Overview | Execution & console usage | ✔ |
| 4 | Integrating JS | Internal vs external JS | ✔ |
| 5 | Dialogue Functions | alert, prompt, confirm abuse | ✔ |
| 6 | Control Flow | Logic & bypassing checks | ✔ |
| 7 | Minified Files | Obfuscation & deobfuscation | ✔ |
| 8 | Best Practices | Secure coding principles | ✔ |
| 9 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered (Module-Level)

- Client-side execution of JavaScript  
- Variables, data types, functions, loops  
- DOM interaction (`document.getElementById`)  
- Internal vs external script loading  
- User interaction functions (alert, prompt, confirm)  
- Control flow logic and bypassing mechanisms  
- Code obfuscation & reverse engineering  
- Secure JS development practices  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("HTML page")
    n1("Loads script")
    n2("Script reads DOM")
    n3("Changes page")
    n4("User input")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n4 --> n2
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
    class n4 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((JavaScript Essentials))
    Introduction
      JS fundamentals overview
    Essential Concepts
      Variables, loops, functions
    JavaScript Overview
      Execution & console usage
    Integrating JS
      Internal vs external JS
    Dialogue Functions
      alert, prompt, confirm abuse
    Control Flow
      Logic & bypassing checks
    Minified Files
      Obfuscation & deobfuscation
    Best Practices
      Secure coding principles
    Conclusion
      Wrap-up
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Essential Concepts

**Room Objective:**  
Understand core JavaScript building blocks.

---

### Key Learning

- Variables:
  - `var`, `let`, `const`
- Data Types:
  - string, number, boolean, object  
- Functions:
  - Reusable blocks of logic  
- Loops:
  - Execute code repeatedly  

---

### Q1: What allows repeated execution of code?

loop

> [!NOTE]
> **Explanation:**  
> Loops (for, while) execute code blocks multiple times based on conditions.

---

### Common Struggles

> [!WARNING]
> - Confusing variable scopes (`var` vs `let`)  
> - Not understanding loop boundaries  
> - Treating functions as optional instead of reusable logic  

---

## Task 3: JavaScript Overview

**Room Objective:**  
Understand how JS executes in the browser.

---

### Key Learning

- JavaScript is **interpreted (not compiled)**  
- Runs directly in browser console  
- Uses `console.log()` for output  
- Executes client-side → visible to users  

---

### Q1: Output when x = 10?

The result is: 20

> [!NOTE]
> **Explanation:**  
> Expression `x + y` evaluates to 20 → printed using `console.log`.

---

### Q2: JS type?

Interpreted

> [!NOTE]
> **Explanation:**  
> Executed directly by browser engine (no compilation step).

---

### Common Struggles

> [!WARNING]
> - Thinking JS is secure (it’s not — fully visible)  
> - Not using browser dev tools  
> - Ignoring client-side exposure  

---

## Task 4: Integrating JavaScript in HTML

**Room Objective:**  
Understand how JS is embedded in web pages.

---

### Key Learning

Two integration methods:

| Type | Description |
|------|------------|
| Internal | JS inside `<script>` tag |
| External | JS in `.js` file |

---

### Q1: JS inside HTML?

Internal

> [!NOTE]
> **Explanation:**  
> Code written directly within HTML file.

---

### Q2: Reusable method?

External

> [!NOTE]
> **Explanation:**  
> External JS allows reuse across multiple pages.

---

### Q3: External file name?

thm_external.js

> [!NOTE]
> **Explanation:**  
> Referenced via `<script src="...">`.

---

### Q4: Linking attribute?

src

> [!NOTE]
> **Explanation:**  
`src` specifies external JS file location.

---

### Common Struggles

> [!WARNING]
> - Not checking source code during testing  
> - Ignoring external JS files (huge mistake in pentesting)  
> - Missing hidden logic in separate files  

---

## Task 5: Abusing Dialogue Functions

**Room Objective:**  
Understand how JS interaction functions can be abused.

---

### Key Learning

Core functions:
- `alert()` → message  
- `prompt()` → user input  
- `confirm()` → boolean decision  

---

### Q1: Alert count in invoice.html?

5

> [!NOTE]
> **Explanation:**  
> Loop executes alert multiple times → controlled via iteration.

---

### Q2: Input dialogue function?

prompt

> [!NOTE]
> **Explanation:**  
> Used to capture user input dynamically.

---

### Q3: Stored value if input = Tesla?

Tesla

> [!NOTE]
> **Explanation:**  
> Prompt returns user input → stored in variable.

---

### Insight

> [!TIP]
> - These functions are **commonly abused in XSS attacks**  
> - Can disrupt UX or inject malicious scripts  

---

### Common Struggles

> [!WARNING]
> - Underestimating alert/prompt abuse  
> - Not linking to XSS concepts  
> - Ignoring user input risks  

---

## Task 6: Bypassing Control Flow

**Room Objective:**  
Understand logic manipulation in JS.

---

### Key Learning

- Conditional statements:
  - `if-else`
- Control execution flow  
- Used in authentication logic  

---

### Q1: Output if age < 18?

You are a minor.

> [!NOTE]
> **Explanation:**  
> Condition fails → else block executes.

---

### Q2: Admin password?

ComplexPassword

> [!NOTE]
> **Explanation:**  
> Credentials exposed in client-side JS → easily bypassable.

---

### Insight

> [!TIP]
> - Client-side validation is **NOT secure**  
> - Attackers can:
>   - Modify JS  
>   - Bypass conditions  

---

### Common Struggles

> [!WARNING]
> - Trusting frontend validation  
> - Not inspecting JS source  
> - Missing hardcoded credentials  

---

## Task 7: Exploring Minified Files

**Room Objective:**  
Understand obfuscation and reverse engineering.

---

### Key Learning

- Minification:
  - Removes spaces, reduces size  
- Obfuscation:
  - Makes code unreadable  

---

### Q1: Alert message?

Welcome to THM

> [!NOTE]
> **Explanation:**  
> Original logic preserved despite obfuscation.

---

### Q2: Value of obfuscated age?

21

> [!NOTE]
> **Explanation:**  
> Hex math resolves to decimal value.

---

### Insight

> [!TIP]
> - Obfuscation ≠ security  
> - Code can always be reversed  

---

### Common Struggles

> [!WARNING]
> - Getting intimidated by obfuscated code  
> - Not using deobfuscation tools  
> - Assuming obfuscation = protection  

---

## Task 8: Best Practices

**Room Objective:**  
Understand secure JS development.

---

### Key Learning

- Never trust client-side validation  
- Avoid untrusted JS libraries  
- Do not hardcode secrets  
- Use obfuscation in production  

---

### Q1: Blindly include JS?

nay

> [!NOTE]
> **Explanation:**  
> Untrusted scripts = supply chain attack risk.

---

### Common Struggles

> [!WARNING]
> - Including random CDN scripts  
> - Hardcoding API keys  
> - Ignoring supply chain risks  

---

# Tools / Technologies Used in This Module

- Google Chrome DevTools (Console)  
- JavaScript (Client-side)  
- HTML DOM interaction  
- Online obfuscation/deobfuscation tools  

---

# Commands, Syntax & Patterns to Remember

Variables

let x = 5;

Output

console.log("text");

Functions

function greet(name) { }

Loops

for (let i = 0; i < 10; i++)

DOM Manipulation

document.getElementById("id").innerHTML

User Input

prompt()  
alert()  
confirm()  

---

# Reflection

This module highlights a critical reality:

> **Client-side code is never secure**

Key takeaways:

- JS is fully visible → attackers can inspect everything  
- Authentication logic in JS = broken by design  
- Obfuscation slows attackers but doesn’t stop them  
- Input handling = major attack vector (XSS)  

This directly connects to:

- Web exploitation (XSS, DOM-based attacks)  
- SOC detection (malicious script behavior)  
- DFIR (analyzing injected scripts)
