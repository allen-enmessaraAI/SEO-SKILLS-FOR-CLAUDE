# Internal Link Mapper

## Purpose

Internal links are the plumbing that distributes ranking authority across your site. A revenue-driving page with 2 internal links is starved. A privacy policy with 200 internal links is an equity drain. This skill maps the full internal link graph, surfaces structural problems, and outputs 10 specific link additions — naming the source page, the paragraph, the target page, and the anchor text — that redirect equity where it actually drives revenue.

## Inputs

The user must provide:

1. **Screaming Frog internal link export** — the "All Inlinks" or "Internal" tab export. Must include:
   - Source URL
   - Target URL
   - Anchor text
   - Link type (hyperlink, image, canonical, pagination, etc.)
   - Link position (navigation, content, footer, sidebar)

Helpful additional data:
- **Screaming Frog crawl overview** — for total page count and site structure
- **GA4 or Search Console data** — to identify which pages drive revenue/traffic (high-value pages)
- **Backlink data** — to identify which pages hold external equity that should flow inward
- **Sitemap.xml** — to cross-reference which pages the site declares as important

2. **Domain** — the user's domain (default: enmessara.ai)

If the internal link export is missing, ask for it. Do not fabricate link data.

---

## Page Classification

Before analyzing links, classify every URL in the crawl:

### Value Classification

| Classification | Criteria | Examples |
|---|---|---|
| **Revenue pages** | Directly generate conversions, signups, or purchases | Product pages, pricing, demo request, service pages |
| **Traffic pages** | Top 20 pages by organic traffic (from Search Console/GA4) | High-traffic blog posts, guides, tools |
| **Authority pages** | Pages with 5+ external referring domains (from backlink data) | Cited articles, original research, founder profiles |
| **Pillar pages** | Hub pages for topical clusters | Main topic overview pages |
| **Supporting pages** | Cluster spoke pages, supplementary content | How-tos, comparisons, definitions |
| **Utility pages** | Legal, privacy, terms, contact, about | Required but don't need ranking equity |
| **Dead weight** | Thin content, outdated posts, tag archives, empty categories | Candidates for noindex or consolidation |

If GA4/Search Console data isn't provided, classify based on URL path and page type:
- `/pricing/`, `/demo/`, `/product/`, `/services/` → Revenue
- `/blog/` posts → Traffic (assume top pages by external link count)
- Legal/privacy/terms/contact → Utility

---

## Analysis

### 1. Orphan Pages

Orphan pages have zero internal inbound links from content pages. They are invisible to both users and Googlebot following internal links.

**Detection:**
- Count internal inbound links per URL (exclude self-links)
- Filter to only count `<a href>` hyperlinks (exclude canonical, hreflang, pagination, and XML sitemap references)
- A page is orphaned if it has 0 inbound hyperlinks from other crawled pages

**Sub-categories:**
| Type | Description | Priority |
|---|---|---|
| **Orphaned revenue page** | A product/service page with no internal links pointing to it | Critical — immediate fix |
| **Orphaned indexed page** | Page appears in Search Console as indexed but has no internal links | High — Google found it via sitemap or external link, but no internal support |
| **Orphaned non-indexed page** | Page has no internal links and isn't indexed | Medium — decide if it should exist at all |

### 2. Under-Linked High-Value Pages

High-value pages (revenue, traffic, authority, pillar) that have fewer than 5 internal inbound hyperlinks.

**Detection:**
- Filter to pages classified as Revenue, Traffic, Authority, or Pillar
- Count internal inbound hyperlinks (not nav/footer — content links only)
- Flag any with fewer than 5 content-area inbound links

**Benchmark:**
| Internal Inbound Links (content) | Assessment |
|---|---|
| 0 | Orphaned — critical |
| 1–2 | Severely under-linked |
| 3–4 | Under-linked |
| 5–9 | Adequate |
| 10–19 | Well-linked |
| 20+ | Strong internal support |

### 3. Over-Linked Equity Drains

Pages receiving disproportionate internal link equity relative to their value.

**Detection:**
- Identify pages with > 50 internal inbound links
- Cross-reference against page classification
- Flag utility pages (legal, privacy, contact, terms) with high link counts — these typically appear in site-wide navigation or footers, receiving a link from every page

**Equity drain calculation:**
```
Equity drain score = (inbound link count ÷ site average inbound links) × (1 - page value weight)
```

Page value weights: Revenue = 1.0, Traffic = 0.9, Authority = 0.8, Pillar = 0.8, Supporting = 0.5, Utility = 0.1, Dead weight = 0.0

A utility page with 200 inbound links on a site averaging 5 inbound links per page has a high drain score.

**Common equity drains:**
| Pattern | Why It Drains | Fix |
|---|---|---|
| Privacy/terms in sitewide footer | Every page links to it, splitting equity to non-ranking pages | Add `rel="nofollow"` to footer legal links, or move to a subfooter |
| Login/signup in main nav | Every page links to authenticated pages | Use `rel="nofollow"` or JavaScript navigation for auth links |
| Pagination next/prev | Deep pagination creates long link chains | Use `rel="nofollow"` on pagination beyond page 3, or implement load-more |
| Tag/category archives | Hundreds of tag pages each linked from post footers | Consolidate tags, noindex low-value archives, remove tag links from templates |

### 4. Equity Flow Map

Map where internal link equity concentrates across the site:

**Page equity score** (simplified PageRank proxy):
- Start: every page has a base score of 1.0
- Each inbound internal link adds: (source page score ÷ source page outbound link count)
- Iterate 3 times for convergence

