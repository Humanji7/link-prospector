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

## Quick Start

```bash
# Clone the repo
git clone <repo-url>
cd linkbuilder

# Open with Claude Code
claude

# Run a batch for any segment
> Find link opportunities in wedding directories
> Prospect local Portland directories
> Find eco/sustainability directory listings
```

Claude will follow the pipeline in `skills/link-prospector/SKILL.md` and deliver prospect cards with step-by-step registration instructions.

## Project Structure

```
linkbuilder/
├── CLAUDE.md                          # Project context for Claude Code
├── README.md                          # This file
├── skills/
│   └── link-prospector/
│       └── SKILL.md                   # Main pipeline skill
├── docs/
│   └── segments-research.md           # Research: 20 segments, 71+ platforms
└── data/
    ├── prospects-summary.md           # All prospects (human-readable)
    ├── prospects.tsv                  # TSV for Google Sheets
    └── batch-NNN.md                   # Individual batch results
```

## Segments

20 segments organized by SEO priority. Each is labeled as **Citation** (NAP directory) or **Backlink** (editorial/partner page).

### Tier 1 — Must Have (Weeks 1-3)
1. Maps & core profiles — `Citation` High
2. Review sites & social — `Citation + Backlink` High
3. Wedding directories — `Backlink` High

### Tier 2 — High Value (Weeks 4-5)
4. Portland-specific directories — `Backlink` High
5. Florist niche directories — `Backlink` Medium-High
6. Event/workshop platforms — `Backlink` Medium

### Tier 3 — Niche & Creative (Weeks 6+, ongoing)
7. Lifestyle blogs & local media — `Backlink` **HIGH** (top priority here!)
8. Awards & best-of lists — `Backlink` High
9. Eco/sustainability directories — `Backlink` Medium-High
10. LGBTQ+ directories — `Backlink` Medium
11. Wedding venue preferred vendor lists — `Backlink` Medium-High
12. Wedding planner vendor pages — `Backlink` Medium
13. Photographer blog mentions — `Backlink` Medium
14. Boutique hotel/restaurant partnerships — `Backlink` Medium
15. Real estate/home staging — `Backlink` Medium
16. Funeral/memorial (content strategy) — `Backlink` Medium
17. Professional associations — `Backlink` Medium-High
18. Neighborhood business associations — `Backlink` Medium
19. Farmer's markets — `Backlink` Medium

### Optional — Low SEO Value
20. General business directories (YP, Manta, Hotfrog) — `Citation` Low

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
