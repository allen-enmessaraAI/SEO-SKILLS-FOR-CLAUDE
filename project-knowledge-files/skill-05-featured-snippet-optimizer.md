# Featured Snippet Optimizer

## Purpose

Ranking top 10 without owning the featured snippet means you're leaving clicks on the table. Position 1 organic + snippet captures roughly 2x the CTR of Position 1 alone on informational queries. This skill identifies every snippet opportunity in your ranking data, determines the exact format Google rewards, and produces paste-ready copy rewrites placed in the right spot on the page.

## Inputs

The user must provide:

1. **Search Console export** — filtered to average position 1–10. Must include: query, page URL, average position, clicks, impressions
2. **Domain** — the user's domain (default: enmessara.ai)
3. **Brand voice sample** (optional) — a paragraph or two of existing content that represents the user's tone. If not provided, ask for one before writing copy

If the Search Console export is missing, ask for it. Do not fabricate ranking data.

---

## Snippet Opportunity Qualification

A keyword qualifies as a snippet opportunity when ALL of these are true:

| Criterion | Rule |
|---|---|
| **User ranks top 10** | Average position 1.0–10.9 for this keyword |
| **Featured snippet exists** | The SERP for this keyword shows a featured snippet (verify via WebSearch) |
| **User doesn't own it** | The featured snippet is held by a different domain |
| **Intent is compatible** | The query has informational (I) or commercial investigation (CI) intent — transactional and navigational queries rarely trigger snippets |

---

## Snippet Format Detection

For each qualifying keyword, check the live SERP and classify the snippet format:

| Format | Description | Typical Trigger |
|---|---|---|
| **Paragraph** | 40–60 word text block answering the query directly | "What is...", "Why does...", definition queries |
| **Table** | 3–5 rows × 2–4 columns of structured data | Comparison queries, pricing, specs, "vs." queries |
| **Unordered list** | 3–8 bulleted items, no sequence implied | "Types of...", "Examples of...", feature lists |
| **Ordered list** | 3–8 numbered steps in sequence | "How to...", "Steps to...", process queries |
| **FAQ block** | FAQPage schema-triggered expandable Q&A | Multi-part questions, "FAQ" in query |

Record the current snippet holder's domain and the exact format they use.

---

## Content Rewrite Process

For each opportunity, follow this process:

### Step 1: Fetch the User's Current Page

- WebFetch the user's ranking URL
- Identify the section that addresses this keyword's query
- Note the current format (paragraph, list, etc.) and word count

### Step 2: Analyze the Current Snippet Winner

- Note the snippet holder's format, word count, and structure
- Identify what they do that the user's page doesn't: direct answer in first sentence, specific data points, clean HTML structure, schema markup

### Step 3: Write the Replacement Copy

Write the rewritten section following these format-specific rules:

**Paragraph snippets:**
- Exactly 40–60 words
- First sentence directly answers the query (no throat-clearing)
- Include one specific data point, number, or year
- End with a clause that invites the reader deeper into the page

**Table snippets:**
- 3–5 rows × 2–4 columns
- Column headers must be clear nouns (not clever labels)
- Use `<table>` HTML or markdown table — no images of tables
- Include the most-searched comparison dimensions first

**Unordered list snippets:**
- 3–8 items
- Each item starts with a bolded keyword phrase
- Keep items to one line (under 15 words each)
- Use `<ul><li>` or markdown bullets

**Ordered list snippets:**
- 3–8 steps
- Each step starts with an action verb
- Keep steps to one line (under 15 words each)
- Use `<ol><li>` or markdown numbered list

**FAQ block snippets:**
- Use FAQPage JSON-LD schema
- 3–5 questions, each answered in 40–60 words
- Questions must match real PAA or autocomplete variations
- Provide the JSON-LD snippet alongside the visible HTML

### Step 4: Specify Placement

Recommend where the rewritten content should go on the page:

| Placement | When to Use |
|---|---|
| **Above the fold, under H1** | The page is a dedicated answer page for this query |
| **In the first H2 section** | The page covers multiple topics and this keyword maps to the first subtopic |
| **Dedicated "Quick answer" box** | The page is long-form and the snippet-targeted answer needs to be extractable without competing with the existing structure |
| **Replace existing section** | The current section addresses this query but in the wrong format |

---

## Output Format

For each opportunity, output a complete block:

```
### [Keyword] — Position [rank]

**Current snippet owner:** [domain]
**Target snippet format:** [paragraph/table/unordered list/ordered list/FAQ block]
**Placement:** [where on the page]
**Capture probability:** [High/Medium/Low]
**Estimated CTR uplift:** [percentage based on position and query type]

**Current page:** [URL]

**Rewritten copy (paste-ready):**

[The verbatim rewritten content, formatted exactly as it should appear on the page. For FAQ blocks, include both the visible HTML and the JSON-LD schema.]

**What changed:** [One sentence explaining the structural difference between the old content and the rewrite]
```

### Capture Probability Criteria

| Rating | Criteria |
|---|---|
| **High** | User ranks 1–3, snippet holder is a weaker domain (lower DA), snippet format is straightforward |
| **Medium** | User ranks 3–7, snippet holder has similar authority, format requires structural page changes |
| **Low** | User ranks 7–10, snippet holder is a high-DA domain, or SERP is volatile (snippet changes frequently) |

---

## Priority Ranking

Sort all opportunities by estimated traffic gain:

```
Traffic gain = current impressions × (snippet CTR - current position CTR)
```

Typical CTR benchmarks:
- Position 1 + snippet: ~35–45% CTR (informational queries)
- Position 1 organic only: ~18–22% CTR
- Position 3 organic only: ~8–11% CTR
- Position 5 organic only: ~4–6% CTR
- Position 10 organic only: ~1–2% CTR

---

## Summary

End with:

| Metric | Count |
|---|---|
| Total keywords analyzed (position 1–10) | [count] |
| Snippet opportunities found | [count] |
| High capture probability | [count] |
| Medium capture probability | [count] |
| Low capture probability | [count] |
| Estimated total monthly click gain | [sum of traffic gains] |

**Top 5 opportunities by traffic gain** — a quick-reference list of the 5 rewrites that will move the most clicks.

---

## Cross-Skill References

- Feed from [[serp-feature-auditor]] "Snippet opportunities" list directly into this skill
- After rewrites are published, track position changes with [[competitor-keyword-tracker]]
- Ensure rewritten content passes [[geo-content]] E-E-A-T checks — snippet copy still needs to demonstrate expertise

---

## Output File

Write results to: `output/snippets/SNIPPET-OPTIMIZER-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
total_keywords_analyzed: [count]
opportunities_found: [count]
high_probability: [count]
medium_probability: [count]
low_probability: [count]
estimated_monthly_click_gain: [number]
skill: featured-snippet-optimizer
---
```
