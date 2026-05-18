# Access Guide — Where Things Live

**This file has no credentials.** It documents which accounts to log into for each system. Get passwords from David directly.

## Account → System map

| Google account | What it owns |
|---|---|
| `info@steadystatecommerce.com` | Google Ads (235-508-8893), Base44 admin (steadystatecommerce.com/AdminDashboard) |
| `davids.steadystate@gmail.com` | Google Search Console (sc-domain:steadystatecommerce.com), GA4 |
| `davidshamosh16@gmail.com` (David's personal) | NOT used for SSC business systems |

When the browser bounces around between accounts, watch the `authuser=` parameter in the URL — `authuser=0` is the first-signed-in Google account, `authuser=1` is the second, etc.

## URLs

### Google Ads
- Account home: https://ads.google.com/aw/overview?ocid=8162392974
- Campaign: https://ads.google.com/aw/campaigns?ocid=8162392974
- Negative keywords: https://ads.google.com/aw/keywords/negative?campaignId=23755245274&ocid=8162392974
- Search terms report: https://ads.google.com/aw/keywords/searchterms?campaignId=23755245274&ocid=8162392974
- Asset Group 1 details: https://ads.google.com/aw/unifiedassetreport/pmaxassetdetails?campaignId=23755245274&assetGroupId=6700024451&ocid=8162392974
- Asset Group signals editor: open Asset Group 1 (Summary view) → click edit pencil next to "Signals" panel

### Google Search Console
- Performance report: https://search.google.com/u/2/search-console/performance/search-analytics?resource_id=sc-domain%3Asteadystatecommerce.com
- URL inspection: https://search.google.com/u/2/search-console/inspect?resource_id=sc-domain%3Asteadystatecommerce.com

### Google Analytics 4
- Property: `G-9K1NPQ8927`
- Account: `389363231`
- Property numeric: `530583057`
- Reports: https://analytics.google.com/analytics/web/#/a389363231p530583057/reports/dashboard
- DebugView: https://analytics.google.com/analytics/web/#/a389363231p530583057/admin/debugview

### Base44 / SteadyState admin
- Public site: https://steadystatecommerce.com
- Admin login: https://steadystatecommerce.com/AdminLoginV2
- Admin dashboard (after login): https://steadystatecommerce.com/AdminDashboard
- Admin hub (private tool launcher): https://steadystatecommerce.com/AdminHub
- Brand Kit (private): https://steadystatecommerce.com/BrandKit

### YouTube
- Channel: David Shamosh
- Campaign Short: https://www.youtube.com/shorts/YpZP82ItIMY
- YouTube Studio: https://studio.youtube.com

## Useful workarounds

### Google Ads desktop save-stuck issue

When the Google Ads desktop UI silently fails to save changes (asset group dialogs after a 2FA "Confirm it's you" challenge), the workaround is to **complete the save via the Google Ads mobile app** on the same account. Mobile uses a separate session token that doesn't carry the broken auth state.

This pattern was confirmed twice — sitelink attachment 2026-05-04 and video attachment 2026-05-07.

### Custom date range in Google Ads reports

Default reports show Last 30 days. To set custom range:
1. Click the date picker (top right of report)
2. Click "Custom" tab
3. Type dates in the Start date / End date inputs (format: `M/D/YYYY`)
4. Click Apply

## Frontend codebase

The site frontend lives in a separate Git repository (`Steadystate-Commerce-v2`). Base44 deploys from a designated branch into production. Changes to spam protection live in:

- `src/utils/emailValidation.js`
- `src/pages/Contact.jsx`
- `src/pages/AdminDashboard.jsx`
- `src/components/admin/AdminOptions.jsx`
- `src/components/admin/LeadsTableGroup.jsx`
- `src/components/admin/LeadRow.jsx`

Base44 owns:
- `Lead` entity schema (and other entities)
- All cloud functions, including `submitContactForm` and `sendLeadNotification`
- Auth flow (`AdminLoginV2` page authenticates via Google OAuth → Base44 backend)
- Production deployment pipeline

Frontend deploys may require manual sync from Base44 (per memory: Base44 deploys from a GitHub main branch; sometimes needs a kick).

## Related Google Sheets

- **DEMO Dashboard** — inventory planning workbook (separate workstream)
- **SEO Tracker** — manual SEO progress sheet

Sheet IDs are in David's bookmarks; ask if needed.

## Reaching the founder

- David Shamosh — `info@steadystatecommerce.com` (business) or his personal channels.
- Partner takeover initiated 2026-05-18 — you (Edward) get the keys via this repo.
