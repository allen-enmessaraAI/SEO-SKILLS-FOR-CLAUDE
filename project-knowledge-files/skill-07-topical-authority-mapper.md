# Topical Authority Mapper

## Purpose

Search engines reward topical depth — a domain that covers a topic comprehensively with interlinked pillar and supporting content outranks a domain with one strong page on the same topic. This skill maps your actual cluster coverage against what full topical authority looks like, scores each cluster's depth, and names the exact missing pages that would close the biggest gaps.

## Inputs

The user must provide:

1. **Domain** — the user's domain (default: enmessara.ai)
2. **Sitemap** — sitemap.xml URL or pasted sitemap content
3. **3–5 topical clusters** — the named topic areas the user wants to own (e.g., "AI SEO auditing," "GEO optimization," "technical SEO for SaaS")

If the sitemap is not provided, attempt to fetch `{domain}/sitemap.xml` and `/sitemap_index.xml`. If neither exists, crawl the site's main navigation and internal links to build a page inventory.

If clusters are not named, ask. Do not invent clusters — the user decides which topics they want to own.

---

## Analysis Process

### Step 1: Build Page Inventory

Parse the sitemap (or crawl results) into a list of all indexed URLs. For each URL, capture:

| Field | Source |
|---|---|
| **URL** | Sitemap or crawl |
| **Title** | Fetch page and extract `<title>` tag |
| **H1** | Fetch page and extract first `<h1>` |
| **Word count** | Approximate from page content |
| **Schema types present** | Check for JSON-LD: Article, FAQPage, HowTo, BreadcrumbList, etc. |
| **Internal links out** | Count links pointing to other pages on the same domain |
| **Internal links in** | Count pages in the inventory that link to this URL |

For large sites (500+ URLs), focus on URLs whose path or title matches the named clusters rather than fetching every page.

### Step 2: Assign URLs to Clusters

For each named cluster, identify which URLs belong to it based on:
- URL path segments (e.g., `/blog/ai-seo/` maps to the "AI SEO" cluster)
- Title and H1 keyword matching
- Content topic (fetch and scan if path/title is ambiguous)

URLs that don't match any named cluster go into an "Unclustered" group. Flag any URL that could belong to multiple clusters.

### Step 3: Identify Pillar Pages

For each cluster, identify the pillar page — the comprehensive top-level page that serves as the hub. A pillar page must meet ALL of these:

| Criterion | Definition |
|---|---|
| **Comprehensive scope** | Covers the cluster topic broadly (2000+ words or equivalent depth) |
| **Hub position** | Receives internal links from the most supporting pages in the cluster |
| **Top-level URL** | Sits at a higher URL hierarchy level than supporting pages (e.g., `/ai-seo/` not `/blog/ai-seo-tip-3/`) |

If no page meets all three criteria, mark the pillar as **MISSING** and flag this as the highest-priority gap for the cluster.

If multiple pages compete for pillar status (content cannibalization), flag this as **CANNIBALIZATION RISK** and name the competing URLs.

### Step 4: Classify Supporting Pages

For each non-pillar URL in the cluster, classify its role:

| Type | Purpose | Example |
|---|---|---|
| **Subtopic deep-dive** | Covers one aspect of the cluster topic in depth | "How AI crawlers index JavaScript content" |
| **How-to / tutorial** | Step-by-step guide for a specific task | "How to set up llms.txt for your domain" |
| **Comparison / vs.** | Compares two options within the cluster | "Ahrefs vs. Semrush for AI SEO tracking" |
| **Definition / glossary** | Defines a key term in the cluster | "What is Generative Engine Optimization (GEO)?" |
| **Case study** | Documents a real outcome on this topic | "How we increased AI citations 3x for [client]" |
| **Tool / calculator** | Interactive utility related to the cluster | "Free AI visibility checker" |
| **Listicle / roundup** | Curated list of resources, tools, or tips | "11 GEO tools for enterprise SEO teams" |

---

## Depth Scoring (0–100)

Score each cluster on three factors:

### Supporting URL Count — 40 points

| Count | Score |
|---|---|
| 15+ supporting URLs | 40 |
| 10–14 supporting URLs | 30 |
| 5–9 supporting URLs | 20 |
| 2–4 supporting URLs | 10 |
| 0–1 supporting URLs | 0 |

### Internal Link Density — 35 points

Measure two link relationships:

**Supporting → Pillar links (20 points):**
| % of supporting pages linking to pillar | Score |
|---|---|
| 90–100% | 20 |
| 70–89% | 15 |
| 50–69% | 10 |
| Under 50% | 5 |
| No pillar exists | 0 |

