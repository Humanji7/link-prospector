# Link Prospector — Free Link Building for Portland Florist

## What This Project Does

Automated pipeline for finding FREE link-building opportunities for a local florist in Portland, Oregon. Uses Claude Code as the execution engine — the user runs skills to discover, verify, and track directory listings, vendor pages, editorial mentions, and other backlink sources.

## SEO Framework

This pipeline is built on 2025-2026 local SEO best practices:

- **NAP consistency** — every listing must use the canonical NAP from `data/nap.txt`
- **GBP first** — Google Business Profile must be fully optimized before any other link building
- **Citation vs Backlink** — directory NAP listings (citations) and editorial/partner links (backlinks) have different SEO value; backlinks are prioritized
- **Velocity control** — max 5-8 new registrations per week to avoid Google spam detection
- **Anchor text diversity** — vary link text (40% branded, 20% URL, 20% generic, 20% descriptive)
- **Review generation** — empty profiles hurt; platforms with reviews need 3-5 genuine reviews after registration
- **SEO Value assessment** — based on real traffic + editorial control + thematic relevance (not just DA)

## How It Works

1. User runs `/link-prospector` skill (or describes what they need)
2. Claude follows the pipeline in `skills/link-prospector/SKILL.md`
3. Results are delivered as prospect cards and saved to `data/`

## Key Files

| File | Purpose |
|------|---------|
| `skills/link-prospector/SKILL.md` | Main pipeline skill — prerequisites → NAP → discovery → gates → verification → delivery |
| `docs/segments-research.md` | Master research: 20 segments, 71+ platforms, prioritized with SEO labels |
| `data/nap.txt` | Canonical NAP (Name, Address, Phone) — use verbatim on every platform |
| `data/prospects-summary.md` | All delivered prospects (human-readable) |
| `data/prospects.tsv` | TSV export for Google Sheets |
| `data/batch-NNN.md` | Individual batch results |

## Segments (from research)

20 segments across 3 tiers + optional:

- **Tier 1 (Weeks 1-3):** Maps/profiles `Citation`, review sites `Citation+Backlink`, wedding directories `Backlink`
- **Tier 2 (Weeks 4-5):** Portland directories `Backlink`, florist niches `Backlink`, event platforms `Backlink`
- **Tier 3 (Weeks 6+):** Local media `Backlink HIGH`, awards, eco, LGBTQ+, venues, planners, photographers, hotels, staging, funeral, associations, markets
- **Optional:** General directories (YP, Manta, Hotfrog) `Citation LOW` — NAP coverage only

## Running a Batch

```
User: Find link opportunities in [segment name]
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
