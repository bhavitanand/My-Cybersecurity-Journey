# TryHackMe Room: Windows Forensics 1

**Path:** Stand-alone room (Digital Forensics)  
**Module Type:** Mixed, ending in a triage-data challenge  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

This room is about the Windows Registry as an evidence source. It covers the structure of the registry, where the hive files sit on disk, how to acquire them correctly, which tools parse them, and which keys answer the usual investigative questions: what machine is this, who used it, what did they open, what did they run, and which devices were plugged in. It ends with a KAPE triage collection analysed with Eric Zimmerman's tools.

The underlying idea:

> **Windows records activity to make itself convenient, and those conveniences are the evidence.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Computer forensics and artefacts | ✔ |
| 2 | Windows Registry | Keys, values, hives | ✔ |
| 3 | Offline hives | File locations, logs, backups | ✔ |
| 4 | Data Acquisition | KAPE, Autopsy, FTK Imager | ✔ |
| 5 | Exploring the Registry | Viewers and parsers | ✔ |
| 6 | System and Accounts | System facts, autoruns, SAM | ✔ |
| 7 | Files and Folders | RecentDocs, ShellBags, MRUs | ✔ |
| 8 | Evidence of Execution | UserAssist, ShimCache, AmCache, BAM | ✔ |
| 9 | External Devices | USB history | ✔ |
| 10 | Hands-on Challenge | Unauthorised access scenario | ✔ |
| 11 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Registry root keys and hive files
- Dirty hives and transaction logs
- Forensic acquisition of locked files
- Control sets
- Per-user versus per-machine artefacts
- Knowledge-of-file and evidence-of-execution artefacts
- USB device tracing

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction to Windows Forensics

**Room Objective:**  
Define computer forensics and artefacts.

### Key Learning

- Computer forensics gathers evidence of activity on computers, for legal cases as well as internal and intrusion investigations. The room cites the BTK case, where a recovered deleted document and its metadata led to an arrest
- Windows holds roughly 80% of the desktop market, so it is the system an examiner meets most
- A forensic artefact is a footprint of human activity, often in places users never visit
- Most of them exist because Windows saves preferences and history for usability

### Q1: What is the most used desktop operating system?

Microsoft Windows

### Insight

An artefact's original purpose explains its limits: it records what the feature needed, not what an investigator would like.

### Common Struggles

- Assuming every action leaves a record

---

## Task 2: Windows Registry and Forensics

**Room Objective:**  
Understand registry structure.

### Key Learning

The registry is a set of databases of configuration for hardware, software and users. **Keys** look like folders, **values** hold data, and a **hive** is a group of keys and values stored in one file.

| Root key | Contents |
|----------|----------|
| HKEY_CURRENT_USER (HKCU) | Logged-on user's settings; a subkey of HKU |
| HKEY_USERS (HKU) | All loaded user profiles |
| HKEY_LOCAL_MACHINE (HKLM) | Machine-wide configuration |
| HKEY_CLASSES_ROOT (HKCR) | File associations; a merged view of HKLM and HKCU Software\Classes, with the user's entries overriding |
| HKEY_CURRENT_CONFIG | Hardware profile used at startup |

### Q1: What is the short form for HKEY_LOCAL_MACHINE?

HKLM

### Insight

Per-user overrides of machine file associations are a persistence opportunity that needs no administrator rights.

### Common Struggles

- Confusing the live logical view with the files on disk

---

## Task 3: Accessing registry hives offline

**Room Objective:**  
Find the hive files in a disk image.

### Key Learning

