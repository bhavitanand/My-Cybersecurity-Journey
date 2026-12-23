# Encoded PowerShell Command

**Rule:** [powershell-encoded-command.yml](powershell-encoded-command.yml) (Sigma)  
**Status:** Run against public sample data, alerts  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1059.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/), [T1027.010 Command Obfuscation](https://attack.mitre.org/techniques/T1027/010/)  
**Log source:** Process creation with command line: Sysmon event 1, or Security 4688 with command line logging

---

## What It Detects

PowerShell started with `-EncodedCommand` or any of its short forms (`-e`, `-ec`, `-enc` and so on) followed by a Base64 block. The match on the Base64 block keeps `-ExecutionPolicy` from triggering it.

## Test Results

- Sysmon samples: matched all 3 encoded commands, started by `cmd.exe` and `explorer.exe`
- Did not alert on the other PowerShell processes in those samples

Data: [Encoded PowerShell samples (attack_data)](https://github.com/splunk/attack_data/tree/HEAD/datasets/attack_techniques/T1059.001/encoded_powershell)

## Likely False Positives

- Management and deployment tools that encode scripts to avoid quoting problems
- Some monitoring agents and installers

## What It Misses

- Code decoded inside the script with `FromBase64String`, with no encoded switch on the command line
- Switches typed with a Unicode dash instead of a hyphen or slash
- A renamed `powershell.exe` if the log has no `OriginalFileName` (4688 does not)

## Source Writeups

- [Living Off the Land Attacks](../../tryhackme/modules/SOC-Level-1/11-malware-concepts-for-soc/03-Living-Off-the-Land-Attacks/README.md)
- [Boogeyman 1](../../tryhackme/modules/SOC-Level-1/14-capstone-challenges/02-Boogeyman-1/README.md)
