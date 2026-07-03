# E-E-A-T Content Grader

## Purpose

Google's Quality Rater Guidelines weight E-E-A-T signals across all competitive queries. AI search platforms use similar trust heuristics to decide which sources to cite. This skill grades every page on four dimensions — Experience, Expertise, Authority, Trust — and outputs specific, named fixes tied to specific paragraphs, not generic recommendations.

"Add an author bio" is not a fix. "Add a 3-sentence author bio under the H1 that mentions 12 years in B2B SaaS PR and links to a Wired byline" is a fix.

## Inputs

The user must provide:

1. **Page URL** — or pasted page content if the URL is behind a paywall or not yet published
2. **Topic** — what the page is about (e.g., "AI-powered SEO auditing for mid-market SaaS")
3. **Author bio** (optional) — the author's credentials, publications, and relevant experience. If not provided, check the page itself for a byline or bio section

If the page URL is missing, ask for it. If the topic isn't clear from the content, ask.

---

## Grading Framework

### EXPERIENCE — 0 to 100

Does the content show first-person operator experience? This is the difference between "SEO audits improve rankings" (reporting) and "We ran 47 audits last year and the median client moved from position 18 to position 6 in 90 days" (operating).

| Signal | Points | Scoring |
|---|---|---|
| **First-person voice** | 20 | 20 = consistent "we did X" with named specifics; 10 = occasional first-person but generic; 0 = third-person throughout |
| **Specific examples with details** | 25 | 25 = 3+ examples with named metrics, timeframes, or outcomes; 15 = 1–2 examples with some detail; 5 = vague references; 0 = none |
| **Named clients, projects, or case studies** | 20 | 20 = named clients with permission or anonymized with enough detail to be credible; 10 = generic "a client" references; 0 = none |
| **"We ran this and here's what happened" framing** | 20 | 20 = clear before/after with methodology; 10 = results mentioned without method; 0 = no results framing |
| **Original screenshots, data, or artifacts** | 15 | 15 = original visuals from real work; 8 = stock or generic visuals; 0 = no visuals or text-only |

### EXPERTISE — 0 to 100

Does the author know this topic at a depth that goes beyond surface-level summarization?

| Signal | Points | Scoring |
|---|---|---|
| **Author bio matches the topic** | 25 | 25 = bio shows direct professional experience in this exact topic area; 15 = bio shows adjacent expertise; 5 = bio exists but is unrelated; 0 = no bio |
| **Claims supported by data or citations** | 25 | 25 = 80%+ of factual claims have a named source, link, or data point; 15 = 50–79%; 5 = under 50%; 0 = no citations |
| **Depth beyond page-1 Google results** | 20 | 20 = covers subtopics, edge cases, or nuances that competitors miss; 10 = matches competitor depth; 0 = thinner than top-3 competitors |
| **Technical accuracy** | 15 | 15 = no factual errors or misleading simplifications; 8 = minor inaccuracies; 0 = material errors |
| **Original frameworks, models, or terminology** | 15 | 15 = introduces a named framework or model; 8 = applies existing frameworks with original analysis; 0 = no frameworks |

### AUTHORITY — 0 to 100

Is the publisher or author recognized as a source on this topic by the broader web?

| Signal | Points | Scoring |
|---|---|---|
| **External citations from Tier-1 publications** | 30 | 30 = cited by 3+ Tier-1 publications (Forbes, NYT, Wired, HBR, industry-specific top outlets) on this topic; 15 = 1–2 citations; 0 = none |
| **Domain topical authority** | 25 | 25 = domain has 20+ indexed pages on this topic cluster; 15 = 10–19 pages; 8 = 3–9 pages; 0 = fewer than 3 |
| **Author presence on topic elsewhere** | 20 | 20 = author has published on this topic on 3+ other reputable sites; 10 = 1–2 other sites; 0 = no external presence |
| **Inbound links to this specific page** | 15 | 15 = page has earned editorial links from relevant domains; 8 = has links but from low-relevance sources; 0 = no inbound links |
| **Brand mentions in AI search results** | 10 | 10 = domain is cited in AI Overview, Perplexity, or ChatGPT results for this topic; 5 = cited for adjacent topics; 0 = not cited |

