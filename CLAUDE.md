# Link Prospector — Free Link Building for Portland Florist

## What This Project Does

Automated pipeline for finding FREE link-building opportunities for a local florist in Portland, Oregon. Uses Claude Code as the execution engine — the user runs skills to discover, verify, and track directory listings, vendor pages, editorial mentions, and other backlink sources.

## Skills (agent entry points)

Two skills. Each is a self-contained pipeline the agent follows end-to-end.

| Skill | File | Purpose | Trigger |
|-------|------|---------|---------|
| `/link-prospector` | `skills/link-prospector/SKILL.md` | **Core pipeline.** Discovers, verifies, and delivers free link-building prospects for a given segment. Writes results to `data/`. | "Find link opportunities in [segment]" or `/link-prospector` |
| `/link-status` | `skills/link-status/SKILL.md` | **Dashboard.** Read-only progress report — overall stats, segment completion, velocity check, next step. No web searches, just file reads. | "Show status" or `/link-status` |

### How they work together

```
/link-status → see what's done, what's next
    ↓
/link-prospector → run a batch for the next segment
    ↓
/link-status → verify batch was recorded, plan next week
```

**Rule:** Always run `/link-status` before starting a new batch to check velocity and avoid duplicate work.

## SEO Framework

This pipeline is built on 2025-2026 local SEO best practices:

- **NAP consistency** — every listing must use the canonical NAP from `data/nap.txt`
- **GBP first** — Google Business Profile must be fully optimized before any other link building
- **Citation vs Backlink** — directory NAP listings (citations) and editorial/partner links (backlinks) have different SEO value; backlinks are prioritized
- **Velocity control** — max 5-8 new registrations per week to avoid Google spam detection
- **Anchor text diversity** — vary link text (40% branded, 20% URL, 20% generic, 20% descriptive)
- **Review generation** — empty profiles hurt; platforms with reviews need 3-5 genuine reviews after registration
- **SEO Value assessment** — based on real traffic + editorial control + thematic relevance (not just DA)

## Key Files

| File | Purpose | Modified by |
|------|---------|-------------|
| `skills/link-prospector/SKILL.md` | Core pipeline — prerequisites → NAP → discovery → gates → verification → delivery | Never (skill definition) |
| `skills/link-status/SKILL.md` | Dashboard — reads data files, outputs progress report | Never (skill definition) |
| `docs/segments-research.md` | Master research: 20 segments, 71+ platforms, prioritized with SEO labels | Rarely (when new segments found) |
| `data/nap.txt` | Canonical NAP — use verbatim on every platform | Once (setup) |
| `data/prospects-summary.md` | All 22 delivered prospects + batch results | After each batch |
| `data/prospects.tsv` | TSV export (22 rows) for Google Sheets | After each batch |

## Current State (2026-03-02)

**ALL 20 SEGMENTS VALIDATED.** Pipeline is in execution phase (registration + outreach).

| Metric | Value |
|--------|-------|
| Prospects delivered | 22 (12 Ready, 9 Outreach, 1 Blocked) |
| Pre-existing listings | 12 (GBP, Yelp, The Knot, Zola, Nextdoor, BBB, Eventective, DoorDash, Facebook, Instagram, Pinterest, Katy Weaver Photography) |
| Platforms checked | 58 total |
| Kill rate | 62% (36 of 58 failed) |
| Registered | 0 (not yet executed by client) |
| Batches | 6 (001-Maps, 002-Portland dirs, 003-Local media, 004-Events, 005-Venues/Social/Assoc, 006-Awards/Photos/Hotels/GenDirs) |

## Segments (from research — all validated)

20 segments across 3 tiers + optional. Full details in `docs/segments-research.md`.

- **Tier 1:** Maps/profiles `Citation` ✅ | review sites `Citation+Backlink` ✅ | wedding directories ❌ Exhausted (WeddingWire paid, others pre-existing)
- **Tier 2:** Portland directories `Backlink` ✅ | florist niches ❌ Exhausted (all paid or no links) | event platforms `Backlink` ✅
- **Tier 3:** Local media `Backlink HIGH` ✅ | awards ✅ | eco ❌ Exhausted (wrong categories/closed) | LGBTQ+ ❌ Exhausted (all paid) | venues 🔄 | planners ✅ | photographers ✅ | hotels ❌ Exhausted (no partner pages) | staging ✅ (Houzz only) | funeral ❌ Exhausted (closed partnerships) | associations 🔄 (paid, discuss) | neighborhoods ❌ Exhausted (BDAs dead) | markets ❌ Exhausted (grower-only)
- **Optional:** General directories `Citation LOW` ✅ (YP, Manta, Hotfrog)

## Next Actions (all prospecting is done)

All 20 segments are prospected. The workflow is now:

1. **Register** — client registers on 12 Ready platforms (5-8 per week max)
2. **Outreach** — client sends pitches to 9 Outreach contacts (media, photographers, planners, venues)
3. **Track** — update `Registered` column in `data/prospects.tsv` as registrations happen
4. **Monitor** — run `/link-status` to check velocity and progress

### Registration priority order
1. Maps: Bing, Apple, Foursquare (Week 1)
2. Portland dirs: Shop Small PDX, Small Shops Big Hearts + Houzz (Week 2)
3. Events + General: Eventbrite, PartySlate, Hotfrog, YP, Manta (Week 3)
4. Alignable (Week 3-4, low priority)
5. Outreach targets: start pitching after core registrations are done

## Conventions

- All output in English (this is a US-market tool)
- Prospect cards use the format defined in SKILL.md
- TSV uses tab separator, first row is headers
- Batch files: `data/batch-001.md`, `data/batch-002.md`, etc.
- Only FREE listings (no paid directories, no premium-only platforms)
- Every listing uses canonical NAP from `data/nap.txt`

## Target Business

- **Type:** Local florist
- **Location:** Portland, Oregon
- **Services:** Wedding florals, events, sympathy, daily bouquets, workshops
- **Goal:** Maximum free backlinks and directory presence

## Agent Quick Start

If you're a new agent session starting work on this project:

1. Read this file — you're doing it now
2. Read `data/nap.txt` — NAP is filled in with real data for Kvetka Flower
3. All 20 segments are fully prospected — no new batches needed
4. Check user's request — likely registration tracking, outreach help, or status check
5. Run `/link-status` for current progress, or help with outreach templates
