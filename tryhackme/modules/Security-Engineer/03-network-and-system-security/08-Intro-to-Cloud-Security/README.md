<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-08-intro-to-cloud-security.svg" alt="Intro to Cloud Security banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Cloud Security

**Path:** Security Engineer  
**Module Type:** Concept (Cloud Models and AWS Controls)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introductiontocloudsecurityc6"><img src="https://cdn-images.tryhackme.com/room-icons/2d08277a6c26c5d0976de96d0448ea28.png" width="110" alt="Intro to Cloud Security room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introductiontocloudsecurityc6"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers cloud service and deployment models, their risks and the controls used to secure them, with **AWS** examples.

It covers:

- IaaS, PaaS, SaaS and deployment models
- Data classification and lifecycle
- IAM and policies
- Security groups, NACLs and storage encryption
- Disaster recovery, logging and patching

> The provider secures the cloud; what you put in it is still **yours** to secure

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Architectural Concepts | Service and deployment models | ✔ |
| 3 | Cloud Security Concepts | Data lifecycle | ✔ |
| 4 | Deployment Model Risks | Private, public, community | ✔ |
| 5 | Access Management | Identities and IAM | ✔ |
| 6 | Policies | Granting and denying | ✔ |
| 7 | Network Management | Security groups and NACLs | ✔ |
| 8 | Storage Management | Encryption | ✔ |
| 9 | Additional Concepts | DR, logging, patching | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Shared responsibility
- Protect data in every lifecycle phase
- Deny by default
- Recovery options trade cost for speed

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Provider secures the cloud")
    n1("Shared responsibility")
    n2("Customer secures what is in it")
    n3("Data lifecycle protection")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to Cloud Security))
    Introduction
      Objectives
    Architectural Concepts
      Service and deployment models
    Cloud Security Concepts
      Data lifecycle
    Deployment Model Risks
      Private, public, community
    Access Management
      Identities and IAM
    Policies
      Granting and denying
    Network Management
      Security groups and NACLs
    Storage Management
      Encryption
    Additional Concepts
      DR, logging, patching
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Architectural Concepts of Cloud

**Room Objective:**  
Learn the service and deployment models.

---

### Key Learning

- Public, private, community and hybrid deployment models
- Public clouds are shared, private ones dedicated
- Hybrid mixes the two

---

Cloud is computing delivered over the internet and paid for as used: scalable, simple, cost effective and automated.

| Model | Provider manages | Customer manages |
|-------|------------------|------------------|
| IaaS | Data centre and hardware | OS, software, data |
| PaaS | Plus the OS and platform | Applications and data |
| SaaS | The whole application | Use, accounts and data |

Deployment can be **public** (shared hardware), **private** (one customer), **hybrid** (both) or **community**.

---

### Why organisations move

| Characteristic | What it gives |
|---------------|---------------|
| Scalability | Resources go up or down with need |
| Simplicity | Little configuration to start |
| Cost effectiveness | Pay as you go, no up front hardware |
| Automation | Less human administration |

Four terms recur: **virtualisation** shares resources among customers, **compute** is processing power, **storage** is logical pools of physical disks on the provider's premises and **networking** is the connectivity the provider supplies. A typical hybrid split keeps confidential production data private and does testing in public, so testing cannot crash production.

---

### Q1: In Infrastructure as a Service, what will be deployed by the vendor (Hardware or Software)?

`Hardware`

> [!NOTE]
> **Explanation:**  
> The customer installs and manages the software.

---

### Q2: What is the type of cloud dedicated to a single customer called?

`Private`

> [!NOTE]
> **Explanation:**  
> Its resources are not shared.

---

### Insight

> [!TIP]
> The model decides what you can control

---

### Common Struggles

> [!WARNING]
> - Mixing deployment models with service models

---

## Task 3: Cloud Security Concepts

**Room Objective:**  
Protect data through its lifecycle.

---

### Key Learning

- Data has a lifecycle, starting at creation
- Data is created, stored, used, shared, archived and destroyed
- Encryption protects it at rest and in transit

---

Classify data as confidential, internal or public, then protect each phase:

| Phase | Controls |
|-------|----------|
| Create | Owner, classification, TLS |
| Store | Encryption at rest, backups |
| Use | Authentication, restricted permissions, tenant isolation |
| Share | Data loss prevention, jurisdiction |
| Archive | Encryption, physical security, location |
| Destroy | Secure deletion, **crypto shredding** (destroy the key) |

Common issues: confidentiality, virtualisation isolation, insecure APIs, malicious insiders, account hijacking and weak access control.

---

### The three data classes

| Class | If exposed |
|------|-----------|
| Confidential | Serious damage, includes personal data |
| Internal | Moderate harm to the company |
| Public | No consequence; it is meant to be seen |

Classification comes first because it decides which controls apply. Data has to be decrypted to be used, which is why the use phase leans on secure authentication, strict permissions and isolation between tenants.

---

### Q1: What is the first phase in the cloud data lifecycle?

`Create`

> [!NOTE]
> **Explanation:**  
> Data is classified and given an owner there.

---

### Q2: What is the flag after completing the exercise?

`THM{CLOUD_11101}`

> [!NOTE]
> **Explanation:**  
> Shown after the static site exercise.

---

### Insight

> [!TIP]
> Protection has to follow data through every stage

---

### Common Struggles

> [!WARNING]
> - Protecting storage but not deletion

---

## Task 4: Cloud Security Risks Concerning Deployment Models

**Room Objective:**  
Match risks to models.

---

### Key Learning

- Shared infrastructure brings shared risks
- Multi tenancy and loss of direct control are key concerns
- Check where data physically resides

---

- **Private:** insiders at the provider, natural disasters, external attacks
- **Public:** vendor lock-in, sharing a provider with competitors, privilege escalation across tenants
- **Community:** one weak member affects others, and baselines and policy are hard to enforce

---

Two more public cloud risks the room names: the provider may also serve a **competitor**, and a user who illegitimately gains administrative access may reach devices processing **other customers' data**. Private cloud customers still have no control over the provider's data centre or administrators.

---

### Q1: In which cloud model does the customer become the hostage of cloud providers (vendor locked in)?

`Public`

> [!NOTE]
> **Explanation:**  
> Moving data out becomes difficult.

---

### Q2: Is it challenging to enforce specific business decisions and procedures in the community cloud (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> Several organisations have to agree.

---

### Insight

> [!TIP]
> Responsibility is shared, so know which part is yours

---

### Common Struggles

> [!WARNING]
> - Assuming the provider secures everything

---

## Task 5: Security Through Access Management

**Room Objective:**  
Control identities.

---

### Key Learning

- IAM is the main control in the cloud
- Least privilege applies to people and services
- MFA protects console access

---

Identities represent people, services or APIs, authenticated by factors and given roles. In AWS, **IAM** manages users, groups, roles and policies, with MFA. Grant roles instead of sharing passwords.

---

### IAM vocabulary

| Term | Meaning |
|------|---------|
| Resource | Object in a service, such as users, roles, groups and policies |
| Identity | Who is permitted to perform roles and actions |
| Entity | Resource used for authentication: users and roles |
| Principal | Person or application making a request after signing in |

The room's optional exercise creates an IAM user in a group with `AdministratorAccess`. That is useful in a lab, and on a real account it is exactly the sort of grant to keep rare and protect with MFA.

---

### Q1: Are FaceID and biometrics types of authentication factors (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> Both are something you are.

---

### Insight

> [!TIP]
> One over broad role can expose a whole account

---

### Common Struggles

> [!WARNING]
> - Using long lived keys

---

## Task 6: Security Through Policies

**Room Objective:**  
Allow or deny by policy.

---

### Key Learning

- Policies set what is allowed across resources
- Policy as code applies rules consistently
- Audit policies as the environment grows

---

Policies are **identity-based**, **resource-based** or **session-based** (temporary). A policy names a service, actions, resources and conditions, so access can be limited by date or time.

---

Whenever an identity requests a service, the cloud **evaluates the policies** to allow or deny it. AWS offers a JSON editor and a visual editor, and a policy is built from a service, an action, a resource and a condition. The room's example denies all RDS permissions and attaches that to an identity.

---

### Q1: Can we create a policy to enable database access for a user at a specific time of day (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> Policy conditions can include time.

---

### Insight

> [!TIP]
> A written policy applied automatically beats a manual one

---

### Common Struggles

> [!WARNING]
> - Policies nobody enforces

