# Content Cluster Builder

## Purpose

A single page ranks. A cluster dominates. This skill designs the complete hub + spoke architecture for any pillar topic: the pillar page structure, 15–20 supporting spoke pages with full internal linking maps, and a 6-month publishing calendar that builds link equity into the pillar from day one. The output is a production-ready content plan, not a strategy deck.

## Inputs

The user must provide:

1. **Pillar topic** — the broad topic to build the cluster around (e.g., "Generative Engine Optimization")
2. **Domain** — the user's domain (default: enmessara.ai)
3. **Target audience** — who the content is for (e.g., "Director-of-SEO at mid-market SaaS companies")
4. **Existing content** (optional) — URLs of pages already published on this topic. If provided, the cluster plan incorporates them as existing spokes rather than proposing duplicates

If the pillar topic or target audience is missing, ask. Do not assume the audience.

---

## Research Phase

Before designing the cluster, gather:

### 1. Keyword Universe

Search for the pillar topic and related terms to build a keyword map:
- Head term for the pillar (e.g., "generative engine optimization")
- Long-tail variations for spokes (e.g., "how to optimize for AI overviews," "GEO vs SEO," "AI citability scoring")
- PAA questions from the head term SERP
- Autocomplete suggestions
- Related searches from page 1

### 2. Competitor Cluster Analysis

Identify 2–3 competitors who already have clusters on this topic:
- How many pages do they have in this cluster?
- What subtopics do they cover?
- What's their pillar page structure?
- What gaps do they leave?

### 3. Existing Content Audit

If the user provided existing URLs:
- Fetch each page and extract topic, keyword focus, word count, and internal links
- Identify which spoke roles they already fill
- Flag pages that need updating vs. pages that can be incorporated as-is

---

## Pillar Page Design

### Pillar Page Specification

```
**Title:** [Exact title — include the primary keyword naturally]
**Target keyword:** [primary keyword]
**Secondary keywords:** [3–5 secondary keywords to weave in]
**Recommended word count:** [typically 3000–5000 for a pillar]
**Target URL:** [proposed URL path]
**Meta description:** [155 characters max, includes primary keyword and a clear value proposition]
```

### Pillar H2 Structure

Design 7–10 H2 sections that anchor the pillar. Each section must:
- Cover a distinct facet of the topic
- Map to one or more spoke pages (creating natural internal linking opportunities)
- Follow a logical reading flow (definition → why it matters → how it works → how to do it → tools → examples → FAQ)

```
| # | H2 Section | Purpose | Maps to Spoke(s) | Word Count |
|---|---|---|---|---|
| 1 | [H2 title] | [what this section covers] | [spoke title(s)] | [target words] |
| 2 | [H2 title] | [what this section covers] | [spoke title(s)] | [target words] |
...
```

### Pillar Page Rules

- The pillar summarizes each subtopic in 200–400 words, then links to the spoke for depth
- Every spoke page gets at least one contextual link from the pillar (not a list of links at the bottom — embedded in the relevant H2 section)
- Include a table of contents at the top
- Include FAQ schema (FAQPage JSON-LD) for the 5–8 most-searched questions
- Include Article schema with author markup

---

## Spoke Page Design

Design 15–20 spoke pages. For each spoke:

```
| # | Title | Target Keyword | Intent | Word Count | Spoke Type | Pillar Link Anchor | Cross-Links |
|---|---|---|---|---|---|---|---|
| 1 | [title] | [keyword] | [I/CI/T/N] | [count] | [type] | [anchor text + section] | [spoke #, spoke #, spoke #] |
```

### Spoke Types

Each cluster should include a mix of these types to cover all angles:

| Type | Count Target | Purpose |
|---|---|---|
| **How-to / tutorial** | 4–5 | Step-by-step guides for specific tasks within the topic |
| **Definition / explainer** | 2–3 | Define key terms and concepts for informational queries |
| **Comparison / vs.** | 2–3 | Compare tools, approaches, or concepts within the topic |
| **Listicle / roundup** | 2–3 | Curated lists of tools, tips, examples, or resources |
| **Case study / example** | 2–3 | Real-world applications and outcomes |
| **Data / research** | 1–2 | Original data, surveys, benchmarks, or trend analysis |
| **FAQ / troubleshooting** | 1–2 | Common questions and problems |

Flag if the proposed cluster is missing any type entirely.

### Internal Linking Specification

For each spoke page, specify:

