# Canonical & Hreflang Conflict Detector

## Purpose

Canonical and hreflang mistakes silently destroy indexation. A canonical loop tells Google to ignore both pages. A canonical chain dilutes signals across hops. A broken hreflang cluster serves the wrong language version. These issues don't trigger visible errors — pages just quietly stop ranking. This skill finds every conflict, scores severity, and outputs fixes ranked by how much indexable surface area each one unblocks.

## Inputs

The user should provide:

1. **Screaming Frog canonical export** — the Canonicals tab export showing each URL's declared canonical
2. **Hreflang export** (if applicable) — Screaming Frog's Hreflang tab, or a manual export of hreflang declarations

Optional but useful:
- **Screaming Frog full crawl export** — for HTTP status codes, content similarity, and robots.txt status
- **Search Console Index Coverage report** — to identify pages Google has excluded due to canonical issues
- **Sitemap.xml** — to cross-reference which canonicalized pages are also submitted in the sitemap (a conflict)

If no data is provided, offer to crawl a list of URLs via WebFetch to extract canonical and hreflang tags directly.

---

## Issue Detection

### Issue Type 1: Canonical Loops

A canonical loop exists when two or more pages point to each other in a circle:

```
Page A canonical → Page B
Page B canonical → Page A
```

**Detection:**
- For every URL, follow its canonical declaration
- If the canonical target's own canonical points back to the original URL, flag as a loop
- Also detect multi-node loops: A → B → C → A

**Severity:** Critical — Google may ignore both/all pages' canonicals entirely, leading to unpredictable indexation.

### Issue Type 2: Canonical Chains

A canonical chain exists when resolution requires more than one hop:

```
Page A canonical → Page B canonical → Page C
```

**Detection:**
- For every URL, follow its canonical declaration
- If the canonical target itself has a canonical pointing elsewhere, flag as a chain
- Record chain length (number of hops)
- Flag chains of 2+ hops as higher severity (Google may stop following after 1 hop)

**Severity:**
- 2 hops: High — Google usually follows but signal dilution is likely
- 3+ hops: Critical — Google will likely ignore the chain and pick its own canonical

### Issue Type 3: Canonicals to Non-200 URLs

A canonical pointing to a URL that doesn't serve content is broken:

