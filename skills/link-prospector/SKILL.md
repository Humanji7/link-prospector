---
name: link-prospector
description: Find free link-building opportunities for a local florist in Portland, OR. Discovers platforms, directories, blogs, and partner pages where the business can get listed for free. Use when prospecting for backlinks, directory listings, or vendor page placements.
---

# Link Prospector Pipeline

Structured agentic research pipeline for finding free link-building opportunities with quality gates at every stage.

## When to Use

- User asks to find link-building opportunities for the florist
- Need to prospect a specific segment (wedding directories, local blogs, eco-directories, etc.)
- Need structured, verified listing opportunities with action steps
- When NOT to use: for general web research unrelated to link building

## Target Business Profile

**Local florist in Portland, Oregon.**
Services: wedding florals, event arrangements, sympathy flowers, daily bouquets, workshops.
Positioning: local, artisan, sustainable (adjust per actual business).
Goal: maximum free backlinks and directory presence in Portland area.

## Prerequisites (before first batch)

### Google Business Profile (GBP)

GBP = 32% of Local Pack ranking weight. It is NOT "just another listing" — it is the foundation. **Must be fully set up before any other link building.**

GBP readiness checklist:
- [ ] Profile created and ownership verified (postcard/phone/email)
- [ ] Business name matches canonical NAP exactly
- [ ] Primary category: "Florist" (add secondary: "Wedding Florist", "Flower Designer" if applicable)
- [ ] Full address, phone, website, hours filled in
- [ ] Business description written (750 chars max, include "Portland" naturally)
- [ ] Minimum 10 photos uploaded (storefront, arrangements, team, interior)
- [ ] At least 1 Google Post published
- [ ] Q&A section seeded with 2-3 common questions
- [ ] Review generation started (ask 3-5 past clients for reviews)

**Do not proceed to Stage 0 until GBP is verified and live.**

### Website Minimum

Links to a thin site don't help. Before link building, the florist's website needs at minimum:
- Homepage with NAP in footer
- Services page (weddings, events, sympathy, daily)
- About page
- Contact page with NAP + embedded Google Map
- Ideally: Portland-specific landing pages ("Portland wedding florist", "Portland flower delivery")

## Stage 0: NAP SETUP

**Run once, before the very first batch. Reference in every subsequent batch.**

NAP = Name, Address, Phone. Inconsistent NAP across listings = Google can't connect them = SEO damage.

### Define Canonical NAP

```
CANONICAL NAP (use EXACTLY this on every platform):
━━━━━━━━━━━━━━━━━━━━━━
Business Name: [Exact legal/brand name as in GBP]
Address:       [Exact format — include/exclude Suite, St vs Street — pick one]
City/State:    Portland, OR [always this format]
ZIP:           [5-digit]
Phone:         [Format: (503) 555-1234 — same everywhere]
Website:       [https://www.example.com — with or without www, pick one]
Email:         [Primary business email]
━━━━━━━━━━━━━━━━━━━━━━
```

### NAP Rules
- **Every listing must use the canonical NAP verbatim** — no abbreviations, no variations
- "Street" vs "St." — pick one and use it everywhere
- Phone format: always `(503) 555-1234` or always `503-555-1234` — never mix
- Website: always `https://www.domain.com` or always `https://domain.com` — never mix
- If a platform auto-formats your address differently, manually override if possible
- Store canonical NAP in `data/nap.txt` for quick reference

## Pipeline Architecture

```dot
digraph pipeline {
    rankdir=TB;
    node [shape=box];

    prereq [label="PREREQUISITES\nGBP verified + Website ready" shape=doubleoctagon];
    nap [label="STAGE 0: NAP SETUP\nDefine canonical NAP\n(once, before first batch)"];
    discovery [label="STAGE 1: DISCOVERY\nSearch for platforms in segment"];
    gate1 [label="GATE 1: RELEVANCE\n✓ Portland/Oregon/national?\n✓ Accepts florists?\n✓ Site is live?\n✓ Free tier exists?" shape=diamond];
    extraction [label="STAGE 2: EXTRACTION\nVisit platform, extract listing details"];
    gate2 [label="GATE 2: LISTING QUALITY\nScore: A / B / C" shape=diamond];
    verify [label="STAGE 3: VERIFICATION\nWebFetch registration page\nConfirm free + category + process"];
    gate3 [label="GATE 3: ACTIONABILITY\nReady / Outreach / Blocked" shape=diamond];
    delivery [label="STAGE 4: DELIVERY\nProspect card with action steps"];
    skip [label="SKIP" shape=plaintext];

    prereq -> nap;
    nap -> discovery;
    discovery -> gate1;
    gate1 -> extraction [label="PASS"];
    gate1 -> skip [label="FAIL"];
    extraction -> gate2;
    gate2 -> verify [label="A or B"];
    gate2 -> skip [label="C"];
    verify -> gate3;
    gate3 -> delivery [label="Ready or Outreach"];
    gate3 -> skip [label="Blocked"];
}
```

