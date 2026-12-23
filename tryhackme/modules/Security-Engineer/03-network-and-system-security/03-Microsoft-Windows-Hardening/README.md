<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-03-microsoft-windows-hardening.svg" alt="Microsoft Windows Hardening banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Microsoft Windows Hardening

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Windows 10)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/microsoftwindowshardening"><img src="https://cdn-images.tryhackme.com/room-icons/efef926dddd6aa1e30d6558cfa5968e6.png" width="110" alt="Microsoft Windows Hardening room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/microsoftwindowshardening"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room hardens a Windows 10 workstation across identity, network, applications and storage.

It covers:

- Services, registry, Event Viewer and telemetry
- Accounts, UAC and password policy
- Firewall, SMBv1, hosts file, ARP and RDP
- Defender, Office, AppLocker and SmartScreen
- BitLocker, Sandbox, Secure Boot, backups and updates

> Hardening is a **continuing** process, not a one-off checklist

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | General Concepts | Services, registry, logs | ✔ |
| 3 | Identity and Access Management | Accounts and UAC | ✔ |
| 4 | Network Management | Firewall and protocols | ✔ |
| 5 | Application Management | Defender and Office | ✔ |
| 6 | Storage Management | BitLocker and backups | ✔ |
| 7 | Updating Windows | Patching | ✔ |
| 8 | Cheatsheet | Summary | ✔ |

---

# Key Concepts Covered

- Least privilege with standard accounts
- Default deny inbound
- Reducing risky features
- Encryption, backups and updates

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Standard accounts")
    n1("Default deny firewall")
    n2("Fewer features")
    n3("Encryption and backups")
    n4("Updates")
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
  root((Microsoft Windows Hardening))
    Introduction
      Lab setup
    General Concepts
      Services, registry, logs
    Identity and Access Management
      Accounts and UAC
    Network Management
      Firewall and protocols
    Application Management
      Defender and Office
    Storage Management
      BitLocker and backups
    Updating Windows
      Patching
    Cheatsheet
      Summary
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Understanding General Concepts

**Room Objective:**  
Know the parts you will be hardening.

---

### Key Learning

- Services, the registry and Event Viewer are the core areas
- Services can start automatically with high rights
- The registry holds system and application settings

---

| Component | Open with | Notes |
|-----------|-----------|-------|
| Services | `services.msc` | Background functions run by the Service Control Manager |
| Registry | `regedit` | Configuration database; Run and RunOnce keys give startup persistence |
| Event Viewer | `eventvwr` | Application, System and Security logs |
| Telemetry | DiagTrack service | Data stored under `%ProgramData%\Microsoft\Diagnosis` |

---

| Component | Open with | Security point |
|----------|----------|----------------|
| Services | `services.msc` | Run in the background under Local, Network or System |
| Registry | `regedit` | Run and RunOnce keys start programs at boot, so restrict access |
| Event Viewer | `eventvwr` | Application, System and Security logs |
| Telemetry | DiagTrack service | Diagnostic data sent to Microsoft, stored under `%ProgramData%\Microsoft\Diagnosis` |

Attackers read Event Viewer too, to profile a system.

---

### Q1: What is the startup type of the App Readiness service in the services panel?

`Manual`

> [!NOTE]
> **Explanation:**  
> Shown in the Services console.

---

### Q2: Open Registry Editor and find the key "tryhackme". What is the default value of the key?

`{THM_REG_FLAG}`

> [!NOTE]
> **Explanation:**  
> Found by searching the registry.

---

### Q3: Open the Diagnosis folder and go through the log files. Can you find the flag?

`{THM_1000710}`

> [!NOTE]
> **Explanation:**  
> Found among the telemetry log files.

---

### Insight

> [!TIP]
> Know what runs automatically before changing it

---

### Common Struggles

> [!WARNING]
> - Editing the registry without a backup

---

## Task 3: Identity & Access Management

**Room Objective:**  
Limit who can do what.

---

### Key Learning

- Standard users for daily work, UAC kept on
- Daily accounts should not be administrators
- Lockout and password policy slow guessing

---

