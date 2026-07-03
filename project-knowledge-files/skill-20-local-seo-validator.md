# Local SEO Validator

## Purpose

Local pack visibility is driven by three factors: GBP completeness, NAP consistency across the citation ecosystem, and review signals. A business with a half-filled GBP profile, inconsistent phone numbers across Yelp and Bing, and no posts in 90 days is invisible in the local pack — even if their website ranks well organically. This skill audits every local SEO signal, flags suspension risks, and identifies the "near me" queries where GBP visibility exists but organic ranking doesn't.

## Inputs

The user must provide:

1. **Business name** — exact legal name as it should appear on GBP
2. **Address** — full physical address (street, city, state, ZIP, country)
3. **Phone number** — primary business phone
4. **Primary GBP URL** — the Google Business Profile listing URL
5. **Website URL** — the business website (default: enmessara.ai)
6. **Business category** — primary and secondary GBP categories
7. **Primary citations list** (optional) — URLs of known citations (Yelp, BBB, etc.)

If GBP URL is not provided, search for the business name + address to locate the listing.

---

## 1. GBP Completeness Audit

Check every GBP field and score completeness:

### Core Fields

| Field | Status | Score | Notes |
|---|---|---|---|
| **Business name** | [Matches legal name / Modified] | /5 | Flag if name contains stuffed keywords (e.g., "Enmessara AI - Best SEO Agency in Austin" instead of "Enmessara AI") |
| **Primary category** | [Set / Not set] | /10 | Must match the business's primary service. Flag if a vague category is used when a specific one exists |
| **Secondary categories** | [count] set | /5 | Target: 3–5 relevant secondary categories. Flag if > 8 (over-optimization) or 0 |
| **Address** | [Set / Service area / Hidden] | /5 | Must match the physical address exactly. Flag discrepancies |
| **Phone** | [Set / Not set] | /5 | Must be a local number, not a call tracking number (Google flags tracking numbers) |
| **Website URL** | [Set / Not set] | /5 | Must point to the correct page. Flag if pointing to a generic homepage when a location page exists |
| **Hours** | [Set / Not set / Special hours] | /5 | Flag if no special hours set for holidays. Flag if hours are "24/7" for a non-24/7 business |
| **Business description** | [Set / Not set] | /5 | 750 character max. Must include primary keyword naturally. Flag if empty or stuffed |

### Engagement Fields

| Field | Status | Score | Target | Notes |
|---|---|---|---|---|
| **Photos** | [count] | /10 | 25+ total, updated quarterly | Break down: logo, cover, interior, exterior, team, product/service photos. Flag if < 10 or all uploaded on same day |
| **Posts** | [count in last 30 days] | /10 | 4+/month | Flag if 0 posts in last 30 days. Note post types: Update, Offer, Event, Product |
| **Products** | [count] | /5 | All products/services listed | Flag if product list is empty on a product/service business |
| **Services** | [count] | /5 | All services listed with descriptions | Flag if service list is empty |
| **Q&A** | [count] | /5 | Owner has seeded 5+ Q&As with answers | Flag if no owner-answered questions. Flag unanswered customer questions |
| **Reviews** | [count] | /10 | Industry-dependent benchmark | Record: total count, average rating, response rate, avg response time |
| **Review responses** | [% responded] | /10 | 100% response rate | Flag if < 80% of reviews have owner responses. Flag template-only responses |

### GBP Completeness Score

```
Total: [sum] / 100

| Grade | Score Range |
|---|---|
| A | 85–100 |
| B | 70–84 |
| C | 55–69 |
| D | 40–54 |
| F | 0–39 |
```

---

## 2. NAP Consistency Audit

NAP = Name, Address, Phone. Inconsistencies across citations confuse Google and weaken local ranking signals.

### Major Citation Sources (check all)

| Source | Status | Name Match | Address Match | Phone Match | URL Match | Action |
|---|---|---|---|---|---|---|
| **Google Business Profile** | [Listed/Not found] | Baseline | Baseline | Baseline | Baseline | — |
| **Yelp** | [Listed/Not found] | [Match/Mismatch: detail] | [Match/Mismatch] | [Match/Mismatch] | [Match/Mismatch] | [Fix/Create] |
| **Bing Places** | [Listed/Not found] | [status] | [status] | [status] | [status] | [action] |
| **Apple Maps** | [Listed/Not found] | [status] | [status] | [status] | [status] | [action] |
| **Facebook** | [Listed/Not found] | [status] | [status] | [status] | [status] | [action] |
| **BBB** | [Listed/Not found] | [status] | [status] | [status] | [status] | [action] |
| **Yellow Pages** | [Listed/Not found] | [status] | [status] | [status] | [status] | [action] |

