# TryHackMe Room: Geolocating Images

**Path:** Stand-alone room (OSINT)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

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

**Explanation:** The room wanted the name that identifies it uniquely, not a generic one.

---

## Task 7: Image 4

### Q1: Where was it taken?

Abbey Road

---

## Task 8: Done

### Q1: Check the links

No answer needed.

### Common Struggles

- Accepting the first visually similar result without checking details
- Relying on one search engine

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

- Photos shared by staff can reveal sites and layouts
- State confidence and evidence for any location claim
