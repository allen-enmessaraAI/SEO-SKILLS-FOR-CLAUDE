# SERP Feature Auditor

## Purpose

Ranking #1 organic means nothing if an AI Overview, featured snippet, or video carousel sits above you. This skill maps every SERP feature present for each target keyword, identifies the content format that actually wins each query, and flags three specific risk/opportunity categories: snippets you should own but don't, AI Overviews that exclude you, and pages where your content format doesn't match what Google rewards.

## Inputs

The user must provide:

1. **Keyword list** — one keyword per line
2. **Target country** — e.g., US, UK, DE (default: US)
3. **Target language** — e.g., en, de, fr (default: en)
4. **Domain** — the user's domain (default: enmessara.ai)

If the keyword list is missing, ask for it. Country and language default to US/en if not specified.

---

## SERP Feature Detection

For each keyword, check the live SERP and mark presence (Yes/No) for each feature:

| Feature | What to Look For |
|---|---|
| **AI Overview** | Google's generative AI summary block at top of SERP. Note which domains are cited in it |
| **Featured Snippet** | Paragraph, list, or table snippet pulled from a page and displayed above organic results. Record the domain that owns it |
| **People Also Ask (PAA)** | Expandable question boxes. Record the first 4 questions shown |
| **Image Pack** | Row or grid of images in organic results |
| **Video Carousel** | Video results (usually YouTube) in a horizontal carousel or inline |
| **Knowledge Panel** | Right-side entity panel (brand, person, organization) |
| **Local Pack** | Map + 3-pack of local business listings |
| **Shopping Results** | Product listing ads or free shopping results |

---

## Winning Format Analysis

For each keyword, examine the top 3 organic results and classify the dominant winning format:

| Format | Definition |
|---|---|
| **Long-form pillar** | 2000+ word comprehensive guide or pillar page |
| **Short answer** | Direct answer page, under 800 words, structured for snippet capture |
| **Listicle** | Numbered or bulleted list post ("10 best...", "7 ways...") |
| **Video page** | YouTube video or page where video is the primary content |
| **Product page** | E-commerce or SaaS product/pricing page |
| **Schema-tagged Q&A** | FAQ or Q&A page with FAQPage or QAPage schema markup |
| **Comparison** | Side-by-side comparison or vs. page |
| **Tool/calculator** | Interactive tool, calculator, or free utility |

Record the format that appears in 2+ of the top 3 positions. If all three differ, record the #1 result's format and note "mixed SERP."

---

## Primary Output Table

```
| Keyword | AI Overview | Snippet | PAA | Video | Local | Winning Format |
|---|---|---|---|---|---|---|
| [keyword] | Yes/No | Yes ([owner]) | Yes/No | Yes/No | Yes/No | [format] |
```

Sort by keyword alphabetically.

For each "Yes" in the AI Overview column, add a sub-note listing the domains cited in the overview.

---

## Opportunity & Risk Analysis

### 1. Snippet Opportunities

Keywords where ALL of these are true:
- The user's domain ranks in positions 1–5 for this keyword
- A featured snippet exists for this keyword
- The user's domain does NOT own the snippet

For each, output:

| Keyword | User Position | Current Snippet Owner | Recommended Action |
|---|---|---|---|
| [keyword] | [position] | [domain] | [specific action: add summary paragraph, add list markup, restructure H2s, etc.] |

### 2. AI Overview Risks

Keywords where ALL of these are true:
- The user's domain ranks in positions 1–5 organic
- An AI Overview is present
- The user's domain is NOT cited in the AI Overview

For each, output:

| Keyword | User Position | AI Overview Sources | Gap |
|---|---|---|---|
| [keyword] | [position] | [domains cited] | [what the cited sources have that the user lacks: specific data, schema, citations, etc.] |

### 3. Format Mismatches

Keywords where the user has a ranking URL but its format does NOT match the winning format:

| Keyword | User URL | User Format | Winning Format | Fix |
|---|---|---|---|---|
| [keyword] | [url] | [current format] | [winning format] | [specific fix: convert to listicle, add video embed, add FAQ schema, etc.] |

---

## Summary Statistics

End with a summary block:

- **Total keywords analyzed:** [count]
- **Keywords with AI Overview:** [count] ([%])
- **Keywords with Featured Snippet:** [count] ([%])
- **Snippet opportunities found:** [count]
- **AI Overview risks found:** [count]
- **Format mismatches found:** [count]
- **Most common winning format:** [format] ([%] of keywords)

---

## Cross-Skill References

- Feed "Chase" keywords from [[keyword-difficulty-scorer]] into this audit to understand what SERP features you're competing against
- Feed "Format mismatch" results into content planning to prioritize reformatting
- Feed "AI Overview risks" into [[geo-citability]] for deeper AI visibility analysis

---

## Output File

Write results to: `output/serp/SERP-FEATURES-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
country: [country code]
language: [language code]
date: [YYYY-MM-DD]
total_keywords: [count]
ai_overview_count: [count]
snippet_opportunities: [count]
ai_overview_risks: [count]
format_mismatches: [count]
skill: serp-feature-auditor
---
```