## Velocity Control (anti-spam pacing)

Google's October 2025 spam update targets unnatural link velocity. Do NOT register on 50 platforms in one week.

### Pacing Rules

| Week | What to register | Max new listings |
|------|-----------------|-----------------|
| Week 1 | Bing Places + Apple Business Connect + Foursquare | 3 |
| Week 2 | Shop Small PDX + Small Shops Big Hearts + Houzz | 3 |
| Week 3 | Eventbrite + PartySlate + Hotfrog + YP + Manta | 5 |
| Week 4 | Alignable + start outreach pitches (media, photographers) | 1-3 |
| Week 5+ | Continue outreach (planners, venues) — 2-3 per week | 2-3 |

**Hard limit: no more than 5-8 new listings per week.**

After each batch delivery, note the recommended registration date range in the prospect card.

## Segments Master List

Reference: `docs/segments-research.md` — 20 segments, 71+ platforms.

Work through segments in tier order:

| Tier | Segments | SEO Type | Approach |
|------|----------|----------|----------|
| Tier 1 | Maps, review sites, wedding directories | Citation + Backlink | Self-registration |
| Tier 2 | Portland directories, florist niches, event platforms | Backlink + Citation | Self-registration |
| Tier 3 | Local media, venue/planner vendor lists, awards, eco, LGBTQ+, photographers, hotels, staging, funeral, associations, markets | Backlink (high value) | Outreach + registration |
| Optional | General directories (YP, Manta, Hotfrog, etc.) | Citation (low value) | Self-registration, only if time permits |

## Stage 1: DISCOVERY

### Search Strategy

For each segment, run 2-4 targeted queries:

**Pattern: "[segment type] Portland OR directory/listing free"**

Example queries by segment:

```
Segment: Wedding directories
  "wedding vendor directory Portland Oregon free listing"
  "list your wedding business Portland free"
  "Portland wedding florist directory"

Segment: Local directories
  "Portland Oregon business directory free listing"
  "Portland small business directory submit"
  "shop local Portland directory"

Segment: Lifestyle blogs
  "best florists Portland Oregon" (find who writes these lists)
  "Portland florist blog feature"
  "Portland local business spotlight blog"

Segment: Wedding venue vendor lists
  "Portland wedding venue preferred vendor list"
  "[venue name] preferred vendors" (per venue)

```

