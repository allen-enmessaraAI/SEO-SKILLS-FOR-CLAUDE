# Annual SEO Strategy Builder

## Purpose

This is the roadmap you bring to your board. It translates 20 skills' worth of audit findings into a sequenced 12-month execution plan with quarterly deliverables, team capacity requirements, target metrics, and risk gates. Every line item traces back to a specific audit finding. No generic "improve SEO" — every deliverable has a named page, a named metric, and a named deadline.

## Inputs

The user must provide:

1. **Prior audit outputs** — results from any or all of Skills 1–20. At minimum:
   - Technical health summary (Skills 9–13)
   - Content/E-E-A-T assessment (Skills 5–8)
   - Keyword strategy (Skills 1–4)
   - Backlink profile (Skills 14–16)
   - AI search visibility (Skills 17–18)

   If full audit outputs aren't available, accept a summary covering: current organic traffic, top-ranking pages, known technical issues, content inventory size, backlink count/DR, and AI visibility status.

2. **Business goals for the year:**
   - Target organic traffic (monthly sessions by EOY)
   - Target MQL contribution from organic (monthly MQLs)
   - Target SQL contribution from organic (monthly SQLs)
   - Target ARR attributable to SEO channel
   - Any board-level commitments or executive constraints

3. **Current team capacity:**
   - In-house SEO headcount and hours/week
   - Content team headcount and output capacity (pages/month)
   - Engineering/dev hours available for SEO work per sprint
   - Agency/contractor budget (if any)
   - Digital PR partner (yes/no — if no, flag this as a constraint)

4. **Domain** — the user's domain (default: enmessara.ai)

If business goals are missing, ask for them. This skill cannot produce a roadmap without target numbers.

---

## Roadmap Construction Logic

### Sequencing Principles

The roadmap follows a fixed sequencing logic because SEO gains compound only when the foundation is solid:

```
Q1: Foundation    → Technical fixes + on-page optimization
                    (Nothing ranks well on a broken site)
                           ↓
Q2: Content       → Cluster builds + content velocity
                    (New content needs a clean crawl/index path from Q1)
                           ↓
Q3: Authority     → Link building + AI citation seeding
                    (Links amplify existing content, not missing content)
                           ↓
Q4: Compounding   → Refresh + consolidation + planning
                    (Compound Q1-Q3 gains before planning Y2)
```

If audit findings reveal that one layer is already strong (e.g., technical health scores 85+), reduce that quarter's scope and pull forward the next quarter's work. The sequence stays the same — the time allocation shifts.

---

## QUARTER 1 — Foundation Work

### Purpose
Fix the infrastructure that determines whether content CAN rank. Every technical issue left unfixed in Q1 throttles Q2–Q4 gains.

### Deliverables

Pull directly from audit findings. Rank by traffic impact:

**Technical Fixes (from Skills 9–13):**

```
| # | Fix | Source Skill | Traffic Impact | Effort | Owner | Deadline |
|---|---|---|---|---|---|---|
| 1 | [specific fix from schema-markup-validator] | Skill 9 | [pageviews affected] | [S/M/L] | [Dev/SEO] | [week] |
| 2 | [specific fix from core-web-vitals-monitor] | Skill 10 | [pageviews affected] | [S/M/L] | [Dev] | [week] |
| 3 | [specific fix from crawl-budget-analyzer] | Skill 11 | [pages unblocked] | [S/M/L] | [Dev/SEO] | [week] |
| 4 | [specific fix from canonical-conflict-detector] | Skill 12 | [pages unblocked] | [S/M/L] | [Dev/SEO] | [week] |
| 5 | [specific fix from site-speed-auditor] | Skill 13 | [pageviews affected] | [S/M/L] | [Dev] | [week] |
```

**On-Page Optimizations (from Skills 5–7):**

```
| # | Optimization | Source Skill | Est. Click Gain | Effort | Owner | Deadline |
|---|---|---|---|---|---|---|
| 1 | [snippet rewrites for top 5 keywords] | Skill 5 | [monthly clicks] | [hours] | [Content] | [week] |
| 2 | [E-E-A-T improvements for top 5 pages] | Skill 6 | [score improvement] | [hours] | [Content] | [week] |
| 3 | [topical authority gaps — missing pillar/spokes] | Skill 7 | [cluster depth gain] | [hours] | [Content/SEO] | [week] |
```

