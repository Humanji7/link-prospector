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
| `data/nap.txt` | Canonical NAP (Name, Address, Phone) — use verbatim on every platform | Once (setup) |
| `data/prospects-summary.md` | All delivered prospects (human-readable) | After each batch |
| `data/prospects.tsv` | TSV export for Google Sheets | After each batch |
| `data/batch-NNN.md` | Individual batch results | Created per batch |

## Segments (from research)

20 segments across 3 tiers + optional. Full details in `docs/segments-research.md`.

- **Tier 1 (Weeks 1-3):** Maps/profiles `Citation`, review sites `Citation+Backlink`, wedding directories `Backlink`
- **Tier 2 (Weeks 4-5):** Portland directories `Backlink`, florist niches `Backlink`, event platforms `Backlink`
- **Tier 3 (Weeks 6+):** Local media `Backlink HIGH`, awards, eco, LGBTQ+, venues, planners, photographers, hotels, staging, funeral, associations, markets
- **Optional:** General directories (YP, Manta, Hotfrog) `Citation LOW` — NAP coverage only

## Running a Batch

```
Step 1: /link-status              → check progress and velocity
Step 2: Find link opportunities   → run pipeline for next segment
        in [segment name]
Step 3: /link-status              → verify results recorded
```

Claude will:
1. Check prerequisites (GBP ready? NAP defined?)
2. Search for platforms in that segment
3. Filter by relevance (Portland, florist, free, active)
4. Extract listing details (URL, category, cost, process, SEO type, SEO value, reviews)
5. Verify registration pages via WebFetch
6. Deliver prospect cards with step-by-step instructions, NAP reminder, anchor text suggestion, and pacing schedule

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
2. Read `data/nap.txt` — check if NAP is filled in (placeholders = not ready)
3. Run `/link-status` logic — understand current progress
4. Check user's request — which segment to prospect, or status check
5. Follow the appropriate skill end-to-end
