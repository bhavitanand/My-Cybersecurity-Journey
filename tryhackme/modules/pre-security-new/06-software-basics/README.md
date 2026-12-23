<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-new-06-software-basics.svg" alt="Software Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Software Basics

**Path:** Pre Security (New)  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/datarepresentation"><img src="https://cdn-images.tryhackme.com/room-icons/1773400279781-Room_Image-10.png" width="56" alt="Data Representation" title="Data Representation"></a>
  <a href="https://tryhackme.com/room/dataencoding"><img src="https://cdn-images.tryhackme.com/room-icons/1773400285735-Room_Image-13.png" width="56" alt="Data Encoding" title="Data Encoding"></a>
  <a href="https://tryhackme.com/room/javascriptsimpledemo"><img src="https://cdn-images.tryhackme.com/room-icons/1773400296115-Room_Image-12.png" width="56" alt="JavaScript: Simple Demo" title="JavaScript: Simple Demo"></a>
  <a href="https://tryhackme.com/room/pythonsimpledemo"><img src="https://cdn-images.tryhackme.com/room-icons/1773400291430-Room_Image-11.png" width="56" alt="Python: Simple Demo" title="Python: Simple Demo"></a>
  <a href="https://tryhackme.com/room/databasesqlbasics"><img src="https://cdn-images.tryhackme.com/room-icons/1773400301430-Room_Image-14.png" width="56" alt="Database SQL Basics" title="Database SQL Basics"></a>
</p>
<!-- /viz:icons -->

---

## Summary

New in this path. Introduces data representation and encoding, programming logic in Python and JavaScript, and SQL fundamentals.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | Data Representation | Binary & Hex | ✔ |
| 2 | Data Encoding | ASCII & Unicode | ✔ |
| 3 | Python: Simple Demo | Programming Logic | ✔ |
| 4 | JavaScript: Simple Demo | Input Handling | ✔ |
| 5 | Database SQL Basics | Query Fundamentals | ✔ |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Software Basics))
    Data Representation
      Binary & Hex
    Data Encoding
      ASCII & Unicode
    Python Simple Demo
      Programming Logic
    JavaScript Simple Demo
      Input Handling
    Database SQL Basics
      Query Fundamentals
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

### Rooms Covered:
- Data Representation
- Data Encoding
- Python: Simple Demo
- JavaScript: Simple Demo
- Database SQL Basics

---

## Section Overview

This section introduced logical thinking and data-level awareness not deeply covered in Legacy.

---

## What I Learned from Each Room

### Data Representation

**Focus:**
- Binary
- Hexadecimal
- Bytes

**Key Learning:**
- 8 bits = 1 byte
- Hex simplifies binary
- Color encoding (RGB)

**Security Relevance:**
- Packet inspection
- Hash comparison
- Hex dump reading

---

### Data Encoding

**Focus:**
- ASCII
- Unicode
- UTF-8

**Key Learning:**
- Encoding defines character mapping
- Unicode solves multi-language limitations

**Security Relevance:**
- Encoding bypass attacks
- Log corruption detection

---

### Python: Simple Demo

**Focus:**
- Variables
- Loops
- Conditionals

**Key Learning:**
- Control flow logic
- Input validation basics

**Security Relevance:**
Foundation for:
- Log parsing
- Automation scripts

---

### JavaScript: Simple Demo

**Focus:**
- Web input handling
- Basic validation

**Key Learning:**
- Client-side validation is not secure
- Regex filtering basics

**Security Relevance:**
Understanding:
- Input manipulation
- Web-based attack vectors

---

### Database SQL Basics

**Focus:**
- SELECT
- WHERE
- ORDER BY

**Key Learning:**
- Query filtering logic
- Structured data retrieval

**Security Relevance:**
- SQL injection awareness
- SIEM query logic parallels

---

# Room Questions and Answers

## Database SQL Basics

### Task 2

#### Q1: Name for the tables that hold data?

`table`

> [!NOTE]
> **Explanation:**  
> A database stores records in tables.

### Task 3

#### Q1: Rows returned when listing all orders?

`50`

> [!NOTE]
> **Explanation:**  
> Counted from the result.

#### Q2: First drink when sorted cheapest first?

`Tea`

> [!NOTE]
> **Explanation:**  
> Sorted ascending by price.

