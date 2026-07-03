# Competitor Keyword Tracker

## Purpose

Rankings shift every week. This skill compares two weekly snapshots of ranking data — yours and 3 competitors across a shared keyword set — and surfaces the moves that matter: where you gained, where you lost, where a competitor surged, and where a new domain just appeared on a money keyword. The output is a weekly briefing the SEO team can act on in under 10 minutes.

## Inputs

The user must provide:

1. **This week's ranking export** — CSV or pasted data containing: keyword, domain, position. Must include the user's domain and 3 named competitors
2. **Last week's ranking export** — same format, same keyword set
3. **Domain** — the user's domain (default: enmessara.ai)
4. **Competitor domains** — the 3 named competitors being tracked

Accepted data formats:
- Ahrefs rank tracking export
- Semrush position tracking export
- CSV with columns: keyword, domain, position
- Pasted table data

If either snapshot is missing, ask for it. Do not fabricate ranking data.

---

## Analysis Logic

### Data Normalization

1. Parse both snapshots into a unified structure: `{keyword, domain, position_last_week, position_this_week}`
2. For keywords where a domain had no ranking last week, set last-week position to `>100`
3. For keywords where a domain dropped out of tracking this week, set this-week position to `>100`
4. Calculate delta: `position_last_week - position_this_week` (positive = improvement, negative = decline)

### Movement Thresholds

| Category | Trigger |
|---|---|
| **We gained** | User's domain moved up >= 3 positions |
| **We lost** | User's domain moved down >= 3 positions |
| **Competitor surged** | Any named competitor moved up >= 5 positions |
| **New entrant on money keyword** | A domain not in top 10 last week is now in top 5 this week, on any keyword in the tracked set |

---

## Output Format

### 1. We Gained

Keywords where the user's domain improved by 3+ positions:

```
| Keyword | Last Week | This Week | Delta | Notes |
|---|---|---|---|---|
| [keyword] | [position] | [position] | +[delta] | [what changed: new content indexed, backlink acquired, competitor dropped, etc.] |
```

Sort by delta descending (biggest gains first).

### 2. We Lost

Keywords where the user's domain declined by 3+ positions:

```
| Keyword | Last Week | This Week | Delta | Who Took Our Spot |
|---|---|---|---|---|
| [keyword] | [position] | [position] | -[delta] | [domain that now occupies the user's old position] |
```

Sort by delta ascending (biggest losses first).

### 3. Competitor Surged

Keywords where any named competitor moved up 5+ positions:

```
| Competitor | Keyword | Last Week | This Week | Delta | Threat Level |
|---|---|---|---|---|---|
| [domain] | [keyword] | [position] | [position] | +[delta] | High/Medium/Low |
```

Threat Level:
- **High** — the competitor surged past the user's current position
- **Medium** — the competitor is now within 3 positions of the user
- **Low** — the competitor surged but is still 4+ positions below the user

Sort by Threat Level (High first), then delta descending.

### 4. New Entrants on Money Keywords

Domains that appeared in top 5 this week but were outside top 10 last week:

```
| Keyword | New Entrant | This Week Position | Last Week Position | User Position | Risk |
|---|---|---|---|---|---|
| [keyword] | [domain] | [position] | >100 or [position] | [user position] | [one sentence: is this a one-off or a domain building authority in this space?] |
```

Sort by this-week position ascending.

---

## Week-Over-Week Summary

| Metric | This Week | Last Week | Trend |
|---|---|---|---|
| Keywords in top 3 | [count] | [count] | +/- [delta] |
| Keywords in top 10 | [count] | [count] | +/- [delta] |
| Keywords in top 20 | [count] | [count] | +/- [delta] |
| Average position (tracked set) | [avg] | [avg] | +/- [delta] |
| Keywords where user outranks all 3 competitors | [count] | [count] | +/- [delta] |

---

## Top 3 Things to Investigate This Week

End with exactly 3 action items, each structured as:

**[N]. [Action verb] + [specific keyword or cluster]**
- **What happened:** [one sentence describing the ranking move]
- **Why it matters:** [one sentence on traffic or competitive impact]
- **Recommended response:** [one specific action: publish content, update page, build links, investigate competitor's new page, etc.]

Prioritize by: (1) losses on high-traffic keywords first, (2) competitor surges that threaten current positions, (3) new entrant threats on money keywords.

---

## Cross-Skill References

- Run [[keyword-difficulty-scorer]] on keywords where you lost position to reassess winnability
- Run [[serp-feature-auditor]] on keywords where a competitor surged to check if SERP features shifted
- Feed "New entrant" domains into [[content-gap-finder]] as potential new competitors to track

---

## Output File

Write results to: `output/tracking/KEYWORD-TRACKER-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
competitors: [competitor1, competitor2, competitor3]
date: [YYYY-MM-DD]
snapshot_current: [this week date]
snapshot_previous: [last week date]
total_keywords_tracked: [count]
gains: [count]
losses: [count]
competitor_surges: [count]
new_entrants: [count]
skill: competitor-keyword-tracker
---
```