1. **Pillar link** — the exact anchor text and which pillar H2 section it links to (e.g., "Link to pillar H2 'How GEO Works' using anchor text 'generative engine optimization process'")
2. **Cross-links** — 2–3 other spoke pages this page should link to, with rationale (e.g., "Link to Spoke #7 'GEO vs SEO' in the context section because readers comparing approaches will want the full comparison")
3. **Link placement** — where in the spoke the links should appear (intro paragraph, body section, related reading box, or CTA)

### Spoke Pages That Already Exist

If the user provided existing content, mark those spokes with:
- **Status:** Exists — [URL]
- **Action needed:** None / Update (describe what needs updating) / Merge with proposed spoke #X

---

## Internal Link Map

Produce a visual-friendly link map showing all connections:

```
### Cluster Link Map

Pillar: [Title]
├── Spoke 1: [Title] → links to: Pillar, Spoke 3, Spoke 7
├── Spoke 2: [Title] → links to: Pillar, Spoke 1, Spoke 5
├── Spoke 3: [Title] → links to: Pillar, Spoke 1, Spoke 4
...
```

Include summary stats:
- Total internal links in cluster: [count]
- Average links per spoke: [count]
- Spokes linking to pillar: [count]/[total] ([%])
- Orphan spokes (no cross-links): [count] — should be 0

---

## 6-Month Publishing Roadmap

### Publishing Order Strategy

The publish order follows this logic:
1. **Month 1:** Publish the 3–5 highest-traffic spokes first — these build indexing signals and start earning authority before the pillar launches
2. **Month 2:** Publish 3–5 more spokes, including at least one case study or data piece for E-E-A-T signals
3. **Month 3:** Publish the pillar page — by now it launches with 6–10 spokes already live and linking to it, giving it link equity from day one
4. **Month 4–5:** Publish remaining spokes, filling out long-tail coverage
5. **Month 6:** Internal linking audit — verify all spoke→pillar and cross-links are live, update pillar to link to all spokes, submit cluster to Search Console

### Publishing Calendar

```
| Month | Week | Page | Type | Target Keyword | Est. Traffic | Status |
|---|---|---|---|---|---|---|
| 1 | 1 | [title] | [type] | [keyword] | [monthly volume] | To publish |
| 1 | 2 | [title] | [type] | [keyword] | [monthly volume] | To publish |
| 1 | 3 | [title] | [type] | [keyword] | [monthly volume] | To publish |
...
| 3 | 1 | **[PILLAR: title]** | Pillar | [keyword] | [monthly volume] | To publish |
...
```

### Capacity Notes

For each month, note:
- Total pieces to publish: [count]
- Total word count to produce: [sum]
- Estimated production hours at 500 words/hour: [hours]

---

## First 3 Spokes to Publish This Month

End with:

```
### Spoke 1: [Title]
**Target keyword:** [keyword] ([monthly search volume])
**Why publish first:** [one sentence — e.g., "Highest volume spoke in the cluster at 2,400/mo, and no competitor has a dedicated page for this subtopic"]
**Publish by:** [date]

### Spoke 2: [Title]
**Target keyword:** [keyword] ([monthly search volume])
**Why publish first:** [one sentence]
**Publish by:** [date]

### Spoke 3: [Title]
**Target keyword:** [keyword] ([monthly search volume])
**Why publish first:** [one sentence]
**Publish by:** [date]
```

**Why these 3 before anything else:** [2–3 sentences explaining the strategic rationale — traffic potential, cluster foundation, competitive gap, etc.]

---

## Cross-Skill References

- Run spoke keywords through [[keyword-difficulty-scorer]] to validate winnability before committing to the calendar
- Run spoke keywords through [[serp-feature-auditor]] to match content format to SERP expectations
- Feed the cluster map into [[topical-authority-mapper]] after publication to measure depth score improvement
- Run each published spoke through [[eat-content-grader]] to ensure E-E-A-T signals are strong before the pillar launches
- Feed pillar page into [[featured-snippet-optimizer]] after it ranks top 10

---

## Output File

Write results to: `output/clusters/CLUSTER-BUILD-{topic-slug}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
pillar_topic: [topic]
target_audience: [audience]
date: [YYYY-MM-DD]
pillar_keyword: [primary keyword]
pillar_word_count: [target]
spoke_count: [count]
existing_content_incorporated: [count]
total_cluster_word_count: [sum]
publish_duration_months: 6
first_spoke_publish_date: [date]
pillar_publish_date: [target month]
skill: content-cluster-builder
---
```
