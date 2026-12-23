<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-03-windows-and-ad-fundamentals.svg" alt="Windows and AD Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Windows and AD Fundamentals

**Path:** Cyber Security 101  
**Module Type:** Mixed (Theory + Hands-on)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowsfundamentals1xbx"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals1xbx-1785241454665.png" width="56" alt="Windows Fundamentals 1" title="Windows Fundamentals 1"></a>
  <a href="https://tryhackme.com/room/windowsfundamentals2x0x"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals2x0x-1785241454868.png" width="56" alt="Windows Fundamentals 2" title="Windows Fundamentals 2"></a>
  <a href="https://tryhackme.com/room/windowsfundamentals3xzx"><img src="https://cdn-images.tryhackme.com/room-icons/windowsfundamentals3xzx-1785241455111.png" width="56" alt="Windows Fundamentals 3" title="Windows Fundamentals 3"></a>
  <a href="https://tryhackme.com/room/winadbasics"><img src="https://cdn-images.tryhackme.com/room-icons/winadbasics-1785241454256.png" width="56" alt="Active Directory Basics" title="Active Directory Basics"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module focuses on learning the fundamentals of **Microsoft Windows environments and Active Directory (AD)**. Since a majority of corporate networks rely heavily on Windows-based infrastructure, understanding how Windows and Active Directory function is essential for both offensive and defensive cybersecurity roles.

The Windows Fundamentals rooms introduce the Windows operating system, its security mechanisms, system configuration tools, and built-in defensive technologies.

The final room, **Active Directory Basics**, explores the architecture and management of Windows domains, including domain controllers, organizational units, group policies, authentication mechanisms, and domain trust relationships.

Since Windows Fundamentals 1–3 were previously completed, they are briefly summarized, while the **Active Directory Basics** room is explored in more detail.

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|------|----------|--------------|--------|
| 1 | Windows Fundamentals 1 | Windows OS basics & desktop environment | ✔ |
| 2 | Windows Fundamentals 2 | System configuration, registry & monitoring | ✔ |
| 3 | Windows Fundamentals 3 | Windows security features | ✔ |
| 4 | Active Directory Basics | Domain architecture & identity management | ✔ |

---

## Key Concepts Covered (Module-Level)

- Windows operating system architecture
- NTFS filesystem permissions
- Windows security mechanisms (UAC, BitLocker, Defender)
- System configuration and monitoring tools
- Windows Registry
- Windows Domain architecture
- Active Directory objects and structure
- Organizational Units (OUs)
- Security Groups
- Group Policy Objects (GPOs)
- Kerberos authentication
- NetNTLM authentication
- Domain trees, forests, and trust relationships

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Windows OS")
    n1("NTFS permissions")
    n2("Registry")
    n3("UAC, BitLocker, Defender")
    n4("Active Directory")
    n5("Users and Group Policy")
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c2
    class n3 c2
    class n4 c2
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Windows and AD Fundamentals))
    Windows Fundamentals 1
      Windows OS basics & desktop environment
    Windows Fundamentals 2
      System configuration, registry & monitoring
    Windows Fundamentals 3
      Windows security features
    Active Directory Basics
      Domain architecture & identity management
```

---
<!-- /viz:diagram -->

## Room Notes & Task Breakdown

---

### Room: Windows Fundamentals 1

**Room Objective:**  
Introduce the Windows operating system, desktop interface, filesystem structure, and security controls.

---

#### Key Learning

- Understanding the **Windows desktop environment**
- Introduction to the **NTFS filesystem**
- Understanding **User Account Control (UAC)**
- Using the **Control Panel** and system management tools

---

#### Important Concepts

**NTFS File System**

NTFS is the primary filesystem used by modern Windows operating systems. It provides:

- File permissions
- Encryption support
- Compression
- Access control lists (ACLs)

These features allow administrators to control how users interact with files and system resources.

---

#### Security Relevance

- NTFS permissions enforce access control
- UAC prevents unauthorized privilege escalation
- File permissions help restrict sensitive data access

---

#### Windows Fundamentals 1 Questions

##### Task 3

###### Q2: Option that hides the Task View button?

`Show Task View button`

> [!NOTE]
> **Explanation:**  
> Found on the taskbar's right-click menu.

##### Task 6

###### Q1: Name of the other user account?

`tryhackmebilly`

> [!NOTE]
> **Explanation:**  
> Listed under local users.

###### Q2: Groups this user belongs to?

`Remote Desktop Users,Users`

> [!NOTE]
> **Explanation:**  
> Shown in the account's group membership.

###### Q4: Account description?

`window$Fun1!`

> [!NOTE]
> **Explanation:**  
> Shown in the account properties.

##### Task 8

###### Q1: Last item in the Control Panel small icons view?

`Windows Defender Firewall`

> [!NOTE]
> **Explanation:**  
> Items are listed alphabetically.

---

### Room: Windows Fundamentals 2

**Room Objective:**  
Explore Windows system configuration tools and deeper operating system components.

---

#### Key Learning

- System Configuration (`msconfig`)
- Windows Registry
- Resource monitoring
- Task Manager and performance monitoring

---

#### Windows Registry

The **Windows Registry** is a hierarchical database used to store configuration settings for:

- Operating system components
- Applications
- Hardware settings
- User preferences

Registry structure example:

```

