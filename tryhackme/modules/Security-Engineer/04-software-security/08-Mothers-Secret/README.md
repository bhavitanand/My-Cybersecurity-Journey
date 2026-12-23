<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-08-mothers-secret.svg" alt="Mother&#x27;s Secret banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Mother's Secret

**Path:** Security Engineer  
**Module Type:** Challenge (Code Analysis)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/codeanalysis"><img src="https://cdn-images.tryhackme.com/room-icons/2e9eabce2b052b3da2df535ff2636225.png" width="110" alt="Mother&#x27;s Secret room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/codeanalysis"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A short challenge applying **SAST and DAST thinking** to a themed web application, "Mother," to uncover a hidden secret.

It covers:

- Limited-role access and alternate routes
- Reviewing provided source files for hints
- Finding and reading a protected file

> Read access does not mean the **intended** access

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Mother's Secrets | Full challenge | ✔ |

---

# Key Concepts Covered

- Enumerating endpoints from provided code
- Using discovered values together to unlock further access

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Provided source code")
    n1("Find endpoints")
    n2("Collect values")
    n3("Chain them")
    n4("Unlock data")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Mother's Secrets!

**Room Objective:**  
Find alternate routes into a restricted system.

---

### Key Learning

- A code review challenge: read the routes, then test them
- Code shows which endpoints and parameters exist
- Small flaws can be combined

---

Starting with only read access, the challenge works by reviewing the provided source files for the server's routes, noticing an emergency override value and a special order number mentioned in the code or responses, and using them together in the right order to reach higher-privileged routes and ultimately a path serving a secrets file directly.

---

### Q1: What is the number of the emergency command override?

`100375`

> [!NOTE]
> **Explanation:**  
> Found in the provided code and responses.

---

### Q2: What is the special order number?

`937`

> [!NOTE]
> **Explanation:**  
> Found while exploring the unlocked routes.

---

### Q3: What is the hidden flag in the Nostromo route?

`Flag{X3n0M0Rph}`

> [!NOTE]
> **Explanation:**  
> Returned once the route was reached in the right sequence.

---

### Q4: What is the name of the Science Officer with permissions?

`Ash`

> [!NOTE]
> **Explanation:**  
> Revealed by one of the unlocked responses.

---

### Q5: What are the contents of the classified "Flag" box?

`THM_FLAG{0RD3R_937}`

> [!NOTE]
> **Explanation:**  
> Returned once the special order was used correctly.

---

### Q6: Where is Mother's secret?

`/opt/m0th3r`

> [!NOTE]
> **Explanation:**  
> The path revealed by the unlocked responses.

---

### Q7: What is Mother's secret?

`Flag{Ensure_return_of_organism_meow_meow!}`

> [!NOTE]
> **Explanation:**  
> Read directly from the file once that path was reached.

---

### Insight

> [!TIP]
> The source code handed to you is the map; the application's own responses are the directions

---

### Common Struggles

> [!WARNING]
> - Missing that two separate hints had to be combined
> - Stopping after the first unlocked route instead of continuing to the file

---

# Tools / Technologies Introduced

- Browser developer tools
- Provided server source files

---

# Mother's Secret Cheat Sheet

| Step | Unlocks |
|------|---------|
| Review source | Routes and hidden values |
| Emergency override | Restricted route |
| Special order | Deeper access |
| Combine both | Secrets file |

---

# Reflection

A low-privilege role plus a careful read of the code was enough; nothing here needed exploiting a software bug.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Static hints embedded in client-accessible code or files are a common real-world mistake worth checking for in any review
