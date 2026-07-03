# Keyword Difficulty Scorer

## Purpose

Not all keywords deserve your time. This skill scores every target keyword on three axes — difficulty, winnability, and intent — then splits them into a Chase list (go after this quarter) and a Skip list (don't waste cycles). The output gives the SEO team a prioritized hit list grounded in competitive reality, not vanity volume.

## Inputs

The user must provide:

1. **Keyword list** — one keyword per line
2. **Domain** — the user's domain (default: enmessara.ai)
3. **Top 3 competitors** — named competitor domains to benchmark against

If any input is missing, ask for it before proceeding. Do not guess competitors.

---

## Scoring Framework

### 1. Difficulty Score (0–100)

Score each keyword's difficulty based on three factors:

| Factor | Weight | How to Score |
|---|---|---|
| **SERP composition** | 40% | Count how many top-10 results come from DA 70+ domains. 0–2 = low (0–30), 3–5 = medium (31–60), 6+ = high (61–100) |
| **Commercial intent saturation** | 30% | How many top-10 results are commercial pages vs. informational. High commercial saturation = harder to crack without matching authority |
| **SERP features present** | 30% | AI Overview present (+20), Featured Snippet locked by competitor (+15), Video carousel (+10), PAA boxes (+5). Sum and normalize to 0–100 |

**Final Difficulty** = weighted average of the three factors, rounded to nearest integer.

### 2. Winnability Score (0–100)

Score each keyword's winnability for THIS specific domain:

| Factor | Weight | How to Score |
|---|---|---|
| **Existing topical authority** | 40% | Does the domain already have indexed content in this keyword's topic cluster? 5+ relevant pages = high (70–100), 2–4 = medium (40–69), 0–1 = low (0–39) |
| **Backlink gap** | 35% | Compare the user's domain DA/DR to the #10 result's DA. Gap < 10 = high winnability (70–100), 10–25 = medium (40–69), 25+ = low (0–39) |
| **Content gap opportunity** | 25% | Are existing top-10 results thin, outdated, or missing key subtopics? Major gap = high (70–100), some gap = medium (40–69), no gap = low (0–39) |

**Final Winnability** = weighted average, rounded to nearest integer.

### 3. Intent Classification

Classify each keyword into exactly one category:

| Code | Intent | Definition | Example |
|---|---|---|---|
| **I** | Informational | User wants to learn or understand | "what is AI SEO" |
| **CI** | Commercial Investigation | User is comparing options before buying | "best AI SEO tools 2026" |
| **T** | Transactional | User is ready to buy or sign up | "buy AI SEO audit" |
| **N** | Navigational | User is looking for a specific brand/page | "enmessara ai pricing" |

---

## Verdict Logic

Each keyword gets one verdict:

| Verdict | Rule |
|---|---|
| **Chase** | Winnability >= 60 |
| **Defer** | Winnability 31–59 AND Difficulty < 80 |
| **Skip** | Difficulty >= 80 AND Winnability <= 30 |

Keywords that don't match Skip or Chase criteria default to Defer.

---

## Output Format

### Primary Table

Output a markdown table:

```
| Keyword | Difficulty | Winnability | Intent | Verdict |
|---|---|---|---|---|
| [keyword] | [0-100] | [0-100] | [I/CI/T/N] | [Chase/Defer/Skip] |
```

Sort by Winnability descending.

### Chase This Quarter

List all keywords with Verdict = Chase, sorted by Winnability descending. For each, add one line explaining WHY it's winnable for this domain specifically.

### Skip List

List all keywords with Verdict = Skip. For each, add one line explaining the specific barrier (name the competitor or SERP feature blocking it).

### Defer List

List all keywords with Verdict = Defer. For each, add one line stating what would need to change to move it to Chase (e.g., "Need 3 more cluster pages indexed" or "Close DA gap by 15 points").

---

## Closing Analysis

End with two sections:

**Top 3 reasons the Skip list is unwinnable for this domain:**
Name specific competitors, DA gaps, or SERP features that make these keywords not worth pursuing this quarter.

**Top 3 reasons the Chase list is winnable for this domain:**
Name specific authority signals, content advantages, or competitive gaps that make these keywords realistic targets.

---

## Output File

Write results to: `output/keywords/KEYWORD-DIFFICULTY-{domain}-{YYYY-MM-DD}.md`

Include a YAML frontmatter block:

```yaml
---
domain: [domain]
competitors: [competitor1, competitor2, competitor3]
date: [YYYY-MM-DD]
total_keywords: [count]
chase_count: [count]
defer_count: [count]
skip_count: [count]
skill: keyword-difficulty-scorer
---
```
