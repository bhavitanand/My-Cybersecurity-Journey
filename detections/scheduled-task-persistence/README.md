# Suspicious Scheduled Task Created

**Rule:** [scheduled-task-persistence.yml](scheduled-task-persistence.yml) (Sigma)  
**Status:** Run against public sample data, alerts  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1053.005 Scheduled Task](https://attack.mitre.org/techniques/T1053/005/)  
**Log source:** Windows Security log, event 4698 (needs Audit Other Object Access Events)

---

## What It Detects

A new scheduled task whose definition runs a script interpreter or points into a user writable folder. It reads the task XML, so it also catches tasks created through the GUI or an API and not only `schtasks.exe`.

## Test Results

- Two samples with one event 4698 each: both matched, each a `cmd.exe` task using a `Temp` folder

Data: [Scheduled task sample (EVTX-ATTACK-SAMPLES)](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES/blob/HEAD/Execution/temp_scheduled_task_4698_4699.evtx), [Task spawning a shell (attack_data)](https://github.com/splunk/attack_data/tree/HEAD/datasets/attack_techniques/T1053.005/winevent_scheduled_task_created_to_spawn_shell)

## Likely False Positives

- Software updaters that run from `AppData` or `ProgramData`
- IT maintenance tasks that call PowerShell or `cmd.exe`
- Built in tasks registered again after a Windows or antivirus update

## What It Misses

- A task that runs a binary from a normal looking system path
- An existing task that is changed rather than created (event 4702)
- Folders written as environment variables, such as `%APPDATA%`, with none of the listed words

## Source Writeups

- [Windows Threat Detection 3](../../tryhackme/modules/SOC-Level-1/09-windows-security-monitoring/04-Windows-Threat-Detection-3/README.md)
- [Boogeyman 2](../../tryhackme/modules/SOC-Level-1/14-capstone-challenges/03-Boogeyman-2/README.md)
- [Alert Triage With Splunk](../../tryhackme/modules/SOC-Level-1/13-siem-triage-for-soc/02-Alert-Triage-With-Splunk/README.md)
