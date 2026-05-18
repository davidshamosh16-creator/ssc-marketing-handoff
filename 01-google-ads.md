# Google Ads — Complete Settings & History

## Account

| Field | Value |
|---|---|
| Customer ID | `235-508-8893` |
| Account login | `info@steadystatecommerce.com` |
| Billing | Active |
| Currency | USD |
| Time zone | (GMT-04:00) Eastern Time |

## Campaign

| Field | Value |
|---|---|
| Name | Ecommerce Operations Help |
| ID | `23755245274` |
| Type | Performance Max (PMax) |
| Status | Enabled, Eligible |
| Current budget | **$7.00/day** (as of 2026-05-18, lowered from $20) |
| Bid strategy | Maximize Conversions |
| Languages | English |
| Devices | All |
| Geo targeting | United States (changed from 40-mile Brooklyn radius on 2026-05-04) |
| Optimization score | 94.9% |
| Ad strength | Average |

## Asset Group 1

| Field | Value |
|---|---|
| ID | `6700024451` |
| Final URL | https://steadystatecommerce.com/ |
| Audience persona ID | `346169249` (saved as `AssetGroupPersona_6700024451_2026-04-28T17:31:22.599494Z`) |

### Asset composition

- **Headlines:** 11 (all Excellent strength)
- **Long headlines:** 2
- **Descriptions:** 4
- **Images:** 6
- **Logos:** 1
- **Videos:** 1 (vertical YouTube Short — see below)
- **Sitelinks:** 6 (Our Services, Our Process, Free FBA Calculator, Schedule a Call, About SteadyState, Marketplaces We Support)
- **Calls:** 1 (campaign-level)

### Attached video

- **URL:** https://www.youtube.com/shorts/YpZP82ItIMY
- **Title:** "Amazon FBA Operations Support | SteadyState Commerce"
- **Length:** 0:27
- **Aspect ratio:** Vertical 9:16 (Short)
- **Channel:** David Shamosh
- **Status:** Public on YouTube; attached to asset group 2026-05-07
- **Outstanding:** Google wants additional horizontal + square versions to reach Excellent ad strength

## Search themes (26 active)

### Amazon FBA — 21 themes

1. supply chain planning
2. supply chain solutions
3. logistics and supply chain management
4. amazon fba inventory management
5. amazon fba consultant
6. supply chain inventory management
7. e-commerce logistics
8. replenishment planning in supply chain management
9. amazon fba operations
10. amazon fba supply chain help
11. amazon seller inventory planning
12. fba demand forecasting
13. ecommerce inventory management service
14. amazon fba logistics support
15. ecommerce operations outsourcing
16. amazon stockout prevention
17. amazon fba purchasing management
18. amazon fba replenishment
19. amazon private label operations
20. outsource amazon operations
21. amazon fba freight forwarding

### Walmart — 5 themes (added 2026-05-12)

22. walmart marketplace seller
23. walmart wfs operations
24. walmart marketplace inventory management
25. walmart seller logistics
26. walmart marketplace fulfillment

**Cap:** 50 per asset group. Currently at 26/50 — room to add Shopify or multi-channel themes if desired.

## Negative keywords (38 phrase-match, campaign level)

All entered as `"phrase"` format (phrase match — blocks any query containing the phrase as a token).

### Original batch (12) — added 2026-05-12 from test-week diagnosis

| # | Negative | Reason |
|---|---|---|
| 1 | "warehouse jobs" | Job seekers |
| 2 | "warehouse careers" | Career seekers |
| 3 | "warehousing today" | Industry news/info readers ($22.99 wasted test week) |
| 4 | "warehouse rental" | Real estate seekers |
| 5 | "warehouse picking and packing" | Worker-skill searches ($17.34 wasted test week) |
| 6 | "warehouse areas" | Layout/design ($4.49 wasted) |
| 7 | "in house warehouse" | Build-your-own ($2.96 wasted) |
| 8 | "warehouse logistics" | Generic industry ($6.48 wasted) |
| 9 | "warehousing services" | 3PL competitors ($6.93 wasted) |
| 10 | "inventory liquidation" | Liquidators (not our service) |
| 11 | "surplus inventory" | Surplus disposal |
| 12 | "warehouse software" | Software shoppers |

### Cirro brand block (1) — added 2026-05-12

13. "cirro" — Specific competitor brand search burning $34.77/2 clicks

### Category-level batch (22) — added 2026-05-12