#### Q3: First drink when sorted dearest first?

`Latte`

> [!NOTE]
> **Explanation:**  
> Sorted descending by price.

---

## Data Encoding

### Task 2

#### Q1: Decimal ASCII code for `@`?

`64`

> [!NOTE]
> **Explanation:**  
> ASCII gives each character a number.

#### Q3: Name of control character 7?

`BEL`

> [!NOTE]
> **Explanation:**  
> BEL sounds the bell.

### Task 3

#### Q1: UTF-32 encoding of the emoji?

`U+0001F60C`

> [!NOTE]
> **Explanation:**  
> UTF-32 uses four bytes per code point.

#### Q2: UTF-16 encoding of the katakana character?

`U+30B7`

> [!NOTE]
> **Explanation:**  
> Similar looking characters have different code points.

#### Q3: Character for U+2615?

`☕`

> [!NOTE]
> **Explanation:**  
> Looked up by code point.

#### Q4: Character for U+2658?

`♘`

> [!NOTE]
> **Explanation:**  
> Looked up by code point.

---

## Data Representation

### Task 2

#### Q1: Colour of `#3BC81E` in one word?

`green`

> [!NOTE]
> **Explanation:**  
> Green is the strongest channel.

#### Q2: Binary form of `#EB0037`?

`11101011 00000000 00110111`

> [!NOTE]
> **Explanation:**  
> Each hex pair is one byte.

#### Q3: Decimal form of `#D4D8DF`?

`212 216 223`

> [!NOTE]
> **Explanation:**  
> Each pair converts on its own.

### Task 3

#### Q1: Hex FF in binary?

`1111 1111`

> [!NOTE]
> **Explanation:**  
> Each hex digit is four bits.

#### Q2: Hex AB in decimal?

`171`

> [!NOTE]
> **Explanation:**  
> 10 times 16 plus 11.

#### Q3: FFFFFF as one decimal number, rounded in millions?

`17`

> [!NOTE]
> **Explanation:**  
> It equals 16,777,215.

---

## JavaScript: Simple Demo

### Task 2

#### Q1: Keyword that declares a variable?

`let`

> [!NOTE]
> **Explanation:**  
> `let` can be reassigned.

#### Q2: Keyword that declares a constant?

`const`

> [!NOTE]
> **Explanation:**  
> `const` cannot be reassigned.

#### Q3: Method that prints to the screen?

`console.log()`

> [!NOTE]
> **Explanation:**  
> Writes to the console.

### Task 3

#### Q1: Method that converts input to a number?

`parseInt()`

> [!NOTE]
> **Explanation:**  
> Input arrives as text.

### Task 4

#### Q1: Output for a guess of 15?

`Too high, try again.`

> [!NOTE]
> **Explanation:**  
> Higher than the secret.

#### Q2: Output for a guess of 35?

`That number is out of range. Try again.`

> [!NOTE]
> **Explanation:**  
> Outside the allowed range.

### Task 5

#### Q1: Loop used in the task?

`while`

> [!NOTE]
> **Explanation:**  
> Repeats while the guess is wrong.

#### Q2: Variable counting wrong guesses?

`tries`

> [!NOTE]
> **Explanation:**  
> Increased on each attempt.

#### Q3: How is not equal written?

`!==`

> [!NOTE]
> **Explanation:**  
> Strict inequality also compares type.

---

## Python: Simple Demo

### Task 2

#### Q1: Function that prints text?

`print()`

> [!NOTE]
> **Explanation:**  
> Writes to the screen.

#### Q2: Function that converts input to an integer?

`int()`

> [!NOTE]
> **Explanation:**  
> Input arrives as text.

### Task 3

#### Q1: Python for else if?

`elif`

> [!NOTE]
> **Explanation:**  
> `elif` adds another condition.

#### Q2: Output for an input of 50?

`That number is out of range. Try again.`

> [!NOTE]
> **Explanation:**  
> Outside the allowed range.

### Task 4

#### Q1: Type of loop used?

`while`

> [!NOTE]
> **Explanation:**  
> Repeats until the guess is right.

#### Q2: Message for success in three tries?

`You got it in 3 tries!`

> [!NOTE]
> **Explanation:**  
> Includes the attempt count.