HKEY_LOCAL_MACHINE
HKEY_CURRENT_USER
HKEY_CLASSES_ROOT

```

---

#### Security Relevance

Registry modifications are frequently used by malware to:

- Achieve persistence
- Modify startup behavior
- Disable security tools

Monitoring registry changes is an important defensive practice.

---

#### Windows Fundamentals 2 Questions

##### Task 2

###### Q1: Service whose manufacturer is Systems Internals?

`PsShutdown`

> [!NOTE]
> **Explanation:**  
> Seen on the Services tab of System Configuration.

###### Q2: Who is Windows registered to?

`Windows User`

> [!NOTE]
> **Explanation:**  
> Shown in the System Information details.

###### Q3: Command for Windows Troubleshooting?

`C:\Windows\System32\control.exe /name Microsoft.Troubleshooting`

> [!NOTE]
> **Explanation:**  
> Listed on the Tools tab of System Configuration.

###### Q4: Executable that opens the Control Panel?

`control.exe`

> [!NOTE]
> **Explanation:**  
> `control.exe` can be run directly.

##### Task 3

###### Q1: Executable that opens UAC settings?

`UserAccountControlSettings.exe`

> [!NOTE]
> **Explanation:**  
> Listed on the Tools tab.

##### Task 4

###### Q2: When is the npcapwatchdog task set to run?

`At system startup`

> [!NOTE]
> **Explanation:**  
> Shown in Task Scheduler.

###### Q3: Name of the hidden shared folder?

`sh4r3dF0Ld3r`

> [!NOTE]
> **Explanation:**  
> Listed under Shared Folders in Computer Management.

##### Task 5

###### Q2: What is listed under System Name?

`THM-WINFUN2`

> [!NOTE]
> **Explanation:**  
> The computer name in System Information.

##### Task 7

###### Q1: Full command for Internet Protocol Configuration?

`C:\Windows\System32\cmd.exe /k %windir%\system32\ipconfig.exe`

> [!NOTE]
> **Explanation:**  
> Listed on the Tools tab.

##### Task 8

###### Q1: Executable that opens the Registry Editor?

`regedt32.exe`

> [!NOTE]
> **Explanation:**  
> `regedt32.exe` opens the registry.

---

### Room: Windows Fundamentals 3

**Room Objective:**  
Introduce built-in Windows security tools and update mechanisms.

---

#### Key Learning

- Windows Update
- Windows Defender
- BitLocker encryption
- Security monitoring tools

---

#### Windows Security Tools

| Tool | Purpose |
|-----|--------|
| Windows Defender | Built-in antivirus |
| Windows Firewall | Network protection |
| BitLocker | Full disk encryption |
| Windows Update | Patch management |

---

#### Security Relevance

These tools help protect endpoints from:

- Malware infections
- Unauthorized access
- Vulnerabilities due to outdated software

Patch management is critical in enterprise environments.

---

#### Windows Fundamentals 3 Questions

##### Task 2

###### Q1: Date the two definition updates were installed?

`5/3/2021`

> [!NOTE]
> **Explanation:**  
> Read from the Windows Update history.

##### Task 5

###### Q1: Firewall profile likely on airport Wi-Fi?

`Public network`

> [!NOTE]
> **Explanation:**  
> Untrusted networks should use the public profile.

---

### Room: Active Directory Basics

**Room Objective:**  
Introduce the structure and functionality of Active Directory and Windows domains.

---

#### Task: Windows Domains

A **Windows Domain** centralizes the management of users and computers within an organization.

Key component:

**Active Directory**

Active Directory acts as the central repository storing:

- User accounts
- Computers
- Groups
- Network resources

The server responsible for running Active Directory is called a:

```

Domain Controller (DC)

```

---

#### Task: Active Directory Objects

Active Directory stores information as **objects**.

Common objects include:

| Object Type | Description |
|-------------|-------------|
| Users | Accounts representing individuals or services |
| Machines | Computer accounts joined to the domain |
| Groups | Collections of users or machines |
| Printers | Network printing resources |
| Shares | Shared folders |

Users and machines are both considered **security principals**, meaning they can be authenticated and assigned permissions.

---

#### Machine Accounts

When a computer joins a domain, a **machine account** is automatically created.

Naming format:

```

COMPUTERNAME$

```

Example:

```

TOM-PC$

```

Machine passwords are automatically rotated and often consist of long random values.

---

#### Security Groups

Security groups allow administrators to manage permissions efficiently.

Example default groups:

| Group | Description |
|------|-------------|
| Domain Admins | Full administrative privileges |
| Server Operators | Manage domain servers |
| Backup Operators | Access files for backup purposes |
| Account Operators | Manage user accounts |
| Domain Users | All users in the domain |

---

#### Organizational Units (OUs)

OUs organize objects inside Active Directory.

Example OU structure:

```