| Hive | Location |
|------|----------|
| DEFAULT, SAM, SECURITY, SOFTWARE, SYSTEM | `C:\Windows\System32\Config` |
| NTUSER.DAT (hidden) | `C:\Users\<user>\` |
| USRCLASS.DAT (hidden) | `C:\Users\<user>\AppData\Local\Microsoft\Windows` |
| Amcache.hve | `C:\Windows\AppCompat\Programs\Amcache.hve` |

**Transaction logs** (`.LOG`, `.LOG1`, `.LOG2`, beside each hive) are a journal of changes and can hold newer data than the hive itself. **Backups** are copied to `Config\RegBack` about every ten days and help when keys have been deleted or changed recently.

### Q1: Path of the five main hives?

C:\Windows\System32\Config

### Q2: Path of the AmCache hive?

C:\Windows\AppCompat\Programs\Amcache.hve

### Insight

Collect the logs with the hives. Without them the newest, often most relevant, changes can be missing.

### Common Struggles

- Not showing hidden files, so NTUSER.DAT appears absent
- Newer Windows builds may leave RegBack empty, so do not rely on it

---

## Task 4: Data Acquisition

**Room Objective:**  
Copy hives without altering the source.

### Key Learning

The live hives are locked and cannot be copied normally.

| Tool | How it acquires |
|------|-----------------|
| KAPE | Command-line and GUI collection from live systems or images |
| Autopsy | Add a data source, then Extract File(s) |
| FTK Imager | Export files from a mounted image; Obtain Protected Files on a live system (does not include Amcache.hve) |

### Q1: Try collecting data with one of these tools

No answer needed.

### Insight

Know what a collection option leaves out. A "protected files" grab that skips AmCache removes an execution artefact.

### Common Struggles

- Analysing the live registry and calling it acquired evidence

---

## Task 5: Exploring Windows Registry

**Room Objective:**  
Choose a parser for exported hives.

### Key Learning

| Tool | Strength | Limit |
|------|----------|-------|
| Registry Viewer (AccessData) | Familiar interface | One hive at a time, ignores transaction logs |
| Registry Explorer (Zimmerman) | Multiple hives, merges transaction logs, forensic bookmarks | |
| RegRipper | Text report of key artefacts from a hive | Ignores transaction logs, so merge first |

`regedit.exe` only works with the live registry.

### Q1: Study the differences

No answer needed.

### Insight

The bookmarks in Registry Explorer are a practical checklist of where to look first.

### Common Struggles

- Running RegRipper on a dirty hive and missing recent entries

---

## Task 6: System Information and System Accounts

**Room Objective:**  
Establish which machine and which users you are examining.

### Key Learning

| Question | Location |
|----------|----------|
| OS version | `SOFTWARE\Microsoft\Windows NT\CurrentVersion` |
| Control set in use | `SYSTEM\Select\Current` and `LastKnownGood` |
| Computer name | `SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName` |
| Time zone | `SYSTEM\CurrentControlSet\Control\TimeZoneInformation` |
| Network interfaces | `SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces` |
| Past networks | `SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList` (Signatures) |
| Autoruns | `Run` and `RunOnce` keys under `CurrentVersion` in NTUSER.DAT and SOFTWARE |
| Services | `SYSTEM\CurrentControlSet\Services` (Start value 2 means start at boot) |
| Accounts | `SAM\Domains\Account\Users` |

ControlSet001 is usually what the machine booted with and ControlSet002 the last known good, but the `Select` key says for certain. CurrentControlSet exists only on a live system, so offline you map it yourself. The SAM holds RID, logon count, last logon and failed logon, password change, policy, hint and group membership.

### Q1: Current build number?

19044

### Q2: Which ControlSet holds the last known good configuration?

1

### Q3: Computer name?

THM-4n6

### Q4: TimeZoneKeyName value?

Pakistan Standard Time

### Q5: DHCP IP address?

192.168.100.58

### Q6: RID of the Guest account?

501

**Explanation:** RID 500 is the built-in Administrator and 501 is Guest.

### Insight

Establish the time zone before building any timeline: some artefacts are in UTC and others local.

### Common Struggles

- Looking for CurrentControlSet in an offline hive
- Merging timestamps from different zones

---

## Task 7: Usage or knowledge of files/folders

**Room Objective:**  
Show which files and folders a user touched.

### Key Learning

| Artefact | Location (NTUSER.DAT unless noted) | Shows |
|----------|-----------------------------------|-------|
| RecentDocs | `Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs` | Recently opened files, also split by extension, in MRU order |
| Office recent files | `Software\Microsoft\Office\<version>` (Office 365 ties it to the account's Live ID) | Documents opened in Office, with full paths |
| ShellBags | `Software\Microsoft\Windows\Shell\Bags` and `BagMRU`, plus USRCLASS.DAT | Folders opened and their view settings |
| Open/Save dialog MRUs | `Explorer\ComDlg32\OpenSavePidlMRU` and `LastVisitedPidlMRU` | Files chosen in dialogs and the application used |
| TypedPaths / WordWheelQuery | Under `Explorer` | Addresses typed into Explorer and searches made |

ShellBag Explorer presents ShellBags far more clearly than Registry Explorer.

### Q1: When was EZtools opened?

2021-12-01 13:00:34

### Q2: When was My Computer last interacted with?

2021-12-01 13:06:47

### Q3: Absolute path of the file opened using notepad.exe?

C:\Program Files\Amazon\Ec2ConfigService\Settings

### Q4: When was this file opened?

2021-11-30 10:56:19

### Insight

ShellBags can show that a folder was browsed even after the folder, or the removable drive holding it, is gone.

### Common Struggles

- Reading a key's last write time as the open time of every entry in it; it only dates the most recent change

---

## Task 8: Evidence of Execution

**Room Objective:**  
Show that programs ran.

### Key Learning

| Artefact | Location | Records | Caveat |
|----------|----------|---------|--------|
| UserAssist | `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{GUID}\Count` | Programs launched through Explorer, times and counts | Misses command-line launches |
| ShimCache (AppCompatCache) | `SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache` | File name, size, last modified time | Compatibility cache; parse with AppCompatCacheParser |
| AmCache | `Amcache.hve`, `Root\File\{Volume GUID}` | Path, installation, execution and deletion times, SHA1 | |
| BAM / DAM | `SYSTEM\CurrentControlSet\Services\bam` (and `dam`) `\UserSettings\{SID}` | Full path and last execution time per user | |

The parser output is CSV, readable in EZViewer.

### Q1: How many times was File Explorer launched?

26

### Q2: Another name for ShimCache?

AppCompatCache

### Q3: Which artefact also saves SHA1 hashes?

AmCache

### Q4: Which artefact saves the full path of executed programs?

BAM/DAM

**Explanation:** This is the room's framing; AmCache also records paths, but BAM is the one tied to last execution per user.

### Insight

The SHA1 in AmCache lets you search threat intelligence even after the binary has been deleted.

### Common Struggles

- Treating a ShimCache entry or its modified time as proof of execution. On modern Windows it shows the file was seen, not necessarily run

---

## Task 9: External Devices/USB device forensics

**Room Objective:**  
Identify removable devices and when they were used.

### Key Learning

- `SYSTEM\CurrentControlSet\Enum\USBSTOR` and `...\Enum\USB`: vendor, product, version, serial
- `...\USBSTOR\<device>\<serial>\Properties\{83da6326-97a6-4088-9453-a1923f573b29}\####`: 0064 first connected, 0066 last connected, 0067 last removed
- `SOFTWARE\Microsoft\Windows Portable Devices\Devices`: volume or friendly name, matched back by identifier

