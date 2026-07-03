# Schema Markup Validator

## Purpose

Structured data is the language search engines use to understand page content. Missing or broken schema means missing rich results — star ratings, FAQ dropdowns, how-to steps, product pricing — that competitors are capturing instead. This skill audits every page for schema completeness, flags conflicts, and outputs the exact JSON-LD to paste for every fix.

## Inputs

The user must provide:

1. **Page URL(s)** — one or more URLs to audit, OR pasted JSON-LD to validate
2. **Domain** — the user's domain (default: enmessara.ai)

If given a sitemap URL, audit all pages in the sitemap. For large sitemaps (100+ URLs), prioritize: homepage, product/service pages, top 10 blog posts by traffic, and any page with existing schema.

---

## Schema Extraction

For each page:

1. Fetch the page via WebFetch
2. Extract all `<script type="application/ld+json">` blocks
3. Extract any Microdata (`itemscope`/`itemprop` attributes)
4. Extract any RDFa markup
5. Parse and validate the JSON-LD structure (check for syntax errors, unclosed brackets, trailing commas)

If the user pastes JSON-LD directly, skip fetching and validate the pasted code.

---

## Page Type Detection

Before checking schemas, classify each page into its type based on content, URL path, and visible elements:

| Page Type | Detection Signals |
|---|---|
| **Homepage** | Root URL (`/`), contains company description, navigation, hero section |
| **Product / Service page** | Pricing, feature lists, CTAs, `/product/` or `/services/` in path |
| **Blog post / Article** | Author byline, publish date, `/blog/` in path, long-form content |
| **FAQ page** | Question/answer format, `/faq` in path |
| **How-to / Tutorial** | Numbered steps, `/how-to/` or instructional content |
| **About page** | Team bios, company history, `/about/` in path |
| **Contact page** | Contact form, address, phone, `/contact/` in path |
| **Category / Listing page** | Grid or list of items, pagination, filter controls |
| **Case study** | Client name, problem/solution/result structure |
| **Landing page** | Single CTA focus, minimal navigation, campaign-specific content |

---

## Required Schema by Page Type

### Homepage

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **Organization** | `name`, `url`, `logo` | `description`, `sameAs` (social profiles), `contactPoint`, `foundingDate`, `founder`, `address` |
| **WebSite** | `name`, `url` | `potentialAction` (SearchAction for sitelinks search box) |
| **SiteNavigationElement** | `name`, `url` for each nav item | — |

### Product / Service Page

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **Product** | `name`, `description`, `image` | `brand`, `sku`, `mpn`, `gtin` |
| **Offer** (nested in Product) | `price`, `priceCurrency`, `availability` | `priceValidUntil`, `url`, `seller` |
| **AggregateRating** (nested in Product) | `ratingValue`, `reviewCount` | `bestRating`, `worstRating` |
| **Review** (if reviews exist) | `author`, `reviewRating`, `datePublished` | `reviewBody` |

### Blog Post / Article

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **Article** (or BlogPosting) | `headline`, `datePublished`, `author`, `image` | `dateModified`, `description`, `mainEntityOfPage`, `wordCount`, `articleSection` |
| **Person** (as author) | `name` | `url`, `sameAs`, `jobTitle`, `image` |
| **Organization** (as publisher) | `name`, `logo` | `url` |
| **BreadcrumbList** | `itemListElement` with `position`, `name`, `item` | — |

### FAQ Page

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **FAQPage** | `mainEntity` (array of Question) | — |
| **Question** (per Q) | `name` (the question text), `acceptedAnswer` | — |
| **Answer** (per A) | `text` (the answer text) | — |

### How-to / Tutorial

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **HowTo** | `name`, `step` (array of HowToStep) | `description`, `totalTime`, `estimatedCost`, `image`, `tool`, `supply` |
| **HowToStep** | `text` | `name`, `image`, `url` |

### About Page

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **Organization** | `name`, `url`, `logo` | `founder`, `foundingDate`, `description`, `address`, `sameAs` |
| **Person** (per team member) | `name` | `jobTitle`, `image`, `sameAs`, `url` |

### Contact Page

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **Organization** | `name`, `url` | — |
| **ContactPoint** | `contactType`, `telephone` or `email` | `areaServed`, `availableLanguage`, `hoursAvailable` |
| **PostalAddress** (if physical) | `streetAddress`, `addressLocality`, `addressRegion`, `postalCode`, `addressCountry` | — |

### Local Business (if applicable)

| Schema | Required Properties | Recommended Properties |
|---|---|---|
| **LocalBusiness** | `name`, `address`, `telephone` | `openingHours`, `geo` (lat/long), `image`, `priceRange`, `sameAs` |

---

## Validation Checks

For each schema found on each page, run these checks:

### Structural Checks

