# TryHackMe Room: Linux System Hardening

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Boot, disk, firewall, SSH, accounts, updates and logs.

---

## Tasks 2-3: Boot and disk

**Q:** Command creating a GRUB password?  
**Answer:** `grub2-mkpasswd-pbkdf2`  
**Why:** Hashes the password.

**Q:** What does PBKDF2 stand for?  
**Answer:** `Password-Based Key Derivation Function 2`  
**Why:** Definition.

**Q:** What does LUKS stand for?  
**Answer:** `Linux Unified Key Setup`  
**Why:** Definition.

**Q:** Vault flag?  
**Answer:** `THM{LUKS_not_LUX}`  
**Why:** Opened the volume.

---

## Tasks 4-6: Firewall, SSH, accounts

**Q:** Other allowed TCP port?  
**Answer:** `12526`  
**Why:** Firewall rules.

**Q:** Allowed UDP port?  
**Answer:** `14298`  
**Why:** Firewall rules.

**Q:** Flag in sshd_config?  
**Answer:** `THM{secure_SEA_shell}`  
**Why:** File content.

**Q:** Shell to disable an account?  
**Answer:** `/sbin/nologin`  
**Why:** Blocks login.

**Q:** sudoers group on Red Hat?  
**Answer:** `wheel`  
**Why:** Convention.

**Q:** sudoers group on Debian?  
**Answer:** `sudo`  
**Why:** Convention.

**Q:** Other user in the sudo group?  
**Answer:** `blacksmith`  
**Why:** Group membership.

---

## Tasks 7-9: Software, updates, logs

**Q:** Secure replacement besides FTPS?  
**Answer:** `SFTP`  
**Why:** Runs over SSH.

**Q:** Update an older Red Hat system?  
**Answer:** `yum update`  
**Why:** Package manager.

**Q:** Update modern Fedora?  
**Answer:** `dnf update`  
**Why:** Package manager.

**Q:** Update Debian?  
**Answer:** `apt update && apt upgrade`  
**Why:** Refresh then upgrade.

**Q:** What does yum stand for?  
**Answer:** `Yellowdog Updater, Modified`  
**Why:** Definition.

**Q:** What does dnf stand for?  
**Answer:** `Dandified YUM`  
**Why:** Definition.

**Q:** Flag in sources.list?  
**Answer:** `THM{not_Advanced_Persistent_Threat}`  
**Why:** File content.

**Q:** Last 15 lines of kern.log?  
**Answer:** `tail -n 15 kern.log`  
**Why:** tail.

**Q:** Lines containing "denied" in secure?  
**Answer:** `grep denied secure`  
**Why:** grep.
