# SteadyState Commerce — Marketing & Ads Handoff

Comprehensive documentation of everything done on SteadyState Commerce's Google Ads, Google Search Console (organic SEO), and contact-form spam protection — current as of **2026-05-18**.

## What this repo is

A standalone reference for taking over and continuing the SSC paid-ads + organic SEO program. Includes:

- All Google Ads campaign settings, negatives, themes, conversion tracking
- Google Search Console performance + opportunity analysis
- Form spam protection architecture (frontend + Base44 backend)
- Full chronological timeline of every change
- Current state snapshot + open roadmap
- Access guide (which account logs in where)

## Quick orientation

- **Company:** SteadyState Commerce (SSC) — B2B e-commerce supply chain operations for Amazon FBA sellers (also Walmart, Shopify)
- **Website:** https://steadystatecommerce.com
- **Built on:** Base44 platform (handles auth, DB, entities, cloud functions)
- **Frontend repo:** Separate (Base44 deploys from a GitHub main branch into production)
- **Google Ads account:** 235-508-8893 (under `info@steadystatecommerce.com`)
- **GA4 property:** G-9K1NPQ8927 (linked to Google Ads)
- **Search Console property:** `sc-domain:steadystatecommerce.com` (under `davids.steadystate@gmail.com`)

## File index

| File | What it covers |
|---|---|
| [01-google-ads.md](./01-google-ads.md) | Campaign settings, all 38 negatives, 26 themes, asset group, bid strategy |
| [02-google-search-console.md](./02-google-search-console.md) | Organic performance, top queries, URL casing, pending issues |
| [03-form-spam-protection.md](./03-form-spam-protection.md) | Honeypot + email validation architecture, file diffs, verification |
| [04-timeline.md](./04-timeline.md) | Chronological history of every change |
| [05-current-state.md](./05-current-state.md) | Snapshot as of 2026-05-18 — settings, status, metrics |
| [06-roadmap.md](./06-roadmap.md) | Pending items, weekly review process, decision points |
| [07-access-guide.md](./07-access-guide.md) | Which account to log into where |

## Reading order for someone taking this over

1. **README.md** (this file)
2. **05-current-state.md** — get the now-snapshot
3. **04-timeline.md** — get the why-it's-this-way
4. **01-google-ads.md** + **02-google-search-console.md** — the data
5. **03-form-spam-protection.md** — the spam-fix architecture (relevant if you'll touch the form/admin)
6. **06-roadmap.md** — what's next
7. **07-access-guide.md** — when you need to log in

## Status as of handoff (2026-05-18)

| System | Status |
|---|---|
| Google Ads campaign | Live, $7/day budget (lowered from $20 on 5/18 to cap waste while PMax relearns) |
| Negative keywords | 38 phrase-match negatives in place |
| Search themes | 26 (21 Amazon FBA + 5 Walmart) |
| Spam protection | Deployed and verified — honeypot, server-side email validation, qualify_lead gating |
| Real qualified leads to date | 0 (test week leads were all fake; spam fix went live 5/11–5/12) |
| Next checkpoint | Friday 2026-05-22 (weekly search-terms review) |

## Major open question for whoever takes this on

PMax has had 5 days of clean signal (since spam fix). Real conversions have not materialized yet. By ~June 1 we should decide:
- (a) Keep going at $7/day if conversions appear
- (b) Switch to Search-only campaign with exact-match keywords
- (c) Pause paid and focus 100% on FBA Calculator SEO push (biggest free opportunity — see `02-google-search-console.md`)