#### A. DIY/templates (3)
14. "template"
15. "excel"
16. "spreadsheet"

#### B. Researchers/comparison shoppers (4)
17. "review"
18. "reviews"
19. "vs"
20. "comparison"

#### C. Bargain hunters (3)
21. "cheap"
22. "discount"
23. "coupon"

#### D. Other services SSC doesn't sell (5)
24. "tax"
25. "accountant"
26. "bookkeeping"
27. "product photography"
28. "copywriting"

#### E. Software/tool shoppers (3)
29. "app"
30. "chrome extension"
31. "plugin"

#### F. Students/learners (4)
32. "student"
33. "college"
34. "class"
35. "university"

### Leak patch (3) — added 2026-05-18 from week-2 diagnosis

36. "warehouse service" (singular — different from "warehousing services")
37. "pick pack ship"
38. "at logistic"

### Deliberately NOT blocked

Risk-flagged keywords kept open to protect real prospects:

| Keyword | Why kept open |
|---|---|
| `free` | Blocks the "Free FBA Calculator" sitelink searches |
| `dropshipping`, `wholesale`, `import` | Some FBA sellers mix models |
| `freight forwarder`, `customs broker` | Real customers might ask about these |
| `ppc`, `amazon ads`, `advertising`, `marketing` | SSC may add ad management as service line later |
| `seo`, `listing optimization` | Adjacent services SSC might offer |
| `manufacturing`, `factory`, `supplier` | Adjacent sourcing intent |

## Conversion tracking

| Item | Status |
|---|---|
| GA4 property | `G-9K1NPQ8927` |
| GA4 ↔ Google Ads link | Active |
| Imported conversion action | `qualify_lead` (category: Qualified lead) |
| Trigger source | Server-side via Base44 `submitContactForm` cloud function |
| Conditional firing | Only fires when `flagged !== true` on Lead entity |
| Verified working | 2026-05-12 — clean submits fire, flagged submits suppressed |

### How `qualify_lead` flows end-to-end

1. User submits /Contact form
2. Frontend (`Contact.jsx`) calls Base44 cloud function `submitContactForm`
3. Server validates email (typo'd domains, disposable services) and computes `flagged` boolean
4. Server creates Lead entity with `flagged` + `flag_reasons` fields
5. **If `flagged === false`:** server fires `qualify_lead` event to GA4 (and via GA4↔Ads link → counts as Google Ads conversion)
6. **If `flagged === true`:** `qualify_lead` is NOT fired (prevents PMax from training on spam)
7. Response: `{success: true, flagged: boolean}`

## Performance history

### Test week (May 4-10, 2026) — Pre-fix

| Metric | Value |
|---|---|
| Spend | $163.45 |
| Impressions | 1,451 |
| Clicks | 94 |
| CTR | 6.48% (inflated by bot clicks) |
| Avg CPC | $1.74 |
| Conversions | 2 (BOTH FAKE — see [03-form-spam-protection.md](./03-form-spam-protection.md)) |
| Qualified leads | **0** |

### Post-fix week (May 11-17, 2026)

| Metric | Value |
|---|---|
| Spend | $144.22 |
| Impressions | 4,662 (impressions UP 221% — better targeting + Walmart themes opening reach) |
| Clicks | 59 |
| CTR | 1.27% (collapsed to realistic B2B rate after bots gone) |
| Avg CPC | $2.44 |
| Conversions | 1 — **investigated, phantom from David's own May 11 testing** (not a real lead) |
| Qualified leads | **0** |

### Reading the post-fix numbers

The 80% CTR drop and 221% impression increase are **correct directions**. Pre-fix CTR was inflated by bots clicking everything. Post-fix the auction is showing the ad to more people who don't all click (normal). Higher CPC ($2.44 vs $1.74) reflects real competitive auction prices instead of cheap bot clicks.

The 0 real conversions is the concern. Either:
- Real prospects haven't found us yet (need more time for PMax to relearn — typically 2-3 weeks)
- The auction isn't reaching the right audience at all (consider Search-only campaign)
- Form-side issue we haven't seen yet (verified the system is clean as of 5/18)

## Audience signal

- **Persona name:** `AssetGroupPersona_6700024451_2026-04-28T17:31:22.599494Z`
- **Type:** "Your data" (first-party signal) + "Additional signals" (interest/demo)
- **Content:** ~12 audience signals saved (mix of Interests, detailed demographics)
- **Exact composition:** Not audited in detail — recommend reviewing before scaling budget back up
