# Timeline — Every Change in Chronological Order

## Pre-test setup

### 2026-04-13
- Campaign "Ecommerce Operations Help" published in Google Ads.

### 2026-04-28
- GA4 ↔ Google Ads link verified active.
- `qualify_lead` event configured as Key Event in GA4 (G-9K1NPQ8927).
- Two test contact form submissions submitted to verify tracking pipeline ("TEST - Claude Verification" and "TEST 2 - Claude Verification"). Both reached GA4 successfully.
- Audit results: 11 headlines (all Excellent), 2 long headlines, 4 descriptions, 21 search themes, 12 audience signals, 5 priority page meta tags optimized.
- Verified: `gtag('event', 'qualify_lead', ...)` was in production bundle (`index-DIX1phIg.js`).

## Test week launch

### 2026-04-30
- First impressions received by campaign.

### 2026-05-04 — Critical fixes before $20/day launch
- **Geo targeting fix:** Campaign was set to 40-mile radius around Brooklyn HQ — the single biggest reason for only 1 impression in 21 days. Changed to United States (country) via Campaign settings → Other settings → Locations.
- **Conversion action imported:** `qualify_lead` had never been imported into Google Ads as a conversion action (the missing piece blocking optimization). Imported via Tools → Conversions → New conversion action → GA4 import → SteadyState Commerce property → qualify_lead event with "Qualified lead" category.
- **Sitelinks expanded 4 → 6:** Added "About SteadyState" (links to /About) and "Marketplaces We Support" (links to /Marketplaces). All 6 attached to Asset Group 1.
  - Note: desktop save kept looping after 2FA challenge. Saved via Google Ads mobile app — documented as workaround pattern.
- **Budget:** $3.50/day → $20/day.
- Lead L-1000 (Elena) created — Spanish-only, not target market.

### 2026-05-05
- First conversion received by Google Ads.
- Lead L-1001 (LOREN HETER, DVPO) created — job seeker.

### 2026-05-06
- Lead L-1002 (tyu7jy, `yjujyh@gmail.com`) created — keyboard-mash name.

### 2026-05-07 — YouTube video attached
- YouTube Short uploaded to David Shamosh channel: `https://www.youtube.com/shorts/YpZP82ItIMY`.
  - Title: "Amazon FBA Operations Support | SteadyState Commerce"
  - 0:27 vertical, 5-slide slideshow
  - 965-char description with CTAs and 10 hashtags
  - 15 tags, 328/500 chars
  - Made-for-kids: No, Language: English, License: Standard, Public.
- Attached to Asset Group 1 in Google Ads. Desktop save loop again — saved via mobile app.
- Ad strength: Average. Optimization score: 94.2%.
- Notification: "Add horizontal and square videos to reach Excellent ad strength".

### 2026-05-08
- Lead L-1003 (Margaret Sartee, `sarteemargaret@ggmail.com`) created — typo'd Gmail domain.

## Test week verdict

### 2026-05-11 — Day 7 review
- **Diagnosis:** All 4 leads from test week were fake. $163.45 spent, 0 qualified leads.
- Search Terms report pulled: 309 search terms, top 10 were 90%+ warehouse-industry, not Amazon FBA.
- Wasted budget breakdown: `warehouse picking and packing` $17.34, `warehousing today` $22.99, `cirro e commerce tracking` $34.77, etc.
- Decision: keep campaign running, fix the form-level spam problem instead.

## Spam-fix sprint

### 2026-05-11 (continued)
- **Honeypot field added** to `/Contact` form (frontend change to `Contact.jsx`). Hidden `<input name="website">`. Early-return in `handleSubmit` if filled.
- **Email validation utility created** (`src/utils/emailValidation.js`) — typo + disposable detection.
- **Contact.jsx** updated to call email validation, set `flagged` + `flag_reasons` on Lead.
- **Admin dashboard** updated: `LeadsTableGroup` `variant="flagged"`, `LeadRow` reason chips, `AdminDashboard` groups flagged at top.
- **Spec** for Base44: `BASE44_HANDOFF_spam_protection.md` written and sent.
- Base44 deployed:
  - Lead schema additions (`flagged`, `flag_reasons`)
  - `submitContactForm` cloud function with server-side email validation
  - `qualify_lead` GA4 event gated on `flagged !== true`
  - Bonus: Base44 also added gibberish-name detection (not in original spec)
- Tested in production on May 11 evening (Playwright):
  - 4 tests: honeypot bot, typo'd email, disposable email, clean email — all behaved correctly
  - 3 test records created in CRM (typo, disposable, clean), 1 silently rejected by honeypot
  - GA4 confirmed: `qualify_lead` fires for clean, suppressed for flagged

### 2026-05-12 — Cleanup + negatives + Walmart themes
- Verified `qualify_lead` gating in production via Network tab analysis. Confirmed working.
- Deleted 5 test CRM records (TEST 2, 3, 4 + TEST DEBUG CLEAN + TEST DEBUG FLAGGED).
- David moved old 4 fake leads to "Closed / Not Moving Forward" status.
- Pulled May 4-10 Search Terms report → annotated as warehouse-industry contamination.
- **Added 22 negative keywords** in 6 categories (DIY/templates, comparisons, bargain, other-services, software shoppers, students) + 1 brand block (cirro). Total negatives: 13 → 35.
- **Added 5 Walmart positive search themes** to Asset Group 1. Total themes: 21 → 26.
- **Pulled Google Search Console** organic performance data (885 impressions / 3 months at avg position 28.3) — found that 29 of top 30 queries are FBA Calculator variants.

## Mid-recovery review

### 2026-05-15
- Quick check-in. Last 7 days: $164.46 spend, 2,110 impressions, 72 clicks, CTR 3.41% (down from inflated 6.48% — correct direction), 0 conversions.

### 2026-05-18 — Full review
- Last 7 days (May 11-17): $144.22 spent, 4,662 impressions, 59 clicks, CTR 1.27% (normal B2B rate), **1 conversion**.
- **Conversion mystery investigated:** GA4 events showed 3 qualify_lead events from 2 users, all on May 11. Determined these were David's own testing (TEST 4 - CLEAN + TEST DEBUG CLEAN, plus a duplicate fire from Playwright session reset). The Google Ads "1 conversion" was credited to one of these tests. **No real prospect converted.**
- Verdict: system is clean, nothing broke. Real prospects haven't started converting yet (5 days post-fix).
- Search terms May 11-17: old patterns 100% blocked. New leaks emerged: `warehouse service` (singular) $14.59, `pick pack ship` $5.77, `at logistic` $4.07.
- **Added 3 more negatives** (#36-38): `"warehouse service"`, `"pick pack ship"`, `"at logistic"`. Total negatives: 35 → 38.
- **Budget dropped $20/day → $7/day** to cap weekly waste at $49 (vs $140) while PMax relearns.
- Updated marketing roadmap memory.
- Created this handoff repo.

## Decision points coming up

- **Friday 2026-05-22** — first weekly review under the new process.
- **~2026-06-01** — Decision: if 0 real conversions after 2 weeks at $7/day, switch to Search-only campaign with exact-match keywords, OR pause paid and focus on FBA Calculator SEO push.