### Industry-Specific Citations

Identify the top 10 citation sources specific to the user's business category:

| Industry | Key Citation Sources |
|---|---|
| **SEO / Digital marketing** | Clutch, UpCity, GoodFirms, DesignRush, G2, Capterra, Agency Spotter, Digital Agency Network, TopSEOs, SEOblog |
| **SaaS / Technology** | G2, Capterra, TrustRadius, GetApp, Software Advice, Product Hunt, Crunchbase, AngelList, TechCrunch, SaaSWorthy |
| **Legal** | Avvo, FindLaw, Justia, Lawyers.com, Martindale, Super Lawyers, Nolo, LegalZoom directory, HG.org, Best Lawyers |
| **Healthcare** | Healthgrades, Zocdoc, Vitals, WebMD, RateMDs, CareDash, Wellness.com, Doctor.com, Doximity, Sharecare |
| **Real estate** | Zillow, Realtor.com, Trulia, Homes.com, Redfin, HomeFinder, LandWatch, LoopNet, Movoto, FastExpert |
| **Restaurants / Food** | TripAdvisor, OpenTable, Zomato, Grubhub, DoorDash, Foursquare, MenuPages, EatStreet, AllMenus, Zagat |
| **Other** | Research the top 10 for the user's specific category |

For each industry-specific citation:

```
| Source | Listed | NAP Consistent | Profile Complete | Action |
|---|---|---|---|---|
| [source] | Yes/No | Yes/No/Partial | [%] | [Update NAP / Complete profile / Create listing] |
```

### NAP Consistency Score

```
Consistency rate = (citations with perfect NAP match ÷ total citations checked) × 100
```

| Score | Assessment |
|---|---|
| 95–100% | Excellent — minor cleanup only |
| 85–94% | Good — fix the outliers |
| 70–84% | Needs work — inconsistencies are hurting local rankings |
| < 70% | Critical — major NAP cleanup project required |

### Common NAP Issues to Flag

| Issue | Example | Impact |
|---|---|---|
| **Suite/unit number inconsistency** | "Suite 200" vs "Ste 200" vs "#200" vs omitted | Medium — Google usually resolves, but fix anyway |
| **Phone format inconsistency** | "(512) 555-1234" vs "512-555-1234" vs "5125551234" | Low — Google normalizes, but consistency signals quality |
| **Old address still live** | Moved offices but Yelp still shows old address | Critical — sends Googlebot and customers to wrong location |
| **Old phone number** | Changed numbers but BBB still has the old one | High — calls go nowhere, trust signal broken |
| **Business name variation** | "Enmessara" vs "Enmessara AI" vs "Enmessara AI LLC" | Medium — pick one and use it everywhere |
| **Duplicate listings** | Two GBP listings, two Yelp pages | Critical — Google may suppress both |

---

## 3. Top 5 Missing Citations to Build

Identify the 5 highest-value citation sources where the user has no listing:

```
| # | Citation Source | Type | DA | Why Build It | Effort |
|---|---|---|---|---|---|
| 1 | [source] | [general/industry-specific] | [DA] | [one sentence: e.g., "Top industry directory for SEO agencies, frequently cited by Google local algorithm"] | [S/M — most citations are free but time-consuming] |
```

Prioritize by:
1. Industry-specific directories with high DA that the top 3 local competitors are listed on
2. General citations with high DA that the user is missing
3. Data aggregators that feed multiple downstream citations (Foursquare/Factual, Neustar/Localeze, Acxiom, Infogroup)

---

## 4. Local Pack Risk Flags

Check for signals that could trigger a GBP suspension or demotion:

### Suspension Risk Factors

