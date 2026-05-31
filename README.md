# MorphUGC Creation LLC — TikTok Content Automation

LLC operating two TikTok accounts for supplement and wellness brand deals. The business side is brand deal negotiation and posting cadence. The engineering side is the tooling that makes it run without constant manual work.

---

## What the Business Does

- Negotiate and execute paid brand deals for supplement / wellness products on TikTok
- Operate accounts including [@themorphcreation](https://tiktok.com/@themorphcreation) with active TikTok Shop
- Post on a fixed cadence (current: 3 videos/day for active campaigns)
- Source brand deals through inbound email (auto-triaged — see [brand-deal-triage](https://github.com/josephmikhail32-lab/brand-deal-triage))

---

## Engineering Stack

Three custom tools handle the operational load:

### 1. Competitor Intelligence Scraper

Pulls every video from a target TikTok profile via `yt-dlp`, classifies each one with Claude, outputs a strategy recommendation report.

**Pipeline:**

```
yt-dlp profile scrape
        │
        ▼
metadata extraction (views, likes, date, duration, hashtags)
        │
        ▼
Claude classification per video:
  - hook_type (question / stat / visual / challenge)
  - product_category (protein / nootropic / fat_burner / etc.)
  - content_format (talking_head / voiceover / b_roll_heavy / text_overlay)
  - performance_tier (viral / solid / weak / dead)
        │
        ▼
aggregated report:
  - top hook types by view velocity
  - best-performing product categories
  - format breakdown
  - recommended posting cadence
```

**Output example:**
```json
{
  "profile": "@chrisorb",
  "videos_analyzed": 1337,
  "top_hook_type": "stat",
  "best_format": "talking_head_with_overlay",
  "avg_views_viral_threshold": 500000,
  "recommended_cadence": "2/day",
  "strategy_notes": "Stat hooks on nootropic content outperform question hooks 3:1 above 100k views"
}
```

### 2. Watermark-Free Video Downloader

Downloads own posted TikTok videos at source quality (no watermark) for cross-posting to Trybe and other platforms.

Built on `yt-dlp` with a custom post-processor chain that strips the TikTok watermark overlay at the codec level rather than cropping.

```bash
yt-dlp \
  --cookies cookies.txt \
  --format "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" \
  --merge-output-format mp4 \
  -o "%(uploader)s_%(id)s.%(ext)s" \
  "$VIDEO_URL"
```

### 3. Brand Deal Email Triage

See [brand-deal-triage](https://github.com/josephmikhail32-lab/brand-deal-triage) — auto-classifies inbound pitches, drafts replies in brand voice, auto-sends at confidence ≥ 0.75.

---

## Content Guidelines (Active Campaigns)

Scripts follow platform-compliant guardrails:

- Never use "results" in hooks — claims must be product-label-safe
- Never claim efficacy beyond label copy (FTC / TikTok policy)
- CTA always references the orange TikTok Shop card
- Posting cadence: 1–3 videos/day depending on account standing

---

## Architecture Pattern

All three tools share the same design principle — **AI in the loop, deterministic guardrails around it**:

```
deterministic filter / fetch
         │
         ▼
    LLM classify / draft
         │
         ▼
confidence gate (auto-act vs. human review)
         │
         ▼
    audit log
```

Same pattern as the [trading bot](https://github.com/josephmikhail32-lab/alpaca-trading-agent) and the [email triage workflow](https://github.com/josephmikhail32-lab/brand-deal-triage). Build the deterministic scaffolding first, put the LLM only where judgment is needed, gate on confidence before any irreversible action.

---

## Stack

- Python 3.12
- `yt-dlp` — video scraping and download
- Anthropic Claude API — video metadata classification
- `pandas` — aggregation and report generation
- n8n — email triage orchestration
- Groq API — email classification LLM

---

## Research

Ongoing competitor analysis:

| Account | Videos | Top View | Notes |
|---------|--------|----------|-------|
| @chrisorb | 1,337 | 10.5M | Ashwagandha/Goli promo, stat-hook heavy |
| @morphcreation | — | — | Ecommerce revoked by TikTok for misleading efficacy claims; 4 public videos remain |

Inconsistent TikTok enforcement across accounts running identical supplement content. Lesson: content guardrails are non-negotiable regardless of what competitors appear to get away with.
