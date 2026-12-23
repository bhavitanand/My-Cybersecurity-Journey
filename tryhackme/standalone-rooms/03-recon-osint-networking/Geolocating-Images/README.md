<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-geolocating-images.svg" alt="Geolocating Images banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Geolocating Images

**Path:** Stand-alone room (OSINT)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/geolocatingimages"><img src="https://cdn-images.tryhackme.com/room-icons/59bb6a64228a88219c0a9de1928226b8.jpeg" width="110" alt="Geolocating Images room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/geolocatingimages"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Working out where a picture was taken, using reverse image search first and then careful observation of what is in the frame, finishing with map verification.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Getting Started | Reverse search engines | ✔ |
| 2 | Image 1 | Reverse search | ✔ |
| 3 | Geolocating 101 | Worked webcam example | ✔ |
| 4 | Image 2 | Observation | ✔ |
| 5 | Helpful tips | Clues | ✔ |
| 6 | Image 3 | Observation | ✔ |
| 7 | Image 4 | Observation | ✔ |
| 8 | Done | Further practice | ✔ |

---

# Key Concepts Covered (Module-Level)

- Comparing Yandex, Bing and Google image search
- Landmarks, text and road details
- Verifying with map imagery and its capture date
- EXIF and post location tags

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Photo")
    n1("Visible clues")
    n2("Reverse image search")
    n3("Map imagery check")
    n4("Location")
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
  root((Geolocating Images))
    Getting Started
      Reverse search engines
    Image 1
      Reverse search
    Geolocating 101
      Worked webcam example
    Image 2
      Observation
    Helpful tips
      Clues
    Image 3
      Observation
    Image 4
      Observation
    Done
      Further practice
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Getting Started

### Key Learning

Start by asking where the image appears online. The author ranks Yandex far ahead for recognising scenes, then Bing, then Google, citing Bellingcat's comparison. Relative quality changes over time, so try several.

### Q1: Download the zip

No answer needed.

---

## Task 2: Image 1

### Q1: Which country?

China

---

## Task 3: Geolocating Images 101

**Room Objective:**  
Follow a worked example on a webcam.

### Key Learning

Reverse search found nothing, so the clues were used: a crest and logo, a glass building beside a concrete one, a road, and the university domain in the URL. Searching the logo name with the university led to a news article, then to the map. Street imagery was older than the building, so **check the capture date** before concluding something does not match.

### Q1

No answer needed.

---

## Task 4: Image 2 (no reverse search)

### Q1: Name of the place that likely set up the webcam?

Wrigleyville Sports

---

## Task 5: Tips

### Key Learning

| Clue | Narrows |
|------|---------|
| Religious and architectural style | Region |
| Language on signs and vehicles | Country |
| Driving side, plates, road markings, traffic lights | Country or state |
| Clothing and weather | Climate and season |
| EXIF and tagged location | Exact position, if present |

### Q1: Read the material

No answer needed.

---

## Task 6: Image 3 (no reverse search)

### Q1: Place the webcam faces?

Meudon Observatory

> [!NOTE]
> **Explanation:** The room wanted the name that identifies it uniquely, not a generic one.

---

## Task 7: Image 4

### Q1: Where was it taken?

Abbey Road

---

## Task 8: Done

### Q1: Check the links

No answer needed.

### Common Struggles

> [!WARNING]
> - Accepting the first visually similar result without checking details
> - Relying on one search engine

---

# Tools / Technologies Introduced

- Yandex, Bing, Google Images, Google Maps, Shodan (as image source), GeoGuessr for practice

---

# Cheat Sheet

1. Check metadata
2. Reverse search with several engines
3. List visible clues
4. Hypothesise
5. Verify on a map, noting imagery date

---

# Reflection

The useful habit is describing what is actually visible before guessing.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Photos shared by staff can reveal sites and layouts
> - State confidence and evidence for any location claim