Keep **standard** accounts for daily work and use administrator accounts only for installs and system changes. **UAC** prompts before elevated actions and should stay at **Always Notify**. Windows Hello adds PIN and biometric sign-in. Through Local Group Policy (not in Home editions) set password rules and an **account lockout** policy.

---

| Control | Setting |
|--------|---------|
| Accounts | Daily work in a **standard** account, administrator only for installs and system tools |
| Sign in | Password or Windows Hello (something you know, have or are) |
| UAC | Control Panel → User Accounts, set to **Always Notify** |
| Policies | Group Policy Editor, including password complexity (Pro and Enterprise editions) |

UAC makes programs run without administrator rights until elevation is approved, which limits what malware can do on its own.

---

### Q1: Find the name of the Administrator Account of the attached VM.

`Harden`

> [!NOTE]
> **Explanation:**  
> Shown in User Accounts.

---

### Q2: Go to the User Account Control setting panel. What is the default level of notification?

`Always Notify`

> [!NOTE]
> **Explanation:**  
> The slider position on the lab VM.

---

### Q3: How many standard accounts are created in the VM?

`0`

> [!NOTE]
> **Explanation:**  
> No standard account is listed, only administrator access.

---

### Insight

> [!TIP]
> UAC makes elevation visible

---

### Common Struggles

> [!WARNING]
> - Turning prompts off for convenience

---

## Task 4: Network Management

**Room Objective:**  
Close network exposure.

---

### Key Learning

- Firewall profiles, host file and ARP entries matter
- Block inbound connections that are not needed
- Disable legacy network features that are unused

---

