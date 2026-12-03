# TryHackMe Room: Linux System Hardening

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Linux)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room hardens a Linux system layer by layer, from the **keyboard** to the **logs**.

It covers:

- GRUB passwords and LUKS disk encryption
- iptables, nftables and ufw
- SSH hardening
- sudo, password policy and unused accounts
- Software, updates and log files

> Boot access is **root access**, so layer the defences

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Physical Security | GRUB password | ✔ |
| 3 | Filesystem Partitioning and Encryption | LUKS | ✔ |
| 4 | Firewall | netfilter front-ends | ✔ |
| 5 | Remote Access | SSH | ✔ |
| 6 | Securing User Accounts | sudo and nologin | ✔ |
| 7 | Software and Services | Attack surface | ✔ |
| 8 | Update and Upgrade Policies | apt, dnf, yum | ✔ |
| 9 | Audit and Log Configuration | /var/log | ✔ |
| 10 | Conclusion | Change management habits | ✔ |

---

# Key Concepts Covered

- Defence in depth on one host
- Default deny firewalls
- Key-based SSH without root login
- Supported releases and patched kernels

---

# Room Notes & Task Breakdown

---

## Task 2: Physical Security

**Room Objective:**  
Protect the boot process.

---

### Key Learning

- Physical access can bypass system controls
- A GRUB password protects boot settings

---

Anyone at the keyboard can use GRUB to reset the root password, or remove the disk. Layers include locked rooms, a BIOS/UEFI boot password (impractical for servers) and a GRUB password (not relevant on cloud VMs with no console access).

```bash
grub2-mkpasswd-pbkdf2    # produces the hash to put in the GRUB config
```

---

**Boot access is root access**: with physical access, the GRUB bootloader can be used to reset the root password. A firmware boot password suits personal machines, not servers that must restart unattended. A GRUB password protects the advanced boot options:

```bash
grub2-mkpasswd-pbkdf2
```

The generated hash goes into the GRUB configuration. It makes no sense on a cloud VM, where there is no physical terminal. A stolen disk needs a further layer, encryption.

---

### Q1: What command can you use to create a password for the GRUB bootloader?

`grub2-mkpasswd-pbkdf2`

**Explanation:**  
It hashes the password with PBKDF2 for the configuration.

---

### Q2: What does PBKDF2 stand for?

`Password-Based Key Derivation Function 2`

**Explanation:**  
It repeats hashing many times to slow guessing.

---

### Insight

> Whoever controls boot can often control the system

---

### Common Struggles

- Hardening software on an unprotected machine

---

## Task 3: Filesystem Partitioning and Encryption

**Room Objective:**  
Make a stolen disk useless.

---

### Key Learning

- Disk encryption (LUKS) protects data at rest
- Separate partitions limit the effect of a full or abused area
- LUKS needs the passphrase before data can be read

---

**LUKS** has a partition header, up to eight key slots (each holding the master key encrypted with one passphrase) and the encrypted bulk data.

```bash
cryptsetup -y -v luksFormat /dev/sdb1    # destroys existing data
cryptsetup luksOpen /dev/sdb1 EDCdrive
mkfs.ext4 /dev/mapper/EDCdrive
mount /dev/mapper/EDCdrive /media/secure-USB
cryptsetup luksDump /dev/sdb1            # cipher, key slots, KDF
```

---

### How LUKS is laid out

| Part | Holds |
|-----|-------|
| Partition header | UUID, cipher, mode, key length and master key checksum |
| Key material slots (up to 8) | The master key encrypted with a user's password |
| Bulk data | The data, encrypted with the master key |

The password is run through **PBKDF2** with a salt and many iterations. Because users unlock the same master key, several passwords can open one volume.

```bash
lsblk
cryptsetup -y -v luksFormat /dev/sdb1
```

`luksFormat` destroys existing data on the partition named, so the device name needs checking first. The remaining steps map, format and mount the volume.

---

### Q1: What does LUKS stand for?

`Linux Unified Key Setup`

**Explanation:**  
The standard disk encryption format on most distributions.

---

### Q2: Open /home/tryhackme/secretvault.img with cryptsetup and mount it. What is the flag in the secret vault?

`THM{LUKS_not_LUX}`

**Explanation:**  
Read from the mounted volume after `cryptsetup luksOpen` with the given passphrase.

---

### Insight

> Encryption protects a powered off disk, not a running system

---

### Common Struggles

- Losing the passphrase with no backup

---

## Task 4: Firewall

**Room Objective:**  
Control what enters and leaves the host.

---

### Key Learning

- Allow only needed ports, deny the rest
- `ufw` and `iptables` manage filtering rules
- Review open ports against the services really needed

---

**netfilter** is the kernel framework; **iptables**, **nftables** and **ufw** are front-ends. Modern filtering is stateful. Rules match addresses and ports, not programs, so use SELinux or AppArmor to restrict by binary.

