# Content Gap Finder

## Purpose

Your competitors are ranking for topics you haven't touched yet. This skill identifies the 30 highest-value gaps — topics where at least 2 of 3 competitors rank top 10 and you have no ranking URL — groups them into 5 thematic clusters, and tells you which 3 clusters to attack first this quarter based on traffic potential and ICP relevance.

## Inputs

The user must provide:

1. **Domain** — the user's domain (default: enmessara.ai)
2. **3 named competitors** — specific competitor domains to benchmark against
3. **Competitor keyword data** (optional) — Ahrefs or Semrush keyword export CSVs

If competitor keyword data is provided, parse it directly. If not, work from:
- WebSearch queries scoped to each competitor's domain (site:competitor.com)
- Known SEO footprint patterns for each competitor's vertical
- The user's existing indexed pages (site:userdomain.com) to confirm gaps

Do NOT guess competitors. If the user hasn't named them, ask.

---

## Gap Qualification Criteria

A topic qualifies as a gap when ALL of these are true:

| Criterion | Rule |
|---|---|
| **Competitor coverage** | At least 2 of the 3 named competitors rank in the top 10 for keywords in this topic |
| **User absence** | The user's domain has NO URL ranking in the top 50 for the topic's primary keyword |
| **Intent filter** | The keyword has Informational (I) or Commercial Investigation (CI) intent — skip pure Navigational (N) and brand-specific Transactional (T) |
| **Relevance filter** | The topic is plausibly relevant to the user's business, ICP, or product category |

---

## Analysis Process

### Step 1: Map Competitor Keyword Footprints

For each of the 3 competitors:
- Identify their top-ranking content categories
- Extract keywords they rank top 10 for (from provided data or research)
- Note which content formats they use for each topic (pillar, listicle, comparison, tool, etc.)

### Step 2: Cross-Reference Against User's Domain

- Check which of those topics the user already covers (site:domain.com searches, existing content audit)
- Mark any topic where the user has a ranking URL as "covered" and exclude it
- Mark any topic with a URL ranking 11–50 as "weak coverage" and flag it separately

### Step 3: Score and Rank Gaps

For each qualifying gap topic, estimate:

| Metric | How to Estimate |
|---|---|
| **Monthly traffic potential** | Sum the estimated organic traffic the top-10 competitors receive for keywords in this cluster. Use provided Ahrefs/Semrush data if available; otherwise estimate from keyword volume and typical CTR curves |
| **ICP relevance** | How directly does this topic connect to the user's ideal customer profile? Score: High / Medium / Low |
| **Content effort** | Estimated production effort: Light (< 1 day), Medium (1–3 days), Heavy (3+ days) |

---

## Output Format

### Top 30 Gap Topics Table

```
| # | Topic / Cluster Name | Primary Keyword | Est. Monthly Traffic | Competitors Ranking | ICP Relevance | Recommended Format | Content Effort |
|---|---|---|---|---|---|---|---|
| 1 | [topic] | [keyword] | [traffic] | [competitor1, competitor2] | High/Med/Low | [format] | Light/Med/Heavy |
```

Sort by estimated monthly traffic descending.

### Thematic Cluster Grouping

Group the 30 topics into exactly 5 thematic clusters. For each cluster:

```
### Cluster [N]: [Cluster Name]
**Total estimated monthly traffic:** [sum across topics in cluster]
**Topics in cluster:** [count]

| Topic | Primary Keyword | Traffic | Format | Effort |
|---|---|---|---|---|
| [topic] | [keyword] | [traffic] | [format] | [effort] |

**Cluster rationale:** [One sentence: why these topics belong together and why they matter to the user's ICP]
```

Rank clusters by total estimated traffic descending.

### Weak Coverage Flags

Topics where the user has a URL ranking 11–50 (not a full gap, but underperforming):

```
| Topic | User URL | Current Position | Top Competitor | Competitor Position | Fix |
|---|---|---|---|---|---|
| [topic] | [url] | [rank] | [competitor] | [rank] | [specific fix: expand content, add internal links, update data, etc.] |
```

---

## Quarterly Attack Plan

End with a section titled **"Top 3 Clusters to Attack This Quarter"** containing:

For each of the top 3 clusters:

1. **Cluster name**
2. **Total traffic opportunity** — estimated monthly traffic if the user captures top-5 positions
3. **Why attack now** — one sentence on timing (competitor content is aging, SERP is shifting, user has adjacent authority, etc.)
4. **First piece to publish** — the single highest-traffic topic in the cluster, with recommended format and word count
5. **Supporting pieces** — 2–3 additional topics in the cluster to publish within 30 days of the first piece to build cluster authority

### Closing Rationale

**Top 3 reasons these clusters are the right priority:**
Name specific traffic numbers, competitor weaknesses, or ICP alignment that makes these clusters the best use of the next 90 days.

**What's NOT worth chasing yet:**
Name the 1–2 clusters from the 5 that should wait, and state the specific blocker (DA gap, missing expertise, saturated SERP, etc.).

---

## Cross-Skill References

- Run [[keyword-difficulty-scorer]] on the primary keywords from each cluster to validate winnability before committing resources
- Run [[serp-feature-auditor]] on the "First piece to publish" keywords to understand what SERP features you're competing against
- Feed "Recommended Format" into content briefs and [[geo-content]] for E-E-A-T optimization

---

## Output File

Write results to: `output/content-gaps/CONTENT-GAP-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
competitors: [competitor1, competitor2, competitor3]
date: [YYYY-MM-DD]
total_gaps_found: 30
clusters: 5
top_cluster: [name]
top_cluster_traffic: [estimated monthly traffic]
weak_coverage_flags: [count]
data_source: [ahrefs|semrush|research]
skill: content-gap-finder
---
```
