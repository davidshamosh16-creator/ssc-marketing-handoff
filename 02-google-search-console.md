# Google Search Console — Organic SEO State

## Property

| Field | Value |
|---|---|
| Property type | Domain (sc-domain) |
| Resource ID | `sc-domain:steadystatecommerce.com` |
| Account | `davids.steadystate@gmail.com` (NOT info@..., NOT David's personal Gmail) |
| GSC URL | `https://search.google.com/u/2/search-console/performance/search-analytics?resource_id=sc-domain%3Asteadystatecommerce.com` |

## 3-month performance snapshot (as of 2026-05-12 audit)

| Metric | Value |
|---|---|
| Total clicks | 18 |
| Total impressions | 885 |
| Average CTR | 2% |
| **Average position** | **28.3 (page 3 of Google)** |

## Top 30 organic queries

**29 out of 30 are FBA Calculator variants. 1 is the founder's name.** This is the most important finding in this entire repo for organic SEO strategy.

| Query | Impressions | Avg position |
|---|---|---|
| fba calculator | 96 | 61.8 (page 7) |
| amazon fba profit calculator | 56 | 50.2 (page 6) |
| fba roi calculator | 21 | 52.6 |
| amazon fba calculator | 17 | 51.1 |
| amazon roi calculator | 13 | 43.6 |
| fba fee calculator | 11 | 59.5 |
| fba fees calculator | 11 | 65.2 |
| fba calculator usa | 10 | 50.5 |
| fba by amazon calculator | 10 | 52.6 |
| fba profit calculator | 9 | 56.9 |
| calculator fba | 7 | 56.4 |
| amazon fba calculator usa | 6 | 39.2 |
| **david shamosh** | **5** | **5.2 (page 1!)** |
| calculate fba fees | 5 | 70.8 |
| amazon fba calculator us | 4 | 37.2 |
| fba calculator amazon us | 4 | 38.8 |
| fba amazon calculator | 4 | 47.0 |
| fba calculator amazon | 4 | 48.5 |
| amazon profit calculator fba | 4 | 52.5 |
| fba calculator us | 4 | 53.0 |
| fba estimator | 4 | 58.5 |
| fba cost calculator | 4 | 63.2 |
| fba calc | 4 | 75.2 |
| amazon fba profit margin calculator | 4 | 78.0 |
| amazon calculator fba | 3 | 44.3 |
| amazon fba profit | 3 | 44.7 |
| amazon fba fulfillment calculator | 3 | 45.3 |
| amazon fba cost calculator | 3 | 48.7 |
| amazon fba fee calculator | 3 | 53.7 |
| amazon fba fees calculator | 3 | 57.0 |

## The big opportunity

Google considers your `/FbaCalculator` page **relevant** for all these queries (you're being shown 885 times in 3 months). The problem is **ranking position 50-78** — virtually invisible to users (most click results in positions 1-10).

**If `/FbaCalculator` improved to position 10:**
- "fba calculator" alone (96 impressions/3mo) at 10x CTR for top vs bottom = +30-50 clicks
- Compounded across 30 variants = potentially 3-5x organic traffic increase
- And this is FREE — no ad spend

## Indexed URL canonical casing

**Critical:** Google has indexed your site with specific mixed-case URLs. When inspecting / requesting re-indexing in GSC, use these exact URLs:

| Use this URL | NOT this |
|---|---|
| `https://steadystatecommerce.com/` | – |
| `https://steadystatecommerce.com/Services` | /services |
| `https://steadystatecommerce.com/Process` | /process |
| **`https://steadystatecommerce.com/FbaCalculator`** | **`/FBACalculator` (returns "URL is not on Google")** |
| `https://steadystatecommerce.com/Contact` | /contact |

The React router renders content for both casings, but Google's index only knows the mixed-case form.

## Pending GSC issues

| Issue | Status |
|---|---|
| 1 unused verification token warning | Open — to be resolved |
| FBA Calculator SEO push | Open — biggest organic opportunity (see below) |
| URL casing fix `/FBACalculator` → `/FbaCalculator` | Open — either 301 redirect server-side OR update internal links throughout site |

## Recommended SEO strategy — FBA Calculator focus

Based on the data, the highest-ROI move is improving the `/FbaCalculator` page's ranking:

### Page content improvements
- Add comprehensive FAQ section (answer 10-20 common FBA fee questions)
- Add detailed how-it-works section
- Add example calculations with screenshots
- Add comparison with Amazon's own FBA calculator
- Aim for 1500+ words of authoritative, calculator-related content

### Technical SEO
- Add **FAQ schema** (JSON-LD structured data) — enables rich snippets in search
- Add **Calculator/Tool schema**
- Improve page load speed (calculator should be Core Web Vitals clean)
- Internal links from Home page and Services page → /FbaCalculator (boost authority)

### Off-page
- Outreach to Amazon FBA blogs/newsletters for backlinks
- Submit to FBA tool directories
- Reddit r/FulfillmentByAmazon helpful comment + link (organic, not spam)

### URL hygiene
- Implement 301 redirect: `/FBACalculator` → `/FbaCalculator` (or update internal links to mixed-case canonical)
- Request re-indexing of `/FbaCalculator` after any major content changes

## Brand search opportunity (smaller)

`david shamosh` query — 5 impressions at position 5.2 on page 1. Real people searching the founder's name and (presumably) seeing LinkedIn / Twitter above the SSC site. Smaller volume but worth nailing eventually:
- Improve `/About` page to rank for the founder's name
- Schema.org Person + Organization markup
- Cross-link from social profiles to /About
