# TryHackMe Module: How The Web Works

**Path:** Pre Security (Legacy)  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

## Summary

This module follows a web request end to end: DNS resolution, HTTP mechanics, the frontend/backend split, and how the pieces fit together.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|-------|-----------|---------------|--------|
| 1 | DNS in Detail | Domain Resolution | ✔ |
| 2 | HTTP in Detail | Web Protocol | ✔ |
| 3 | How Websites Work | Web Architecture | ✔ |
| 4 | Putting it all together | Web Communication Flow | ✔ |

---

# Room Notes & Key Learnings

---

## 🔹 DNS in Detail

### DNS Purpose

Translate domain names into IP addresses.

Example:
example.com → 93.184.216.34

### DNS Record Types

- A – IPv4 address
- AAAA – IPv6 address
- MX – Mail exchange
- CNAME – Canonical name
- TXT – Text record (often used for verification or abused for exfiltration)

### Recursive vs Authoritative

Recursive resolver:
- Queries other DNS servers.

Authoritative server:
- Holds official domain records.

### TTL (Time To Live)

Determines how long DNS responses are cached.

Security relevance:
- Fast-flux malware infrastructure
- Data exfiltration via TXT records
- Domain Generation Algorithms (DGA)

---

## 🔹 HTTP in Detail

### HTTP Structure

Request:

GET /index.html HTTP/1.1
Host: example.com
User-Agent: browser

Response:

HTTP/1.1 200 OK
Content-Type: text/html

### HTTP Methods

- GET – Retrieve data
- POST – Submit data
- PUT – Update data
- DELETE – Remove data

### Status Codes

- 200 – OK
- 301/302 – Redirect
- 401 – Unauthorized
- 403 – Forbidden
- 404 – Not Found
- 500 – Internal Server Error
- 503 – Service Unavailable

### Headers

- Host
- User-Agent
- Cookie
- Set-Cookie
- Content-Type
- Content-Length

HTTP is stateless. Sessions rely on cookies.

---

## 🔹 How Websites Work

### Frontend

- HTML
- CSS
- JavaScript

### Backend

- PHP
- Python
- Node.js
- Database (SQL)

### Supporting Infrastructure

- Load balancers
- CDN (Content Delivery Network)
- WAF (Web Application Firewall)

Security exposure areas:

- Input validation flaws
- Authentication logic
- Misconfigured headers
- Sensitive data exposure

---

## 🔹 Putting It All Together

Full request flow:

1. User enters domain
2. DNS resolves IP
3. TCP handshake occurs
4. HTTP request sent
5. Server processes request
6. Response returned
7. Browser renders page

Understanding this complete lifecycle is critical for analyzing web-based attacks.
