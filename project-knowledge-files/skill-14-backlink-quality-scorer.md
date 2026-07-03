# Backlink Quality Scorer

## Purpose

Not all backlinks are equal. A contextual link from a Wired feature article is worth more than 500 sidebar links from low-DR directories. This skill scores every backlink across four dimensions — quality, contextual fit, traffic delivery, and AI-citation weight — surfaces the top 20 best and top 20 worst, and gives a clear disavow recommendation with reclaim priorities for lost high-value links.

## Inputs

The user must provide:

1. **Backlink export** — from Ahrefs or Semrush. Must include at minimum:
   - Referring page URL
   - Referring domain
   - Domain Rating (DR) or Domain Authority (DA)
   - Anchor text
   - Link type (dofollow/nofollow/UGC/sponsored)
   - First seen / last seen dates

Helpful additional fields (if available):
- Referring page organic traffic estimate
- Referring domain organic traffic
- Referring page topic/category
- Link context (editorial, sidebar, footer, comment)
- Target URL (which page on the user's domain the link points to)

2. **Domain** — the user's domain (default: enmessara.ai)
3. **Brand topic** — the user's primary business topic, for contextual fit scoring (e.g., "AI-powered SEO and GEO auditing")

If the backlink export is missing, ask for it. Do not fabricate link data.

---

## Scoring Framework

### Dimension 1: Quality (0–100)

The referring domain and page's intrinsic strength.

| Signal | Weight | Scoring |
|---|---|---|
| **Domain Rating / DA** | 40% | DR 80+: 100, DR 60–79: 75, DR 40–59: 50, DR 20–39: 25, DR < 20: 10 |
| **Referring domain's total backlinks** | 15% | 10K+ referring domains: 100, 1K–10K: 70, 100–999: 40, < 100: 15 |
| **Referring page traffic** | 25% | 10K+ monthly visits: 100, 1K–10K: 70, 100–999: 40, < 100: 10 |
| **Link type** | 20% | Dofollow: 100, UGC: 40, Nofollow: 30, Sponsored: 20 |

### Dimension 2: Contextual Fit (0–100)

How naturally the link fits within the referring page's content and topic.

| Signal | Weight | Scoring |
|---|---|---|
| **Topic match** | 40% | Referring page topic directly matches user's brand topic: 100. Adjacent topic: 60. Unrelated topic: 15. Generic "links" page: 5 |
| **Anchor text quality** | 30% | Natural branded or descriptive anchor in-content: 100. Generic ("click here," "read more"): 50. Exact-match keyword anchor: 40 (over-optimized risk). Random/gibberish anchor: 5 |
| **Link placement** | 20% | In-content editorial: 100. Author bio: 70. Resource section: 60. Sidebar: 25. Footer: 15. Comment section: 5 |
| **Surrounding content quality** | 10% | Link appears within a substantive paragraph with context: 100. Link in a list of 50+ links: 15. Link on a page with thin/no content: 5 |

### Dimension 3: Traffic Delivery (0–100)

Does this link actually send visitors?

| Signal | Weight | Scoring |
|---|---|---|
| **Referring page organic traffic** | 50% | 5K+ monthly: 100, 1K–5K: 75, 100–999: 45, 10–99: 20, < 10: 5 |
| **Referring page's ranking position** | 25% | Page ranks top 3 for its primary keyword: 100. Top 10: 70. Top 20: 40. Not ranking: 10 |
| **Link visibility** | 25% | Above the fold in-content: 100. Below fold in-content: 70. Sidebar/footer: 25. Requires click-through to see: 10 |

### Dimension 4: AI-Citation Weight (0–100)

Is the referring domain a source that AI platforms train on or cite from?

| Tier | Domains | Score |
|---|---|---|
| **Tier 1 — AI training staples** | Reuters, Financial Times, Forbes, Inc., Wired, TechCrunch, Bloomberg, NYT, WSJ, The Guardian, BBC, Harvard Business Review, MIT Technology Review, Nature, Science | 100 |
| **Tier 2 — Frequently cited by AI** | Business Insider, CNBC, VentureBeat, The Verge, Ars Technica, Fast Company, Entrepreneur, ZDNet, CNET, The Information, Protocol | 75 |
| **Tier 3 — Industry trade publications** | Search Engine Journal, Search Engine Land, Moz Blog, HubSpot Blog, MarTech, CMSWire, Content Marketing Institute, industry-specific trade outlets | 55 |
| **Tier 4 — Established niche sites** | Active blogs with DR 40+, niche authority sites, established SaaS company blogs | 35 |
| **Tier 5 — Low-authority misc** | DR < 40 blogs, directories, forum profiles, aggregator sites | 10 |
| **Unscored** | PBN signatures, link farms, expired domain networks | 0 |

### Composite Score

```
Composite = (Quality × 0.30) + (Contextual Fit × 0.25) + (Traffic Delivery × 0.20) + (AI-Citation Weight × 0.25)
```

---

## Toxic Link Detection

Flag a backlink as toxic if it matches ANY of these patterns:

| Toxic Signal | Detection Rule | Severity |
|---|---|---|
| **PBN signature** | Referring domain has: thin content, no real brand identity, links to unrelated sites across different industries, recently expired/reregistered domain history | Critical |
| **Link farm / directory spam** | Referring page contains 100+ outbound links, or the domain's primary purpose is link aggregation with no editorial standards | Critical |
| **Anchor stuffing** | Exact-match keyword anchor text on a low-DR domain, especially if multiple links from the same domain use different exact-match anchors | High |
| **Low DR + zero traffic** | DR < 15 AND referring page organic traffic < 10 AND link is dofollow | Medium |
| **Foreign-language spam** | Referring page is in a language completely unrelated to the user's market, with no topical connection | Medium |
| **Comment / forum spam** | Link placed in user-generated content (comments, forums) on an otherwise legitimate site, with commercial anchor text | Medium |
| **Sitewide links** | Link appears in header, footer, or sidebar on every page of the referring domain — inflating link count without editorial intent | Medium |
| **Negative SEO pattern** | Sudden spike of low-quality links from multiple domains in a short timeframe, all pointing to the same target URL | High |

---

## Output Format

### Backlink Profile Summary

```
| Metric | Value |
|---|---|
| Total backlinks analyzed | [count] |
| Unique referring domains | [count] |
| Dofollow links | [count] ([%]) |
| Average composite score | [score] |
| Median DR of referring domains | [DR] |
| Links from Tier-1 publications | [count] |
| Links from Tier-2 publications | [count] |
| Toxic links flagged | [count] ([%]) |
```

### Score Distribution

```
| Score Range | Count | % of Total | Category |
|---|---|---|---|
| 80–100 | [count] | [%] | Elite |
| 60–79 | [count] | [%] | Strong |
| 40–59 | [count] | [%] | Moderate |
| 20–39 | [count] | [%] | Weak |
| 0–19 | [count] | [%] | Toxic / Worthless |
```

### Top 20 Highest-Quality Backlinks

```
| # | Referring Domain | Referring Page | DR | Anchor | Quality | Fit | Traffic | AI-Citation | Composite | Target URL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [domain] | [url] | [DR] | [anchor] | [score] | [score] | [score] | [score] | [composite] | [user's page] |
```

Sort by composite score descending.

For each of the top 5, add a one-line note on why this link is valuable (e.g., "In-content editorial mention in a TechCrunch feature on AI SEO tools — Tier 1 AI-citation source with 45K monthly page traffic").

### Top 20 Toxic Backlinks

```
| # | Referring Domain | Referring Page | DR | Anchor | Toxic Signal | Severity | Action |
|---|---|---|---|---|---|---|---|
| 1 | [domain] | [url] | [DR] | [anchor] | [signal] | [Critical/High/Medium] | [Disavow / Monitor / Ignore] |
```

Sort by severity (Critical first), then by referring domain traffic (lowest first).

### Anchor Text Distribution

```
| Anchor Type | Count | % | Health |
|---|---|---|---|
| Branded (company name, domain) | [count] | [%] | [Healthy if 30–60%] |
| URL / naked link | [count] | [%] | [Healthy if 10–25%] |
| Descriptive / natural phrase | [count] | [%] | [Healthy if 15–30%] |
| Exact-match keyword | [count] | [%] | [Risk if > 10%] |
| Generic ("click here," "read more") | [count] | [%] | [Neutral] |
| Other / gibberish | [count] | [%] | [Flag if > 5%] |
```

Flag if exact-match keyword anchors exceed 10% — this is an over-optimization signal Google's Penguin algorithm targets.

---

## Disavow Recommendation

```
### Disavow Decision: [YES / NO / SELECTIVE]

**Rationale:** [2–3 sentences explaining the decision. Address: total toxic link count, severity distribution, whether there's evidence of negative SEO, and whether the site has a manual action or penalty history.]

**If YES or SELECTIVE:**

Disavow file contents (ready to upload to Google Search Console):

```
# Backlink disavow file for [domain]
# Generated [YYYY-MM-DD]
# [count] domains disavowed

domain:[toxic-domain-1.com]
domain:[toxic-domain-2.com]
[url of specific toxic page if domain-level disavow is too broad]
...
```

**Domains to disavow:** [count]
**Individual URLs to disavow:** [count]

**If NO:**

"The toxic link count is [X]% of total backlinks, all at Medium severity. Google's algorithms are sophisticated enough to ignore these without a disavow file. Submitting an overly aggressive disavow risks accidentally devaluing legitimate links. Monitor quarterly and reassess if toxic percentage exceeds [threshold]%."
```

---

## Reclaim Priority

Identify backlinks that were previously live but are now lost (if first-seen/last-seen data shows the link disappeared). Rank the top 3 worth reclaiming:

```
### Top 3 Backlinks to Reclaim

#### 1. [Referring domain] — [referring page title]
**Composite score when active:** [score]
**Lost date:** [date]
**Why it matters:** [one sentence — DR, traffic, AI-citation tier]
**Likely cause of loss:** [page removed, site redesign, content updated, link rot]
**Reclaim action:** [email the editor, submit updated URL, offer a content refresh, check Wayback Machine for the original page]

#### 2. ...
#### 3. ...
```

---

## Cross-Skill References

- AI-Citation Weight scores feed into [[eat-content-grader]] Authority dimension — Tier 1-2 backlinks directly boost Authority scores
- Toxic link findings inform [[crawl-budget-analyzer]] — if Googlebot is crawling toxic referring pages that link to you, those inbound crawl signals may dilute quality
- Anchor text distribution analysis should align with [[keyword-difficulty-scorer]] Chase keywords — your best backlinks should point to pages targeting your highest-priority keywords
- Feed top backlink target URLs into [[topical-authority-mapper]] — pillar pages should have the strongest backlink profiles

---

## Output File

Write results to: `output/backlinks/BACKLINK-QUALITY-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_source: [ahrefs|semrush]
total_backlinks: [count]
unique_referring_domains: [count]
average_composite_score: [score]
tier_1_links: [count]
tier_2_links: [count]
toxic_links: [count]
toxic_percentage: [%]
disavow_recommendation: [yes|no|selective]
reclaim_candidates: [count]
skill: backlink-quality-scorer
---
```
