<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-08-web-hacking-01-web-application-basics.svg" alt="Web Application Basics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Web Application Basics

**Path:** Web Hacking  
**Module Type:** Theory + Practical (Fundamentals)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/webapplicationbasics"><img src="https://cdn-images.tryhackme.com/room-icons/webapplicationbasics-1785241454064.png" width="110" alt="Web Application Basics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/webapplicationbasics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces the **fundamentals of how web applications work**, focusing on:

- Client ↔ Server interaction  
- URL structure and components  
- HTTP request and response lifecycle  
- Request methods, headers, and bodies  
- Response codes and headers  
- Security headers and their role in defense  

It forms the **base layer for web security**, required before learning:
- Burp Suite  
- Web exploitation (XSS, SQLi, etc.)  

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Overview of web apps | ✔ |
| 2 | Web Application Overview | Frontend vs Backend | ✔ |
| 3 | URL | Structure & components | ✔ |
| 4 | HTTP Messages | Request/Response basics | ✔ |
| 5 | Request Line & Methods | HTTP methods & usage | ✔ |
| 6 | Request Headers & Body | Data transmission | ✔ |
| 7 | Response Codes | Status handling | ✔ |
| 8 | Response Headers | Server responses | ✔ |
| 9 | Security Headers | Defensive controls | ✔ |
| 10 | Practical | HTTP interaction | ✔ |
| 11 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered (Module-Level)

- Web application architecture (Frontend / Backend)
- HTTP protocol fundamentals
- URL anatomy & attack surface
- HTTP methods (GET, POST, etc.)
- Request & response structure
- Headers as control mechanisms
- Status codes interpretation
- Security headers (CSP, HSTS, etc.)

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Browser")
    n1("HTTP request")
    n2("Web server")
    n3("Application")
    n4("Database")
    n5("HTTP response")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n5 --> n0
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
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Web Application Basics))
    Introduction
      Overview of web apps
    Web Application Overview
      Frontend vs Backend
    URL
      Structure & components
    HTTP Messages
      Request/Response basics
    Request Line & Methods
      HTTP methods & usage
    Request Headers & Body
      Data transmission
    Response Codes
      Status handling
    Response Headers
      Server responses
    Security Headers
      Defensive controls
    Practical
      HTTP interaction
    Conclusion
      Wrap-up
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Web Application Overview

**Room Objective:**  
Understand how web applications are structured.

---

### Key Learning

- Frontend:
  - HTML → structure  
  - CSS → styling  
  - JavaScript → logic  

- Backend:
  - Web Server → handles requests  
  - Database → stores data  
  - Infrastructure → supports operations  
  - WAF → filters malicious traffic  

---

### Q1: Which component hosts web applications?

web server

> [!NOTE]
> **Explanation:**  
> The web server processes incoming HTTP requests and serves content.

---

### Q2: Tool used to access web apps?

web browser

> [!NOTE]
> **Explanation:**  
> Acts as the client that sends requests and renders responses.

---

### Q3: Security filtering layer?

web application firewall

> [!NOTE]
> **Explanation:**  
> WAF blocks malicious traffic like SQLi/XSS before reaching server.

---

### Common Struggles

> [!WARNING]
> - Mixing frontend vs backend roles  
> - Ignoring backend attack surface  
> - Not understanding WAF importance  

---

## Task 3: Uniform Resource Locator (URL)

**Room Objective:**  
Understand structure and components of a URL.

---

### Key Learning

URL Components:
- Scheme (HTTP/HTTPS)
- Host (domain)
- Port
- Path
- Query String
- Fragment

---

### Q1: Secure protocol?

HTTPS

> [!NOTE]
> **Explanation:**  
> Encrypts communication using TLS → prevents interception.

---

### Q2: Fake domain attack?

Typosquatting

> [!NOTE]
> **Explanation:**  
> Attackers exploit similar-looking domains for phishing.

---

### Q3: Input data part of URL?

Query String

> [!NOTE]
> **Explanation:**  
> User-controlled input → major injection point.

---

### Common Struggles

> [!WARNING]
> - Ignoring URL as attack surface  
> - Not recognizing query manipulation risks  
> - Missing phishing indicators  

---

## Task 4: HTTP Messages

**Room Objective:**  
Understand structure of HTTP communication.

---

### Key Learning

HTTP Message Structure:
- Start Line  
- Headers  
- Empty Line  
- Body  

Types:
- Request (client → server)  
- Response (server → client)  

---

### Q1: Server returns?

HTTP response

> [!NOTE]
> **Explanation:**  
> Response contains requested data or error status.

---

### Q2: What separates headers and body?

Empty Line

> [!NOTE]
> **Explanation:**  
> Critical delimiter in HTTP parsing.

---

### Common Struggles

> [!WARNING]
> - Confusing request vs response  
> - Ignoring structure importance  
> - Not visualizing packet flow  

---

## Task 5: HTTP Request Line & Methods

**Room Objective:**  
Understand request structure and methods.

---

### Key Learning

Request Line:

METHOD /path HTTP/version

---

### Common Methods

| Method | Purpose | Risk |
|-------|--------|------|
| GET | Fetch data | Info leakage |
| POST | Send data | Injection |
| PUT | Update data | Unauthorized modification |
| DELETE | Remove data | Data loss |

---

### Q1: Most used HTTP version?

HTTP/1.1

> [!NOTE]
> **Explanation:**  
> Introduced persistent connections → widely adopted.

