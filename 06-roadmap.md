# Roadmap — What's Next

## 🔴 Active monitoring (start now, recur weekly)

### Friday weekly review (5 minutes)

Every Friday at a consistent time:

1. **Search terms report** — Ads → Insights and reports → Search terms (date range: Last 7 days)
   - Sort by Cost descending
   - Top 10 — any that don't fit your customer? Add as phrase-match negative
   - Look for new patterns (PMax shifts targeting over time)
2. **CRM check** — admin dashboard
   - Flagged section: review each one. Real customer typo? Move to New Submissions. Spam? Trash.
   - New Submissions: real prospect? Contact within 24h
3. **Conversion check** — Google Ads campaign view
   - Did real conversions happen? At what cost?

## 🟡 Decisions coming up

### ~2026-06-01 — Budget direction call

By this date you'll have ~2 weeks of clean data at $7/day. Three paths:

| Path | When to choose |
|---|---|
| **Keep $7/day** | Real conversions appearing, just slowly |
| **Scale back to $20-40/day** | Real conversions at reasonable cost ($50-100 each) |
| **Switch to Search-only campaign** | PMax still bringing junk after 2 weeks of clean signal — use exact-match keywords like `[amazon fba consultant]` for tight control |
| **Pause paid, focus on SEO** | Concluded paid ads aren't the right channel right now |

### ~2026-07-01 — Asset strength sprint (if scaling)

If choosing to scale back up, first close ad-strength gaps:
- 2 horizontal images
- 3 square images
- 2 vertical (4:5) images
- 1 horizontal video (variant of existing Short)
- 1 square video (variant of existing Short)

Excellent ad strength = ~6% more conversions per Google's own data.

## 🟢 Pending work items

### High-priority

1. **FBA Calculator SEO push** — biggest single opportunity in this entire program
   - 885 impressions/3mo at avg position 28-78 — Google says you're relevant, but you're ranking too low to capture clicks
   - 29 of top 30 organic queries are FBA Calculator variants
   - Strategy:
     - Add FAQ section to /FbaCalculator (10-20 common FBA fee questions)
     - Add detailed how-it-works section
     - Add example calculations with screenshots
     - Add 1500+ words of authoritative content
     - Add **FAQ schema** (JSON-LD) for rich snippets
     - Add internal links from Home and Services pages
     - Outreach for backlinks (FBA blogs, communities)
   - Likely 3-5x organic traffic increase if execution lands

2. **URL casing fix** `/FBACalculator` → `/FbaCalculator`
   - Google has only indexed mixed-case version
   - Either 301 redirect server-side OR update internal links throughout the site
   - Coordinate with Base44 if it's a routing-level change

3. **Resolve 1 unused verification token warning in Google Search Console**

### Medium-priority

4. **Add structured snippets + callout extensions to the campaign**
   - Quick win in Google Ads UI (~10 minutes)
   - Improves ad real estate / SERP appearance

5. **Time-based form check** (sub-2s submit = bot)
   - Records when form rendered + when submitted
   - If <2s elapsed → flag as bot (or silently reject)
   - Pure frontend change in `Contact.jsx`
   - Universal catch with near-zero false-positive risk

6. **Watch gibberish-name detection for false positives**
   - Base44 added this layer beyond original spec
   - Could falsely flag legitimate foreign names
   - If any real customer gets flagged for "Name appears auto-generated," dial back this check

### Lower-priority / parked

7. **Content/blog strategy** targeting long-tail Amazon FBA queries
   - "how to prevent Amazon stockouts"
   - "FBA inventory planning guide"
   - "when to reorder Amazon inventory"
   - Each post → drive organic traffic + link to /FbaCalculator and /Contact

8. **Remarketing audience** in Google Ads
   - Wait until ~1000 site visitors with `qualify_lead` data
   - Then build remarketing audience for warm prospect re-engagement

9. **Dedicated ad landing page**
   - Single CTA, social proof, no marketing-site navigation
   - Often 2-3x higher conversion rate than general homepage

10. **LinkedIn outreach build-out**
    - Per project scope, SSC wants outbound LinkedIn presence
    - Separate workstream from paid/organic

11. **Inventory dashboards**
    - Per project scope (DEMO Dashboard sheet exists)
    - Separate workstream

## 🚫 Things deliberately not done

- **reCAPTCHA on /Contact form** — David preferred to avoid Google API dependency risk that could block real customers. May revisit if spam volume becomes unmanageable.
- **Wholesale removal of "supply chain" themes** — David clarified those describe SSC's real services. Kept themes, relied on negatives to filter the bad-query side effects.
- **Aggressive broad-match negatives** — chose phrase-match consistently to avoid over-blocking real customers.

## Reference: stop-loss triggers (from original test-week framework)

These guided the May 4-10 test week decision-making and stay relevant:

| Day after launch | Trigger |
|---|---|
| Day 3 with 0 impressions | Diagnose immediately — something structurally wrong |
| Day 5 with impressions but 0 clicks | Review creative quality |
| Day 7 with clicks but 0 form fills | Diagnose landing page |
| Day 7+ with form fills but all spam | Form-level spam fix (which we did) |
