<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-pre-security-legacy-03-how-the-web-works.svg" alt="How The Web Works banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: How The Web Works

**Path:** Pre Security (Legacy)  
**Module Type:** Theory + Light Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/howwebsiteswork"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image11.png" width="56" alt="How Websites Work" title="How Websites Work"></a>
  <a href="https://tryhackme.com/room/puttingitalltogether"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image12.png" width="56" alt="Putting it all together" title="Putting it all together"></a>
  <a href="https://tryhackme.com/room/dnsindetail"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image9.png" width="56" alt="DNS in Detail" title="DNS in Detail"></a>
  <a href="https://tryhackme.com/room/httpindetail"><img src="https://cdn-images.tryhackme.com/room-icons/presec-room-image10.png" width="56" alt="HTTP in Detail" title="HTTP in Detail"></a>
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((How The Web Works))
    DNS in Detail
      Domain Resolution
    HTTP in Detail
      Web Protocol
    How Websites Work
      Web Architecture
    Putting it all together
      Web Communication Flow
```

---
<!-- /viz:diagram -->

# Room Notes & Key Learnings

---

## DNS in Detail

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

## HTTP in Detail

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

## How Websites Work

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

## Putting It All Together

Full request flow:

1. User enters domain
2. DNS resolves IP
3. TCP handshake occurs
4. HTTP request sent
5. Server processes request
6. Response returned
7. Browser renders page

Understanding this complete lifecycle is critical for analyzing web-based attacks.
