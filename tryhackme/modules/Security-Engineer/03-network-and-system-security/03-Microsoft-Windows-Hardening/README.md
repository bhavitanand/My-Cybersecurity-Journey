# TryHackMe Room: Microsoft Windows Hardening

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Windows 10)  
**Difficulty:** Beginner  
**Status:** Completed  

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

**Explanation:**  
Shown in the Services console.

---

### Q2: Open Registry Editor and find the key "tryhackme". What is the default value of the key?

`{THM_REG_FLAG}`

**Explanation:**  
Found by searching the registry.

---

### Q3: Open the Diagnosis folder and go through the log files. Can you find the flag?

`{THM_1000710}`

**Explanation:**  
Found among the telemetry log files.

---

### Insight

> Know what runs automatically before changing it

---

### Common Struggles

- Editing the registry without a backup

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

**Explanation:**  
Shown in User Accounts.

---

### Q2: Go to the User Account Control setting panel. What is the default level of notification?

`Always Notify`

**Explanation:**  
The slider position on the lab VM.

---

### Q3: How many standard accounts are created in the VM?

`0`

**Explanation:**  
No standard account is listed, only administrator access.

---

### Insight

> UAC makes elevation visible

---

### Common Struggles

- Turning prompts off for convenience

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

**Explanation:**  
Shown as the active profile.

---

### Q2: Find the IP address resolved for the website tryhack.me as per the local hosts file.

`192.168.1.140`

**Explanation:**  
A hosts file entry overrides DNS.

---

### Q3: What is the physical address for the IP address 255.255.255.255?

`ff-ff-ff-ff-ff-ff`

**Explanation:**  
Shown by `arp -a`; it is the broadcast address.

---

### Insight

> A changed hosts file silently redirects names

---

### Common Struggles

- Setting an untrusted network to a trusted profile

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

**Explanation:**  
Listed in Defender's exclusions, which is exactly where an attacker would hide.

---

### Q2: A Word document is received from an unknown email address. Is it best practice to open it immediately on your personal computer (yay/nay)?

`nay`

**Explanation:**  
It could carry malicious macros or exploits.

---

### Q3: What is the flag you received after executing the Office Hardening batch file?

`{THM_1101110}`

**Explanation:**  
Shown after running `office.bat` as administrator.

---

### Insight

> Application control stops unknown scripts as well as programs

---

### Common Struggles

- Forgetting script file types such as `.ps1`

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

**Explanation:**  
Read from the key file, which shows why it should not be stored there.

---

### Q2: How many characters does the BitLocker recovery key have in the attached VM?

`48`

**Explanation:**  
The recovery password is 48 digits.

---

### Q3: A backup file is placed on the Desktop. What is its extension?

`.bkf`

**Explanation:**  
Shown on the file.

---

### Insight

> A backup only counts if it can be restored

---

### Common Struggles

- Storing the recovery key on the same disk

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

**Explanation:**  
Taken from the vulnerability's published score.

---

### Insight

> An antivirus exclusion is a place where nothing is being watched

---

### Common Struggles

- Using an administrator account for daily work
- Breaking business workflows by disabling macros without checking
- Keeping recovery keys on the encrypted machine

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

- Check Defender exclusions, the hosts file and Run keys during triage
- Administrator accounts used for browsing widen the impact of any infection
- Lockout events can indicate password guessing