| Risk Factor | Detection | Severity | Status |
|---|---|---|---|
| **Keyword stuffing in business name** | Business name on GBP contains keywords beyond the legal business name | High — Google actively suspends for this | [Clean/Flagged: detail] |
| **Multiple listings same business** | More than one GBP listing for the same business at the same address | High — duplicate suppression risk | [Clean/Flagged] |
| **Virtual office / coworking address** | Address is a known virtual office or shared coworking space without dedicated suite | Medium — Google scrutinizes these | [Clean/Flagged] |
| **P.O. Box as address** | GBP address is a P.O. Box | High — violates GBP guidelines | [Clean/Flagged] |
| **Suspicious review patterns** | Burst of 5-star reviews in a short period, reviews from accounts with no other activity, reviews with similar language | High — review removal and possible suspension | [Clean/Flagged] |
| **Review gating** | Evidence of only asking satisfied customers for reviews | Medium — violates Google guidelines | [Clean/Flagged] |
| **Category abuse** | Using a primary category that doesn't match the actual business | Medium — ranking demotion | [Clean/Flagged] |
| **Service area + storefront conflict** | Listed as both a storefront and a service-area business with hidden address when it should be one or the other | Medium | [Clean/Flagged] |

### Review Health

```
| Metric | Value | Benchmark | Status |
|---|---|---|---|
| Total reviews | [count] | Industry average: [count] | [Above/Below] |
| Average rating | [rating] | 4.0+ for pack visibility | [Pass/Fail] |
| Reviews in last 90 days | [count] | 5+/quarter minimum | [Active/Stale] |
| Owner response rate | [%] | 100% target | [Pass/Fail] |
| Average response time | [hours/days] | < 24 hours | [Pass/Fail] |
| Negative review ratio | [%] | < 10% | [Healthy/Concerning] |
| Suspected fake reviews | [count] | 0 | [Clean/Flagged] |
```

---

## 5. "Near Me" Query Opportunities

Identify keywords where the business has local/GBP visibility but no organic website ranking:

```
| Keyword | Monthly Volume | GBP Visibility | Organic Position | Gap | Opportunity |
|---|---|---|---|---|---|
| [keyword + "near me"] | [volume] | [Local pack: Yes/No, position] | [organic rank or "Not ranking"] | [description] | [create local landing page / optimize existing page / add location schema] |
```

Search for variations:
- "[service] near me"
- "[service] in [city]"
- "[service] [neighborhood]"
- "best [service] [city]"
- "[service] open now"

For each opportunity, recommend:
- Whether to create a dedicated local landing page
- What schema to add (LocalBusiness, Service, GeoCoordinates)
- How to link the landing page to the GBP listing

---

## Output Summary

### Local SEO Scorecard

```
| Dimension | Score | Grade |
|---|---|---|
| GBP Completeness | [X]/100 | [A-F] |
| NAP Consistency | [X]% | [assessment] |
| Review Health | [qualitative] | [Healthy/Needs Work/Critical] |
| Citation Coverage | [X] of [Y] key citations | [Good/Gaps/Major Gaps] |
| Local Pack Risk | [count] flags | [Low/Medium/High risk] |
| Near Me Opportunities | [count] found | — |
```

---

## The Single Highest-Impact Local SEO Action This Month

```
## Do This First

**Action:** [specific action — not "improve your GBP" but "Add 15 new photos (5 interior, 5 team, 5 service delivery) and publish 4 posts this month covering [topics]"]
**Why:** [one sentence on the specific ranking signal this addresses]
**Expected impact:** [what changes — local pack visibility, review velocity, citation consistency]
**Effort:** [S/M/L]
**Timeline:** [can be done this week / requires 2-week project / ongoing monthly]

**What this does NOT fix:** [one sentence on the next priority after this one — e.g., "NAP inconsistencies on Yelp and BBB still need manual correction — that's the second action"]
```

---

## Cross-Skill References

- NAP consistency issues compound [[canonical-conflict-detector]] problems — if the website URL listed on citations doesn't match the canonical URL, signals are diluted
- Local landing pages for "near me" opportunities should be run through [[eat-content-grader]] for trust signals (address, phone, map embed, local testimonials)
- LocalBusiness schema should be validated by [[schema-markup-validator]] — check that address, geo, and opening hours match GBP exactly
- Local pack keywords should be added to [[competitor-keyword-tracker]] for weekly monitoring
- Review management feeds into overall [[backlink-quality-scorer]] Authority dimension — some review platforms pass link equity

---

## Output File

Write results to: `output/local/LOCAL-SEO-AUDIT-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
business_name: [name]
date: [YYYY-MM-DD]
gbp_completeness_score: [0-100]
gbp_grade: [A-F]
nap_consistency_rate: [%]
total_citations_checked: [count]
nap_mismatches: [count]
missing_citations: [count]
review_count: [count]
average_rating: [rating]
suspension_risk_flags: [count]
near_me_opportunities: [count]
highest_impact_action: [description]
skill: local-seo-validator
---
```
