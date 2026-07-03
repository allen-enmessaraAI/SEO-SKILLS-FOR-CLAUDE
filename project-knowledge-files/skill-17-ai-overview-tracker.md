# AI Overview Tracker

## Purpose

Organic rank #1 means less when an AI Overview sits above it and doesn't mention your brand. Perplexity, ChatGPT, and Claude are now decision-support tools for B2B buyers — if they cite your competitor and not you, the buyer never reaches your site. This skill tracks brand presence across all major AI answer surfaces for every target keyword, identifies where competitors are cited and you're not, and finds the Tier-1 coverage gaps you need to fill to get cited.

## Inputs

The user must provide:

1. **Target keyword list** — one keyword per line
2. **Brand name** — the user's brand and common variations (e.g., "Enmessara," "Enmessara AI," "enmessara.ai")
3. **Target country** — for Google AI Overview geo-targeting (default: US)
4. **Competitors** (recommended) — 3 named competitor brands to track

If the keyword list is missing, ask for it.

---

## Analysis by Platform

### Platform 1: Google AI Overview

For each keyword:

**Step 1: AI Overview Detection**
- Search the keyword via WebSearch targeting the user's country
- Determine if an AI Overview is triggered (Google's generative AI summary block at the top of the SERP)
- Record: triggered (Yes/No), position on SERP, estimated word count of the overview

**Step 2: Citation Analysis**
If an AI Overview is triggered:
- Extract all domains/sources cited in the overview
- Check if the user's brand appears as a cited source
- Check if any named competitor appears as a cited source
- Record the top 3 cited sources in order of prominence

**Step 3: Citation Attributes**
For each cited source in the AI Overview, note:
| Attribute | What to Record |
|---|---|
| **Domain** | The referring domain |
| **Page type** | Article, product page, documentation, data/research, definition page |
| **Content format** | The format of the cited content (list, table, paragraph, FAQ, data point) |
| **Citation type** | Direct quote, paraphrase, data attribution, source link |

These attributes reveal WHAT type of content gets cited — essential for creating content that earns citations.

### Platform 2: Perplexity

For each keyword, assess likely citation behavior:

- Check if the keyword's top-ranking content matches Perplexity's citation preferences:
  - Perplexity favors recent, well-structured content with clear claims
  - Perplexity cites the page it extracts from, not just the domain
  - Pages with structured data, clear headings, and factual density are preferred

- Assess whether the user's content for this keyword would be cited based on:
  - Does the user have a ranking page with clear, extractable answers?
  - Does the page use structured formatting (lists, tables, defined terms)?
  - Is the content recent (updated within 6 months)?

- Record likely cited domains based on SERP composition and content quality

### Platform 3: ChatGPT (with web search)

For each keyword, assess likely citation behavior:

- ChatGPT with web search draws from Bing results and its training data
- Check Bing rankings for the keyword (may differ from Google)
- ChatGPT favors:
  - Authoritative domains with strong brand recognition
  - Content with clear expertise signals
  - Pages that directly answer the query in the first 2–3 paragraphs
  - Well-known industry publications over niche blogs

- Record likely cited domains

### Platform 4: Claude (with web search)

For each keyword, assess likely citation behavior:

- Claude with web search cites from retrieved results
- Claude favors:
  - Primary sources over secondary commentary
  - Content with specific data, numbers, and named examples
  - Pages with clear authorship and publication dates
  - Technical depth over surface-level overviews

- Record likely cited domains

---

## Output Format

### Primary Tracking Table

```
| Keyword | AI Overview | Brand Cited | Competitors Cited | Top 3 Sources | Perplexity Likely | ChatGPT Likely | Claude Likely |
|---|---|---|---|---|---|---|---|
| [keyword] | Yes/No | Yes/No | [names] | [source1, source2, source3] | [domains] | [domains] | [domains] |
```

Sort by keywords where AI Overview is triggered first, then alphabetically.

### Citation Detail (for keywords with AI Overview)

For each keyword that triggers an AI Overview, provide:

```
### [Keyword]
**AI Overview:** Yes — [word count] words
**Brand cited:** [Yes (as [citation type]) / No]
**Competitors cited:** [list with citation types]

**Sources cited:**
| # | Domain | Page Type | Content Format | Citation Type |
|---|---|---|---|---|
| 1 | [domain] | [type] | [format] | [type] |
| 2 | [domain] | [type] | [format] | [type] |
| 3 | [domain] | [type] | [format] | [type] |

**Why these sources were cited:** [one sentence on what they have in common — data, structure, authority, recency]
**What the user's content lacks:** [one sentence on the specific gap — e.g., "No page on this topic includes a comparison table with pricing data, which is what all 3 cited sources provide"]
```

---

## Opportunity & Risk Analysis

### Brand-Cited Wins

Keywords where the user's brand appears across 2+ AI platforms:

```
| Keyword | Google AIO | Perplexity | ChatGPT | Claude | Platforms Cited | Strength |
|---|---|---|---|---|---|---|
| [keyword] | Yes/No | Yes/No | Yes/No | Yes/No | [count]/4 | [what makes the user's content citable: data, structure, authority] |
```

These are the user's strongest AI-visible keywords. Protect them: keep content updated, maintain schema, don't let competitors publish better content on these topics.

### Competitor-Cited Gaps

Keywords where at least one named competitor is cited and the user is NOT:

```
| Keyword | Competitor Cited | Platform(s) | Competitor's Page | What They Have | What User Lacks | Priority |
|---|---|---|---|---|---|---|
| [keyword] | [competitor] | [platforms] | [url] | [specific advantage] | [specific gap] | High/Medium/Low |
```

Priority:
- **High** — keyword is in the user's Chase list and competitor is cited on 2+ platforms
- **Medium** — keyword is relevant but competitor is cited on only 1 platform
- **Low** — keyword is tangential to the user's core topics

For each High-priority gap, include a one-sentence action: "Publish a [format] page on [topic] that includes [specific element the competitor has] by [date]."

### Untrusted Source Opportunities

Keywords where no Tier-1 publication is cited in the AI Overview — these are topics where AI platforms are citing mid-tier or niche sources because no authoritative coverage exists yet:

```
| Keyword | Current Sources Cited | Highest-Tier Source | Opportunity |
|---|---|---|---|
| [keyword] | [sources] | [tier level] | [one sentence: what kind of content or coverage would win this citation] |
```

These are the highest-leverage opportunities for digital PR: if you can get a Tier-1 publication to cover this topic and cite your brand, you'll likely own the AI citation because no Tier-1 source currently exists for this query.

---

## AI Visibility Score

Calculate an aggregate AI visibility score for the brand:

```
| Metric | Value |
|---|---|
| Keywords analyzed | [count] |
| Keywords triggering AI Overview | [count] ([%]) |
| Brand cited in AI Overview | [count] ([% of AIO-triggered keywords]) |
| Brand cited in Perplexity (likely) | [count] ([%]) |
| Brand cited in ChatGPT (likely) | [count] ([%]) |
| Brand cited in Claude (likely) | [count] ([%]) |
| Average platforms citing brand per keyword | [avg out of 4] |
| **AI Visibility Score** | **[0-100]** |
```

AI Visibility Score formula:
```
Score = (brand_cited_keywords ÷ total_keywords) × 100
```

Weighted by platform importance: Google AIO = 40%, Perplexity = 25%, ChatGPT = 20%, Claude = 15%

### Competitor Comparison

```
| Brand | AI Visibility Score | AIO Citations | Perplexity | ChatGPT | Claude |
|---|---|---|---|---|---|
| [user brand] | [score] | [count] | [count] | [count] | [count] |
| [competitor 1] | [score] | [count] | [count] | [count] | [count] |
| [competitor 2] | [score] | [count] | [count] | [count] | [count] |
| [competitor 3] | [score] | [count] | [count] | [count] | [count] |
```

---

## Action Plan

End with a prioritized action list:

### Protect (Brand-Cited Wins)
- [Keyword 1]: Keep [page URL] updated quarterly, maintain schema markup, monitor for competitor content upgrades
- [Keyword 2]: ...

### Attack (Competitor-Cited Gaps — High Priority)
- [Keyword 1]: Publish [format] covering [specific element] by [date]. Target: [platform(s)]
- [Keyword 2]: ...

### Seed (Untrusted Source Opportunities)
- [Keyword 1]: Pitch [angle] to [Tier-1 publication] — no authoritative coverage exists yet
- [Keyword 2]: ...

---

## Cross-Skill References

- Feed "Competitor-cited gaps" into [[content-gap-finder]] to prioritize content creation on topics where competitors own AI citations
- Feed citation format analysis into [[featured-snippet-optimizer]] — the content formats that win AI citations often also win featured snippets
- Brand-cited wins should be protected with [[eat-content-grader]] quarterly reviews to maintain E-E-A-T signals
- AI Visibility Score feeds into the composite GEO score produced by [[geo-citability]]
- "Untrusted source opportunities" are the inputs for digital PR pitches — pair with [[backlink-quality-scorer]] Tier-1 publication targeting

---

## Output File

Write results to: `output/ai-search/AI-OVERVIEW-TRACKER-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
brand: [brand name]
country: [country code]
date: [YYYY-MM-DD]
total_keywords: [count]
aio_triggered: [count]
brand_cited_aio: [count]
brand_cited_perplexity: [count]
brand_cited_chatgpt: [count]
brand_cited_claude: [count]
ai_visibility_score: [0-100]
competitor_cited_gaps: [count]
untrusted_source_opportunities: [count]
skill: ai-overview-tracker
---
```
