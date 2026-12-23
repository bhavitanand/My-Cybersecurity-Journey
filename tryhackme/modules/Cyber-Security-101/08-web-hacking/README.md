<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-08-web-hacking.svg" alt="Web Hacking (Module 08) banner" width="100%">
</p>
<!-- /viz:banner -->

# Web Hacking (Module 08)

This module builds foundational knowledge of **web application security**, covering how web apps function, how client-side and backend logic works, and how attackers exploit weaknesses using real tools like Burp Suite.

It focuses on understanding:
- Web communication (HTTP/HTTPS)
- Client-side scripting (JavaScript)
- Backend databases (SQL)
- Traffic interception and manipulation

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/webapplicationbasics"><img src="https://cdn-images.tryhackme.com/room-icons/webapplicationbasics-1785241454064.png" width="56" alt="Web Application Basics" title="Web Application Basics"></a>
  <a href="https://tryhackme.com/room/javascriptessentials"><img src="https://cdn-images.tryhackme.com/room-icons/javascriptessentials-1785241446451.png" width="56" alt="JavaScript Essentials" title="JavaScript Essentials"></a>
  <a href="https://tryhackme.com/room/sqlfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/sqlfundamentals-1785241453087.png" width="56" alt="SQL Fundamentals" title="SQL Fundamentals"></a>
  <a href="https://tryhackme.com/room/burpsuitebasics"><img src="https://cdn-images.tryhackme.com/room-icons/burpsuitebasics-1785241443798.png" width="56" alt="Burp Suite: The Basics" title="Burp Suite: The Basics"></a>
</p>
<!-- /viz:icons -->

---

# Module Structure

### 01 — Web Application Basics  
→ [`01-Web-Application-Basics`](./01-Web-Application-Basics)

Covers how web applications work, including **HTTP requests/responses, methods, headers, status codes, and URLs** — forming the foundation for all web-based attacks.

---

### 02 — JavaScript Essentials  
→ [`02-Javascript-Essentials`](./02-Javascript-Essentials)

Introduces **client-side scripting**, how JavaScript interacts with HTML, and how attackers abuse features like **dialogs, control flow, and client-side validation**.

---

### 03 — SQL Fundamentals  
→ [`03-SQL-Fundamentals`](./03-SQL-Fundamentals)

Builds understanding of **databases and SQL queries**, including CRUD operations, filtering, and functions — essential for understanding **SQL Injection and backend data flow**.

---

### 04 — Burp Suite: The Basics  
→ [`04-Burp-Suite-The-Basics`](./04-Burp-Suite-The-Basics)

Introduces **Burp Suite**, the industry-standard web testing tool, focusing on **proxying, intercepting traffic, modifying requests, and basic attack workflows (e.g., XSS)**.

---

# Key Skills Developed

- Understanding web architecture  
- Interpreting HTTP traffic  
- Identifying client-side vs server-side logic  
- Working with databases and queries  
- Intercepting and modifying web requests  
- Recognizing common web vulnerabilities  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Web Application Basics")
    n1("JavaScript Essentials")
    n2("SQL Fundamentals")
    n3("Burp Suite — The Basics")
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
<!-- /viz:diagram -->