| Check | Rule | Severity |
|---|---|---|
| **Valid JSON-LD syntax** | Parses without errors | Critical |
| **@context present** | Must be `"https://schema.org"` | Critical |
| **@type present** | Every schema object must have a type | Critical |
| **No duplicate @type** | Two Article schemas on one page = conflict | Error |
| **Nested vs. flat** | Author should be nested in Article, not a separate top-level schema unless it's a Person page | Warning |

### Content Match Checks

| Check | Rule | Severity |
|---|---|---|
| **Schema matches visible content** | Product schema on a blog post = mismatch | Error |
| **headline matches `<title>` or H1** | Article headline should match the page's actual title | Warning |
| **datePublished is real** | Must be a valid ISO 8601 date, not a placeholder | Error |
| **author exists on page** | If Article schema has an author, a visible byline should exist too | Warning |
| **price matches visible price** | Offer price must match what the user sees on the page | Error |
| **FAQ questions match visible questions** | FAQPage questions must appear as visible text on the page | Error |

### Rich Result Eligibility

| Check | Rule |
|---|---|
| **FAQ rich result eligible** | FAQPage schema present + questions visible on page + no more than recommended limit of Q&As |
| **HowTo rich result eligible** | HowTo schema present + steps visible + total steps under Google's display limit |
| **Review snippet eligible** | AggregateRating with ratingValue + reviewCount + ratingValue between 1–5 |
| **Sitelinks search box eligible** | WebSite schema with SearchAction potentialAction |
| **Breadcrumb rich result eligible** | BreadcrumbList with 2+ items, each with position + name + item URL |

---

## Output Format

### Per-Page Summary Table

```
| Page URL | Page Type | Schemas Present | Schemas Missing | Conflicts | Priority Fix |
|---|---|---|---|---|---|
| [url] | [type] | [list] | [list] | [count] | [one sentence] |
```

### Per-Page Detail

For each page, output a detailed block:

```
## [Page URL]
**Page type:** [detected type]

### Schemas Present
| Schema | Status | Issues |
|---|---|---|
| [type] | Valid / Has warnings / Has errors | [list of specific issues] |

### Missing Required Schemas
| Schema | Why It's Needed | Rich Result Unlocked |
|---|---|---|
| [type] | [one sentence] | [FAQ dropdown / Star rating / How-to steps / etc.] |

### Conflicts
- [Describe each conflict: e.g., "Two Article schemas detected — remove the duplicate in the second JSON-LD block"]

### JSON-LD Fix (paste-ready)
```json
[Complete, corrected JSON-LD for this page — includes both fixes to existing schemas and new schemas that should be added. Ready to paste into the page's <head>.]
```
```

---

## Site-Wide Schema Health Score

If auditing multiple pages, output a site-wide summary:

| Metric | Value |
|---|---|
| Pages audited | [count] |
| Pages with valid schema | [count] ([%]) |
| Pages with no schema at all | [count] ([%]) |
| Pages with schema errors | [count] ([%]) |
| Pages with schema conflicts | [count] ([%]) |
| Rich result eligible pages | [count] ([%]) |
| **Site schema health score** | **[0–100]** |

Score formula:
- Start at 100
- Subtract 5 per page with no schema
- Subtract 3 per page with missing required schemas
- Subtract 10 per page with conflicts
- Subtract 2 per page with missing recommended properties
- Floor at 0

---

## Top 3 Schema Additions by Rich Result Impact

End with:

```
### 1. [Schema type] on [page URL or page category]
**Rich result unlocked:** [specific rich result: FAQ dropdown, review stars, how-to carousel, etc.]
**Estimated CTR impact:** [percentage improvement based on rich result type — FAQ dropdowns add ~3–8% CTR, review stars add ~5–15% CTR]
**JSON-LD to add:**
```json
[paste-ready JSON-LD]
```

### 2. [Schema type] on [page URL or page category]
...

### 3. [Schema type] on [page URL or page category]
...
```

Prioritize by: (1) schemas that unlock visible rich results in SERPs, (2) schemas that improve AI search citation eligibility, (3) schemas that fix conflicts or errors.

---

## Cross-Skill References

- Feed schema gaps into [[topical-authority-mapper]] depth scoring — schema coverage is 25% of the depth score
- Feed FAQ schema opportunities into [[featured-snippet-optimizer]] — FAQ schema pages are eligible for featured snippet capture
- Run alongside [[geo-schema]] for AI-search-specific schema signals (speakable, sameAs, Organization)
- Check author Person schema against [[eat-content-grader]] author bio findings

---

## Output File

Write results to: `output/schema/SCHEMA-AUDIT-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
pages_audited: [count]
pages_with_valid_schema: [count]
pages_with_no_schema: [count]
pages_with_errors: [count]
pages_with_conflicts: [count]
rich_result_eligible: [count]
site_schema_health_score: [0-100]
top_fix_rich_result: [type]
skill: schema-markup-validator
---
```