```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A OUTPUT -p tcp --sport 22 -j ACCEPT
iptables -A INPUT -j DROP
iptables -A OUTPUT -j DROP

nft add table fwfilter
nft add chain fwfilter fwinput { type filter hook input priority 0 \; }
nft add rule fwfilter fwinput tcp dport 22 accept

ufw allow 22/tcp
ufw status
```

Rule order matters. Either block everything and allow exceptions (tighter) or allow everything and block exceptions.

---

A firewall controls what may **enter** and what may **leave**. A host based firewall protects one machine. Without one, an exploit could open a listening port that anyone can connect to; with rules in place the port may open but nothing can reach it.

Early Linux firewalls were stateless, and flags could be crafted to look like part of an existing connection. Modern ones are **stateful** and match on IP and port fields as well as connection state.

---

### Q1: There is a firewall on the Linux VM allowing port 22 TCP. It is allowing another TCP port; what is it?

`12526`

**Explanation:**  
Found in the active firewall rules.

---

### Q2: What is the allowed UDP port?

`14298`

**Explanation:**  
Found in the same rules.

---

### Insight

> Default deny is easier to defend than a list of blocks

---

### Common Struggles

- Enabling the firewall before allowing SSH

---

## Task 5: Remote Access

**Room Objective:**  
Harden SSH.

---

### Key Learning

- Harden SSH: keys, no root login
- Key authentication resists password guessing
- Disabling direct root login keeps actions attributable

---

Threats are sniffing, password guessing and exploiting the service. Use SSH, never Telnet, and set in `/etc/ssh/sshd_config`:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

```bash
ssh-keygen -t rsa
ssh-copy-id username@server
```

Confirm key login works, and keep console access, before disabling passwords.

---

| Threat | Defence |
|-------|---------|
| Password sniffing | Use encrypted protocols: SSH, never Telnet |
| Password guessing | Disable root login and password authentication, use keys |
| Service exploitation | Keep the service updated |

```text
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
```

SSH servers are listening all day, every day, so an attacker has unlimited time to guess. Confirm key login works before turning passwords off.

---

### Q1: What flag is hidden in the sshd_config file?

`THM{secure_SEA_shell}`

**Explanation:**  
Read from the configuration file.

---

### Insight

> Keys remove password guessing

---

### Common Struggles

- Disabling passwords before testing the key

---

## Task 6: Securing User Accounts

**Room Objective:**  
Limit who can become root.

---

### Key Learning

- Use sudo, disable unused accounts, restrict shells
- Service accounts get `/sbin/nologin`
- Group membership such as `sudo` or `wheel` grants elevation

---

```bash
usermod -aG sudo username     # Debian, Ubuntu
usermod -aG wheel username    # Red Hat, Fedora
```

Work as a normal user with `sudo`. Disable direct root login by setting its shell to `/sbin/nologin`, and do the same for departed users and service accounts such as `www-data`. Password rules live in `/etc/security/pwquality.conf` or PAM, with options like `minlen`, `minclass` and `difok`.

---

```bash
usermod -aG sudo username     # Debian and Ubuntu
usermod -aG wheel username    # Red Hat and Fedora
```

To stop direct root logins, change root's shell in `/etc/passwd` to `/sbin/nologin` once another administrator account works.

Password rules come from `libpwquality` (`/etc/security/pwquality.conf` on Red Hat, PAM configuration on Debian):

| Option | Effect |
|-------|--------|
| `difok=5` | Characters that must differ from the old password |
| `minlen=10` | Minimum length |
| `minclass=3` | Required character classes |
| `badwords` | Words not allowed |
| `retry=2` | Attempts before an error |

---

### Q1: One way to disable an account is to edit the passwd file and change the account's shell. What is the suggested value?

`/sbin/nologin`

**Explanation:**  
It refuses interactive login.

---

### Q2: What is the name of the RedHat and Fedora systems sudoers group?

`wheel`

**Explanation:**  
The traditional name on Red Hat systems.

---

### Q3: What is the name of the sudoers group on Debian and Ubuntu systems?

`sudo`

**Explanation:**  
Debian-based systems use the command's name.

---

### Q4: Other than tryhackme and ubuntu, what is the username that belongs to the sudoers group?

`blacksmith`

**Explanation:**  
Listed as a member of the sudo group on the VM.

---

### Insight

> `/sbin/nologin` stops interactive use of service accounts

---

### Common Struggles

- Working as root out of habit

---

## Task 7: Software and Services

**Room Objective:**  
Reduce the attack surface.

---

### Key Learning

- Remove unneeded software and prefer secure protocols
- Every package adds possible vulnerabilities
- SFTP and SSH replace cleartext FTP and Telnet

---

Remove or disable what is not needed, close the matching ports, replace legacy protocols (Telnet, TFTP, FTP) and hide version banners.

---

Every package adds possible vulnerabilities.

- Do not install what is not needed, and remove or disable what no longer is
- Block unused ports, so a disabled service that gets started is still unreachable
- Replace legacy protocols: SSH for Telnet, SFTP for TFTP
- Remove **version banners**, which tell attackers the product, version and operating system