---

## Task 7: Security Through Network Management

**Room Objective:**  
Layer network controls.

---

### Key Learning

- Segmentation and filtering still apply in cloud networks
- Security groups filter per resource
- Private subnets hide internal services

---

| Control | Rules | Applies to |
|---------|-------|-----------|
| Security group | Allow only; everything else denied | Instances |
| Network ACL | Allow and deny | Subnets in a VPC |
| Vendor services | For example DNS Firewall and Network Firewall | VPC |

---

On premises networks lean on physical firewalls; cloud networking is layered in software. The exercise creates a **Network ACL** in a VPC and adds an inbound rule denying port 22. A security group could not express that as a deny rule, because it only holds allow rules.

---

### Q1: Is it good practice to operate security groups on "deny all unless allowed explicitly" (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> Only intended traffic gets through.

---

### Insight

> [!TIP]
> Open security groups are a common mistake

---

### Common Struggles

> [!WARNING]
> - Allowing any source for management ports

---

## Task 8: Security Through Storage Management

**Room Objective:**  
Protect stored data.

---

### Key Learning

- Encrypt storage and control access to it
- Manage keys as carefully as data
- Block public access unless intended

---

Set geographic boundaries, use role-based access, encrypt at rest (for example server-side encryption on S3) and protect database connection strings.

---

The aim is data that stays safe **at rest and in transit** through the whole lifecycle. For any store the room lists four things to settle: how the connection string (hostname, username, password) is handled, the access policy, the encryption standard and the provider's physical security. The exercise creates an S3 bucket, whose name must be globally unique, with server side encryption using S3 managed keys.

---

### Q1: Is encryption of data at rest unnecessary if we encrypt in transit (yea/nay)?

`nay`

> [!NOTE]
> **Explanation:**  
> Transit encryption does nothing for data sitting on disk.

---

### Insight

> [!TIP]
> Public storage buckets are a frequent leak

---

### Common Struggles

> [!WARNING]
> - Assuming storage is private by default everywhere

---

## Task 9: Cloud Security - Some Additional Concepts

**Room Objective:**  
Plan recovery, logging and patching.

---

### Key Learning

- Further concepts complete the picture
- Availability and recovery planning still matter
- The provider's tools help but must be configured

---

| DR type | Setup | Recovery time | Cost |
|---------|-------|---------------|------|
| Cold | Stored images and backups | Longest | Low |
| Warm | Kept in sync, needs bringing up | Medium | Medium |
| Hot | Runs alongside production | Near zero | High |

In AWS, **CloudTrail** logs API calls, **CloudWatch** monitors resources, **GuardDuty** detects malicious activity, IAM credential reports show credential use and **Systems Manager Patch Manager** schedules patching.

---

### Logging and patching

Providers record real time activity and **API calls**, including source address and time. A **credential report** lists each user with password last used and changed, creation time and MFA status, downloadable as CSV. That makes stale accounts and missing MFA easy to spot.

**Patch Manager**, part of Systems Manager, can either scan for missing patches or scan and install, immediately or on a schedule.

---

### Q1: Is it good practice to keep disaster recovery backups of a server in the same data centre (yea/nay)?

`nay`

> [!NOTE]
> **Explanation:**  
> One disaster would take out both.

---

### Insight

> [!TIP]
> Most cloud controls are configuration, so a single wrong setting can expose everything

---

### Common Struggles

> [!WARNING]
> - Confusing security groups with NACLs
> - Assuming the provider secures the data
> - Mixing up warm and hot recovery

---

# Tools / Technologies Introduced

- AWS IAM, VPC security groups and NACLs, S3
- CloudTrail, CloudWatch, GuardDuty, Systems Manager

---

# Cloud Security Cheat Sheet

| Need | AWS service |
|------|-------------|
| Identity and policy | IAM |
| Who called which API | CloudTrail |
| Metrics and alarms | CloudWatch |
| Threat detection | GuardDuty |
| Patching | Patch Manager |

---

# Reflection

The practical steps in this room need an AWS account and are optional, so these notes cover the concepts.

> **Classify → Restrict → Encrypt → Log → Recover**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - CloudTrail is the first place to look after a suspected key leak
> - Review who can change security groups and bucket policies
> - Check that logging is enabled before it is needed
