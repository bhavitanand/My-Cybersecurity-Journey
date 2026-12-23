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

---

# Room Questions and Answers

## DNS in Detail

### Task 1

#### Q1: What does DNS stand for?

`Domain Name System`

> [!NOTE]
> **Explanation:**  
> It turns names into addresses.

### Task 2

#### Q1: Maximum length of a subdomain?

`63`

> [!NOTE]
> **Explanation:**  
> Each label is limited to 63 characters.

#### Q2: Character not allowed in a subdomain?

`_`

> [!NOTE]
> **Explanation:**  
> Underscores are not allowed in hostnames.

#### Q3: Maximum length of a domain name?

`253`

> [!NOTE]
> **Explanation:**  
> 253 characters in total.

#### Q4: Type of TLD is `.co.uk`?

`ccTLD`

> [!NOTE]
> **Explanation:**  
> A country code TLD.

### Task 3

#### Q1: Record that says where to send email?

`MX`

> [!NOTE]
> **Explanation:**  
> MX records point to mail servers.

#### Q2: Record for IPv6 addresses?

`AAAA`

> [!NOTE]
> **Explanation:**  
> AAAA.

### Task 4

#### Q1: Field that sets how long a record is cached?

`TTL`

> [!NOTE]
> **Explanation:**  
> Time to live.

### Task 5

#### Q1: CNAME of `shop.website.thm`?

`shops.myshopify.com`

> [!NOTE]
> **Explanation:**  
> Returned by a CNAME lookup.

#### Q2: TXT record of `website.thm`?

`THM{7012BBA60997F35A9516C2E16D2944FF}`

> [!NOTE]
> **Explanation:**  
> Returned by a TXT lookup.

#### Q3: Priority of the MX record?

`30`

> [!NOTE]
> **Explanation:**  
> Lower numbers are tried first.

#### Q4: A record of `www.website.thm`?

`10.10.10.10`

> [!NOTE]
> **Explanation:**  
> Returned by an A lookup.

---

## How Websites Work

### Task 2

#### Q2: Text revealed by fixing the broken image?

`HTMLHERO`

> [!NOTE]
> **Explanation:**  
> Correct the image tag in the HTML.

#### Q3: Text shown after adding the dog image?

`DOGHTML`

> [!NOTE]
> **Explanation:**  
> Add an `img` tag pointing at the file.

### Task 3

#### Q1: Text from changing the demo element with JavaScript?

`JSISFUN`

> [!NOTE]
> **Explanation:**  
> Set the element's content from a script.

### Task 4

#### Q1: Password hidden in the source code?

`testpasswd`

> [!NOTE]
> **Explanation:**  
> Anything in page source is public.

### Task 5

#### Q1: Flag from injecting a link?

`HTML_INJ3CTI0N`

> [!NOTE]
> **Explanation:**  
> Unsanitised input lets HTML be injected.

---

## HTTP in Detail

### Task 1

#### Q1: What does HTTP stand for?

`HyperText Transfer Protocol`

> [!NOTE]
> **Explanation:**  
> The protocol for web requests and responses.

#### Q2: What does the S in HTTPS stand for?

`secure`

> [!NOTE]
> **Explanation:**  
> Traffic is protected with TLS.

#### Q3: Flag from the faulty page?

`THM{INVALID_HTTP_CERT}`

> [!NOTE]
> **Explanation:**  
> Found by clicking the certificate problem.

### Task 3

#### Q1: Method to create a user account?

`POST`

> [!NOTE]
> **Explanation:**  
> POST submits new data.

#### Q2: Method to update an email address?

`PUT`

> [!NOTE]
> **Explanation:**  
> PUT updates data.

#### Q4: Method to view a news article?

`GET`

> [!NOTE]
> **Explanation:**  
> GET retrieves data.

### Task 4

#### Q1: Status code for a newly created resource?

`201`

> [!NOTE]
> **Explanation:**  
> 201 Created.

#### Q2: Status code for a missing page?

`404`

> [!NOTE]
> **Explanation:**  
> 404 Not Found.

#### Q3: Status code when the server cannot reach its database?

`503`

> [!NOTE]
> **Explanation:**  
> 503 Service Unavailable.

#### Q4: Status code for editing without logging in?

`401`

> [!NOTE]
> **Explanation:**  
> 401 Not Authorised.

### Task 7

#### Q1: Flag for a GET request to `/room`?

`THM{YOU'RE_IN_THE_ROOM}`

> [!NOTE]
> **Explanation:**  
> Sent with the request emulator.

#### Q2: Flag for `/blog` with `id` set to 1?

`THM{YOU_FOUND_THE_BLOG}`

> [!NOTE]
> **Explanation:**  
> The parameter goes in the query string.

#### Q3: Flag for deleting user 1?

`THM{USER_IS_DELETED}`

> [!NOTE]
> **Explanation:**  
> A DELETE request to the user path.

#### Q4: Flag for updating user 2 to admin?

`THM{USER_HAS_UPDATED}`

> [!NOTE]
> **Explanation:**  
> A PUT request with a body parameter.

#### Q5: Flag for the login request?

`THM{HTTP_REQUEST_MASTER}`

> [!NOTE]
> **Explanation:**  
> A POST request with a username and password.

---

## Putting it all together

### Task 2

#### Q1: What hosts static files closer to visitors?

`CDN`

> [!NOTE]
> **Explanation:**  
> A content delivery network.

#### Q2: How does a load balancer check a host is alive?

`health check`

> [!NOTE]
> **Explanation:**  
> Regular health checks.

#### Q3: What helps protect a website from attacks?

`WAF`

> [!NOTE]
> **Explanation:**  
> A web application firewall.

### Task 3

#### Q1: What lets one web server host many sites?

`Virtual Hosts`

> [!NOTE]
> **Explanation:**  
> Virtual hosts.

#### Q2: Name for content that can change?

`Dynamic`

> [!NOTE]
> **Explanation:**  
> Dynamic content is built on request.

#### Q3: Can the client see backend code? (Yay/Nay)

`Nay`

> [!NOTE]
> **Explanation:**  
> Only the output reaches the browser.

### Task 4

#### Q1: Flag from ordering the request journey?

`THM{YOU_GOT_THE_ORDER}`

> [!NOTE]
> **Explanation:**  
> Awarded for the correct order.