**Anchor Editorial Placement:**
- Target 1 Tier-1 editorial placement in Q1 to signal authority for the year
- Named publication target: [publication based on [[backlink-quality-scorer]] Tier-1 gap analysis]
- Pitch angle: [specific angle tied to the user's strongest E-E-A-T content]
- Owner: Digital PR partner or in-house comms
- If no digital PR partner: flag this as a gap and recommend engaging one by end of Q1 Month 1

### Q1 Team Capacity Requirements

```
| Role | Hours/Week | Key Tasks |
|---|---|---|
| SEO Lead | [hours] | Technical fix prioritization, crawl/index monitoring, snippet optimization briefs |
| Content Writer(s) | [hours] | Snippet rewrites, E-E-A-T page updates, author bio creation |
| Dev/Engineering | [hours] | Schema implementation, CWV fixes, canonical/robots.txt changes |
| Digital PR | [hours] | Tier-1 pitch prep and outreach |
```

### Q1 Target Metrics

```
| Metric | Current | Q1 Target | Measurement |
|---|---|---|---|
| Organic sessions/month | [current] | [target — typically 10-15% lift from technical fixes] | GA4 |
| Pages passing CWV | [current %] | [target %] | Search Console CWV report |
| Schema health score | [current] | [target] | [[schema-markup-validator]] |
| Crawl waste rate | [current %] | [target %] | [[crawl-budget-analyzer]] |
| Featured snippets owned | [current] | [target] | Rank tracker |
| Avg E-E-A-T score (top 10 pages) | [current] | [target] | [[eat-content-grader]] |
```

### Q1 Risk Gate

```
**The 1 thing that forces Q1 slippage:**
[Name the specific risk — e.g., "Engineering doesn't allocate sprint capacity for CWV fixes. If the blog template LCP fix doesn't ship by Week 6, every page published in Q2 launches slow, and the content velocity quarter underperforms."]

**Mitigation:** [specific action — e.g., "Get engineering commitment in Week 1 sprint planning. Scope the CWV fix as a single ticket with a 2-day estimate. If blocked, escalate to [VP Eng] by Week 3."]
```

---

## QUARTER 2 — Content Velocity

### Purpose
With the technical foundation clean, flood the index with cluster content that earns topical authority and captures long-tail traffic.

### Deliverables

**Content Cluster Builds (from Skill 8):**

```
| # | Cluster Topic | Pillar Page | Spoke Pages | Total Word Count | Target Keywords | Publishing Schedule |
|---|---|---|---|---|---|---|
| 1 | [cluster] | [title] | [count] | [words] | [keywords from Skill 1 Chase list] | [month/week targets] |
| 2 | [cluster] | [title] | [count] | [words] | [keywords] | [schedule] |
```

Target: 8–12 total pages across 2–3 clusters. Publish spokes first, pillar in Month 2 of Q2 (per [[content-cluster-builder]] strategy).

**Content Gap Fills (from Skill 3):**

```
| # | Gap Topic | Format | Target Keyword | Est. Monthly Traffic | Publish By |
|---|---|---|---|---|---|
| 1 | [topic from content-gap-finder top cluster] | [format] | [keyword] | [traffic] | [date] |
```

**Tier-1 Editorial Placements:**
- Target 2–3 additional Tier-1 placements building on Q1's anchor placement
- Each placement should cite or mention the user's new cluster content
- Named publications: [from [[backlink-quality-scorer]] Tier-1/Tier-2 gap analysis]
- Pitch angles tied to newly published cluster content

### Q2 Team Capacity Requirements

```
| Role | Hours/Week | Key Tasks |
|---|---|---|
| SEO Lead | [hours] | Content brief creation, keyword targeting, internal link planning |
| Content Writer(s) | [hours] | 2–3 pages/week production, E-E-A-T compliance per brief |
| Dev/Engineering | [hours] | Minimal — template/schema support only (carry any Q1 overflow) |
| Digital PR | [hours] | Active Tier-1 outreach, relationship building, pitch follow-up |
| Editor/QA | [hours] | Fact-checking, E-E-A-T review before publication |
```

### Q2 Target Metrics

```
| Metric | Q1 Exit | Q2 Target | Measurement |
|---|---|---|---|
| Organic sessions/month | [Q1 target] | [target — 20-30% lift from new content indexing] | GA4 |
| Indexed pages | [current] | [+8-12 new pages indexed] | Search Console |
| Keywords in top 10 | [current] | [target] | Rank tracker |
| Content cluster depth scores | [current avg] | [target avg] | [[topical-authority-mapper]] |
| MQLs from organic | [current] | [target] | CRM/marketing automation |
| Tier-1 placements YTD | [1 from Q1] | [3-4 total] | PR tracking |
```

### Q2 Risk Gate

```
**The 1 thing that forces Q2 slippage:**
[Name the specific risk — e.g., "Content production capacity. If the content team can only produce 1 page/week instead of 2-3, cluster builds take 6 months instead of 3, and Q3 link building has nothing to amplify."]

**Mitigation:** [e.g., "Hire a freelance writer with subject-matter expertise by Q2 Week 1. Pre-approve budget for 8 contracted pieces at $X/piece. Brief all pieces in Q1 Month 3 so production starts immediately in Q2."]
```

---

## QUARTER 3 — Link Velocity + AI Citation Seeding

### Purpose
Content exists. Now amplify it with external authority signals and seed AI search citations so the brand appears where buyers ask questions.

### Deliverables

**Link Building Campaign:**

```
| # | Target Page | Current DR/Links | Target Links | Outreach Method | Owner |
|---|---|---|---|---|---|
| 1 | [pillar page URL] | [DR, link count] | [+X links] | [guest post/resource page/HARO/PR] | [PR/SEO] |
| 2 | [high-value page] | [current] | [target] | [method] | [owner] |
```

- Anchor text distribution must follow [[anchor-text-balancer]] safe-zone targets
- Prioritize links to pages from [[internal-link-mapper]] that are under-linked externally
- Target: [total new referring domains for Q3]

**AI Citation Seeding (from Skill 17):**

```
| # | Target Keyword | Current AI Visibility | Action | Target Platform | Content to Create/Update |
|---|---|---|---|---|---|
| 1 | [keyword from ai-overview-tracker competitor-cited gaps] | [Not cited] | [Publish data-rich content / Get Tier-1 coverage / Add schema] | [Google AIO / Perplexity / ChatGPT] | [specific content] |
```

- Focus on competitor-cited gaps where the user is NOT cited but competitors are
- Prioritize Untrusted Source Opportunities (keywords where no Tier-1 source exists yet)
- Target: improve AI Visibility Score from [current] to [target]

**Internal Link Consolidation (from Skill 15):**

```
| # | Action | Pages Affected | Source | Deadline |
|---|---|---|---|---|
| 1 | [Add X internal links to pillar pages] | [count] | [[internal-link-mapper]] Fix #1-5 | [week] |
| 2 | [Fix orphan pages] | [count] | [[internal-link-mapper]] orphan list | [week] |
| 3 | [Reduce equity drains] | [count] | [[internal-link-mapper]] drain list | [week] |
```

### Q3 Team Capacity Requirements

```
| Role | Hours/Week | Key Tasks |
|---|---|---|
| SEO Lead | [hours] | Link prospect vetting, AI citation strategy, internal link implementation |
| Content Writer(s) | [hours] | Guest post production, data-rich content for AI citation, page updates |
| Dev/Engineering | [hours] | Internal link template changes, nofollow implementation on equity drains |
| Digital PR | [hours] | Active link outreach, Tier-1 relationship cultivation, AI citation seeding via press |
```

### Q3 Target Metrics

```
| Metric | Q2 Exit | Q3 Target | Measurement |
|---|---|---|---|
| Organic sessions/month | [Q2 target] | [target — 15-25% lift from authority gains] | GA4 |
| Referring domains | [current] | [+X new domains] | Ahrefs/Semrush |
| Domain Rating/Authority | [current] | [target] | Ahrefs/Semrush |
| AI Visibility Score | [current] | [target] | [[ai-overview-tracker]] |
| Keywords in top 3 | [current] | [target] | Rank tracker |
| SQLs from organic | [current] | [target] | CRM |
```

### Q3 Risk Gate

```
**The 1 thing that forces Q3 slippage:**
[Name the specific risk — e.g., "No digital PR partner. If link outreach relies entirely on in-house effort, link velocity will be 2-3 links/month instead of the 8-10 needed. AI citation seeding requires Tier-1 relationships the in-house team doesn't have."]

**Mitigation:** [e.g., "Engage a digital PR agency with B2B tech media relationships by Q2 Month 3. Budget: $X/month for 6 months. Deliverable: 3 Tier-1 placements + 5 Tier-2 placements per quarter."]
```

---

## QUARTER 4 — Compounding

### Purpose
Compound Q1–Q3 gains through content refresh, consolidation, and expansion. Set up the next annual cycle.

### Deliverables

**Top 20 Page Refresh:**

```
| # | Page URL | Last Updated | Current Position | Refresh Action | Expected Impact |
|---|---|---|---|---|---|
| 1 | [url] | [date] | [position] | [add new data, update citations, add 2026 examples, refresh screenshots] | [position maintenance or improvement] |
```

- Run each refreshed page through [[eat-content-grader]] post-update
- Update publication dates only after substantive changes (not cosmetic edits)
- Add new internal links to any Q2/Q3 content that didn't exist when the page was first published

**Local SEO Expansion (if applicable, from Skill 20):**

```
| # | Action | Current State | Target | Deadline |
|---|---|---|---|---|
| 1 | [GBP optimization actions] | [current score] | [target score] | [week] |
| 2 | [Citation building] | [current count] | [target count] | [week] |
| 3 | [Local landing pages] | [current] | [target] | [week] |
```

**Content Consolidation:**
- Merge thin pages identified by [[crawl-budget-analyzer]] and [[topical-authority-mapper]]
- Redirect deprecated content to updated cluster pages
- Remove or noindex pages with zero traffic for 6+ months that aren't serving a cluster role

**Annual Reporting:**
- Re-run Skills 1–20 to produce an end-of-year baseline
- Compare to start-of-year baseline across all dimensions
- Produce Year 2 roadmap brief based on updated findings

### Q4 Team Capacity Requirements

```
| Role | Hours/Week | Key Tasks |
|---|---|---|
| SEO Lead | [hours] | Refresh prioritization, consolidation decisions, Y2 planning |
| Content Writer(s) | [hours] | Page refreshes, updated data/examples, new internal links |
| Dev/Engineering | [hours] | Redirect implementation, page removals, any remaining technical debt |
| Digital PR | [hours] | Maintain Tier-1 relationships, pitch refresh content, Y2 target list |
| Analytics | [hours] | Annual reporting, attribution analysis, Y2 goal setting |
```

### Q4 Target Metrics

```
| Metric | Q3 Exit | Q4 / EOY Target | vs. Year Start | Measurement |
|---|---|---|---|---|
| Organic sessions/month | [Q3 target] | [EOY target] | [% growth] | GA4 |
| MQLs from organic/month | [current] | [EOY target] | [% growth] | CRM |
| SQLs from organic/month | [current] | [EOY target] | [% growth] | CRM |
| ARR attributable to SEO | [current] | [EOY target] | [$X growth] | CRM/Finance |
| Domain Rating | [current] | [EOY target] | [+X points] | Ahrefs |
| Keywords in top 10 | [current] | [EOY target] | [+X keywords] | Rank tracker |
| AI Visibility Score | [current] | [EOY target] | [+X points] | [[ai-overview-tracker]] |
| Content cluster avg depth | [current] | [EOY target] | [+X points] | [[topical-authority-mapper]] |
```

### Q4 Risk Gate

```
**The 1 thing that forces Q4 slippage:**
[Name the specific risk — e.g., "Content refresh gets deprioritized for 'new' content. If the top 20 pages aren't refreshed by Q4 Month 2, they age out of freshness windows and Q1-Q3 ranking gains erode heading into Y2."]

**Mitigation:** [e.g., "Lock the refresh calendar in Q3 Month 3. Assign specific pages to specific writers with deadlines. Refresh is not optional — it protects the gains that took 9 months to build."]
```

---

## 12-Month Summary View

### Quarterly Roadmap Table

```
| Quarter | Theme | Top 3 Deliverables | Pages Created/Updated | Links Target | Key Metric |
|---|---|---|---|---|---|
| Q1 | Foundation | [1. fix, 2. fix, 3. fix] | [count updated] | [1 Tier-1] | [CWV pass rate] |
| Q2 | Content velocity | [1. cluster, 2. cluster, 3. gap fills] | [count new] | [2-3 Tier-1] | [indexed pages] |
| Q3 | Authority | [1. links, 2. AI citations, 3. internal links] | [count updated] | [X new domains] | [AI Visibility Score] |
| Q4 | Compounding | [1. refresh, 2. local, 3. consolidation] | [count refreshed] | [maintain] | [ARR from SEO] |
```

### Annual Investment Summary

```
| Resource | Q1 | Q2 | Q3 | Q4 | Annual Total |
|---|---|---|---|---|---|
| SEO Lead (hours) | [hours] | [hours] | [hours] | [hours] | [total] |
| Content production (hours) | [hours] | [hours] | [hours] | [hours] | [total] |
| Dev/Engineering (hours) | [hours] | [hours] | [hours] | [hours] | [total] |
| Digital PR (cost) | [$] | [$] | [$] | [$] | [$total] |
| Tools (Ahrefs, Semrush, etc.) | [$] | [$] | [$] | [$] | [$total] |
| **Total investment** | **[$]** | **[$]** | **[$]** | **[$]** | **[$total]** |
```

### ROI Projection

```
| Metric | Year Start | Year End (Target) | Growth | Attribution |
|---|---|---|---|---|
| Organic sessions/month | [current] | [target] | [X%] | Direct measurement |
| MQLs from organic/month | [current] | [target] | [X%] | CRM attribution |
| ARR from SEO | [current] | [target] | [$X] | Pipeline attribution |
| Cost of SEO program | — | [$annual total] | — | Budget |
| **SEO ROI** | — | **[ARR gain ÷ annual cost]x** | — | — |
```

---

## The Quarter That Gates Everything

```
## Q1 Is the Gate

**What happens if Q1 ships clean:**
Q2 content launches on a technically sound site with clean crawl paths, proper schema, and passing CWV. New pages index faster, rank faster, and don't carry technical debt that suppresses performance. The 12-month plan stays on track.

**What happens if Q1 doesn't ship clean:**
[Specific consequences — e.g., "New content published in Q2 launches on a site with 35% crawl waste, failing CWV on the blog template, and 12 canonical conflicts. Content that should rank in 30 days takes 90. Q2 traffic targets miss by 40%. Q3 link building amplifies pages that can't convert because they're slow. The entire annual plan runs 1 quarter behind, and the board sees organic as underperforming at the H1 review."]

**Insurance policy:**
[The one safeguard — e.g., "Ring-fence 20 engineering hours in Sprint 1-3 for SEO technical fixes. Get written commitment from [VP Eng] before the annual plan is presented to the board. If engineering capacity is the binding constraint, descope the CWV fixes to the blog template only (65% of organic pageviews) and defer product page fixes to Q2."]
```

---

## Honesty Boundaries

Include this section when the audit reveals authority gaps that content and technical work alone cannot close:

```
## What This Roadmap Can and Cannot Do

**Can do (Q1-Q4 execution):**
- Move from rank #20 to #5 on [X] commercial keywords through technical fixes + content depth
- Capture [X] featured snippets through on-page optimization
- Build [X] referring domains through digital PR
- Achieve AI citations on [X] keywords through structured content

**Cannot do without sustained Tier-1 coverage:**
- Break into top 3 for [named competitive commercial terms] — these are held by [competitor names] with [X] Tier-1 backlinks each
- Displace [competitor] in AI Overviews for [keywords] — they are cited because [specific reason: Forbes coverage, original research, 10-year domain history]

**Recommendation:** Pair this roadmap with a digital PR engagement targeting [named publications] with a [X]-month commitment and [$X] budget. Without this, the ceiling on commercial keyword ranking is position #4-5.
```

---

## Cross-Skill References

This skill synthesizes outputs from all 20 prior skills:

| Quarter | Primary Skills Used |
|---|---|
| Q1 | [[schema-markup-validator]], [[core-web-vitals-monitor]], [[crawl-budget-analyzer]], [[canonical-conflict-detector]], [[site-speed-auditor]], [[featured-snippet-optimizer]], [[eat-content-grader]], [[topical-authority-mapper]] |
| Q2 | [[content-cluster-builder]], [[content-gap-finder]], [[keyword-difficulty-scorer]], [[serp-feature-auditor]] |
| Q3 | [[backlink-quality-scorer]], [[anchor-text-balancer]], [[internal-link-mapper]], [[ai-overview-tracker]], [[zero-click-finder]] |
| Q4 | [[competitor-keyword-tracker]], [[ranking-volatility-scanner]], [[local-seo-validator]], all skills for re-baseline |

---

## Output File

Write results to: `output/strategy/ANNUAL-SEO-ROADMAP-{domain}-{YYYY}-{YYYY+1}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
fiscal_year: [YYYY-YYYY]
target_organic_sessions_eoy: [number]
target_mqls_eoy: [number]
target_sqls_eoy: [number]
target_arr_from_seo: [number]
total_annual_investment: [number]
projected_roi: [multiplier]
q1_theme: foundation
q2_theme: content-velocity
q3_theme: authority
q4_theme: compounding
gate_quarter: Q1
digital_pr_required: [yes|no]
skill: annual-seo-strategy-builder
---
```
