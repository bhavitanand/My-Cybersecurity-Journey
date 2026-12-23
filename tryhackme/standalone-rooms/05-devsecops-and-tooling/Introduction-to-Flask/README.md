<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-introduction-to-flask.svg" alt="Introduction to Flask banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Introduction to Flask

**Path:** Stand-alone room (Python web development and security)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/flask"><img src="https://cdn-images.tryhackme.com/room-icons/7189d9e0b1ec48e6e750491cf4dd10df.jpeg" width="110" alt="Introduction to Flask room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/flask"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Building a small Flask application (setup, routes, methods, templates, uploads) and then seeing how one coding mistake turns the template engine into a server-side injection point. Payload strings are not reproduced here.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-2 | Introduction, installation | Setup | ✔ |
| 3 | Routing | URLs | ✔ |
| 4 | Methods and templates | GET, POST | ✔ |
| 5 | File upload | request.files | ✔ |
| 6 | Flask injection | SSTI | ✔ |
| 7 | References | Close | ✔ |

---

# Key Concepts Covered (Module-Level)

- Microframework and virtual environments
- Routes and HTTP methods
- Jinja2 templates
- Server-Side Template Injection

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Request")
    n1("Route")
    n2("View function")
    n3("Jinja2 template")
    n4("Response")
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
  root((Introduction to Flask))
    Introduction, installation
      Setup
    Routing
      URLs
    Methods and templates
      GET, POST
    File upload
      request.files
    Flask injection
      SSTI
    References
      Close
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Tasks 1-2: Introduction and Installation

### Key Learning

Flask is a small framework extended by libraries. Create a virtual environment per project, set `FLASK_APP`, then `flask run` (add `--host=0.0.0.0` to expose it on the network).

---

### Why a Security Learner Meets Flask

It is quick to build with and common in small tools and services, so knowing how it handles requests helps both when writing a utility and when assessing one. "Microframework" means database access and form handling come from extensions.

---

### What a Microframework Leaves Out

There is no built-in database layer or form validation; extensions provide these, along with upload handling and authentication. Anything left out, including validation, is the developer's responsibility.

---

### Local or Public

`flask run` serves the local machine, while adding the host option makes it reachable on the network. That one option changes who can attack it.

---

### Q1: Variable to set to run Flask?

FLASK_APP

---

## Task 3: Syntax and Routing

### Key Learning

`@app.route` maps a URL to a function.

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello"
```

---

### Dynamic Routes

The same decorator can define several pages and variable URLs, and each route is a piece of attack surface worth listing.

---

### Q1: Default port?

5000

### Q2: Can it be changed?

yay

---

## Task 4: Methods and Templates

### Key Learning

Routes answer GET by default; `methods=` adds POST. `render_template` renders HTML files.

---

### Methods Matter

A route that should only accept submissions should say so, and different methods can be handled by different functions.

---

### Templates

Rendering an HTML file keeps page layout apart from program logic.

---

### Q1: Does Flask support POST?

yay

### Q2: Markup language for templates?

HTML

---

## Task 5: File Upload

### Key Learning

Files arrive in `request.files` and are saved with `save()`. The form needs `enctype="multipart/form-data"`. In real applications also validate type and size, sanitise names and store outside the web root.

---

### Handling the File Object

Each uploaded file behaves like a normal file object with a save method, and the chosen destination is up to the code.

---

### Q1: Awesome

No answer needed.

---

## Task 6: Flask Injection

### Key Learning

Jinja2 evaluates expressions in double curly braces. If user input is concatenated **into the template source**, the user's text is evaluated on the server, which can expose objects, read files or lead to remote code execution. Passing input as a **template variable** keeps it as data.

| Unsafe | Safe |
|--------|------|
| Building the template string from input | Fixed template, input passed as a parameter |

---

### How the Demonstration Escalated

First the injected expression displayed a hidden object attribute, then it called a function that read files from the server. The same root cause can reach remote code execution.

---

### Why It Happens

Jinja2 treats text in its delimiters as expressions. When the page source itself is assembled from user input, the engine cannot tell the developer's expressions from the visitor's.

---

### Q1: Contents of /home/flask/flag.txt?

THM{flask_1njected}

### Insight

> [!TIP]
> The task text describes the fix in terms of quoting, but what matters is that user input never becomes part of the template that gets rendered.

### Common Struggles

> [!WARNING]
> - Confusing this with client-side script injection; SSTI runs on the server

---

## Task 7: References

### Q1: See you next room

No answer needed.

---

# Tools / Technologies Introduced

- Flask, Jinja2, venv, pip

---

# Cheat Sheet

```bash
python3 -m venv venv
export FLASK_APP=app.py
flask run
```

---

# Reflection

Same lesson as SQL injection: keep code and data separate.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Template delimiters in request parameters are worth alerting on
> - Do not run debug servers exposed to a network
