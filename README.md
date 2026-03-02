# Link Prospector

Free link-building pipeline for a local florist in Portland, OR. Powered by [Claude Code](https://claude.com/claude-code).

## What It Does

Finds free platforms, directories, and websites where a Portland florist can get listed — building backlinks and local SEO presence. Uses a structured pipeline with quality gates to ensure every prospect is verified and actionable.

## Prerequisites

### Tools
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- A Claude API key with access to Claude Sonnet or Opus

### Before You Start (SEO foundations)
1. **Google Business Profile** — must be verified and fully optimized (photos, posts, hours, description). GBP = 32% of Local Pack ranking weight.
2. **Website** — must have at minimum: homepage, services, about, contact with NAP + Google Map. Ideally Portland-specific landing pages ("Portland wedding florist").
3. **Canonical NAP** — define your exact Name, Address, Phone format and use it identically everywhere. Save it in `data/nap.txt`.

## Current Status (Kvetka Flower, March 2026)

All 20 segments have been fully prospected and validated for Kvetka Flower.

| Metric | Value |
|--------|-------|
| Prospects delivered | 22 (12 Ready, 9 Outreach, 1 Blocked) |
| Pre-existing listings | 12 |
| Platforms checked | 58 |
| Kill rate | 62% (36 of 58 failed) |
| Registered | 0 (awaiting client execution) |

**Next steps:** Register on 12 Ready platforms (5-8 per week), then send outreach pitches to 9 editorial/partner contacts.

## Quick Start

```bash
# Clone the repo
git clone <repo-url>
cd linkbuilder

# Open with Claude Code
claude

# Check current progress
> /link-status

# For a new business: run a batch for any segment
> Find link opportunities in wedding directories
> Prospect local Portland directories
```

> **Note:** For Kvetka Flower, all 20 segments are already prospected. Use `/link-status` to see what needs registration or outreach next.

Claude will follow the pipeline in `skills/link-prospector/SKILL.md` and deliver prospect cards with step-by-step registration instructions.

## Project Structure

```
linkbuilder/
├── CLAUDE.md                          # Project context for Claude Code
├── README.md                          # This file
├── skills/
│   ├── link-prospector/
│   │   └── SKILL.md                   # Main pipeline skill
│   └── link-status/
│       └── SKILL.md                   # Progress dashboard skill
├── docs/
│   └── segments-research.md           # Research: 20 segments, 71+ platforms
└── data/
    ├── nap.txt                        # Canonical NAP for Kvetka Flower
    ├── prospects-summary.md           # All 22 prospects + batch results
    └── prospects.tsv                  # TSV export (22 rows)
```

## Segments

20 segments organized by SEO priority. Each is labeled as **Citation** (NAP directory) or **Backlink** (editorial/partner page).

### Tier 1 — Must Have
1. ✅ Maps & core profiles — `Citation` High — 3 Ready
2. ✅ Review sites & social — `Citation + Backlink` High — all pre-existing
3. ❌ Wedding directories — Exhausted (WeddingWire paid, others pre-existing)

### Tier 2 — High Value
4. ✅ Portland-specific directories — `Backlink` High — 3 Ready
5. ❌ Florist niche directories — Exhausted (all paid or no links)
6. ✅ Event/workshop platforms — `Backlink` Medium — 2 Ready

### Tier 3 — Niche & Creative
7. ✅ Lifestyle blogs & local media — `Backlink` **HIGH** — 5 Outreach
8. ✅ Awards & best-of lists — `Backlink` High — 1 Outreach (WW BOP)
9. ❌ Eco/sustainability — Exhausted (wrong categories, closed programs)
10. ❌ LGBTQ+ directories — Exhausted (all paid or curated)
11. 🔄 Wedding venue vendor lists — 1 Outreach (Abernethy Center)
12. ✅ Wedding planner vendor pages — 1 Outreach (Events by Emily)
13. ✅ Photographer blog mentions — 2 Outreach
14. ❌ Boutique hotel/restaurant partnerships — Exhausted (no partner pages)
15. ✅ Real estate/home staging — 1 Ready (Houzz)
16. ❌ Funeral/memorial — Exhausted (closed partnerships)
17. 🔄 Professional associations — paid only, discuss with client
18. ❌ Neighborhood business associations — Exhausted (BDAs dead)
19. ❌ Farmer's markets — Exhausted (grower-only)

### Optional — Low SEO Value
20. ✅ General business directories — `Citation` Low — 3 Ready (YP, Manta, Hotfrog)

> **Pacing:** Max 5-8 new registrations per week to avoid Google spam detection.

## Pipeline

```
PREREQUISITES (GBP + Website + NAP)
    → STAGE 0: NAP Setup (once)
    → DISCOVERY → GATE 1 (Relevance) → EXTRACTION → GATE 2 (Quality)
    → VERIFICATION (WebFetch) → GATE 3 (Actionability) → DELIVERY
```

Every prospect is verified before delivery. The pipeline enforces:
- **NAP consistency** across all listings
- **Velocity control** (max 5-8 per week)
- **Citation vs Backlink** distinction for SEO prioritization
- **Anchor text diversity** to avoid over-optimization

See `skills/link-prospector/SKILL.md` for full pipeline documentation.

## Output

Each prospect is delivered as a card:

```
━━━━━━━━━━━━━━━━━━━━━━
🔗 Platform Name
📂 Type: Directory / Vendor Page / Editorial
🔍 SEO: Backlink | Value: High
🌐 https://example.com
📝 Register: https://example.com/join
💰 Cost: Free
⭐ Reviews: Yes — get 3-5 reviews within first month

WHAT YOU GET:
  • Profile page with dofollow backlink
  • Customer reviews
  • Photo gallery

HOW TO LIST:
  1. Go to example.com/join
  2. Select "Florist" category
  3. Fill in business details (use canonical NAP!)
  4. Upload 3-5 photos
  5. Submit — active within 24h

NAP: Use canonical NAP from data/nap.txt
ANCHOR: Branded ("Your Business Name")

⭐ Grade: A | Status: Ready
📊 SEO Value: High | Register by: Week 3
━━━━━━━━━━━━━━━━━━━━━━
```

## Customization

To adapt for a different business or city:

1. **Change location:** Edit `CLAUDE.md` and `SKILL.md` — replace "Portland, Oregon" with your city
2. **Change business type:** Edit segment research and skill — replace "florist" with your niche
3. **Re-run research:** Ask Claude to research segments for your business/location
4. **Run batches:** Prospect each segment using the pipeline

## License

MIT
