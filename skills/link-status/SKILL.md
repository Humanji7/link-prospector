---
name: link-status
description: Dashboard for link-building progress. Shows overall stats, segment completion, velocity check, and next step recommendation. Read-only — does not modify any files.
---

# Link Status Dashboard

Quick progress report for the link-building pipeline. Run anytime to see where things stand.

## When to Use

- Before starting a new batch — check what's done and what's next
- After completing a batch — verify it was recorded
- Weekly planning — check velocity and decide what to register this week
- When NOT to use: for prospecting (use `/link-prospector` instead)

## Data Sources

| File | What we read | Format |
|------|-------------|--------|
| `data/prospects.tsv` | All delivered prospects — platform, grade, status, segment, dates | TSV, first row = headers |
| `data/prospects-summary.md` | Batch stats and human-readable prospect list | Markdown |
| `docs/segments-research.md` | Master list of 20 segments and 71+ platforms | Markdown |

## Pipeline (read-only)

```
Read prospects.tsv → Parse rows → Count stats
Read segments-research.md → Map 20 segments
Cross-reference → Segment completion %
Check velocity (registrations this week vs 5-8 limit)
Recommend next step
→ Output dashboard
```

## Step 1: Read Data Files

Read all three data sources:

1. **`data/prospects.tsv`** — parse all rows after header. Key columns:
   - `Platform` — platform name
   - `SEO_Type` — Citation / Backlink
   - `Grade` — A / B
   - `Status` — Ready / Outreach
   - `SEO_Value` — High / Med / Low
   - `Segment` — which segment this belongs to
   - `Registered` — date registered (empty = not yet registered)
   - `Date` — date delivered by pipeline

2. **`data/prospects-summary.md`** — read Stats table at top for quick totals

3. **`docs/segments-research.md`** — extract all 20 segment names and their tier

## Step 2: Calculate Stats

### Overall Counts

```
Total delivered = rows in prospects.tsv (excluding header)
Registered = rows where Registered column is not empty
Pending = Total delivered - Registered
Backlinks = rows where SEO_Type contains "Backlink"
Citations = rows where SEO_Type contains "Citation"
Grade A = rows where Grade = "A"
Grade B = rows where Grade = "B"
```

### Segment Progress

Map each prospect to its segment. For each of 20 segments from segments-research.md:

```
Status logic:
  ✅ Done    = at least 1 prospect delivered AND all delivered prospects registered
  🔄 Partial = at least 1 prospect delivered but some not registered, OR segment partially prospected
  ❌ Exhausted = segment validated, all platforms failed or paid-only (no actionable prospects exist)
  ⬜ Not started = 0 prospects delivered for this segment
```

