# Anchor Text Balancer

## Purpose

Google's Penguin algorithm penalizes unnatural anchor text profiles. A site with 15% exact-match commercial anchors looks like it bought links. A site with 20% branded anchors looks like nobody knows the brand name. This skill classifies every anchor, compares the distribution to safe-zone benchmarks calibrated to domain age and niche, identifies the specific anchors driving any imbalance, and outputs the exact distribution to target for the next 100 links.

## Inputs

The user must provide:

1. **Backlink export with anchor text column** — from Ahrefs or Semrush. Must include:
   - Referring page URL
   - Referring domain
   - Anchor text
   - Link type (dofollow/nofollow/UGC/sponsored)
   - Domain Rating (DR) or Domain Authority (DA)

Helpful additional fields:
   - Target URL (which page the link points to)
   - First seen date
   - Referring page traffic

2. **Domain** — the user's domain (default: enmessara.ai)
3. **Brand name** — the brand name and common variations (e.g., "Enmessara," "Enmessara AI," "enmessara.ai")
4. **Domain age** — approximate years since first index (affects benchmark calibration)
5. **Primary commercial keywords** — the 5–10 keywords the user most wants to rank for (needed to classify exact-match vs. partial-match)

If anchor text data is missing, ask for it. If brand name or commercial keywords aren't provided, extract the brand from the domain and ask for commercial keywords.

---

## Anchor Classification

Classify every anchor into exactly one category:

| Class | Definition | Examples |
|---|---|---|
| **Branded** | Contains the brand name, company name, or domain with no commercial keyword | "Enmessara," "Enmessara AI," "enmessara.ai," "the Enmessara team" |
| **Branded + keyword** | Brand name combined with a commercial keyword | "Enmessara AI SEO audit," "Enmessara's GEO tools" |
| **Exact-match commercial** | Exactly matches a target commercial keyword with no brand modifier | "AI SEO audit," "GEO optimization services," "SEO agency" |
| **Partial-match commercial** | Contains part of a target keyword or a close variation | "best AI audit tools," "optimization for AI search," "SEO auditing guide" |
| **Generic** | Non-descriptive navigational text | "click here," "read more," "learn more," "this article," "visit site," "here" |
| **URL / naked link** | The raw URL or a variation of it | "https://enmessara.ai/services," "enmessara.ai," "www.enmessara.ai" |
| **Natural phrase** | A descriptive phrase that isn't a target keyword | "this comprehensive guide to search visibility," "according to a recent analysis," "as demonstrated in their case study" |
| **Image (alt text)** | Link is on an image; anchor is the image alt attribute | Any alt text, or empty if no alt attribute |
| **Empty / no anchor** | Anchor text is empty, whitespace, or missing | "", " ", null |

### Classification Rules

- If an anchor could fit multiple categories, apply in this priority: Branded > Branded+keyword > Exact-match > Partial-match > Natural phrase > Generic
- Treat compound anchors literally — "Enmessara AI SEO audit" is Branded+keyword, not Exact-match
- Case-insensitive matching
- Strip leading/trailing whitespace before classifying
- Anchors in foreign languages: translate to determine category, then classify

---

## Safe-Zone Benchmarks

### Standard Benchmarks

| Anchor Class | Safe Range | Risk Below | Risk Above |
|---|---|---|---|
| **Branded** | 35–55% | < 30% (looks like nobody knows your brand) | > 65% (underutilizing contextual opportunities) |
| **Branded + keyword** | 3–8% | — | > 12% (looks manufactured) |
| **Exact-match commercial** | 1–5% | — | > 5% (Penguin trigger zone) |
| **Partial-match commercial** | 5–15% | — | > 20% (approaching manipulation) |
| **Generic** | 8–15% | < 5% (unnaturally low) | > 25% (link farm signature) |
| **URL / naked link** | 10–20% | < 5% | > 30% |
| **Natural phrase** | 10–25% | < 5% (not enough contextual links) | — |
| **Image (alt text)** | 3–10% | — | > 15% (image link spam) |
| **Empty / no anchor** | 0–5% | — | > 10% (broken or spammy links) |

### Calibration by Domain Age

Younger domains need a MORE conservative anchor profile because they haven't earned the benefit of the doubt:

| Domain Age | Exact-Match Cap | Partial-Match Cap | Branded Floor |
|---|---|---|---|
| < 1 year | 2% | 8% | 45% |
| 1–3 years | 3% | 12% | 40% |
| 3–5 years | 5% | 15% | 35% |
| 5+ years | 5% | 18% | 30% |

### Calibration by Niche Competitiveness

Highly competitive commercial niches (finance, insurance, legal, gambling, pharma) receive extra Penguin scrutiny. For these niches, reduce the exact-match cap by 1% and the partial-match cap by 3%.

---

## Analysis

### Step 1: Classify All Anchors

Process every anchor in the export and assign a class. Track:
- Total count per class
- Percentage of total per class
- Dofollow-only distribution (nofollow/UGC/sponsored anchors carry less Penguin risk)

### Step 2: Compare to Benchmarks

For each class, compare the actual percentage to the safe-zone range. Flag:

| Status | Criteria |
|---|---|
| **Safe** | Within benchmark range |
| **Warning** | Within 2% of a boundary |
| **Over-optimized** | Exceeds the upper boundary |
| **Under-represented** | Below the lower boundary |

### Step 3: Identify Imbalance Drivers

For any class flagged as Over-optimized or Under-represented:
- List the 10 most common anchors in that class
- For each, list the referring domains using it
- Flag if multiple referring domains use the same exact anchor (coordinated link building signal)
- Note the first-seen dates — a cluster of identical anchors in a short timeframe is a stronger Penguin signal than the same anchors acquired over years