**Detection:**
- For every canonical target, verify its HTTP status
- Flag if the target returns:
  - 404 or 410 (page doesn't exist)
  - 301 or 302 (redirect — the canonical should point to the final destination)
  - 5xx (server error)
  - 200 but blocked by robots.txt (Google can't access the target)
  - 200 but has a noindex tag (contradicts the purpose of the canonical)

**Severity:**
- Canonical → 404/410: Critical — indexation signal points to a dead page
- Canonical → 301/302: High — extra hop and signal dilution
- Canonical → robots.txt blocked: High — Google can see the canonical but can't access the target
- Canonical → noindex page: High — contradictory signals

### Issue Type 4: Hreflang Conflicts

Hreflang clusters break when any link in the cluster is invalid:

**Detection — check each hreflang declaration for:**

| Issue | Rule |
|---|---|
| **Missing return link** | Page A declares hreflang to Page B for locale X, but Page B does not declare hreflang back to Page A |
| **Target doesn't exist** | Hreflang points to a URL that returns 404, 301, or is blocked |
| **Canonical mismatch** | Page A declares hreflang to Page B, but Page B's canonical points to Page C (not itself) — the hreflang cluster is broken because Google follows canonicals first |
| **Missing x-default** | Hreflang cluster has no `x-default` declaration (not always an error, but a gap if the site has a default language fallback) |
| **Self-referencing missing** | Page doesn't include itself in its own hreflang declarations |
| **Language/region code invalid** | Hreflang uses non-ISO 639-1 language or ISO 3166-1 region codes |
| **Duplicate language targets** | Two different URLs declared for the same language-region in one cluster |

**Severity:**
- Missing return link: Critical — the entire hreflang pair is ignored by Google
- Canonical mismatch breaking cluster: Critical — Google follows canonical, skips hreflang
- Target doesn't exist: High — broken reference
- Others: Medium — degraded but not fully broken

### Issue Type 5: Near-Duplicate Content with Conflicting Canonicals

Pages with substantially similar content that both claim to be the canonical version:

**Detection:**
- If Screaming Frog near-duplicate data is available, use content similarity scores
- Flag page pairs where:
  - Content overlap > 70% (by text similarity or Screaming Frog's near-duplicate detection)
  - Both pages self-canonicalize (each points to itself)
  - Both pages return 200 and are indexable
- Also flag pages where content overlap > 70% but they have DIFFERENT canonical targets (neither pointing to the other)

**Severity:**
- Both self-canonical with > 90% overlap: Critical — Google will pick one arbitrarily, and it may not be the one you want
- Both self-canonical with 70–90% overlap: High — Google may consolidate or split ranking signals
- Different canonical targets: Medium — intentional if content serves different audiences, but verify

---

## Output Format

### Summary Dashboard

```
| Issue Type | Count | Critical | High | Medium |
|---|---|---|---|---|
| Canonical loops | [count] | [count] | — | — |
| Canonical chains | [count] | [count] | [count] | — |
| Canonicals to non-200 | [count] | [count] | [count] | — |
| Hreflang conflicts | [count] | [count] | [count] | [count] |
| Near-duplicate conflicts | [count] | [count] | [count] | [count] |
| **Total** | **[count]** | **[count]** | **[count]** | **[count]** |
```

### Issue Type 1: Canonical Loops

```
| URL A | Canonical Target | URL B Canonical | Severity | Fix |
|---|---|---|---|---|
| [url] | [target] | [target's canonical] | Critical | [which page should be the canonical and why] |
```

### Issue Type 2: Canonical Chains

```
| Start URL | Chain Path | Hops | Severity | Fix |
|---|---|---|---|---|
| [url] | [A → B → C] | [count] | [Critical/High] | [point A's canonical directly to the final target] |
```

### Issue Type 3: Canonicals to Non-200

```
| URL | Canonical Target | Target Status | Severity | Fix |
|---|---|---|---|---|
| [url] | [target] | [status code] | [Critical/High] | [update canonical to the correct live URL] |
```

### Issue Type 4: Hreflang Conflicts

```
| URL | Language | Hreflang Target | Issue | Severity | Fix |
|---|---|---|---|---|---|
| [url] | [lang-region] | [target] | [missing return / canonical mismatch / etc.] | [severity] | [specific fix] |
```

### Issue Type 5: Near-Duplicate Conflicts

```
| URL A | URL B | Content Overlap | A Canonical | B Canonical | Severity | Fix |
|---|---|---|---|---|---|---|
| [url] | [url] | [%] | [target] | [target] | [severity] | [which should be canonical and why — based on traffic, backlinks, or content completeness] |
```

---

## Sitemap Cross-Reference

If a sitemap was provided, flag any of these contradictions:

| Contradiction | Rule | Severity |
|---|---|---|
| **Canonicalized URL in sitemap** | A URL in the sitemap has a canonical pointing to a different URL — the sitemap says "index this" but the canonical says "index that other one" | High |
| **Noindexed URL in sitemap** | A URL in the sitemap has a noindex tag | High |
| **Non-200 URL in sitemap** | A URL in the sitemap returns 404, 301, or 5xx | Medium |
| **Canonical target NOT in sitemap** | The canonical target (the page you want indexed) is not in the sitemap | Medium |

```
| URL | Sitemap Status | Canonical/Index Status | Contradiction | Fix |
|---|---|---|---|---|
| [url] | In sitemap | [canonical/noindex status] | [description] | [add/remove from sitemap, or fix canonical] |
```

---

## Top 3 Fixes to Unblock Indexable Surface Area

End with:

```
### Fix 1: [Description]
**Issue type:** [loop / chain / non-200 / hreflang / near-duplicate]
**URLs affected:** [count]
**Indexable pages unblocked:** [count — pages that will become properly indexable after this fix]
**Current state:** [what's broken — one sentence]
**Fix:** [exact implementation — which canonical tag to change on which URL, which hreflang to add/remove]
**How to verify:** [check in Search Console Index Coverage report after 2–4 weeks; request recrawl of affected URLs]

### Fix 2: ...

### Fix 3: ...
```

**Prioritize by:** number of indexable pages unblocked × average traffic potential per page. A canonical loop on two high-traffic pages outranks 20 canonical chains on zero-traffic archive pages.

---

## Cross-Skill References

- Canonical issues on cluster pages directly degrade [[topical-authority-mapper]] depth scores — if supporting pages canonicalize to the wrong target, the cluster structure breaks
- Near-duplicate detection feeds into [[content-cluster-builder]] — pages with > 70% overlap may need to be merged or differentiated
- Hreflang issues compound [[crawl-budget-analyzer]] waste — broken hreflang clusters cause Googlebot to crawl alternate versions unnecessarily
- Sitemap contradictions should be resolved alongside [[schema-markup-validator]] — if schema and canonical disagree on the primary page, rich results go to the wrong URL

---

## Output File

Write results to: `output/technical/CANONICAL-AUDIT-{domain}-{YYYY-MM-DD}.md`

Include YAML frontmatter:

```yaml
---
domain: [domain]
date: [YYYY-MM-DD]
data_sources: [screaming-frog, hreflang-export, search-console, sitemap]
total_urls_analyzed: [count]
canonical_loops: [count]
canonical_chains: [count]
canonicals_to_non_200: [count]
hreflang_conflicts: [count]
near_duplicate_conflicts: [count]
total_issues: [count]
critical_issues: [count]
indexable_pages_blocked: [estimated count]
skill: canonical-conflict-detector
---
```