Exhausted segments (do NOT recommend for prospecting):
- Seg 3: Wedding directories (WeddingWire paid, others pre-existing)
- Seg 5: Florist niches (BloomNation commission, Slow Flowers paid, Locate-A-Flower-Shop no links)
- Seg 9: Eco/sustainability (EcoBiz wrong category, City Green Biz closed, Clackamas wrong county)
- Seg 10: LGBTQ+ (PDX Gay Pages paid $395, Ringed PDX curated, GayPDX bot-blocked)
- Seg 15: Hotels (no public partner pages exist)
- Seg 16: Staging (pattern doesn't exist, except Houzz which is in prospects)
- Seg 17: Funeral (closed partnerships, competitors not directories)
- Seg 19: Neighborhoods (Venture Portland shutting down, BDA sites dead)
- Seg 20: Farmer's markets (all require grower status — Kvetka is retailer)

Known segments (from segments-research.md):

| # | Segment Name | Tier |
|---|-------------|------|
| 1 | Maps & core profiles | Tier 1 |
| 2 | Review sites & social | Tier 1 |
| 3 | Wedding directories | Tier 1 |
| 4 | Portland-specific directories | Tier 2 |
| 5 | Florist niche directories | Tier 2 |
| 6 | Event/workshop platforms | Tier 2 |
| 7 | General business directories | Optional |
| 8 | Awards / Best-of lists | Tier 3 |
| 9 | Eco/sustainability directories | Tier 3 |
| 10 | LGBTQ+ directories | Tier 3 |
| 11 | Lifestyle blogs & local media | Tier 3 |
| 12 | Wedding venue vendor lists | Tier 3 |
| 13 | Wedding planner vendor pages | Tier 3 |
| 14 | Photographer blog mentions | Tier 3 |
| 15 | Hospitality partnerships | Tier 3 |
| 16 | Real estate / home staging | Tier 3 |
| 17 | Funeral / memorial | Tier 3 |
| 18 | Professional associations | Tier 3 |
| 19 | Neighborhood associations | Tier 3 |
| 20 | Farmer's markets | Tier 3 |

### Velocity Check

```
Current week = prospects where Registered date falls within current Mon-Sun
Velocity = count of registrations this week
Limit = 8

Status:
  ✅ OK          if velocity <= 5
  ⚠️ Approaching  if velocity 6-7
  🛑 At limit     if velocity >= 8
```

If no `Registered` dates exist yet (no registrations done), velocity = 0.

## Step 3: Determine Next Step

Logic for recommending the next action:

```
1. Skip ❌ Exhausted segments — they have no actionable platforms
2. Find the first segment (by tier order: 1→2→3→Optional) that is ⬜ Not started
3. If velocity is at limit → "Wait until next week before registering"
4. If all segments are ✅ Done, 🔄 Partial, or ❌ Exhausted:
   a. If unregistered Ready prospects exist → "Register next Ready prospect (see prospects.tsv)"
   b. If uncontacted Outreach prospects exist → "Send pitch to next Outreach prospect"
   c. If all registered and contacted → "Pipeline complete! Monitor KPIs."
5. Show segment name, expected platforms (from segments-research.md), and estimated prospect count
```

## Step 4: Output Dashboard

### Format

```
━━━━━━━━━━━━━━━━━━━━━━
📊 LINK BUILDING DASHBOARD
━━━━━━━━━━━━━━━━━━━━━━

OVERALL:
  Delivered: [N] | Registered: [N] | Pending: [N]
  Backlinks: [N] | Citations: [N]
  Grade A: [N] | Grade B: [N]

SEGMENTS (20 total):
  ✅ Done ([N]): [segment names]
  🔄 Partial ([N]): [segment name (delivered/total)]
  ❌ Exhausted ([N]): [segment names — no viable platforms]
  ⬜ Not started ([N]): [first 5 segment names...]

VELOCITY (current week):
  Registered: [N] / 8 max — [✅ OK / ⚠️ Approaching / 🛑 At limit]

NEXT STEP:
  → Segment [N]: [Segment Name]
    Platforms: [list from segments-research.md]
    Run: /link-prospector or "Find link opportunities in [segment]"
━━━━━━━━━━━━━━━━━━━━━━
```

### Edge Cases

| Situation | Output |
|-----------|--------|
| No prospects yet (fresh start) | Show all zeros, next step = Segment 1 (Maps) |
| All segments done or exhausted | Show unregistered Ready count + uncontacted Outreach count. Recommend next registration or outreach pitch |
| All registered and contacted | "Pipeline complete! Monitor KPIs monthly." |
| Velocity at limit | Next step says "Wait until [next Monday date]" |
| TSV file empty (header only) | Same as fresh start |
| TSV file missing | Error: "Run /link-prospector first to generate prospects" |

## Rules

- **Read-only** — never modify prospects.tsv, prospects-summary.md, or segments-research.md
- **Fast** — no web searches, no WebFetch, just file reads and math
- **Honest** — if data is inconsistent or missing, say so, don't guess
- **Compact** — dashboard fits in one screen, no scrolling needed