**Output the flow map showing:**
- Top 10 pages by internal equity score (where equity concentrates)
- Bottom 10 indexable pages by equity score (where equity is starved)
- Whether high-value pages appear in the top quartile of equity distribution
- Whether utility/dead-weight pages appear in the top quartile (equity misallocation)

### 5. Click Depth Analysis

Measure how many clicks from the homepage each page requires:

| Click Depth | Assessment | Typical Pages |
|---|---|---|
| 0 | Homepage | Homepage |
| 1 | Strong — directly linked from homepage | Main nav pages, featured content |
| 2 | Good — two clicks from homepage | Blog posts linked from category pages |
| 3 | Acceptable — three clicks | Older posts, subcategory items |
| 4+ | Too deep — Googlebot and users may not reach | Archive content, deeply nested pages |

Flag any high-value page at click depth 4+.

---

## Output Format

### Site-Wide Internal Link Health

```
| Metric | Value |
|---|---|
| Total pages crawled | [count] |
| Total internal links | [count] |
| Average inbound links per page | [count] |
| Median inbound links per page | [count] |
| Orphan pages | [count] ([%]) |
| Under-linked high-value pages (< 5 links) | [count] |
| Over-linked utility pages (> 50 links) | [count] |
| Pages at click depth 4+ | [count] ([%]) |
| Max click depth | [count] |
```

### Orphan Pages (Top 20)

```
| # | URL | Page Type | Value Class | In Sitemap | Indexed | External Links | Action |
|---|---|---|---|---|---|---|---|
| 1 | [url] | [type] | [class] | Yes/No | Yes/No | [count] | [Link from X / Delete / Redirect / Noindex] |
```

Sort by: Revenue pages first, then Traffic pages, then Authority pages.

### Under-Linked High-Value Pages (Top 10)

```
| # | URL | Value Class | Revenue/Traffic | Internal Links (content) | Internal Links (nav/footer) | External Links | Gap |
|---|---|---|---|---|---|---|---|
| 1 | [url] | [class] | [value] | [count] | [count] | [count] | [how many content links needed to reach "well-linked"] |
```

Sort by revenue/traffic value descending.

### Equity Drain Pages (Top 5)

```
| # | URL | Page Type | Inbound Links | Site Average | Drain Score | Fix |
|---|---|---|---|---|---|---|
| 1 | [url] | [type] | [count] | [avg] | [score] | [specific fix — e.g., "Add rel=nofollow to footer link to /privacy-policy/ across all templates"] |
```

### Equity Flow Concentration

```
**Top 10 pages by internal equity:**
| # | URL | Value Class | Equity Score | Inbound Links | Assessment |
|---|---|---|---|---|---|
| 1 | [url] | [class] | [score] | [count] | [Appropriate / Over-concentrated / Misallocated] |

**Bottom 10 indexable pages by internal equity (starved pages):**
| # | URL | Value Class | Equity Score | Inbound Links | Assessment |
|---|---|---|---|---|---|
| 1 | [url] | [class] | [score] | [count] | [Needs more links / Acceptable for page type / Consider removing] |
```

### The 10 Internal Link Additions

For each link addition, be completely specific:

```
### Link [N]: [Source page] → [Target page]

**Source page:** [exact URL]
**Target page:** [exact URL]
**Target page value:** [Revenue/Traffic/Authority/Pillar] — [one sentence on why this page matters]
**Anchor text:** "[exact anchor text to use]"
**Placement:** [exact location — e.g., "In the third paragraph of the H2 section 'How AI SEO Works,' after the sentence ending '...search engine algorithms.' Insert: 'For a deeper look at how this applies to enterprise brands, see our [anchor text](target URL).'"]
**Why this link:** [one sentence — what equity flows from the source and why the target needs it]
**Estimated impact:** [High/Medium — based on source page's equity score and target page's current link deficit]
```

Sort by estimated impact descending.

---

## The Single Most Important Link Addition

End with:

```
## The One Link to Add First

**Source:** [URL] — [why this page has equity to share: high traffic, strong backlinks, high equity score]
**Target:** [URL] — [why this page needs equity: revenue-driving but under-linked, ranking position 6–10 and needs a push]
**Anchor text:** "[exact text]"
**Where to place it:** [exact paragraph and sentence]

**Why this is #1:** [2–3 sentences. Name the target page's current ranking, the traffic it would gain from moving up 2–3 positions, and why the source page is the best equity donor on the site for this specific target.]
```

---

## Cross-Skill References

- Orphan pages in topical clusters directly degrade [[topical-authority-mapper]] depth scores — a spoke page with no internal links doesn't contribute to cluster authority
- Under-linked pillar pages undermine [[content-cluster-builder]] architecture — every spoke must link to the pillar
- High-value pages starved of internal equity are the same pages flagged by [[crawl-budget-analyzer]] as under-crawled — internal links are Googlebot's primary discovery path
- Internal link anchor text should align with target keywords from [[keyword-difficulty-scorer]] Chase list
- Pages with strong external backlinks identified by [[backlink-quality-scorer]] are the best equity donors for internal link additions

---

## Output File

Write results to: `output/links/INTERNAL-LINK-MAP-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_source: [screaming-frog]
total_pages: [count]
total_internal_links: [count]
orphan_pages: [count]
under_linked_high_value: [count]
equity_drain_pages: [count]
max_click_depth: [count]
avg_inbound_links: [count]
top_link_addition_source: [url]
top_link_addition_target: [url]
skill: internal-link-mapper
---
```
