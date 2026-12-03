# TryHackMe Room: Content Discovery

**Path:** Stand-alone room (Web security)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

Content discovery finds pages and files that exist on a web server but are not meant to be found or are not linked. Three approaches are combined: manual checks, open-source intelligence and automated enumeration with Gobuster.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Definitions | ✔ |
| 2 | Common files | robots.txt, sitemap | ✔ |
| 3 | Headers and framework | Fingerprinting | ✔ |
| 4 | Search engines | Dorking, Wappalyzer | ✔ |
| 5 | Repositories and archives | Wayback, GitHub, S3 | ✔ |
| 6 | Gobuster | Directories | ✔ |
| 7 | Subdomains and vhosts | dns and vhost modes | ✔ |
| 8 | Conclusion | Workflow | ✔ |

---

# Key Concepts Covered (Module-Level)

- Files that leak structure
- Header and framework fingerprinting
- Default credentials
- Public history of removed content
- Wordlists
- Subdomain versus virtual host

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Targets include staff portals, old versions, backups, configuration files and admin panels.

---

### Definition of Content

Pages, files, directories, admin portals, configuration files and backups. The interest is in what exists but is not linked or was not meant to be public.

---

### Q1: Ready to learn

No answer needed.

---

## Task 2: Common Files

### Key Learning

- `robots.txt` asks crawlers to skip paths; it is not access control and often lists sensitive ones
- `sitemap.xml` lists wanted pages, sometimes including staging or hidden ones; parameters such as `id=` suggest input points

---

### Why These Files Exist

Both serve search engines. `robots.txt` asks crawlers to stay out of places, and `sitemap.xml` invites them to others. Neither enforces anything, so each reveals something about how the owner sees the site.

---

### Q1: Directory disallowed in robots.txt?

/staff-portal

### Q2: Secret area in sitemap.xml?

/s3cr3t-area

---

## Task 3: Headers and Framework Stack

### Key Learning

`curl -v` shows `Server`, `X-Powered-By` and custom headers. Once the framework is known, its documentation gives default paths and credentials.

---

### Fingerprint, Then Read the Manual

Headers, page comments, copyright notices and favicons point to a framework. Its public documentation then describes default directories, admin paths and default credentials, turning a fingerprint into specific places to check.

---

### Q1: Flag in the X-FLAG header?

THM{HEADER_FLAG}

### Q2: Flag from the framework's admin portal?

THM{CHANGE_DEFAULT_CREDENTIALS}

**Explanation:** A page comment pointed to the framework, whose documented portal still used default credentials.

### Insight

Default credentials turn a discovered path into an immediate compromise.

---

## Task 4: Search Engines and Web Tools

### Key Learning

| Operator | Effect |
|----------|--------|
| `site:` | Limit to a domain |
| `inurl:` | Word in the URL |
| `filetype:` | File type |
| `intitle:` / `intext:` | Word in title / body |
| `cache:` | Cached copy (Google has since retired this operator) |

Wappalyzer identifies the technology stack.

---

### Search as a Source

Dorking asks the search engine what it already indexed, so nothing is sent to the target for the search itself. Operators combine to narrow results, for instance by domain and file type. Technology profilers add version numbers that help match known issues.

---

### Q1: Operator that limits to one site?

site:

### Q2: Tool that identifies technologies?

Wappalyzer

---

## Task 5: Repositories and Archives

### Key Learning

The Wayback Machine shows removed pages. GitHub **commit history** keeps secrets deleted later. S3 buckets (`https://name.s3.amazonaws.com`) with names like `company-backup` are often misconfigured.

---

### History Does Not Disappear

Archived snapshots may show pages removed from the live site whose endpoints still respond. In Git, each commit is kept, and organisations often forget that a cleaned-up file still exists earlier in history. Bucket names tend to follow the company name plus a purpose, which makes them guessable.

---

### Q1: Wayback Machine address?

https://web.archive.org/

### Q2: S3 URL ending?

.s3.amazonaws.com

### Insight

A leaked secret must be rotated; deleting the commit later does not undo exposure.

---

## Task 6: Gobuster Fundamentals

### Key Learning

Modes `dir`, `dns`, `vhost`. Flags: `-u` URL, `-w` wordlist, `-t` threads, `-o` output, `--delay`, `-x` extensions, `-r` follow redirects, `-k` skip TLS checks, `-s` status codes. SecLists supplies wordlists.

---

### Choosing a Wordlist

Results can only be as good as the list. A small common list is fast for a first pass; a larger one covers more at the cost of time and noise. Status codes need reading: a redirect or a forbidden response still shows that something exists.

---

### Reading the Results

Besides ordinary pages, the lab scan showed a customer area that redirects to login, a development log, a private folder and the two crawler files. Each is a lead of a different strength.

---

### Q1: Directory starting with /mo?

/monthly

### Q2: Log file discovered?

/development.log

---

## Task 7: Subdomains and Virtual Hosts

### Key Learning

A **subdomain** is resolved by DNS; a **virtual host** is chosen by the web server from the Host header. `vhost` mode cycles that header; `--append-domain` builds names and `--exclude-length` filters the default response.

---

### Setting Up Name Resolution

Lab domains do not exist in public DNS, so the room configures the resolver and hosts file first. In vhost mode the server returns a default page for unknown names, which is why filtering by response size matters. A scan finding nothing is also a result: it suggests concentrating on the main site.

---

### Q1: Besides dns and -w, which flag is required?

-d

### Q2: Virtual hosts on acmeitsupport.thm returning 200?

3

### Common Struggles

- Not filtering by length, so everything appears to exist

---

## Task 8: Conclusion

---

### Method Order

Manual checks give quick findings, open sources show what is already public, and automation supplies breadth. Their results feed the next testing stage.

---

### Q1: Completed

No answer needed.

---

# Tools / Technologies Introduced

- curl, Gobuster, SecLists, Wappalyzer, Wayback Machine

---

# Cheat Sheet

```bash
curl -v http://<target>
gobuster dir -u http://<target> -w <wordlist> -x php,txt
gobuster dns -d <domain> -w <wordlist>
gobuster vhost -u http://<target> --domain <domain> -w <wordlist> --append-domain --exclude-length <n>
```

---

# Reflection

Manual checks are quick and quiet; brute force is thorough and obvious. Order matters.

### From a SOC / DFIR POV

- Many 404s from one client is a clear enumeration signature
- Remove development logs and backups from web roots