### Q1: Serial number of the Kingston device?

1C6f654E59A3B0C179D366AE&0

### Q2: Name of this device?

Kingston Data Traveler 2.0 USB Device

### Q3: Friendly name of the Kingston device?

USB

### Insight

Linking the serial number to a volume name connects drive-letter paths seen elsewhere to one physical stick.

### Common Struggles

- Confusing the three timestamp subkeys

---

## Task 10: Hands-on Challenge

**Room Objective:**  
Investigate suspected unauthorised access to a research lab desktop, with extra accounts, a network drive and a USB device. KAPE triage data and EZtools are provided.

### Key Learning

Registry Explorer warns that hives are dirty; supplying the `.LOG1` and `.LOG2` files produces a clean hive to analyse.

### Q1: How many user-created accounts?

3

### Q2: Username of the account that never logged in?

thm-user2

### Q3: Password hint for THM-4n6?

count

### Q4: When was 'Changelog.txt' accessed?

2021-11-24 18:18:48

### Q5: Complete path the Python 3.8.2 installer was run from?

Z:\setups\python-3.8.2.exe

### Q6: When was the USB device named 'USB' last connected?

2021-11-24 18:40:06

**Explanation:** Accounts came from the SAM, file access from NTUSER MRU data, the `Z:` path from execution artefacts and the connection time from USBSTOR properties.

### Insight

The `Z:` drive letter is the network drive the scenario suspected, surfacing in an execution record.

### Common Struggles

- Looking in the wrong user's NTUSER.DAT

---

## Task 11: Conclusion

**Room Objective:**  
Recap. Windows Forensics 2 and the KAPE room continue from here.

### Q1: Review the resources

No answer needed.

---

# Tools / Technologies Introduced

- Registry Explorer, ShellBag Explorer, AppCompatCacheParser, EZViewer
- KAPE, Autopsy, FTK Imager, RegRipper, Registry Viewer

---

# Cheat Sheet

| I want to know | Look at |
|----------------|---------|
| Who exists on this box | SAM Users |
| What starts automatically | Run, RunOnce, Services |
| What was opened | RecentDocs, Open/Save MRUs, ShellBags |
| What was run | UserAssist, BAM, AmCache, ShimCache |
| What was plugged in | USBSTOR, Portable Devices |

---

# Reflection

The value is in combining artefacts. No single key proved the scenario; accounts, MRUs, execution data and USB history together did.

### From a SOC / DFIR POV

- Collect hives together with their transaction logs
- State what each artefact proves and what it does not
- Normalise to UTC before correlating