---

### Q2: Method to check allowed operations?

OPTIONS

> [!NOTE]
> **Explanation:**  
> Used for enumeration of allowed methods.

---

### Q3: Resource identifier?

URL Path

> [!NOTE]
> **Explanation:**  
> Specifies exact endpoint on server.

---

### Common Struggles

> [!WARNING]
> - Treating methods as harmless  
> - Ignoring method-based vulnerabilities  
> - Not understanding enumeration via OPTIONS  

---

## Task 6: HTTP Request Headers & Body

**Room Objective:**  
Understand metadata and data transmission.

---

### Key Learning

Important Headers:
- Host  
- User-Agent  
- Cookie  
- Content-Type  

Body Formats:
- URL Encoded  
- JSON  
- XML  
- Form Data  

---

### Q1: Domain header?

Host

> [!NOTE]
> **Explanation:**  
> Defines target server for request.

---

### Q2: Default form encoding?

application/x-www-form-urlencoded

> [!NOTE]
> **Explanation:**  
> Encodes data as key=value pairs.

---

### Q3: Where metadata exists?

Request Headers

> [!NOTE]
> **Explanation:**  
> Headers guide how request is processed.

---

### Common Struggles

> [!WARNING]
> - Ignoring headers during analysis  
> - Not understanding encoding formats  
> - Missing cookie importance  

---

## Task 7: HTTP Response Codes

**Room Objective:**  
Understand server response behavior.

---

### Key Learning

Status Code Categories:

| Range | Meaning |
|------|--------|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

---

### Q1: Contains version + code?

Status Line

> [!NOTE]
> **Explanation:**  
> First line defines outcome of request.

---

### Q2: Server failure category?

Server Error Responses

> [!NOTE]
> **Explanation:**  
> 5xx → server-side issues.

---

### Q3: Not found code?

404

> [!NOTE]
> **Explanation:**  
> Resource does not exist.

---

### Common Struggles

> [!WARNING]
> - Memorizing without understanding  
> - Ignoring status codes in debugging  
> - Not linking codes to attack detection  

---

## Task 8: HTTP Response Headers

**Room Objective:**  
Understand server-side metadata.

---

### Key Learning

Important Headers:
- Content-Type  
- Server  
- Set-Cookie  
- Cache-Control  

---

### Q1: Header leaking server info?

Server

> [!NOTE]
> **Explanation:**  
> Reveals backend tech → useful for attackers.

---

### Q2: HTTPS-only cookie flag?

Secure

> [!NOTE]
> **Explanation:**  
> Prevents transmission over HTTP.

---

### Q3: JS-restricted cookie flag?

HttpOnly

> [!NOTE]
> **Explanation:**  
> Prevents access via JavaScript → XSS mitigation.

---

### Common Struggles

> [!WARNING]
> - Ignoring response headers  
> - Not recognizing info leakage  
> - Missing cookie security flags  

---

## Task 9: Security Headers

**Room Objective:**  
Understand defensive mechanisms.

---

### Key Learning

Important Headers:
- CSP → controls resource loading  
- HSTS → forces HTTPS  
- X-Content-Type-Options → prevents MIME sniffing  
- Referrer-Policy → controls referrer data  

---

### Q1: CSP directive for scripts?

script-src

> [!NOTE]
> **Explanation:**  
> Defines allowed script sources.

---

### Q2: HSTS directive for subdomains?

includeSubDomains

> [!NOTE]
> **Explanation:**  
> Applies HTTPS enforcement across subdomains.

---

### Q3: Prevent MIME sniffing?

nosniff

> [!NOTE]
> **Explanation:**  
> Forces browser to respect declared content type.

---

### Common Struggles

> [!WARNING]
> - Not understanding header impact  
> - Ignoring misconfigurations  
> - Treating headers as optional  

---

## Task 10: Practical HTTP Requests

**Room Objective:**  
Apply HTTP methods in practice.

---

### Q1: GET /api/users

THM{YOU_HAVE_JUST_FOUND_THE_USER_LIST}

> [!NOTE]
> **Explanation:**  
> GET request retrieves data from server.

---

### Q2: POST update user

THM{YOU_HAVE_MODIFIED_THE_USER_DATA}

> [!NOTE]
> **Explanation:**  
> POST modifies server-side data.

---

### Q3: DELETE user

THM{YOU_HAVE_JUST_DELETED_A_USER}

> [!NOTE]
> **Explanation:**  
> DELETE removes resource.

---

### Common Struggles

> [!WARNING]
> - Not mapping methods to actions  
> - Confusion between POST vs PUT  
> - Not understanding API interaction  

---

# Tools / Technologies Used in This Module

- Web Browser  
- HTTP Protocol  
- Basic API interaction  

---

# Commands, Syntax & Patterns to Remember

HTTP Request Format

METHOD /path HTTP/version

Headers

Host: example.com  
User-Agent: Mozilla/5.0  

Common Methods

GET  
POST  
PUT  
DELETE  
OPTIONS  

---

# Reflection

This module builds the **foundation of web security**.

Key takeaways:

- Every web interaction = HTTP request  
- Every input = potential attack vector  
- Headers = control layer (and attack surface)  
- Security headers = first line of defense  

This is directly relevant for:

- SOC (log analysis of HTTP traffic)  
- DFIR (understanding attacker requests)  
- Web pentesting (Burp Suite, injections)