- **Defender Firewall** (`wf.msc`): Domain, Private and Public profiles; deny inbound by default
- Disable unused network adapters
- Disable the obsolete **SMBv1**:

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```

- Check the hosts file, `C:\Windows\System32\drivers\etc\hosts`, which can redirect names
- Check ARP with `arp -a`; one MAC answering for two IPs suggests poisoning (`arp -d` clears the cache)
- Disable **Remote Desktop** if not needed

---

| Control | How |
|--------|-----|
| Windows Defender Firewall | `WF.msc`; Domain, Public and Private profiles; default deny, then exceptions |
| Unused adapters | Disable in Device Manager |
| SMBv1 | `Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol` |
| Hosts file | Check for edits that redirect names to attacker addresses |

DNS replies are neither authenticated nor encrypted, and the hosts file acts as a local override, which is why both are targets.

---

### Q1: Open Windows Firewall and click Monitoring. Which profile is active?

`Public`

> [!NOTE]
> **Explanation:**  
> Shown as the active profile.

---

### Q2: Find the IP address resolved for the website tryhack.me as per the local hosts file.

`192.168.1.140`

> [!NOTE]
> **Explanation:**  
> A hosts file entry overrides DNS.

---

### Q3: What is the physical address for the IP address 255.255.255.255?

`ff-ff-ff-ff-ff-ff`

> [!NOTE]
> **Explanation:**  
> Shown by `arp -a`; it is the broadcast address.

---

### Insight

> [!TIP]
> A changed hosts file silently redirects names

---

### Common Struggles

> [!WARNING]
> - Setting an untrusted network to a trusted profile

---

## Task 5: Application Management

**Room Objective:**  
Restrict what can run.

---

### Key Learning

- Control what may be installed and run
- Install from trusted sources only
- AppLocker style rules restrict what runs

---

- Prefer apps from the Microsoft Store
- **Defender Antivirus:** real-time protection, controlled folder access; review exclusions
- **Office:** macros and object linking are common routes to code execution, so restrict them as far as the business allows (the VM's `office.bat` applies Attack Surface Reduction style settings)
- **AppLocker:** block executables, scripts and installers by rules such as publisher
- **Edge:** SmartScreen and strict tracking prevention

---

- Restrict installs to the Microsoft Store where practical
- Windows Defender: real time protection, browser scanning, Application Guard sandboxing and controlled folder access
- Office: macros and embedded objects are abused for code execution. The right restriction depends on the organisation: a university may disable macros while a bank may need them. The lab applies Attack Surface Reduction style settings with `office.bat`
- **AppLocker** blocks chosen executables, scripts and installers by rule

---

### Q1: Windows Defender Antivirus is configured to exclude a particular extension from scanning. What is the extension?

`.ps`

> [!NOTE]
> **Explanation:**  
> Listed in Defender's exclusions, which is exactly where an attacker would hide.

---

### Q2: A Word document is received from an unknown email address. Is it best practice to open it immediately on your personal computer (yay/nay)?

`nay`

> [!NOTE]
> **Explanation:**  
> It could carry malicious macros or exploits.

---

### Q3: What is the flag you received after executing the Office Hardening batch file?

`{THM_1101110}`

> [!NOTE]
> **Explanation:**  
> Shown after running `office.bat` as administrator.

---

### Insight

> [!TIP]
> Application control stops unknown scripts as well as programs

---

### Common Struggles

> [!WARNING]
> - Forgetting script file types such as `.ps1`

---

## Task 6: Storage Management

**Room Objective:**  
Protect data at rest and keep it recoverable.

---

### Key Learning

- Encrypt drives and keep backups
- BitLocker protects data if the device is lost
- Test restores as well as taking backups

---

- **BitLocker** encrypts drives, ideally with a TPM; keep the recovery key somewhere else
- **Windows Sandbox** is a disposable environment for suspicious files
- **Secure Boot** checks that boot components are trusted
- **File History** backups recover from malware or hardware failure

---

| Feature | Protects against |
|--------|------------------|
| BitLocker | Reading a lost or stolen disk; relies on a TPM, keep the recovery key elsewhere |
| Windows Sandbox | Opening suspicious files; everything is discarded on close |
| Secure Boot | Untrusted software taking control during start up (UEFI) |
| File backups | Permanent data loss |

---

### Q1: A BitLocker recovery key is stored on the same computer. What are the last six digits?

`377564`

> [!NOTE]
> **Explanation:**  
> Read from the key file, which shows why it should not be stored there.

---

### Q2: How many characters does the BitLocker recovery key have in the attached VM?

`48`

> [!NOTE]
> **Explanation:**  
> The recovery password is 48 digits.

---

### Q3: A backup file is placed on the Desktop. What is its extension?

`.bkf`

> [!NOTE]
> **Explanation:**  
> Shown on the file.

---

### Insight

> [!TIP]
> A backup only counts if it can be restored

---

### Common Struggles

> [!WARNING]
> - Storing the recovery key on the same disk

---

## Task 7: Updating Windows

**Room Objective:**  
Patch promptly.

---

### Key Learning

- Keep Windows and applications updated
- Updates close known flaws
- Unsupported versions stop receiving fixes

---

Enable automatic updates under Settings > Update & Security. Old, unsupported versions carry the most risk. The closing cheat sheet notes the **defender's dilemma**: defenders must be right every time, an attacker once.

---

Enable automatic updates under Settings → Update & Security → Windows Update, so patches arrive without delay. Older Windows versions carry the most risk.

---

### Q1: What is the CVE score for CVE-2022-32230?

`7.8`

> [!NOTE]
> **Explanation:**  
> Taken from the vulnerability's published score.

---

### Insight

> [!TIP]
> An antivirus exclusion is a place where nothing is being watched

---

### Common Struggles

> [!WARNING]
> - Using an administrator account for daily work
> - Breaking business workflows by disabling macros without checking
> - Keeping recovery keys on the encrypted machine

---

# Tools / Technologies Introduced

- services.msc, regedit, eventvwr, wf.msc
- Defender Antivirus, AppLocker, SmartScreen
- BitLocker, Windows Sandbox

---

# Windows Hardening Cheat Sheet

| Area | Action |
|------|--------|
| Accounts | Standard user, UAC, lockout |
| Network | Default deny, no SMBv1, RDP off if unused |
| Apps | Restrict macros, AppLocker |
| Data | BitLocker and backups |
| System | Secure Boot, updates |

---

# Reflection

Several flags were found simply by looking, which is a reminder to review what is already configured on a host.

> **Account → Network → Application → Data → Update**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Check Defender exclusions, the hosts file and Run keys during triage
> - Administrator accounts used for browsing widen the impact of any infection
> - Lockout events can indicate password guessing
