# Zero-Click Finder

## Purpose

Ranking top 5 for a keyword with 10,000 monthly searches sounds impressive — until you realize CTR is 2% because an AI Overview answers the query before anyone scrolls. Not all zero-click keywords are worthless: some deliver brand impressions to your target buyer, and some are one snippet optimization away from capturing what clicks remain. This skill separates the keywords worth fighting for from the ones draining content effort with no return.

## Inputs

The user must provide:

1. **Search Console export** — must include:
   - Query (keyword)
   - Page URL
   - Average position
   - Impressions
   - Clicks
   - CTR

   Filter to: queries where average position ≤ 5.0 (top 5 rankings only)

2. **Domain** — the user's domain (default: enmessara.ai)
3. **Target buyer persona** (recommended) — who the user's ideal customer is, so brand-value judgments are grounded in ICP relevance

If Search Console data is missing, ask for it. Do not fabricate CTR data.

---

## Zero-Click Identification

### Step 1: Flag Low-CTR Keywords

A keyword is a zero-click candidate when:

| Criteria | Threshold |
|---|---|
| Average position | ≤ 5.0 |
| CTR | < 5% |
| Impressions | ≥ 100/month (exclude low-volume noise) |

For context, expected CTR benchmarks for non-zero-click SERPs:

| Position | Expected CTR (standard SERP) | Zero-Click Threshold |
|---|---|---|
| 1 | 18–28% | < 8% |
| 2 | 10–15% | < 5% |
| 3 | 7–11% | < 4% |
| 4 | 4–8% | < 3% |
| 5 | 3–6% | < 2% |

Use position-adjusted thresholds: a keyword ranking #1 with 7% CTR is more zero-click-impacted than a keyword ranking #5 with 3% CTR, even though both are "low."

**CTR Depression Score:**
```
CTR Depression = (Expected CTR for position - Actual CTR) ÷ Expected CTR × 100
```
A CTR Depression of 60%+ means SERP features are absorbing most of the clicks.

### Step 2: Identify the Click Absorber

For each flagged keyword, search via WebSearch and identify which SERP feature is absorbing clicks:

| Absorber | Detection | Click Impact |
|---|---|---|
| **AI Overview** | Google's generative AI summary block. Answers the query directly, often with citations | Very High — absorbs 40–60% of potential clicks on informational queries |
| **Featured snippet** | Paragraph, list, or table snippet above organic results | High — absorbs 20–40% of clicks, but snippet owner captures some |
| **People Also Ask (PAA)** | Expandable Q&A boxes satisfying follow-up questions in-SERP | Medium — absorbs 10–20%, mostly on informational queries |
| **Knowledge panel** | Right-side entity panel answering entity queries | High — absorbs 30–50% on navigational/entity queries |
| **Direct answer / calculator** | Google's built-in answers (weather, conversions, definitions) | Very High — absorbs 60–80%, nearly unwinnable |
| **Video carousel** | Video results playing previews in-SERP | Medium — absorbs 15–25%, redirects to YouTube not your site |
| **Shopping results** | Product listing ads/free listings above organic | Medium-High — absorbs 25–40% on transactional queries |
| **Local pack** | Map + 3-pack for local queries | High — absorbs 30–50% on local-intent queries |
| **Multiple absorbers** | Two or more features stacking | Very High — compound effect |

Record all absorbers present, with the primary one (most likely to suppress clicks) flagged.

---

## Verdict Framework

### Verdict: "Yes, brand value"

The keyword is worth ranking for even with low CTR because:

| Signal | Why It Matters |
|---|---|
| **Target buyer query** | The keyword matches the user's ICP search behavior — the buyer sees the brand name in SERP results or AI Overview even without clicking |
| **Brand awareness impressions** | High impression count (1000+/month) on a query where the target buyer is actively researching |
| **AI Overview citation** | The user's brand is cited in the AI Overview — every impression is a branded mention to the buyer |
| **Competitive visibility** | Competitors rank for this keyword — disappearing from the SERP would cede mindshare |

**Action:** Maintain ranking but don't invest in click optimization. Focus on ensuring brand name appears in title tags and meta descriptions for maximum impression value. Optimize for AI Overview citation via [[ai-overview-tracker]].

### Verdict: "Yes, snippet ownership"

The keyword is worth fighting for because owning position zero would capture the remaining clicks:

| Signal | Why It Matters |
|---|---|
| **Featured snippet is the absorber** | Unlike AI Overview, the snippet owner gets the click credit |
| **User already ranks 1–3** | Close enough to capture the snippet with content optimization |
| **Snippet format is achievable** | The winning format (paragraph, list, table) matches what the user can produce |
| **Remaining CTR is meaningful** | Even at reduced CTR, the traffic justifies the effort (impressions × achievable CTR > threshold) |

**Action:** Run the keyword through [[featured-snippet-optimizer]] to capture position zero. The CTR won't match a non-featured-snippet SERP, but snippet ownership typically recovers 30–50% of the lost clicks.

### Verdict: "No, deprioritize"

The keyword should not receive further content investment this quarter:

| Signal | Why It Qualifies |
|---|---|
| **AI Overview or direct answer absorbs 50%+** | Google answers the query itself — no content optimization changes this |
| **Not a target buyer query** | The searcher isn't in the user's ICP (too broad, wrong industry, wrong buying stage) |
| **No brand value from impressions** | The brand name doesn't appear in any visible SERP element for this query |
| **Snippet is unwinnable** | Position zero is held by a much higher-authority domain and the format is locked |
| **Low remaining click value** | Even if CTR improved, total clicks wouldn't justify the content effort |

