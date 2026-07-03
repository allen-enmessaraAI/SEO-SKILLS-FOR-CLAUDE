# Site Speed Auditor

## Purpose

Lighthouse scores are noise until you know which specific resource on which specific page is costing you how many seconds. This skill takes Lighthouse data for your top pages by traffic, names the exact bottleneck (the file, the size, the seconds it costs), estimates the LCP improvement from fixing it, and groups findings by template so one engineering change can fix dozens of pages at once.

## Inputs

The user must provide:

1. **Lighthouse or PageSpeed Insights data** — for the top 20 pages by traffic. Accepted formats:
   - Lighthouse JSON reports (full or summary)
   - PageSpeed Insights API JSON responses
   - Lighthouse HTML reports
   - Pasted Lighthouse scores with opportunities/diagnostics sections
   - Individual URLs (this skill will fetch PageSpeed Insights data via the API)

2. **Traffic data** (recommended) — pageviews or sessions per URL from GA4 or Search Console, to weight fixes by impact

If no data is provided, ask for URLs. If URLs are provided without Lighthouse data, fetch lab data via PageSpeed Insights.

---

## Metrics Framework

### Core Metrics

| Metric | What It Measures | Good | Needs Improvement | Poor |
|---|---|---|---|---|
| **TTFB** (Time to First Byte) | Server response time | ≤ 800ms | 800ms – 1800ms | > 1800ms |
| **FCP** (First Contentful Paint) | Time to first visible content | ≤ 1.8s | 1.8s – 3.0s | > 3.0s |
| **LCP** (Largest Contentful Paint) | Time to largest visible element | ≤ 2.5s | 2.5s – 4.0s | > 4.0s |
| **TBT** (Total Blocking Time) | Main thread blocking during load | ≤ 200ms | 200ms – 600ms | > 600ms |
| **CLS** (Cumulative Layout Shift) | Visual stability | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |
| **INP** (Interaction to Next Paint) | Input responsiveness | ≤ 200ms | 200ms – 500ms | > 500ms |

### Overall Performance Score

Lighthouse weighs metrics as (weights current as of 2026):
- TBT: 30%
- LCP: 25%
- CLS: 25%
- INP: 20% (replaced FID/TBT shift in Lighthouse 12+)

Note: TTFB and FCP are diagnostic metrics, not directly weighted in the score but often root causes of LCP failures.

---

## Per-Page Analysis

For each page, perform this analysis:

### Step 1: Score All Metrics

Record the value and status (Good/NI/Poor) for each of the 6 metrics. Identify the worst-performing metric — this is the primary target.

### Step 2: Identify Top 3 Bottlenecks

From the Lighthouse Opportunities and Diagnostics sections, extract the 3 specific bottlenecks causing the worst metric scores. For each bottleneck, name:

| Detail | What to Record |
|---|---|
| **Resource** | The exact file, element, or process (e.g., `hero-banner.jpg`, `main.bundle.js`, `fonts.googleapis.com/css`) |
| **Size** | File size in KB/MB if applicable |
| **Time cost** | How many milliseconds/seconds this resource adds to the relevant metric |
| **Metric affected** | Which core metric this bottleneck impacts (LCP, TBT, CLS, INP) |
| **Lighthouse audit** | The specific Lighthouse audit that flagged this (e.g., "Serve images in next-gen formats," "Reduce unused JavaScript") |

### Step 3: Estimate LCP Improvement

For each bottleneck that affects LCP, estimate the improvement:

| Bottleneck Type | Estimation Method |
|---|---|
| **Unoptimized image** | Calculate savings from format conversion (PNG→WebP: ~25-35% smaller, PNG→AVIF: ~50% smaller) + proper sizing. Time saved ≈ (bytes saved ÷ connection speed) |
| **Render-blocking CSS/JS** | Time saved ≈ the resource's download + parse time if deferred or inlined critical portion |
| **Missing preload/fetchpriority** | Time saved ≈ discovery delay (typically 200–800ms depending on document depth) |
| **Slow TTFB** | Time saved ≈ (current TTFB - 800ms target). Affects all subsequent metrics |
| **Third-party scripts** | Time saved ≈ main thread time attributed to third-party in Lighthouse's Third-Party Summary |
| **Uncompressed text** | Time saved ≈ (uncompressed size - gzipped/br size) ÷ connection speed |

Express estimates as ranges (e.g., "~0.8–1.2s LCP improvement") not false precision.

---

## Template Grouping

### Step 4: Group by Template

Classify each page into a template type (same taxonomy as [[core-web-vitals-monitor]]):

| Template Type | Detection |
|---|---|
| Homepage | Root URL |
| Product / Service | `/product/`, `/services/`, pricing content |
| Blog post | `/blog/`, article content, byline |
| Category / Listing | Pagination, grid layouts |
| Landing page | `/lp/`, campaign URLs |
| Documentation | `/docs/`, `/help/` |

### Step 5: Identify Template-Level Patterns

A bottleneck is template-level when **80%+ of pages** in a template share the same issue. Common template-level patterns:

| Pattern | Example |
|---|---|
| **Same LCP element type across template** | All blog posts have an unoptimized hero image as LCP element |
| **Same render-blocking resource** | All pages load the same undeferred CSS framework |
| **Same third-party script** | Chat widget loaded synchronously on every page |
| **Same font loading issue** | Web fonts block render across all pages |
| **Same server response pattern** | TTFB consistently > 1s across one template due to uncached database queries |

For each template-level pattern, calculate the aggregate impact:
```
Aggregate impact = (average LCP gain per page) × (number of pages in template) × (average monthly pageviews per page)
```

