# Current State Snapshot — 2026-05-18

## Google Ads

| Setting | Value |
|---|---|
| Account | 235-508-8893 |
| Campaign | Ecommerce Operations Help (ID 23755245274) |
| Type | Performance Max |
| Status | Enabled, Eligible |
| **Budget** | **$7.00/day** |
| Bid strategy | Maximize Conversions |
| Geo | United States |
| Languages | English |
| Devices | All |
| Optimization score | 94.9% |
| Ad strength | Average |

### Counts
- Negative keywords: **38** (phrase-match, campaign level)
- Search themes: **26** (21 Amazon FBA + 5 Walmart)
- Sitelinks: 6
- Headlines: 11
- Descriptions: 4
- Images: 6 + 1 logo
- Videos: 1 vertical (horizontal + square outstanding)

### Outstanding asset gaps (to reach Excellent ad strength)
- 2 horizontal images
- 3 square images
- 2 vertical (4:5) images
- 1 horizontal video
- 1 square video

## Conversion tracking

| Item | Status |
|---|---|
| GA4 property G-9K1NPQ8927 | Linked to Ads ✅ |
| `qualify_lead` event | Live, imported as Conversion Action ✅ |
| Server-side gating on `flagged` | Working (verified 2026-05-12) ✅ |

## Form spam protection (steadystatecommerce.com/Contact)

| Layer | Status |
|---|---|
| Hidden honeypot field | Live in production ✅ |
| Server-side typo'd email detection | Live (in `submitContactForm`) ✅ |
| Server-side disposable email blocklist | Live ✅ |
| Auto-generated name detection (Base44 bonus) | Live ✅ |
| `qualify_lead` event suppression for flagged | Verified ✅ |
| Admin dashboard "Flagged — Needs Review" section | Live ✅ |

## CRM state (as of 2026-05-18)

| Section | Count | Contents |
|---|---|---|
| Important Leads | 0 | (empty) |
| New Submissions | 0 | (empty) |
| Processed Leads | 0 | (empty) |
| Flagged — Needs Review | 0 | (hidden — empty) |
| Closed / Not Moving Forward | 4 | L-1000 Elena, L-1001 LOREN HETER, L-1002 tyu7jy, L-1003 Margaret Sartee (all test-week fake leads, archived not deleted) |

**Net new real leads since spam fix (May 11): 0**

## Performance — last 7 days (May 11-17)

| Metric | Value |
|---|---|
| Spend | $144.22 |
| Impressions | 4,662 |
| Clicks | 59 |
| CTR | 1.27% |
| Avg CPC | $2.44 |
| Conversions | 1 (phantom — was David's own May 11 test) |
| Real qualified leads | 0 |

## Performance — lifetime (since launch April 13)

| Metric | Value |
|---|---|
| Total spend | ~$308 ($163 test week + $144 post-fix week + small residual) |
| Total real qualified leads | **0** |

## Organic SEO — last 3 months

| Metric | Value |
|---|---|
| Total impressions | 885 |
| Total clicks | 18 |
| Average CTR | 2% |
| Average position | 28.3 (page 3) |
| Top query dominance | 29 of top 30 queries are FBA Calculator variants |

## Active monitoring cadence

| Cadence | Action |
|---|---|
| **Every Friday** | 5-min review: pull search terms (Last 7 days), check Flagged + New sections in CRM, add negatives surgically |
| Daily (passive) | Watch optimization score, watch for new flagged leads |
| Monthly | Review GSC organic data, audit ad strength gaps, decide on budget changes |