**Cross-links between supporting pages (15 points):**
| Average cross-links per supporting page | Score |
|---|---|
| 3+ cross-links to other cluster pages | 15 |
| 2 cross-links | 10 |
| 1 cross-link | 5 |
| 0 cross-links | 0 |

### Schema Coverage — 25 points

| Schema state | Score |
|---|---|
| Pillar has Article schema + 80%+ supporting pages have relevant schema (FAQ, HowTo, Article) | 25 |
| Pillar has Article schema + 50–79% supporting pages have schema | 18 |
| Some pages have schema but inconsistently applied | 10 |
| No schema markup across the cluster | 0 |

**Depth Score** = sum of all three factors.

---

## Missing Content Identification

For each cluster, identify the top 5 missing supporting URLs by:

1. **Competitor analysis** — what subtopics do the top 3 ranking competitors cover that you don't?
2. **PAA mining** — what People Also Ask questions appear for the cluster's primary keywords?
3. **Content type gaps** — which of the 7 supporting page types (subtopic, how-to, comparison, definition, case study, tool, listicle) are missing from the cluster?
4. **Search demand** — which missing subtopics have the highest search volume?

---

## Output Format

### Per-Cluster Report

For each of the 3–5 clusters:

```
## Cluster: [Cluster Name]

**Pillar URL:** [URL] or **MISSING**
**Supporting URLs:** [count]
**Depth Score:** [0-100] ([grade A-F])
**Cannibalization risk:** [Yes — list competing URLs / No]

### Existing Supporting Pages

| URL | Type | Word Count | Links to Pillar | Schema | Cross-Links |
|---|---|---|---|---|---|
| [url] | [type] | [count] | Yes/No | [schema types] | [count] |

### Internal Linking Gaps

Pages in this cluster that do NOT link to the pillar:
- [URL] — add link to pillar in [specific section]

Pages with zero cross-links to other cluster content:
- [URL] — add links to [specific related URLs]

### Top 5 Missing Supporting Pages

| Priority | Proposed Title | Target Keyword | Type | Est. Monthly Search Volume | Why It's Needed |
|---|---|---|---|---|---|
| 1 | [title] | [keyword] | [type] | [volume] | [one sentence] |
| 2 | [title] | [keyword] | [type] | [volume] | [one sentence] |
| 3 | [title] | [keyword] | [type] | [volume] | [one sentence] |
| 4 | [title] | [keyword] | [type] | [volume] | [one sentence] |
| 5 | [title] | [keyword] | [type] | [volume] | [one sentence] |
```

### Cluster Comparison Summary

```
| Cluster | Pillar | Supporting Pages | Depth Score | Grade | Missing Pages |
|---|---|---|---|---|---|
| [name] | [url or MISSING] | [count] | [score] | [A-F] | [count identified] |
```

Sort by Depth Score ascending (weakest cluster first).

---

## Priority Recommendation

End with:

**Cluster that needs work first: [name] (Depth Score: [X]/100)**

**Why this cluster is the priority:**
- [Reason 1: e.g., "No pillar page exists — every supporting page is orphaned"]
- [Reason 2: e.g., "Only 3 supporting pages vs. 12+ for competitors ranking top 3"]
- [Reason 3: e.g., "Zero internal cross-links — Google can't see this as a cluster"]

**90-day build plan for this cluster:**
1. **Week 1–2:** [Create/designate pillar page — specific title and target keyword]
2. **Week 3–4:** [Publish missing pages #1 and #2 — titles and formats]
3. **Week 5–6:** [Publish missing pages #3–#5 — titles and formats]
4. **Week 7–8:** [Internal linking pass — add pillar links and cross-links to all cluster pages]
5. **Week 9–12:** [Monitor indexing, submit to Search Console, track ranking movement with [[competitor-keyword-tracker]]]

---

## Cross-Skill References

- Feed missing page keywords into [[keyword-difficulty-scorer]] to validate winnability before creating content
- Feed missing page keywords into [[serp-feature-auditor]] to choose the right content format
- Run published cluster pages through [[eat-content-grader]] to ensure E-E-A-T signals are strong
- Feed schema gaps into [[geo-schema]] for structured data implementation
- Feed pillar pages into [[featured-snippet-optimizer]] to capture position zero on cluster head terms

---

## Output File

Write results to: `output/clusters/TOPICAL-AUTHORITY-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
clusters_analyzed: [count]
total_supporting_pages: [count across all clusters]
average_depth_score: [average]
weakest_cluster: [name]
weakest_cluster_score: [score]
missing_pages_identified: [total count]
cannibalization_risks: [count]
skill: topical-authority-mapper
---
```