---

## Output Format

### Per-Page Table

```
| Page | Traffic | LCP | INP | CLS | Perf Score | Top Bottleneck | Est. LCP Gain |
|---|---|---|---|---|---|---|---|
| [url] | [pageviews] | [value] | [value] | [value] | [0-100] | [resource name + size + time cost] | [estimated improvement] |
```

Sort by traffic descending.

### Per-Page Detail (Top 5 Pages by Traffic)

For the top 5 pages by traffic, output full detail:

```
### [Page URL]
**Monthly traffic:** [pageviews]
**Performance score:** [0-100]

| Metric | Value | Status | Target |
|---|---|---|---|
| TTFB | [value] | [Good/NI/Poor] | ≤ 800ms |
| FCP | [value] | [Good/NI/Poor] | ≤ 1.8s |
| LCP | [value] | [Good/NI/Poor] | ≤ 2.5s |
| TBT | [value] | [Good/NI/Poor] | ≤ 200ms |
| CLS | [value] | [Good/NI/Poor] | ≤ 0.1 |
| INP | [value] | [Good/NI/Poor] | ≤ 200ms |

**LCP Element:** [exact element — e.g., `<img src="/images/hero-banner.jpg" width="1920" height="1080">`]

**Bottleneck 1:** [resource] — [size] — adds [time] to [metric]
- Lighthouse audit: [audit name]
- Fix: [specific action]
- Est. LCP gain: [range]

**Bottleneck 2:** [resource] — [size] — adds [time] to [metric]
- Lighthouse audit: [audit name]
- Fix: [specific action]
- Est. LCP gain: [range]

**Bottleneck 3:** [resource] — [size] — adds [time] to [metric]
- Lighthouse audit: [audit name]
- Fix: [specific action]
- Est. LCP gain: [range]

**Total estimated LCP improvement if all 3 fixed:** [range]
```

### Template-Level Findings

```
| Template | Pages | Avg Traffic | Avg LCP | Avg INP | Shared Bottleneck | % Pages Affected | Aggregate Impact |
|---|---|---|---|---|---|---|---|
| [type] | [count] | [pageviews] | [value] | [value] | [bottleneck] | [%] | [pageviews × gain] |
```

### Top 3 Fixes Ranked by Traffic Impact

```
### Fix 1: [Specific action]
**Scope:** [Template-level / Page-specific]
**Template / Pages affected:** [template name] ([count] pages, [total pageviews] monthly)
**Current LCP:** [average across affected pages]
**Est. LCP after fix:** [range]
**Bottleneck:** [exact resource — name, size, time cost]
**Implementation:**
1. [Step 1 — be specific: "Convert hero-banner.jpg to WebP, resize from 1920×1080 to max 1200px wide, add fetchpriority='high'"]
2. [Step 2]
3. [Step 3]
**Engineering effort:** S / M / L
**Verification:** [how to confirm — "Run Lighthouse on [sample URL] before and after. LCP should drop from [X]s to [Y]s."]
```

---

## The Single Highest-Impact Template Fix

End with:

```
## The One Fix That Moves the Most Pageviews

**Fix:** [specific action — name the resource, the template, the change]
**Template:** [type] ([count] pages)
**Monthly pageviews affected:** [total across template]
**Current avg LCP:** [value]
**Target avg LCP:** [value]
**Estimated improvement:** [range]
**Engineering effort:** S / M / L

**Why this fix first:** [One sentence — e.g., "Blog post template serves 65% of organic traffic and every post loads a 1.4MB uncompressed hero image as the LCP element. Converting to WebP with proper sizing fixes LCP across all 47 posts in one deployment."]

**What this fix does NOT solve:** [One sentence on what remains after this fix — e.g., "INP remains > 200ms due to synchronous chat widget initialization — that's Fix #2."]
```

---

## Relationship to Core Web Vitals Monitor

This skill and [[core-web-vitals-monitor]] are complementary:

| This Skill (Site Speed Auditor) | Core Web Vitals Monitor |
|---|---|
| Lab data (Lighthouse) | Field data (CrUX / Search Console) |
| Names specific resources and files | Tracks aggregate scores over time |
| Per-page bottleneck diagnosis | Template-level trend and regression detection |
| Use for diagnosis and fix planning | Use for ongoing monitoring and regression alerts |

Run this skill first to identify and fix issues. Run [[core-web-vitals-monitor]] weekly to verify fixes landed in field data and catch regressions.

---

## Cross-Skill References

- Feed template-level findings into [[core-web-vitals-monitor]] for ongoing tracking after fixes ship
- LCP failures on pages ranking top 10 compound risks flagged by [[competitor-keyword-tracker]] — a slow page loses position faster when competitors are fast
- TTFB issues may indicate server-side problems that also affect [[crawl-budget-analyzer]] — slow TTFB causes Googlebot to reduce crawl rate
- CLS bottlenecks from missing image dimensions should cross-reference [[schema-markup-validator]] — image schema should include width/height

---

## Output File

Write results to: `output/technical/SPEED-AUDIT-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_source: [lighthouse-json|pagespeed-api|lighthouse-html|manual]
pages_audited: [count]
templates_identified: [count]
avg_performance_score: [0-100]
avg_lcp: [value]
worst_lcp_page: [url]
worst_lcp_value: [value]
template_level_fixes: [count]
highest_impact_fix: [description]
highest_impact_effort: [S|M|L]
total_pageviews_affected: [count]
skill: site-speed-auditor
---
```
