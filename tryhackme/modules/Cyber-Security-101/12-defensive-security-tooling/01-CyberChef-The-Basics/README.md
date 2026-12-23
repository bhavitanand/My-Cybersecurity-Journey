<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-12-defensive-security-tooling-01-cyberchef-the-basics.svg" alt="CyberChef: The Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: CyberChef: The Basics

**Path:** Defensive Security Tooling  
**Module Type:** Tooling (Data Analysis / Decoding)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cyberchefbasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773339692582-cyberchefbasics.png" width="110" alt="CyberChef: The Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cyberchefbasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **CyberChef**, a powerful web-based tool used for data transformation, decoding, and analysis.

It covers:
- CyberChef interface  
- Data transformation operations  
- Recipe-based workflows  
- Encoding/decoding techniques  
- Practical data extraction  

> CyberChef = **Swiss Army knife for data manipulation in cybersecurity**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Intro | Tool overview | ✔ |
| 2 | Access | Usage methods | ✔ |
| 3 | Interface | Tool navigation | ✔ |
| 4 | Workflow | Thinking process | ✔ |
| 5 | Practice | Data extraction | ✔ |
| 6 | Lab | Real transformations | ✔ |
| 7 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered

- Encoding & decoding  
- Data extraction  
- Recipe-based processing  
- Base64 / Base85 / URL decoding  
- UNIX timestamps  
- Binary transformations  

---

# Tool Overview

CyberChef works using:

- **Operations** → tools  
- **Recipe** → workflow  
- **Input** → raw data  
- **Output** → processed data  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Raw input")
    n1("Add operations to recipe")
    n2("Decode step by step")
    n3("Readable output")
    n0 --> n1
    n1 --> n2
    n2 --> n3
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
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((CyberChef The Basics))
    Intro
      Tool overview
    Access
      Usage methods
    Interface
      Tool navigation
    Workflow
      Thinking process
    Practice
      Data extraction
    Lab
      Real transformations
    Conclusion
      Wrap-up
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Objective:**  
Understand CyberChef purpose.

---

### Key Learning

- Handles:
  - Encoding/decoding  
  - Encryption transformations  
  - Data extraction  

---

### Insight

> [!TIP]
> If data looks like gibberish → CyberChef is your first tool

---

## Task 2: Accessing the Tool

**Methods:**

- Online (browser)
- Offline (local file)

---

### Key Learning

- No installation required (web-based)

---

## Task 3: Navigating the Interface

---

### Q1: Where is "From Base64"?

`Operations`

---

### Q2: Heart of the tool?

`Recipe`

---

### Core Components

| Area | Function |
|------|--------|
| Operations | Tools list |
| Recipe | Workflow builder |
| Input | Raw data |
| Output | Result |

---

### Common Operations

| Operation | Purpose |
|----------|--------|
| From Base64 | Decode Base64 |
| URL Decode | Decode URLs |
| ROT13 | Simple cipher |
| To Hex | Convert to hex |
| To Base64 | Encode data |

---

### Key Learning

- Recipe = sequence of operations  

---

### Insight

> [!TIP]
> Order of operations matters

---

## Task 4: Thought Process

---

### Q1: Define objective step?

`1`

---

### Workflow

1. Define goal  
2. Input data  
3. Select operations  
4. Analyze output  

---

### Key Learning

- Don’t randomly try operations  
- Think → then apply  

---

### Insight

> [!TIP]
> CyberChef is logic-driven, not trial-and-error

---

## Task 5: Practice

---

### Categories Used

#### Extractors

- Extract IPs  
- Extract Emails  
- Extract URLs  

---

#### Data Formats

- Base64  
- Base85  
- Base58  
- URL encoding  

---

#### Time Conversion

- UNIX ↔ Datetime  

---

### Key Learning

- Quickly extract useful data from messy input  

---

### Q1: Hidden email address?

`hidden@hotmail.com`

> [!NOTE]
> **Explanation:**  
> Extracted with the email address operation.

### Q2: Hidden IP address ending in .232?

`102.20.11.232`

> [!NOTE]
> **Explanation:**  
> Extracted with the IP address operation.

### Q4: Binary value of decimal 78?

`01001110`

> [!NOTE]
> **Explanation:**  
> 64 + 8 + 4 + 2.

### Q5: URL encoding of the careers link?

`https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Fcareers`

> [!NOTE]
> **Explanation:**  
> URL encode with all special characters.

---

### Insight

> [!TIP]
> Logs = noise → CyberChef extracts signal

---

## Task 6: Practical Lab

---

### Q1: IP starting/ending with 10?

`10.10.2.10`

---

### Q2: Base64 of "Nice Room!"?

`TmljZSBSb29tIQ==`

---

### Q3: URL Decoded value?

`https://tryhackme.com/r/room/cyberchefbasics`

---

### Q4: UNIX → Datetime?

`Sun 1 September 2024 00:40:58 UTC`

---

### Q5: Base85 decoded?

`This is fun!`

---

### Key Learning

- Multi-step transformations  
- Combining operations  

---

### Insight

> [!TIP]
> Real investigations require chaining operations

---

### Common Struggles

> [!WARNING]
> - Not knowing which encoding is used  
> - Wrong operation order  

---

## Task 7: Conclusion

---

### Key Takeaways

- CyberChef simplifies:
  - Decoding  
  - Data extraction  
  - Transformation  

---

# CyberChef Cheat Sheet

---

## Common Use Cases

| Scenario | Operation |
|---------|----------|
| Suspicious string | Base64 decode |
| Logs | Extract IPs |
| URLs | URL decode |
| Timestamps | UNIX conversion |
| Obfuscation | ROT13 / Base85 |

---

## Example Workflow


Input → Extract → Decode → Analyze


---

# Reflection

This tool is **extremely important for DFIR + SOC**.

You now know how to:
- Decode suspicious data  
- Extract indicators (IOCs)  
- Analyze encoded payloads  

---

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Used in:
>   - Log analysis  
>   - Malware decoding  
>   - Threat intelligence