THM
├── IT
├── Marketing
├── Sales
├── Management
└── R&D

```

OUs are primarily used to:

- Organize users
- Apply group policies
- Mirror organizational structure

Important distinction:

| Feature | Purpose |
|-------|---------|
| Organizational Units | Policy management |
| Security Groups | Permission management |

---

#### Task: Managing Users in Active Directory

Administrative tasks include:

- Creating users
- Deleting users
- Resetting passwords
- Delegating permissions

Example PowerShell command used during the lab:

```

Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString)

```

Force password change at next login:

```

Set-ADUser -ChangePasswordAtLogon $true -Identity sophie

```

---

#### Delegation

Delegation allows administrators to grant limited privileges without giving full administrative access.

Example use case:

- Allow helpdesk staff to reset passwords for specific departments.

Delegation improves security by following the **principle of least privilege**.

---

#### Task: Managing Computers

Computers are typically separated into different Organizational Units.

Example structure:

```

thm.local
├── Servers
├── Workstations
└── Domain Controllers

```

Benefits of separating systems:

- Different security policies
- Different update policies
- Improved administrative control

---

#### Task: Group Policy Objects (GPO)

Group Policy Objects allow administrators to enforce configurations across users and computers.

Examples of policies:

- Password policies
- Account lockout rules
- Screen lock policies
- Control panel restrictions

Example command to update policies:

```

gpupdate /force

```

Group policies are distributed via the network share:

```

SYSVOL

```

---

#### Task: Authentication Methods

Windows domains use two authentication protocols.

---

**Kerberos (Default)**

Kerberos uses ticket-based authentication.

Process overview:

1. User authenticates with Domain Controller
2. Receives a **Ticket Granting Ticket (TGT)**
3. Uses TGT to request service tickets
4. Accesses resources using service tickets

Key component:

```

Key Distribution Center (KDC)

```

---

**NetNTLM**

Legacy authentication protocol using a challenge-response mechanism.

Process overview:

1. Server sends challenge
2. Client encrypts challenge using password hash
3. Domain controller verifies response

Important note:

Passwords are **never transmitted directly over the network**.

---

#### Task: Trees, Forests and Trusts

As organizations grow, multiple domains may exist.

---

**Tree**

A group of domains sharing the same namespace.

Example:

```

thm.local
├── uk.thm.local
└── us.thm.local

```

---

**Forest**

A collection of multiple domain trees with different namespaces.

Example:

```

thm.local
mht.local

```

---

**Trust Relationships**

Trust relationships allow users from one domain to access resources in another.

Types:

| Trust Type | Description |
|------------|-------------|
| One-way trust | Domain A trusts Domain B |
| Two-way trust | Both domains trust each other |

Trusts enable cross-domain resource access.

---

#### Active Directory Basics Questions

##### Task 4

###### Q1: Flag on Sophie's desktop?

`THM{thanks_for_contacting_support}`

> [!NOTE]
> **Explanation:**  
> Read after signing in as that user with the delegated reset.

##### Task 5

###### Q1: Computers in the Workstations OU after sorting?

`7`

> [!NOTE]
> **Explanation:**  
> Workstations are moved out of the default Computers container.

###### Q2: Separate OUs for servers and workstations? (yay/nay)

`yay`

> [!NOTE]
> **Explanation:**  
> Different machine types need different policies.

##### Task 6

###### Q2: Can a GPO apply to users and computers? (yay/nay)

`yay`

> [!NOTE]
> **Explanation:**  
> A GPO has both a user and a computer configuration.

##### Task 7

###### Q1: Is NetNTLM the preferred default on current Windows? (yay/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> Kerberos is preferred.

###### Q3: Is the password sent over the network with NetNTLM? (yay/nay)

`nay`

> [!NOTE]
> **Explanation:**  
> It uses a challenge and response.

##### Task 8

###### Q2: What lets a user in Domain A access Domain B?

`A Trust Relationship`

> [!NOTE]
> **Explanation:**  
> A trust relationship allows authentication across domains.

---

## Tools / Technologies Used in This Module

- Windows OS
- Active Directory Domain Services (AD DS)
- Group Policy Management Console
- Active Directory Users and Computers
- Windows Registry
- PowerShell
- Remote Desktop Protocol (RDP)

---

## Commands, Syntax & Patterns to Remember

```

# Reset AD user password

Set-ADAccountPassword username -Reset

# Force password change at login

Set-ADUser -ChangePasswordAtLogon $true

# Force group policy update

gpupdate /force

# Login to domain machine

THM\username

# Identify machine account

COMPUTERNAME$

```

---

## Reflection

Windows and Active Directory are central components of enterprise infrastructure. Most corporate environments rely on Active Directory to manage identity, authentication, and access control across thousands of systems.

Understanding Active Directory is critical for cybersecurity because many attacks specifically target misconfigurations within domain environments.

This module introduced the core concepts of Windows domain architecture and Active Directory management, providing the foundation needed to explore topics such as:

- Active Directory exploitation
- Domain privilege escalation
- Kerberos attacks
- AD security monitoring
- Enterprise incident response