### Discovery Rules
- Run 2-4 queries per segment per batch
- Use WebSearch tool for each query
- Collect platform names, URLs, brief descriptions
- Cross-reference with `docs/segments-research.md` (don't duplicate known platforms)
- Target: 10-20 raw candidates per segment
- Also discover NEW platforms not in segments-research.md

## Gate 1: RELEVANCE FILTER

Check EACH candidate against ALL criteria:

| Check | Pass | Fail |
|-------|------|------|
| Geography | Portland, Oregon, PNW, or national | Other specific city/region only |
| Category | Accepts florists, flowers, wedding vendors, or general small business | Industry-specific (plumbing, legal, etc.) |
| Active | Site loads, recent content (within 1 year) | Domain dead, parked, no updates >2 years |
| Free tier | Has free listing option (even basic) | Paid only, no free tier at all |

**All 4 checks must pass.** If unclear — flag for verification in Stage 3, don't skip yet.

## Stage 2: EXTRACTION

For each platform that passed Gate 1:

### Data to Extract

| Field | Description |
|-------|-------------|
| Platform name | Official name |
| URL | Homepage URL |
| Registration URL | Direct link to signup/submit page |
| SEO type | **Citation** (NAP directory — Yelp, YP, maps) or **Backlink** (editorial, partner page, vendor list) |
| Listing type | Profile / Directory entry / Vendor page / Editorial / Partner page |
| What you get | Backlink (dofollow/nofollow), profile page, reviews, photos |
| Reviews accepted | Yes / No — platforms with reviews need review generation after registration |
| How to register | Self-serve form / Email someone / Pitch to editor / Apply |
| Category | Exact category name for florist (if applicable) |
| Cost | Free / Freemium (paid upgrades) / Commission-based |
| Competitors present | Are other Portland florists listed? (good signal) |
| Contact for outreach | Email/form if outreach needed |
| SEO Value | See SEO Value criteria below |

### SEO Value Assessment (replaces generic "DA")

Google does NOT use Domain Authority. Use these criteria instead:

| SEO Value | Criteria | Examples |
|-----------|----------|----------|
| **High** | Real traffic + editorial control + thematic relevance to florist/local | PDX Monthly, The Knot, OregonLive, Yelp, Houzz |
| **Medium** | Niche traffic + thematic relevance, OR high DA but less relevant | PartySlate, Eventbrite, venue preferred vendor pages, photographer blogs |
| **Low** | Minimal traffic, no editorial control, low relevance | Hotfrog, Citysearch, generic aggregator directories |

**Prioritize High and Medium.** Low SEO Value platforms are optional — useful for NAP coverage only.

### Extraction Sources (in order)
1. Platform's "Join" / "Add Business" / "For Vendors" page
2. Platform's FAQ / Pricing page
3. WebSearch for "[platform] free listing" or "[platform] vendor pricing"
4. Existing Portland florist profiles on the platform (proof it works)

## Gate 2: LISTING QUALITY

| Grade | Criteria | Action |
|-------|----------|--------|
| **A** | Self-serve registration, confirmed free, florist category exists, gives backlink, SEO Value High or Medium | PASS → Stage 3 |
| **B** | Confirmed free but needs outreach/pitch, OR free but no specific florist category (general "business"), OR SEO Value Low but useful for NAP | PASS → Stage 3 |
| **C** | Can't confirm free tier, OR paid-only with no workaround, OR no relevant category, OR dead/abandoned platform | SKIP |

### Grade Modifiers

| Signal | Effect |
|--------|--------|
| SEO type = Backlink (editorial/partner page) | +1 grade |
| Portland-specific platform | +1 grade (B→A) |
| Other Portland florists already listed | +1 grade |
| .gov or .org domain | +1 grade (authority signal) |
| Reviews accepted (Yelp, Google, The Knot) | +1 grade (review signals boost Local Pack) |
| Platform appears abandoned (no updates 1yr+) | -1 grade |
| SEO type = Citation + SEO Value = Low | -1 grade |
| Registration requires paid membership | → C (SKIP) |

## Stage 3: VERIFICATION

For each prospect that scored A or B:

### Verification Checklist

| Check | Method | If fails |
|-------|--------|----------|
| Registration page loads | WebFetch registration URL | Mark as Blocked |
| Free tier confirmed | Read pricing/FAQ on actual page | If paid-only → SKIP |
| Florist/flower category exists | Check category dropdown/list | If no relevant category → note as "General" |
| Registration process clear | Read the form/instructions | If unclear → add notes |
| Other florists listed | Search "[platform] Portland florist" | If none → note (could be opportunity OR dead platform) |
| Site is US/Portland relevant | Check if platform serves this market | If wrong market → SKIP |

### WebFetch Strategy
1. WebFetch the registration/join page
2. Look for: pricing info, category list, form fields, terms
3. If JS-rendered (empty content) → WebSearch "[platform name] how to list business free"
4. If still unclear → mark as "Needs manual check" in notes

### Verification Outcomes

| Outcome | Action |
|---------|--------|
| All checks pass | → Gate 3 |
| Free tier exists but limited | Note limitations, → Gate 3 |
| Can't verify (JS site, blocked) | Mark "Needs manual check", → Gate 3 with note |
| Confirmed paid-only | → SKIP |
| Site is dead/broken | → SKIP |

## Gate 3: ACTIONABILITY

| Status | Criteria | Action |
|--------|----------|--------|
| **Ready** | Self-serve signup, clear process, free confirmed | Deliver with step-by-step instructions |
| **Outreach** | Need to email/pitch someone, but free if accepted | Deliver with outreach template |
| **Blocked** | Can't confirm free, broken site, unclear process | SKIP |

## Anchor Text Rules

When platforms allow a custom description or clickable link text, vary the anchor text to avoid over-optimization penalties.

### Target Distribution

| Anchor Type | Share | Example |
|-------------|-------|---------|
| Branded (business name) | ~40% | "Rose & Thorn Florals" |
| Naked URL | ~20% | "rosethorn.com" |
| Generic | ~20% | "visit our website", "learn more", "click here" |
| Descriptive/keyword | ~20% | "Portland wedding florist", "local flower delivery" |

### Hard Rules
- **Never** use exact-match keyword anchor on more than 1 in 5 listings
- **Never** use the same anchor text on two consecutive platforms
- Most directory profiles auto-generate anchor text from business name — this is fine (counts as branded)
- If a platform only allows URL — that's fine, counts as naked URL

## Stage 4: DELIVERY

### Prospect Card Format

```
━━━━━━━━━━━━━━━━━━━━━━
🔗 [Platform Name]
📂 Type: [Directory / Vendor Page / Editorial / Partner Page]
🔍 SEO: [Citation / Backlink] | Value: [High / Med / Low]
🌐 [URL]
📝 Register: [Registration URL]
💰 Cost: Free [/ Freemium — paid upgrades available]
🏷️ Category: [Florist / Wedding Flowers / General Business]
⭐ Reviews: [Yes — get 3-5 reviews within first month / No]

WHAT YOU GET:
  • [Backlink type: dofollow / nofollow / profile page]
  • [Reviews, photos, portfolio — if applicable]
  • [Other benefits]

HOW TO LIST:
  1. [Step 1]
  2. [Step 2]
  3. [Step 3]

NAP: Use canonical NAP from data/nap.txt — no variations!
ANCHOR: [Suggested anchor text type for this platform]

⭐ Grade: [A/B] | Status: [Ready/Outreach]
📊 SEO Value: [High/Med/Low] | Register by: [Week N]
━━━━━━━━━━━━━━━━━━━━━━
```

### For Outreach prospects — add template:

```
OUTREACH TEMPLATE:
  To: [contact email/form URL]
  Subject: [Suggested subject line]
  Key points to mention:
    • [point 1]
    • [point 2]
    • [point 3]
```

### Delivery Rules
- Batch output: 5-12 prospects per message
- Sort by: Grade A first, then by DA (High first)
- Group by segment within batch
- Add batch header with segment name and count

### Batch Header Format
```
📋 BATCH: [Segment Name]
Found: [N] | Passed gates: [M] | Delivered: [K]
━━━━━━━━━━━━━━━━━━━━━━
```

### Batch Summary (after all cards)
```
SUMMARY:
  Ready (self-serve): [N]
  Outreach needed: [M]
  Skipped: [K] — [brief reasons]

  Backlinks: [N] | Citations: [N]
  Reviews platforms: [list platforms where reviews should be collected]

REVIEW GENERATION REMINDER:
  After registering on platforms that accept reviews (Google, Yelp,
  The Knot, WeddingWire, Facebook), prioritize getting 3-5 genuine
  reviews within the first month. Empty profiles hurt more than help.

NEXT: [suggested next segment to prospect]
PACING: Register these prospects during Week [N] (max 5-8 per week)
```

## Data Files

| File | Purpose |
|------|---------|
| `docs/segments-research.md` | Master list of segments and known platforms |
| `data/prospects-summary.md` | All delivered prospects in plain text |
| `data/prospects.tsv` | TSV for Google Sheets import |
| `data/batch-NNN.md` | Raw batch results |

### TSV Columns
```
#	Platform	URL	Register_URL	Type	Category	Cost	Grade	Status	What_You_Get	How_To_List	DA	Segment	Notes	Date
```

## Tracking & KPIs

After each batch, the florist should track progress. Suggested free tools and metrics:

### Monthly KPIs

| Metric | Tool | Target |
|--------|------|--------|
| Local Pack position (top 3 for "florist Portland") | BrightLocal free audit / manual search | Top 3 within 3-6 months |
| GBP impressions + clicks | GBP Insights (free, built into Google) | Growing month-over-month |
| GBP review count + avg rating | GBP Insights | 20+ reviews, 4.5+ stars |
| Referring domains (unique) | Ahrefs free webmaster tools / Google Search Console | Growing month-over-month |
| Organic clicks from local queries | Google Search Console (free) | Growing month-over-month |
| NAP consistency score | Manual audit quarterly | 100% consistent |

### Per-Batch Tracking

After each batch delivery, record in `data/prospects.tsv`:
- Platform registered: date
- Profile live: date
- Reviews collected: count
- Backlink confirmed (check in Google Search Console): yes/no

## Deduplication

Before adding any prospect to output:
- Check `data/prospects-summary.md` for existing entries by domain
- Check `docs/segments-research.md` to note if it was pre-researched
- If duplicate found → skip silently
- Track processed platforms by normalized domain name

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| **NAP inconsistency across platforms** | Stage 0: define canonical NAP, use verbatim everywhere |
| **Registering 50+ listings in one week** | Velocity control: max 5-8 per week |
| **No reviews after registration** | Prioritize getting 3-5 reviews on key platforms (Google, Yelp, The Knot) |
| **Same anchor text everywhere** | Anchor text rules: 40% branded, 20% URL, 20% generic, 20% descriptive |
| **Treating Hotfrog same as PDX Monthly** | SEO Value assessment: High > Medium > Low. Prioritize accordingly |
| **Confusing citations with backlinks** | Citation = NAP directory. Backlink = editorial/partner. Different value |
| Including paid-only platforms | Gate 1 + Gate 2 filter: must have free tier |
| Not verifying registration page actually works | Stage 3: WebFetch the actual registration URL |
| Listing platforms that don't serve Portland/Oregon | Gate 1: geography check |
| Missing the actual registration URL | Stage 2: find the exact signup/submit link |
| Generic "list your business" without florist context | Check if florist/flower category exists |
| Outreach prospects without contact info | Stage 2: extract contact email/form for outreach |
| Not checking if competitors are already listed | Stage 2: search for existing Portland florists |
| Assuming editorial features are "ready" | Gate 3: editorial = Outreach, not Ready |
| Skipping batch deduplication | Check prospects-summary.md before every batch |
| Not providing step-by-step instructions | Stage 4: every Ready prospect needs HOW TO LIST steps |
| **Skipping GBP optimization** | GBP = 32% of Local Pack. Must be fully set up before anything else |
| **Not tracking results** | Check KPIs monthly: Local Pack position, GBP clicks, referring domains |

## Execution Checklist

Before starting a batch:
- [ ] Confirm segment from `docs/segments-research.md`
- [ ] Check `data/prospects-summary.md` for already-processed platforms
- [ ] Run discovery queries (2-4 per segment)
- [ ] Apply Gate 1 to all raw candidates
- [ ] Extract listing details for Gate 1 passes
- [ ] Score listing quality (Gate 2)
- [ ] Verify registration pages (Stage 3 — WebFetch)
- [ ] Assess actionability (Gate 3)
- [ ] Format prospect cards
- [ ] Deduplicate against existing data
- [ ] Deliver in batches of 5-12
- [ ] Update `data/prospects-summary.md` and `data/prospects.tsv`

## Lessons Learned (from Kvetka Flower validation, March 2026)

Key findings from validating 58 platforms across 20 segments (62% kill rate):

| Finding | Details |
|---------|---------|
| **"Free" directories often paywall the link** | WeddingWire Lite profile has no website link — only paid tiers get it. Always verify the free tier includes a clickable URL. |
| **Eco/green business programs have narrow criteria** | EcoBiz Oregon = auto/landscape only. City of Portland Green Business = closed since 2020. Don't assume "green" = all businesses. |
| **Farmer's markets require grower status** | All Portland markets (PFM, Saturday Market, Hollywood) require you grow what you sell. Retailers don't qualify. |
| **Venue/hotel "preferred vendor" pages rarely exist publicly** | Most venues share vendor recommendations verbally to clients. Only ~1 in 5 has a public web page with links. |
| **Photographer blog roundups = best outreach targets** | Low barrier (just ask), real contextual backlinks, and photographers actively invite new vendors. Best ROI in Tier 3. |
| **Neighborhood BDAs are dying** | Venture Portland (umbrella org) is shutting down. Individual BDA sites are dead or unmaintained. |
| **Niche florist directories are all paid or useless** | BloomNation (25% commission marketplace), Slow Flowers ($99/yr), Locate-A-Flower-Shop (no links). No free option exists. |
| **LGBTQ+ directories in Portland are paid or curated** | PDX Gay Pages ($395), Ringed PDX (invite-only list). Not self-serve. |
