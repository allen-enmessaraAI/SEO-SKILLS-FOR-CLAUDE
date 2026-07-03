# Crawl Budget Analyzer

## Purpose

Googlebot has a finite crawl budget per domain. Every request spent on a paginated archive, faceted search URL, or expired product page is a request NOT spent on a revenue-driving page. This skill quantifies how much crawl budget is wasted, identifies which high-value pages are starved, and outputs the exact robots.txt rules and canonical tags to implement — with risk assessments for each change.

## Inputs

The user should provide at least one of:

1. **Search Console crawl stats** — the Crawl Stats report from Google Search Console (Settings → Crawl stats)
2. **Screaming Frog crawl export** — full site crawl CSV export
3. **Server log sample** — access logs showing Googlebot requests (filter by user-agent containing "Googlebot")

Optional but high-value:
- **GA4 revenue data** — top pages by revenue or conversions, to identify which pages actually matter
- **Search Console performance data** — pages by clicks/impressions, to identify high-traffic pages
- **Sitemap.xml** — to cross-reference which pages you've told Google matter vs. what it's actually crawling

If no data is provided, ask for it. Do not fabricate crawl data.

---

## Analysis Process

### Step 1: Build the Crawl Inventory

Parse available data into a unified crawl inventory:

| Field | Source |
|---|---|
| **URL** | All data sources |
| **Crawl frequency** | Server logs (count of Googlebot hits per URL per period) or Search Console crawl stats |
| **HTTP status** | Screaming Frog or server logs |
| **Indexability** | Screaming Frog (index/noindex status) |
| **Canonical target** | Screaming Frog (self-referencing, pointing elsewhere, or missing) |
| **In sitemap** | Cross-reference against sitemap.xml |
| **Revenue / conversions** | GA4 data if provided |
| **Clicks / impressions** | Search Console performance data if provided |
| **Inbound internal links** | Screaming Frog link data |
| **Inbound external links** | Screaming Frog or Ahrefs data if provided |

### Step 2: Classify Each URL

Classify every URL into one of two buckets:

**High-Value URL** — meets ANY of these:
- Generates revenue or conversions (top 20 by GA4 revenue)
- Receives organic clicks (top 50 by Search Console clicks)
- Has strong external backlink profile (5+ referring domains)
- Is in the sitemap and targets a keyword from the Chase list
- Is a pillar page or key service/product page

**Low-Value URL** — matches ANY of these patterns:

| Pattern | Detection Rule |
|---|---|
| **Deep pagination** | URL contains `/page/6+`, `?page=6+`, or pagination parameters beyond page 5 |
| **Faceted search** | URL contains multiple filter parameters (e.g., `?color=red&size=large&sort=price`) |
| **Internal search results** | URL contains `/search?`, `?q=`, `?s=`, or `/results?` |
| **Parameter-heavy without canonical** | URL has 3+ query parameters and no canonical tag pointing to a clean version |
| **Expired / discontinued products** | Returns 200 but product is out of stock, discontinued, or has no price/availability |
| **Tag / date archives** | URL is a tag archive (`/tag/`), date archive (`/2024/03/`), or author archive with thin content |
| **Duplicate content variants** | Same content accessible via multiple URLs (www/non-www, http/https, trailing slash variants) |
| **Soft 404s** | Returns 200 status but page content is empty, "not found," or placeholder |
| **Development / staging URLs** | URLs with `/staging/`, `/dev/`, `/test/` that leaked into production |
| **Infinite crawl traps** | Calendar widgets, session-based URLs, or relative links generating infinite URL permutations |

### Step 3: Calculate Crawl Waste

```
Wasted crawl % = (Googlebot requests to low-value URLs ÷ total Googlebot requests) × 100
```

Break this down by waste category so the team knows which pattern is burning the most crawl budget.

### Step 4: Identify Starved High-Value URLs

High-value URLs that are crawl-starved meet ALL of these:
- Classified as high-value (revenue, traffic, or backlinks)
- Crawled less than once per month (or significantly less than the site average)
- Not blocked by robots.txt (the starvation is from budget competition, not a block)

For each starved URL, identify the likely cause:
- Low internal link count (orphaned or buried deep in site architecture)
- Competing with thousands of low-value URLs for crawl attention
- No sitemap inclusion
- Slow server response time causing Googlebot to reduce crawl rate

---

## Output Format

### Wasted Crawl Summary

