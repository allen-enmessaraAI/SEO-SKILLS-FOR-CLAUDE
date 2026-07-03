# Ranking Volatility Scanner

## Purpose

When 30% of your tracked keywords drop 5+ positions on the same day, that's not a content problem — that's an algorithm update. This skill detects volatility events in 30-day rank tracking data, correlates them with confirmed Google updates, identifies which competitors gained and which keyword clusters were hit, and tracks your money keywords through the turbulence. The output tells you whether to react (fix something) or wait (the update is still rolling).

## Inputs

The user must provide:

1. **Daily rank tracking export** — 30 days of daily position data. Must include:
   - Date
   - Keyword
   - Domain (user's domain + up to 3 competitors)
   - Position (daily rank)

   Accepted formats: CSV, Ahrefs rank tracker export, Semrush position tracking export, or pasted data

2. **Domain** — the user's domain (default: enmessara.ai)
3. **Competitor domains** — up to 3 named competitors in the tracking set
4. **Money keywords** (recommended) — the user's top 10 keywords by revenue impact. If not provided, use the top 10 by search volume from the tracked set

If rank tracking data is missing, ask for it. Do not fabricate position data.

---

## Analysis Process

### Step 1: Compute Daily Position Deltas

For each keyword × domain × day, calculate:

```
Delta = position_previous_day - position_current_day
```

Positive delta = ranking improved. Negative delta = ranking declined.

For new entries (domain not ranking previous day but ranking today), set delta = `+[100 - current_position]` (entered the rankings).

For exits (domain ranking previous day but not today), set delta = `-[previous_position - 100]` (fell out of rankings).

### Step 2: Calculate Daily Volatility Index

For each day, compute a volatility score for the user's domain:

```
Daily Volatility Index = (keywords with |delta| >= 3) ÷ total_tracked_keywords × 100
```

| Volatility Index | Level | Interpretation |
|---|---|---|
| 0–10% | Normal | Day-to-day fluctuation, no action needed |
| 11–25% | Elevated | Moderate movement, monitor for 48 hours |
| 26–50% | High | Significant movement, likely algorithm activity |
| 51%+ | Extreme | Major algorithm update or manual action |

### Step 3: Detect Volatility Events

A **volatility event** is triggered when ALL of these are true on a single day:

| Criterion | Threshold |
|---|---|
| **Breadth** | ≥ 25% of tracked keywords moved ≥ 5 positions |
| **Directionality** | ≥ 60% of moving keywords moved in the same direction (mostly up OR mostly down) |
| **Persistence** | The movement holds for at least 2 consecutive days (not a 1-day blip that reverses) |

For each detected event, record:
- **Event date** — the first day of significant movement
- **Duration** — how many days the movement persisted
- **Direction** — net positive (user gained) or net negative (user lost)
- **Magnitude** — average position change across affected keywords
- **Recovery** — did positions return to pre-event levels within the 30-day window?

### Step 4: Correlate with Confirmed Updates

For each volatility event, check for confirmed Google updates:

**Sources to check:**
- Search Engine Land algorithm update tracker
- Google Search Status Dashboard
- Search Engine Roundtable daily recaps
- Google's official @GoogleSearchC Twitter/X account
- Semrush Sensor or Algoroo volatility data

Record:
| Field | Value |
|---|---|
| **Confirmed update** | Yes (named update) / Suspected (industry chatter but no confirmation) / No correlation found |
| **Update name** | e.g., "March 2026 Core Update," "Spam Update," "Reviews Update" |
| **Update type** | Core / Spam / Reviews / Helpful Content / Link / Product Reviews / Other |
| **Rollout status** | Rolling out / Completed / Reversed |

### Step 5: Per-Event Winner/Loser Analysis

For each volatility event:

**Winners (domains that gained during the event):**
```
| Domain | Keywords Gained | Avg Position Gain | Top Keyword Gained | New Top-10 Entries |
|---|---|---|---|---|
| [domain] | [count] | [avg delta] | [keyword + delta] | [count] |
```

**Losers (domains that lost during the event):**
```
| Domain | Keywords Lost | Avg Position Loss | Top Keyword Lost | Top-10 Exits |
|---|---|---|---|---|
| [domain] | [count] | [avg delta] | [keyword + delta] | [count] |
```

### Step 6: Keyword Cluster Impact

Group affected keywords by topical cluster and identify which clusters bore the brunt:

```
| Cluster | Keywords Affected | Avg Delta | Direction | Interpretation |
|---|---|---|---|---|
| [cluster name] | [count] | [avg] | Up/Down | [e.g., "Google appears to have demoted thin comparison content in this cluster"] |
```

If one cluster was hit significantly harder than others, this suggests a content-quality or topical-authority issue specific to that cluster, not a site-wide penalty.

---

## Money Keyword Tracking

### Money Keyword Dashboard

For the user's top 10 revenue-impact keywords, show the full 30-day trajectory:

```
| Keyword | Day 1 Pos | Day 30 Pos | 30-Day Delta | Lowest Pos | Highest Pos | Volatility | Trend |
|---|---|---|---|---|---|---|---|
| [keyword] | [pos] | [pos] | [delta] | [worst] | [best] | [index] | Stable / Rising / Declining / Volatile |
```

Trend classification:
- **Stable** — position variance ≤ 2 over 30 days
- **Rising** — net gain of 3+ positions with consistent upward movement
- **Declining** — net loss of 3+ positions with consistent downward movement
- **Volatile** — position variance > 5, no clear directional trend

### Money Keywords vs. Broader Set

Compare money keyword trajectory to the full tracked set:

```
| Metric | Money Keywords (Top 10) | Full Keyword Set |
|---|---|---|
| Avg 30-day delta | [value] | [value] |
| Keywords that improved | [count]/10 | [count]/[total] |
| Keywords that declined | [count]/10 | [count]/[total] |
| Keywords stable | [count]/10 | [count]/[total] |
| Avg volatility index | [value] | [value] |
```

If money keywords are declining while the broader set is stable or rising, this signals a targeted content or authority problem on revenue pages specifically.

---

## Output Format

### 30-Day Volatility Timeline

```
| Date | Volatility Index | Level | Event Detected | Confirmed Update | Notes |
|---|---|---|---|---|---|
| [date] | [%] | [Normal/Elevated/High/Extreme] | [Yes/No] | [update name or "—"] | [brief note] |
```

Highlight days with events in bold or a marker.

### Volatility Events Detail

For each detected event:

```
## Event: [Date Range]

**Duration:** [X] days
**Direction:** Net [positive/negative] for user's domain
**Magnitude:** Average [X] position change across [Y] keywords
**Confirmed update:** [Yes — update name / Suspected / No]
**Recovery:** [Recovered / Partial recovery / No recovery / Still rolling]

### Winners
| Domain | Keywords Gained | Avg Gain |
|---|---|---|
| [domain] | [count] | [avg] |

### Losers
| Domain | Keywords Lost | Avg Loss |
|---|---|---|
| [domain] | [count] | [avg] |

### Clusters Affected
| Cluster | Avg Delta | Direction |
|---|---|---|
| [cluster] | [avg] | [Up/Down] |

### Likely Cause
[2–3 sentences analyzing the probable cause based on: which clusters were affected, which competitors gained, the type of confirmed update, and what the winners have in common that the losers don't]
```

### Money Keyword Trajectory

Full dashboard as specified in Step 6.

---

## The Highest-Impact Event

End with:

```
## Highest-Impact Volatility Event: [Date]

**What happened:** [2 sentences — what moved, how far, for how long]
**Confirmed update:** [update name or "suspected based on industry data"]
**Impact on user:** [gained/lost [X] keywords, average [Y] position shift, money keywords [affected/unaffected]]
**Impact on competitors:** [who gained, who lost]

### Diagnostic Next Steps

1. **[Action 1]:** [specific diagnostic — e.g., "Compare the content depth of your top-5 declining pages against the competitors that gained. If winners added original data or case studies, this is a Helpful Content signal."]
2. **[Action 2]:** [specific diagnostic — e.g., "Check if the affected cluster pages still pass E-E-A-T checks via [[eat-content-grader]]. Core updates increasingly weight first-hand experience."]
3. **[Action 3]:** [specific diagnostic — e.g., "Monitor for 14 more days before making content changes. If this is a core update still rolling out, positions may shift again before settling."]

### React or Wait?

**Recommendation:** [React now / Wait and monitor]
**Rationale:** [2 sentences — if the update is still rolling, premature changes can make things worse. If the update completed 2+ weeks ago and positions haven't recovered, it's time to act.]
```

---

## React vs. Wait Decision Framework

| Scenario | Recommendation |
|---|---|
| Update still rolling out (< 2 weeks since start) | **Wait.** Monitor daily. Do not make content changes during a rolling update — you'll lose the ability to isolate what the update changed vs. what you changed |
| Update completed, positions recovered within 7 days | **No action.** This was transient volatility during the rollout |
| Update completed 2+ weeks ago, positions NOT recovered | **React.** Analyze what winners did differently and prioritize content/technical fixes |
| No confirmed update, volatility limited to 1–2 clusters | **React.** This is likely a content-quality or technical issue specific to those clusters, not an algo update |
| No confirmed update, site-wide volatility | **Investigate.** Check for manual actions in Search Console, new robots.txt blocks, server issues, or a competitor's major content launch |

---

## Cross-Skill References

- If a volatility event hits a topical cluster, run [[topical-authority-mapper]] to check if cluster depth degraded
- If money keywords declined, run them through [[keyword-difficulty-scorer]] to reassess winnability post-update
- If competitors gained during an event, run their gaining keywords through [[content-gap-finder]] to understand what content they added
- Declining keywords should be checked with [[eat-content-grader]] — core updates increasingly weight E-E-A-T signals
- If the event correlates with AI Overview expansion, cross-reference with [[ai-overview-tracker]] and [[zero-click-finder]] — the decline may be click absorption, not rank loss

---

## Output File

Write results to: `output/tracking/VOLATILITY-SCAN-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
competitors: [competitor1, competitor2, competitor3]
date: [YYYY-MM-DD]
analysis_period: [start date] to [end date]
total_keywords_tracked: [count]
volatility_events_detected: [count]
confirmed_updates: [count]
money_keywords_declining: [count]
money_keywords_stable_or_rising: [count]
highest_impact_event_date: [date]
highest_impact_direction: [positive|negative]
recommendation: [react|wait]
skill: ranking-volatility-scanner
---
```