---

### Q1: Besides FTPS, what is another secure replacement for TFTP and FTP?

`SFTP`

**Explanation:**  
File transfer over SSH.

---

### Insight

> A service that is not installed cannot be exploited

---

### Common Struggles

- Leaving legacy cleartext services running

---

## Task 8: Update and Upgrade Policies

**Room Objective:**  
Keep to supported, patched releases.

---

### Key Learning

- Patch regularly with the distribution's package manager
- `apt` and `dnf` or `yum` update by distribution
- Long term support releases get fixes for longer

---

```bash
apt update && apt upgrade   # Debian, Ubuntu
dnf update                  # RHEL 8 and later, Fedora
yum update                  # RHEL 7 and earlier
```

Ubuntu LTS releases get five years of free updates, extendable with a subscription. Patch the **kernel** too: Dirty COW (2016) was a race condition giving local users root. Automatic updates are worth enabling on stable distributions.

---

| System | Commands |
|-------|----------|
| Debian, Ubuntu | `apt update` then `apt upgrade` |
| Red Hat 8 and later | `dnf update` |
| Red Hat 7 and earlier | `yum update` |

Ubuntu LTS releases get five years of free security updates and five more with a paid extension. Red Hat Enterprise Linux 9 has full, maintenance and extended phases. A release past support leaves the whole network exposed.

---

### Q1: What command would you use to update an older Red Hat system?

`yum update`

**Explanation:**  
yum predates dnf.

---

### Q2: What command would you use to update a modern Fedora system?

`dnf update`

**Explanation:**  
dnf is the current package manager.

---

### Q3: What two commands are required to update a Debian system? (Connect them with &&.)

`apt update && apt upgrade`

**Explanation:**  
Refresh the package lists, then install upgrades.

---

### Q4: What does yum stand for?

`Yellowdog Updater, Modified`

**Explanation:**  
It grew out of the Yellow Dog Linux updater.

---

### Q5: What does dnf stand for?

`Dandified YUM`

**Explanation:**  
The successor to yum.

---

### Q6: What flag is hidden in the sources.list file?

`THM{not_Advanced_Persistent_Threat}`

**Explanation:**  
Read from the APT sources file.

---

### Insight

> Most exploited flaws already have a fix

---

### Common Struggles

- Updating package lists without upgrading

---

## Task 9: Audit and Log Configuration

**Room Objective:**  
Know where the evidence is.

---

### Key Learning

- Logs in `/var/log` show what happened
- Authentication, kernel and system messages are separate files
- `grep` and `tail` answer most first questions

---

| File | Contents |
|------|----------|
| /var/log/messages | General messages |
| /var/log/auth.log | Authentication (Debian) |
| /var/log/secure | Authentication (Red Hat) |
| /var/log/wtmp, utmp | Login history, current logins |
| /var/log/kern.log | Kernel |
| /var/log/boot.log | Boot |

The room closes with good habits: document the host, test changes before production and record what you changed.

---

| Log | Contents |
|----|----------|
| `/var/log/messages` | General messages |
| `/var/log/auth.log`, `/var/log/secure` | Authentication on Debian, Red Hat |
| `/var/log/utmp` | Who is logged in now |
| `/var/log/wtmp` | Past logins and logouts |
| `/var/log/kern.log` | Kernel |
| `/var/log/boot.log` | Start up |

```bash
sudo tail -n 12 /var/log/boot.log
sudo grep FAILED /var/log/boot.log
```

The room's closing advice: document the host, test changes before production and record every change.

---

### Q1: What command can you use to display the last 15 lines of kern.log?

`tail -n 15 kern.log`

**Explanation:**  
`tail -n` sets the number of lines from the end.

---

### Q2: What command can you use to display the lines containing the word denied in the file secure?

`grep denied secure`

**Explanation:**  
`grep` prints matching lines.

---

### Insight

> Every package and service you remove is one you never have to patch or monitor

---

### Common Struggles

- Adding a DROP rule before the ACCEPT rule it should follow
- Locking yourself out of SSH
- Mixing up the sudo and wheel groups

---

# Tools / Technologies Introduced

- GRUB, cryptsetup (LUKS)
- iptables, nftables, ufw
- OpenSSH, libpwquality

---

# Linux Hardening Cheat Sheet

| Area | Action |
|------|--------|
| Boot | GRUB password |
| Disk | LUKS |
| Network | Default deny firewall |
| SSH | Keys only, no root |
| Accounts | sudo, nologin for unused |
| Patching | Supported release, kernel included |

---

# Reflection

Working on the VM made the layering concrete: each control covers a failure of the one before it.

> **Boot → Disk → Network → Access → Patch → Log**

### From a SOC / DFIR POV

- A new firewall rule or sudo group member is worth investigating
- `auth.log` and `wtmp` are the first places to check for access
- Forward logs off the host, since root can edit local ones