```
**Total Googlebot requests analyzed:** [count] (over [time period])
**Requests to high-value URLs:** [count] ([%])
**Requests to low-value URLs:** [count] ([%])
**Crawl waste rate:** [%]

| Waste Category | URLs Matching | Googlebot Requests | % of Total Crawl |
|---|---|---|---|
| Deep pagination (page 6+) | [count] | [count] | [%] |
| Faceted search URLs | [count] | [count] | [%] |
| Internal search results | [count] | [count] | [%] |
| Parameter-heavy (no canonical) | [count] | [count] | [%] |
| Expired products (200 status) | [count] | [count] | [%] |
| Tag / date archives | [count] | [count] | [%] |
| Duplicate content variants | [count] | [count] | [%] |
| Soft 404s | [count] | [count] | [%] |
| Other low-value | [count] | [count] | [%] |
```

### Top 10 Wasted-Crawl URL Patterns

```
| # | URL Pattern | Example URL | Matching URLs | Googlebot Requests | % of Total | Recommended Fix |
|---|---|---|---|---|---|---|
| 1 | [pattern] | [example] | [count] | [count] | [%] | [fix] |
```

Sort by Googlebot requests descending.

### Top 10 Starved High-Value URLs

```
| # | URL | Revenue / Clicks | External Links | Crawl Frequency | Internal Links | Starvation Cause |
|---|---|---|---|---|---|---|
| 1 | [url] | [value] | [count] | [times per month] | [count] | [cause] |
```

Sort by revenue/clicks descending.

### The 5 Fixes to Implement

For each fix, provide the exact implementation:

```
### Fix 1: [Description]
**Type:** robots.txt rule / canonical tag / noindex directive / 301 redirect / sitemap update
**Crawl budget reclaimed:** ~[%] of total Googlebot requests
**URLs affected:** [count]

**Implementation:**
[Exact robots.txt rule, canonical tag, or noindex directive to add. Be precise — show the line to add, not a description of what to add.]

**Risks:**
- [Risk 1: e.g., "Blocking /search? will prevent Googlebot from discovering new content linked only from internal search results — verify these pages have other discovery paths"]
- [Risk 2 if applicable]

**Mitigation:**
- [How to mitigate each risk]

**Verification:**
- [How to confirm the fix worked — e.g., "Monitor crawl stats in Search Console over 14 days. Expect Googlebot requests to /search? URLs to drop to near zero."]
```

---

## Risk Assessment Framework

Every robots.txt or noindex change carries risk. Rate each fix:

| Risk Level | Criteria |
|---|---|
| **Low** | Blocking URLs that have zero organic traffic, zero backlinks, and are not in the sitemap |
| **Medium** | Blocking URLs that have some organic impressions or a few backlinks — monitor for 30 days |
| **High** | Blocking URLs that have any organic clicks or meaningful backlinks — test with a small subset first |

Never recommend blocking a URL pattern without checking:
1. Does any URL in this pattern receive organic clicks? (Search Console)
2. Does any URL in this pattern have external backlinks? (Screaming Frog / Ahrefs)
3. Is any URL in this pattern the only discovery path for a high-value page?

---

## The Single Highest-Impact Change

End with:

```
## The One Change to Make First

**Change:** [exact rule or tag to implement]
**Crawl budget reclaimed:** ~[%] of total Googlebot requests ([count] requests per [period])
**High-value URLs that benefit:** The [count] starved high-value pages will receive [X]x more crawl attention as Googlebot reallocates budget
**Risk level:** [Low / Medium / High]
**Risks:** [one sentence on what could go wrong]
**Mitigation:** [one sentence on how to mitigate]
**Engineering effort:** [S / M / L]
**Rollback plan:** [how to undo if something breaks — e.g., "Remove the robots.txt rule and request recrawl via Search Console"]
```

---

## Cross-Skill References

- Feed starved high-value URLs into [[topical-authority-mapper]] — if pillar pages aren't getting crawled, the entire cluster suffers
- Cross-reference wasted crawl patterns with [[schema-markup-validator]] — pages with proper canonical tags and schema are less likely to create crawl waste
- Feed crawl budget findings into [[geo-technical]] for the complete technical health picture
- Crawl starvation on pages ranked top 10 compounds issues flagged by [[competitor-keyword-tracker]] — if Google isn't refreshing your page, competitors' fresher content will overtake you

---

## Output File

Write results to: `output/technical/CRAWL-BUDGET-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_sources: [search-console, screaming-frog, server-logs, ga4]
total_requests_analyzed: [count]
analysis_period: [time period]
crawl_waste_rate: [percentage]
low_value_urls: [count]
starved_high_value_urls: [count]
top_waste_category: [category]
highest_impact_fix: [description]
highest_impact_risk: [Low|Medium|High]
skill: crawl-budget-analyzer
---
```