### TRUST — 0 to 100

Can a skeptical reader verify claims, identify the author, and understand commercial motivations?

| Signal | Points | Scoring |
|---|---|---|
| **Clear byline with real name** | 20 | 20 = full name, photo, linked bio page; 10 = name only; 0 = no byline or "Admin" |
| **Publication and update dates** | 15 | 15 = both published and last-updated dates visible; 8 = published date only; 0 = no dates |
| **Citations and footnotes** | 20 | 20 = inline citations linked to sources, with a reference section; 10 = some linked sources; 0 = no citations |
| **Commercial disclosure** | 15 | 15 = affiliate links, sponsorships, or product relationships clearly disclosed; 8 = partial disclosure; 0 = undisclosed commercial relationships present |
| **Methodology or editorial policy** | 15 | 15 = explains how data was gathered, products tested, or conclusions reached; 8 = partial methodology; 0 = none |
| **Contact and corrections pathway** | 15 | 15 = clear way to contact the author or submit corrections; 8 = generic contact form; 0 = no contact method |

---

## Scoring Output

### Per-Page Score Table

```
| Dimension | Score | Grade | Lowest-Hanging Fix |
|---|---|---|---|
| Experience | [0-100] | [A/B/C/D/F] | [One specific sentence describing the fix] |
| Expertise | [0-100] | [A/B/C/D/F] | [One specific sentence describing the fix] |
| Authority | [0-100] | [A/B/C/D/F] | [One specific sentence describing the fix] |
| Trust | [0-100] | [A/B/C/D/F] | [One specific sentence describing the fix] |
| **Overall** | **[avg]** | **[grade]** | |
```

Grade scale: A = 80–100, B = 65–79, C = 50–64, D = 35–49, F = 0–34.

### Signal-Level Detail

For each dimension, list every signal with its score and a one-line note on what was found (or not found):

```
**Experience (Score: [X]/100)**
- First-person voice: [X]/20 — [what was found]
- Specific examples: [X]/25 — [what was found]
- Named clients/projects: [X]/20 — [what was found]
- Results framing: [X]/20 — [what was found]
- Original artifacts: [X]/15 — [what was found]
```

Repeat for all four dimensions.

---

## Top 3 Fixes by Impact

End with the 3 changes that would move the overall E-E-A-T score the most. Each fix must be specific enough to hand to a writer and execute without further research:

```
### Fix 1: [Action] — Estimated score impact: +[X] points

**Where:** [Name the exact section, paragraph, or page element. e.g., "The third paragraph under the H2 'How AI SEO Works'"]
**Current state:** [What's there now — quote the text or describe the gap]
**Fix:** [Exactly what to write, add, or restructure. Include word counts, source suggestions, or schema snippets as needed]
**Why this moves the score:** [Which signal(s) this addresses and how many points it recovers]
```

### What These Fixes Won't Solve

If the page has Authority gaps that require external coverage (Tier-1 press mentions, editorial backlinks), state this explicitly:

> **Authority gap notice:** This page scores [X]/100 on Authority. Fixes 1–3 address Experience, Expertise, and Trust — those are within editorial control. Moving Authority above [threshold] requires [specific type of external coverage]. Consider pairing this work with a digital PR partner targeting [named publications].

---

## Cross-Skill References

- Feed pages identified by [[content-gap-finder]] through this grader before publishing to ensure they launch with strong E-E-A-T
- Feed this grade into [[featured-snippet-optimizer]] — snippet rewrites should not degrade E-E-A-T signals
- Authority dimension connects to [[geo-citability]] — if AI search platforms aren't citing you, Authority will remain low
- Trust dimension connects to [[geo-schema]] — structured data (author markup, article schema) reinforces trust signals programmatically

---

## Output File

Write results to: `output/eeat/EEAT-GRADE-{domain}-{page-slug}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
page_url: [url]
topic: [topic]
date: [YYYY-MM-DD]
experience_score: [0-100]
expertise_score: [0-100]
authority_score: [0-100]
trust_score: [0-100]
overall_score: [0-100]
overall_grade: [A-F]
top_fix_impact: [estimated points]
skill: eat-content-grader
---
```