### Step 4: Per-Target-URL Analysis

Break the anchor distribution down by target URL (the page the link points to):

- A single page with 30% exact-match anchors is a bigger risk than 5% site-wide
- Flag any target URL where exact-match commercial anchors exceed 8%
- Flag any target URL where the top single anchor text accounts for more than 25% of all links to that page (concentration risk)

---

## Output Format

### Anchor Distribution Table

```
| Anchor Class | Count | % of Total | Dofollow Only % | Safe Range | Status |
|---|---|---|---|---|---|
| Branded | [count] | [%] | [%] | 35–55% | [Safe/Warning/Over/Under] |
| Branded + keyword | [count] | [%] | [%] | 3–8% | [status] |
| Exact-match commercial | [count] | [%] | [%] | 1–5% | [status] |
| Partial-match commercial | [count] | [%] | [%] | 5–15% | [status] |
| Generic | [count] | [%] | [%] | 8–15% | [status] |
| URL / naked link | [count] | [%] | [%] | 10–20% | [status] |
| Natural phrase | [count] | [%] | [%] | 10–25% | [status] |
| Image (alt text) | [count] | [%] | [%] | 3–10% | [status] |
| Empty / no anchor | [count] | [%] | [%] | 0–5% | [status] |
```

### Risk Assessment

```
**Overall Penguin Risk: [Low / Moderate / High / Critical]**

| Risk Factor | Finding | Severity |
|---|---|---|
| Exact-match % | [current]% vs. [cap]% cap | [Safe/Warning/Danger] |
| Branded % | [current]% vs. [floor]% floor | [Safe/Warning/Danger] |
| Anchor concentration | Top anchor = [%] of all links | [Safe/Warning/Danger] |
| Coordinated anchors | [count] identical anchors from different domains in [timeframe] | [Safe/Warning/Danger] |
| Per-URL over-optimization | [count] target URLs with exact-match > 8% | [Safe/Warning/Danger] |
```

Risk level:
- **Low** — all classes within safe range, no coordination signals
- **Moderate** — 1–2 classes in Warning zone, or minor coordination signals
- **High** — any class in Over-optimized zone, or strong coordination signals
- **Critical** — exact-match > 10%, or multiple Over-optimized classes, or clear link scheme pattern

### Imbalance Drivers (if any class is flagged)

For each flagged class:

```
### [Class Name]: [Current %] (safe range: [range])

**Top 10 anchors driving this imbalance:**

| # | Anchor Text | Count | % of Class | Referring Domains | First Seen Range |
|---|---|---|---|---|---|
| 1 | [anchor] | [count] | [%] | [domain1, domain2, ...] | [date range] |
```

**Coordination flag:** [Yes/No — are multiple unrelated domains using the same anchor in a short timeframe?]

### Per-Target-URL Hotspots

```
| Target URL | Total Links | Exact-Match % | Top Anchor | Top Anchor % | Risk |
|---|---|---|---|---|---|
| [url] | [count] | [%] | [anchor] | [%] | [Safe/Flagged] |
```

Only show target URLs where exact-match > 8% or top single anchor > 25%.

### 10 Anchors to Deprioritize

If any class is over-represented, list the 10 specific anchors to stop using in future link building:

```
| # | Anchor Text | Current Count | Class | Why Deprioritize |
|---|---|---|---|---|
| 1 | [anchor] | [count] | [class] | [e.g., "Exact-match for primary keyword, already at 3.2% of profile — any more pushes past 5% cap"] |
```

---

## Recommended Distribution for Next 100 Links

Calculate the exact number of links per class needed to move the profile toward the center of the safe zone:

```
### Target Distribution: Next 100 Links

| Anchor Class | Current % | Target % | Links to Build | Example Anchors |
|---|---|---|---|---|
| Branded | [current] | [target] | [count] | "[brand name]," "[brand name] team," "[domain]" |
| Branded + keyword | [current] | [target] | [count] | "[brand] [keyword variation]" |
| Exact-match commercial | [current] | [target] | [count] | [if over-optimized: 0 until balance restores] |
| Partial-match commercial | [current] | [target] | [count] | "[keyword variation 1]," "[keyword variation 2]" |
| Generic | [current] | [target] | [count] | "read more," "check this out," "here" |
| URL / naked link | [current] | [target] | [count] | "[full URL]," "[short URL]" |
| Natural phrase | [current] | [target] | [count] | "[contextual phrase 1]," "[contextual phrase 2]" |
| Image (alt text) | [current] | [target] | [count] | "[descriptive alt text]" |

**Key rule:** Build ZERO exact-match commercial links until the current percentage drops below [threshold]% through dilution from other anchor types.
```

Provide 3–5 specific example anchors for each class that the user can give to PR and outreach teams as guidance.

---

## Cross-Skill References

- Anchor distribution by target URL should align with [[keyword-difficulty-scorer]] Chase keywords — but NOT with exact-match anchors
- [[backlink-quality-scorer]] Tier 1–2 publication links naturally produce branded and natural-phrase anchors — prioritize these sources
- Feed the recommended distribution into future outreach campaigns alongside [[content-gap-finder]] target pages
- If exact-match anchors are concentrated on pages flagged by [[internal-link-mapper]] as equity hubs, the Penguin risk is amplified — those pages pass tainted signals downstream

---

## Output File

Write results to: `output/backlinks/ANCHOR-BALANCE-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_source: [ahrefs|semrush]
total_anchors_analyzed: [count]
branded_percentage: [%]
exact_match_percentage: [%]
penguin_risk: [Low|Moderate|High|Critical]
over_optimized_classes: [count]
under_represented_classes: [count]
target_urls_flagged: [count]
anchors_to_deprioritize: [count]
skill: anchor-text-balancer
---
```
