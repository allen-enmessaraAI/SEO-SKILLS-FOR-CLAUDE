# Core Web Vitals Monitor

## Purpose

Core Web Vitals are a confirmed Google ranking signal. A page that fails CWV thresholds loses ranking eligibility against competitors that pass. This skill groups pages by template, scores each template against Google's "Good" thresholds, identifies the worst individual URLs with root cause hypotheses, and ranks fixes by traffic-weighted impact so engineering effort goes where it moves the most pageviews.

## Inputs

The user must provide at least one of:

1. **PageSpeed Insights JSON** — API response data for one or more URLs
2. **Search Console Core Web Vitals export** — the CWV report from Google Search Console
3. **CrUX data** — Chrome User Experience Report data (field data)
4. **Individual URLs** — if no export is available, provide URLs and this skill will fetch lab data via PageSpeed Insights API

Optional:
- **Prior period data** — previous CWV snapshot for regression detection
- **Traffic data** — Search Console or analytics export with pageviews/sessions per URL for traffic-weighted prioritization

If no data is provided, ask for it. Do not fabricate performance numbers.

---

## Template Classification

### Step 1: Group URLs by Template Type

Classify each URL into a template category based on URL path patterns, page structure, and content type:

| Template Type | Detection Signals |
|---|---|
| **Homepage** | Root URL (`/`) |
| **Product / Service page** | `/product/`, `/services/`, pricing content, feature lists |
| **Blog post** | `/blog/`, `/posts/`, article content, byline, date |
| **Category / Listing page** | `/category/`, `/blog/`, pagination, grid layouts |
| **Landing page** | `/lp/`, campaign parameters, single CTA focus, minimal nav |
| **Documentation** | `/docs/`, `/help/`, technical content, code blocks |
| **About / Team** | `/about/`, `/team/`, bios |
| **Contact** | `/contact/`, form elements |
| **Other** | Anything that doesn't fit the above |

If the user has a different template taxonomy, use theirs.

---

## CWV Thresholds

Google's "Good" / "Needs Improvement" / "Poor" thresholds (as of 2026):

| Metric | Good | Needs Improvement | Poor |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | ≤ 2.5s | 2.5s – 4.0s | > 4.0s |
| **CLS** (Cumulative Layout Shift) | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |
| **INP** (Interaction to Next Paint) | ≤ 200ms | 200ms – 500ms | > 500ms |

A page passes CWV overall only when ALL THREE metrics are in the "Good" range.

---

## Analysis

### Step 2: Template-Level Scoring

For each template type, calculate:

| Metric | Calculation |
|---|---|
| **Median LCP** | Median of all URLs in template |
| **Median CLS** | Median of all URLs in template |
| **Median INP** | Median of all URLs in template |
| **P75 LCP** | 75th percentile (Google uses P75 for CWV assessment) |
| **P75 CLS** | 75th percentile |
| **P75 INP** | 75th percentile |
| **% URLs passing** | Percentage of URLs in this template where all 3 metrics are "Good" |
| **Template traffic** | Sum of pageviews/sessions for all URLs in this template (if traffic data provided) |

Flag any template where the P75 of ANY metric exceeds the "Good" threshold.

### Step 3: Identify Top 5 Worst URLs

Find the 5 individual URLs with the worst CWV scores, prioritized by traffic (high-traffic failing pages first, then low-traffic). For each, provide a root cause hypothesis:

| Root Cause | Signals | Affects |
|---|---|---|
| **Unoptimized hero image** | LCP element is an `<img>` with no `width`/`height`, not using next-gen format (WebP/AVIF), no `fetchpriority="high"`, large file size | LCP |
| **Late-loading above-fold content** | LCP element loads via JavaScript, lazy-loaded above fold, or depends on render-blocking CSS | LCP |
| **Web font flash (FOIT/FOUT)** | Font files blocking render, no `font-display: swap`, large font file size | LCP, CLS |
| **Layout shift from ads/embeds** | Ad slots, iframes, or third-party embeds without reserved dimensions | CLS |
| **Layout shift from images without dimensions** | `<img>` tags missing `width` and `height` attributes | CLS |
| **Layout shift from dynamic content injection** | Content inserted above the fold after initial render (banners, cookie consent, A/B test variants) | CLS |
| **Heavy JavaScript execution** | Large JS bundles blocking main thread, long tasks > 50ms, heavy framework hydration | INP |
| **Unoptimized event handlers** | Click/input handlers triggering expensive DOM updates, synchronous layout recalculations | INP |
| **Third-party script blocking** | Analytics, chat widgets, or tag manager scripts blocking main thread | INP, LCP |
| **Server response time (TTFB)** | Time to first byte > 600ms, slow backend, no CDN | LCP |

