<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-google-dorking.svg" alt="Google Dorking banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Google Dorking

**Path:** Stand-alone room (OSINT)  
**Module Type:** Theory with light practice  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/googledorking"><img src="https://cdn-images.tryhackme.com/room-icons/24de724519d5a2f65efc6ae06fc2bbd9.png" width="110" alt="Google Dorking room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/googledorking"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

To use a search engine well you need to know how it collects pages. The room covers crawlers and indexing, SEO, `robots.txt`, sitemaps and the advanced operators known as Google dorking.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Search engines | Indexers | ✔ |
| 2 | Crawlers | Discovery and keywords | ✔ |
| 3 | SEO | Ranking | ✔ |
| 4 | robots.txt | Crawler rules | ✔ |
| 5 | Sitemaps | Routes | ✔ |
| 6 | Dorking | Operators | ✔ |

---

# Key Concepts Covered (Module-Level)

- Crawling and indexing
- Ranking factors
- robots.txt directives
- XML sitemaps
- Search operators and legality

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Crawler")
    n1("Index")
    n2("Ranking")
    n3("Search operators")
    n4("Exposed files")
    n5("robots.txt")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n0
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c1
    class n1 c2
    class n2 c3
    class n3 c4
    class n4 c5
    class n5 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Google Dorking))
    Search engines
      Indexers
    Crawlers
      Discovery and keywords
    SEO
      Ranking
    robots.txt
      Crawler rules
    Sitemaps
      Routes
    Dorking
      Operators
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Ye Ol' Search Engine

### Key Learning

Search engines are huge indexers that use crawlers (spiders) to collect content.

---

### More Than a Search Box

The room's point is that search engines hold indexed material a wordlist would never guess, which makes research one of a tester's core skills.

---

### Q1: Roger dodger

No answer needed.

---

## Task 2: Crawlers

### Key Learning

Crawlers find content directly and by following links. They record keywords in an index; a second site is discovered simply because the first links to it.

---

### Following Links

The room's example shows a crawler recording keywords from one site, finding a link to a second and indexing that too. A page can therefore be indexed without its owner ever submitting it, simply because something links to it.

---

### The Index as a Dictionary

Think of the index as a mapping from words to pages. A search looks up the word rather than visiting sites live, so results show what the crawler saw at the time of its visit. When several sites hold the same word, something has to order them, which leads to ranking.

---

### Q1: Collection of resources and their locations?

Index

### Q2: Technique used to retrieve website information?

Crawling

### Q3: Example of content gathered?

Keywords

---

## Task 3: Search Engine Optimisation

### Key Learning

Easier-to-index sites rank better: responsive design, crawlability and sitemaps, keywords. Exact algorithms are private, and ranking can also be bought through advertising.

---

### Why Rank Is Opaque

Responsiveness, crawlability and keywords count, but the engines do not publish how they are weighed.

---

### Q1: Compare SEO tool results

No answer needed.

### Insight

> [!TIP]
> Attackers abuse ranking too (SEO poisoning) to place malicious downloads high in results.

---

## Task 4: Robots.txt

**Room Objective:**  
Read and write crawler rules.

### Key Learning

Served from the web root. A deny list: what is not disallowed may be indexed.

| Keyword | Function |
|---------|----------|
| User-agent | Which crawler (`*` all) |
| Allow | May index |
| Disallow | Should not index |
| Sitemap | Sitemap location |

Patterns such as a trailing `$` can exclude file types.

---

### Directive Patterns

Rules can be given per crawler: allow one and refuse another. Disallowing a subdirectory leaves the rest of its parent indexable. Pattern matching can exclude whole file types, useful for configuration files, though excluding them from search does not stop anyone requesting them.

---

### Files That Should Not Be Indexed

Configuration files and administrator login pages are the room's examples of content an owner would not want in results.

---

### First File Read

A crawler reads `robots.txt` before indexing the rest. Its rules are directions to cooperative crawlers; they decide indexing, not access.

| Goal | Approach |
|------|----------|
| Admit one search engine only | A rule group naming it, and a refusal for others |
| Hide one folder | A Disallow line for it |
| Keep a nested folder out | Disallow the deeper path only |
| Exclude a file type | A pattern ending in the extension |

---

### Q1: Location on ablog.com?

ablog.com/robots.txt

### Q2: Where would a sitemap be?

/sitemap.xml

### Q3: Only allow Bingbot?

User-agent: Bingbot

### Q4: Block `/dont-index-me/`?

Disallow: /dont-index-me/

### Q5: Linux configuration file extension to hide?

.conf

### Insight

> [!TIP]
> Listing a secret path in robots.txt advertises it. Protect it with authentication.

---

## Task 5: Sitemaps

### Key Learning

XML files listing the routes to content, saving the crawler the work of discovering them.

---

### Sitemaps and Efficiency

A sitemap hands the crawler its routes, much as a wordlist saves guessing. Easy crawling helps ranking.

---

### What a Sitemap Reveals

It shows the site's structure of sections and pages. For an owner it improves coverage; for someone assessing the site it is a ready-made list of places to look.

---

### Q1: File structure?

XML

### Q2: Real-life comparison?

Map

### Q3: Keyword for the path to content?

Route

---

## Task 6: What is Google Dorking?

**Room Objective:**  
Refine queries.

### Key Learning

| Operator | Effect |
|----------|--------|
| `"phrase"` | Exact match |
| `site:` | One domain |
| `filetype:` | Extension |
| `intitle:` | Words in title |
| `cache:` | Cached copy (since retired by Google) |

```text
site:bbc.co.uk filetype:pdf
```

Searching public index data is legal; what you do with results, including accessing exposed systems, may not be.

---

### Narrowing Results

Quotation marks force an exact phrase and `site:` removes other domains, which can move a wanted source from far down to the top. The legality of searching does not extend to using what is found, such as opening an exposed login or downloading private files.

---

### Combining Operators

Each operator removes results, so adding them one at a time shows which condition matters. Typical defensive checks are for documents of sensitive types, login pages and open directory listings on your own domain.

---

### Q1: Query bbc.co.uk about flood defences?

site: bbc.co.uk flood defences

### Q2: Search by file type?

filetype:

### Q3: Look for login pages?

intitle: login

> [!NOTE]
> **Explanation:** The space after the colon is how the room's answers are formatted. In real queries write operators with no space.

---

# Tools / Technologies Introduced

- Google operators, SEO checkers

---

# Cheat Sheet

```text
site:example.com filetype:pdf
site:example.com intitle:login
"exact phrase" site:example.com
```

---

# Reflection

Running these against your own domain is a cheap exposure audit.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Check periodically for indexed configuration, backup and log files
> - Warn users that top results can be malicious