**Action:** Stop updating content for this keyword. Redirect the content team's effort to keywords from [[keyword-difficulty-scorer]] Chase list or [[content-gap-finder]] top clusters.

---

## Output Format

### Primary Table

```
| Keyword | Position | CTR | Expected CTR | CTR Depression | Impressions | Clicks | Primary Absorber | Verdict |
|---|---|---|---|---|---|---|---|---|
| [keyword] | [pos] | [%] | [%] | [%] | [count] | [count] | [absorber] | [Brand value / Snippet ownership / Deprioritize] |
```

Sort by CTR Depression descending (most suppressed first).

### Verdict Summary

```
| Verdict | Count | % of Zero-Click Keywords | Total Monthly Impressions | Total Monthly Clicks |
|---|---|---|---|---|
| Brand value — maintain | [count] | [%] | [impressions] | [clicks] |
| Snippet ownership — optimize | [count] | [%] | [impressions] | [clicks] |
| Deprioritize — redirect effort | [count] | [%] | [impressions] | [clicks] |
```

### Brand Value Keywords — Detail

For each "brand value" keyword:

```
| Keyword | Impressions | Position | Why It's Worth Keeping | Brand Visibility Element |
|---|---|---|---|---|
| [keyword] | [count] | [pos] | [one sentence] | [title tag / AI Overview citation / SERP presence] |
```

### Snippet Ownership Keywords — Detail

For each "snippet ownership" keyword:

```
| Keyword | Impressions | Position | Current Snippet Owner | Snippet Format | Capture Probability | Est. Click Recovery |
|---|---|---|---|---|---|---|
| [keyword] | [count] | [pos] | [domain] | [format] | [High/Med/Low] | [estimated additional monthly clicks if snippet captured] |
```

Click recovery estimate:
```
Recovery = impressions × (snippet CTR - current CTR)
```

### Deprioritize Keywords — Detail

For each "deprioritize" keyword:

```
| Keyword | Impressions | Current Clicks | Content Hours Invested | Absorber | Why Deprioritize |
|---|---|---|---|---|---|
| [keyword] | [count] | [count] | [estimate if available] | [absorber] | [one sentence] |
```

---

## Content Effort Redirect

### 5 Keywords to Redirect Effort Away From

For each of the top 5 deprioritize keywords (by content effort currently spent):

```
### [N]. [Keyword]
**Current position:** [pos] | **CTR:** [%] | **Monthly clicks:** [count]
**Absorber:** [SERP feature absorbing clicks]
**Content currently invested:** [URL and estimated hours/effort]
**Why deprioritize:** [one sentence — specific, not generic]
**Redirect effort to:** [specific keyword from Chase list or content gap that would generate more clicks with the same effort]
**Estimated gain from redirect:** [monthly clicks the redirect keyword could generate]
```

### Effort Reallocation Summary

```
**Monthly clicks currently generated by top 5 deprioritized keywords:** [sum]
**Monthly clicks estimated from redirect targets:** [sum]
**Net click gain from reallocation:** [difference]
```

---

## Absorber Trend Analysis

Summarize which SERP features are most impacting the user's keyword set:

```
| Absorber | Keywords Affected | % of Zero-Click Set | Avg CTR Depression | Trend |
|---|---|---|---|---|
| AI Overview | [count] | [%] | [%] | [Growing / Stable / Declining based on recent SERP changes] |
| Featured snippet | [count] | [%] | [%] | [trend] |
| PAA | [count] | [%] | [%] | [trend] |
| Knowledge panel | [count] | [%] | [%] | [trend] |
| Direct answer | [count] | [%] | [%] | [trend] |
| Other | [count] | [%] | [%] | [trend] |
```

If AI Overview is the dominant absorber (50%+ of zero-click keywords), add:

> **AI Overview dominance notice:** Google AI Overviews are absorbing the majority of clicks on your keyword set. The strategic response is not to fight for clicks on these queries but to ensure your brand is cited IN the AI Overview. Run [[ai-overview-tracker]] on these keywords and invest in content that earns AI citations rather than organic clicks.

---

## Cross-Skill References

- "Snippet ownership" keywords feed directly into [[featured-snippet-optimizer]] for position-zero capture
- "Deprioritize" keywords should be cross-checked against [[keyword-difficulty-scorer]] — if they were on the Chase list, remove them
- "Brand value" keywords with AI Overview presence connect to [[ai-overview-tracker]] for citation monitoring
- Absorber analysis feeds into [[serp-feature-auditor]] for a complete picture of SERP feature impact across the full keyword set
- Redirect targets should come from [[content-gap-finder]] top clusters or [[keyword-difficulty-scorer]] Chase list

---

## Output File

Write results to: `output/ai-search/ZERO-CLICK-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
total_keywords_analyzed: [count]
zero_click_keywords: [count]
brand_value_keywords: [count]
snippet_ownership_keywords: [count]
deprioritize_keywords: [count]
dominant_absorber: [absorber type]
avg_ctr_depression: [%]
estimated_click_gain_from_redirect: [monthly clicks]
skill: zero-click-finder
---
```