### Step 4: Regression Detection

If prior period data is provided, compare each template's P75 values:

| Metric | Regression Threshold |
|---|---|
| LCP | P75 increased by ≥ 15% or crossed from Good → Needs Improvement |
| CLS | P75 increased by ≥ 15% or crossed from Good → Needs Improvement |
| INP | P75 increased by ≥ 15% or crossed from Good → Needs Improvement |

Flag any template that regressed and note the direction of change.

---

## Output Format

### Template-Level Scorecard

```
| Template | URLs | Traffic | P75 LCP | P75 CLS | P75 INP | Pass Rate | Status |
|---|---|---|---|---|---|---|---|
| [type] | [count] | [pageviews] | [value] | [value] | [value] | [%] | PASS / FAIL ([which metrics]) |
```

Sort by traffic descending. Highlight failing templates.

### Regression Alerts

If prior data was provided:

```
| Template | Metric | Prior P75 | Current P75 | Change | Severity |
|---|---|---|---|---|---|
| [type] | [LCP/CLS/INP] | [value] | [value] | [+X% or crossed threshold] | Warning / Critical |
```

Critical = crossed from Good to Needs Improvement or Poor.
Warning = 15%+ regression but still within "Good."

### Top 5 Worst URLs

```
### 1. [URL]
**Template:** [type]
**Traffic:** [monthly pageviews]
**LCP:** [value] ([Good/NI/Poor]) | **CLS:** [value] ([Good/NI/Poor]) | **INP:** [value] ([Good/NI/Poor])
**Failing metric(s):** [which ones]
**Root cause hypothesis:** [specific diagnosis — e.g., "Hero image is a 1.8MB PNG loaded without fetchpriority='high'. LCP element is the hero <img> tag. Converting to WebP and adding fetchpriority would cut LCP by ~1.2s."]
**Evidence:** [what in the data points to this cause]
```

### Top 3 Fixes Ranked by Traffic Impact

Rank fixes by: `(traffic per affected template) × (gap between current P75 and "Good" threshold)`

```
### Fix 1: [Specific fix description]
**Affected template:** [type] ([count] URLs, [pageviews] monthly views)
**Current P75:** [metric] = [value]
**Target P75:** [metric] = [Good threshold]
**Gap:** [difference]
**Traffic-weighted impact score:** [traffic × gap, normalized]
**Engineering effort:** S / M / L
**Implementation:**
- [Specific step 1]
- [Specific step 2]
- [Specific step 3]
```

Engineering effort guide:
- **S (Small)** — Config change, image optimization, attribute addition. < 1 day. No code review needed.
- **M (Medium)** — Code changes to templates, JS refactoring, CDN configuration. 1–3 days. Needs code review.
- **L (Large)** — Architecture changes, framework migration, third-party script audit and replacement. 3+ days. Needs planning.

---

## Single Highest-Impact Fix

End with:

```
## The One Fix to Make First

**Fix:** [specific action]
**Why:** This fix improves [metric] for the [template] template, which handles [X] monthly pageviews — [Y]% of the site's total organic traffic. Moving P75 [metric] from [current] to [target] would shift [Z] URLs from "Needs Improvement" to "Good."
**Engineering effort:** [S/M/L]
**Expected timeline:** [days/weeks]
**How to verify:** Run PageSpeed Insights on [sample URL] before and after. Monitor Search Console CWV report for the [template] group over the following 28 days.
```

---

## Cross-Skill References

- CWV failures on blog post templates compound E-E-A-T Trust issues flagged by [[eat-content-grader]] — a slow page with no byline signals low investment
- LCP issues on product pages reduce conversion from organic traffic identified by [[keyword-difficulty-scorer]] Chase keywords
- Feed CWV data alongside [[geo-technical]] crawlability analysis for a complete technical health picture
- CLS issues from missing image dimensions should be caught during [[schema-markup-validator]] audits (image schema should include width/height)

---

## Output File

Write results to: `output/technical/CWV-MONITOR-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_source: [pagespeed-api|search-console|crux|lab-data]
urls_analyzed: [count]
templates_analyzed: [count]
templates_passing: [count]
templates_failing: [count]
worst_metric: [LCP|CLS|INP]
worst_template: [type]
regressions_detected: [count]
highest_impact_fix: [description]
highest_impact_effort: [S|M|L]
skill: core-web-vitals-monitor
---
```
