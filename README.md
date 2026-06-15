# MINY (minyvinyl.com) — Beachhead Workbook v2

A runnable HTML workbook that operationalizes the **Baylands + Voje + Solanki + Test Card** framework for MINY (minyvinyl.com) — "Digital Vinyl Collectibles | Own Your Music, Keep 100% Streaming Royalties." Fair-Play 2.0 anti-label partnership + phygital vinyl + Anchor Studio program.

Light theme. Substrate-agnostic. 6 sections, 4 candidates narrowed, 3 Test Cards, 3/6/12-month checkpoints. The framework is the same regardless of substrate; the substrate is what fills the cells.

This repo is a **product-specific deployment** of the generic template at `github.com/collectivewinca/beachhead-workbook-v2`. The structure is identical; only the substrate values are filled in for MINY.

## Live site

- **here.now:** `https://quartz-charm-brtb.here.now` (password: `Diamonds@12345`)

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | Workbook home — explains the framework, lists contents, links to the 3 beachhead pages, substrate coverage matrix |
| `beachhead-workbook.html` | **The empty template.** Copy this for any new product; fill in the cells. (Identical to the template repo.) |
| `assets/style.css` | Light-theme CSS — form cells, score tables, test cards, layer badges, page nav. (Identical to the template repo.) |
| `beachheads/miny-c1-independent-artists.html` | **Chosen beachhead.** Independent mid-career artists who own their masters + need $5K-$20K funding. 1-3 month cycle, "anti-label" positioning is the literal pitch. |
| `beachheads/miny-c2-artist-managers.html` | **Wedge (months 4-9).** Artist managers + indie A&R reps (UNIFIED, SENSE AM, WK Records, Def Jam, 5+ named via opencli). 1-3 month cycle, named substrate is the strongest of 4 candidates. |
| `beachheads/miny-c3-anchor-studios.html` | **Wedge (months 6-12).** Recording studios (Anchor Studio program). 6-12 month cycle, sticky once on board, cleanest defender landscape of all 4 candidates (no 14/15 UNSAFE). |

## The 4-layer framework

| Layer | Source | What it tests |
|---|---|---|
| **L1 Baylands** | Schart, 2020 (Aulet 12-cell + Moore 3 conditions) | "Is the beachhead real?" — 30+ brainstorm → 5-10 candidates → 12-cell matrix → Moore's 3 conditions |
| **L2 Voje proximity** | GTM Strategist, 2024 | "Can we dominate in 18 months?" — per-candidate proximity assertion |
| **L3 Solanki defender-loyalty** | Marketing Weekly, 2022 (HUL-Nihar case) | "Will the defender's brand loyalty kill us?" — 5-defender × 5-metric probe |
| **L4 Test Card** | Strategyzer, 2023 (4-step form) | "Can we falsify?" — per-week hypothesis-test-action-criteria |

## Substrate coverage for MINY

| Substrate | Source | Cells filled |
|---|---|---|
| **opencli X.com + LinkedIn** | cookie strategy, profile v9xxqvwd | Lead Customers (5+ named managers / A&R; 5+ named studio owners; 5+ named record store owners; LizemmyPOP's 4-paths indie-artist framework via X) |
| **minyvinyl.com + Google summary** | site meta tags + Google Search result synthesis (SPA, full text not directly scrapable) | Section 0 (product, stage), Fair-Play 2.0 mechanics (Cell 2/4), ICP hints (anti-label positioning) |
| **Market reports / industry context** | LizemmyPOP's 4-paths framework (independent → label services → distribution → major) | Market size (Cell 9), Competition context (Cell 10) |
| **Founder intuition** | the "anti-label" positioning + $5K cap + 2M stream reversion suggests active A&R-driven partner selection | Stage, runway estimate, channel hypotheses |

## Chosen beachhead, in one sentence

> **Independent mid-career artists who own their masters and need $5K-$20K in funding for the next release** is the beachhead: 1-3 month review cycle (Layer 2 cleanest of 4 candidates), "anti-label" positioning is the literal pitch, $5K cap + 100% royalties Day 0 + master reversion at 2M streams is the unique mechanism. C2 (managers / A&R) is wedge for months 4-9, C3 (Anchor Studios) is wedge for months 6-12.

## The 3 Test Cards (C1, next 6 weeks)

- **TC1:** Apply-form conversion test (200 indie artists → 50 complete submissions → 10 qualified) — target ≥ 50 complete, ≥ 10 qualified
- **TC2:** Instagram artist-takeover (3 design-partner artists × 14 days × 3 Stories) — target ≥ 100 visits, ≥ 25 submissions, ≥ 1 viral Story
- **TC3:** "Master-back" case study (1 design-partner artist who hit the 2M-stream reversion) — target ≥ 500 organic visits, ≥ 100 submissions, ≥ 10 new design-partner agreements

## 3-month checkpoint (C1)

5 success criteria: apply-form conversion ≥ 50/200, Instagram takeover reach ≥ 100 visits, master-back case study ≥ 100 submissions, defender probe depth maintained, ≥ 15 new design-partner artists in 90 days.

5 risks: A&R filtering is the bottleneck, EMPIRE/Believe launch a "no-master-surrender" tier, master-reversion mechanics become controversial, apply form has a leaky top-of-funnel (no-master filter), C2+C3 don't convert.

## How to reuse this for another product

1. Copy this repo (or use the template at `github.com/collectivewinca/beachhead-workbook-v2`).
2. Replace the 3 beachhead pages with `<product>-<candidate>.html` files for your product.
3. Update `index.html` to point at your new pages.
4. Re-run the substrate research for your product (opencli X + LinkedIn, site scrape, market reports).
5. Re-publish to here.now with a new slug.

## Hosting

The workbook is plain static HTML with one CSS file. It works in any static host (here.now, Vercel, GitHub Pages, S3, etc.). For password-gated distribution, set a password via the host's auth layer (here.now supports `PATCH /api/v1/publish/{slug}/metadata` with `{"password": "..."}`).

## License

MIT.
