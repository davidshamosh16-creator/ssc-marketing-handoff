# Form Spam Protection — Architecture & Implementation

## The problem (May 4-11, 2026)

During the Google Ads test week, 4 form submissions landed in the CRM:

| # | Lead | Date | Issue |
|---|---|---|---|
| L-1000 | Elena | May 4 | Spanish-only speaker, not target market |
| L-1001 | LOREN HETER (DVPO) | May 5 | Job-seeker, not buyer |
| L-1002 | tyu7jy | May 6 | Keyboard-mash name, `yjujyh@gmail.com` |
| L-1003 | Margaret Sartee | May 8 | Typo'd `ggmail.com` email |

Plus the email `ThSa3951@InboxOrigin.com` (InboxOrigin = known disposable email service).

**0 of 4 were real prospects.** All passed through because the form had **zero spam protection**.

Worse: each fake submission was firing `qualify_lead` to GA4 → counting as a conversion in Google Ads → training Performance Max to find more bot/junk-shaped audience.

## Design decision: quarantine, not reject

Two possible designs:

| Design | Behavior | Risk |
|---|---|---|
| **Reject** (rejected) | Bad pattern → no CRM entry at all | False positive = real customer silently blocked, never seen |
| **Quarantine** (chosen) | Bad pattern → saved to CRM with `flagged: true`, in separate "Flagged — Needs Review" section | David reviews and approves or trashes — never miss a real lead |

Reasoning: David's risk tolerance is "never lose a real customer." Quarantine puts the human in the loop. Trust filter for known-bad patterns; quarantine for maybe-bad.

## Two-layer architecture

### Layer 1: Honeypot (silent reject — zero false-positive risk)

A hidden `<input name="website">` is added to the form. Real users never see it or interact with it (off-screen, opacity 0, no tab focus, aria-hidden). Bots that parse the HTML fill every field they find — including the invisible one.

When the form submits:
- If `formData.website` has any value → silently abort, show fake "Request Received" success screen
- No Base44 entity is created. No notification. Bot thinks it succeeded → doesn't retry.

### Layer 2: Server-side email validation + flagging (in `submitContactForm` cloud function)

When honeypot passes (real user), the form submits to Base44's `submitContactForm` cloud function. The function:
1. Validates the email against a **typo'd-domain list** (`ggmail.com`, `gmial.com`, `hotmial.com`, etc.)
2. Validates the email against a **disposable-email blocklist** (`mailinator.com`, `inboxorigin.com`, `yopmail.com`, etc.)
3. (Bonus added by Base44) Checks for **auto-generated name patterns** (gibberish)
4. Sets `flagged: true` + `flag_reasons: [...]` on the Lead entity if any check fails
5. Creates the Lead entity with status `"Flagged"` (if flagged) or `"New Inquiry"` (if clean)
6. **Only fires `qualify_lead` to GA4 if `flagged === false`** — this is the critical PMax fix

## Files changed

### Frontend (in `Steadystate-Commerce-v2` repo)

| File | Change |
|---|---|
| `src/utils/emailValidation.js` (new) | Client-side mirror of typo + disposable detection. Exports `detectEmailTypo(email)`, `isDisposableEmail(email)`, `evaluateEmail(email)`. |
| `src/pages/Contact.jsx` | Added honeypot input (`name="website"`, off-screen styled). Added early-return in `handleSubmit` if honeypot has value. Calls Base44 `submitContactForm` cloud function with form data. |
| `src/components/admin/AdminOptions.jsx` | Added `"Flagged"` as first value in `OPTIONS.status` array. |
| `src/components/admin/LeadsTableGroup.jsx` | New `variant="flagged"` styling — orange-warning palette, Flag icon (lucide-react). |
| `src/components/admin/LeadRow.jsx` | Orange hover state when `variant === 'flagged'`. Status pill shows orange + flag icon when status is Flagged. Renders `flag_reasons[]` as chips below lead name. Falls back to showing email when company is empty (typical for spam). |
| `src/pages/AdminDashboard.jsx` | Grouping logic now extracts flagged leads into top group `"Flagged — Needs Review"`. Pass `variant="flagged"` to `LeadsTableGroup`. |

### Backend (Base44 cloud functions and entity schema)

| Item | Change |
|---|---|
| `Lead` entity schema | Added `flagged: boolean` (default false) and `flag_reasons: string[]` (default []) |
| `Lead` status enum | Accepts `"Flagged"` as valid value |
| Cloud function `submitContactForm` | Receives raw form data → validates email server-side → creates Lead entity with flagged + flag_reasons → conditionally fires `qualify_lead` GA4 event |

### Brainstorm artifacts (in `Steadystate-Commerce-v2/brainstorm/`)

- `admin-flagged-section-v1.html` — initial mockup of dashboard with Flagged section
- `admin-flagged-section-v2.html` — added collapsible sections (click header to hide/show)

## Verification (production, 2026-05-12)

Test results from Playwright submissions on live site:

| Test | Email | Honeypot | Expected | Actual |
|---|---|---|---|---|
| Honeypot bot | filled `website` field | filled | No API call | ✅ No `/entities/Lead` POST, no `/functions/submitContactForm` POST |
| Typo'd email | `test.typo@ggmail.com` | empty | Server returns `flagged: true` | ✅ `{success:true, flagged:true}` |
| Disposable email | `test.disposable@mailinator.com` | empty | `flagged: true` | ✅ `{success:true, flagged:true}` |
| Clean | `test+clean@steadystatecommerce.com` | empty | `flagged: false` | ✅ `{success:true, flagged:false}` |

Admin dashboard verified rendering:
- Orange "Flagged — Needs Review" section at top
- Reason chips below lead name ("Typo domain: ggmail.com (lik...", "Disposable email service: mai...", "Name appears auto-generate...")
- Clean lead in "New Submissions" (blue) section

### `qualify_lead` gating verified

Network analysis of Google Analytics `/g/collect` requests:

| Submission type | `en=qualify_lead` fired? |
|---|---|
| Clean submission | ✅ YES — two `collect` requests with `en=qualify_lead&ep.form_name=contact_cta` |
| Flagged submission | ✅ NO — only `page_view` and `scroll` events fired |

This is the critical Performance Max fix. Real customer form fills are reported as conversions to Google Ads. Bot/spam fills are silently dropped. PMax learns from quality, not quantity.

## Curated lists (in `src/utils/emailValidation.js`)

### Typo'd domains map (~20)

```js
const TYPO_DOMAIN_MAP = {
  'ggmail.com': 'gmail.com',
  'gmial.com': 'gmail.com',
  'gmai.com': 'gmail.com',
  'gnail.com': 'gmail.com',
  'gmali.com': 'gmail.com',
  'gmaill.com': 'gmail.com',
  'yhaoo.com': 'yahoo.com',
  'yaho.com': 'yahoo.com',
  'yahooo.com': 'yahoo.com',
  'hotmial.com': 'hotmail.com',
  'hotmai.com': 'hotmail.com',
  'hotmial.co': 'hotmail.com',
  'outlok.com': 'outlook.com',
  'outloo.com': 'outlook.com',
  'outllook.com': 'outlook.com',
  'aoo.com': 'aol.com',
  'aol.co': 'aol.com',
  'comcat.net': 'comcast.net',
  'icoud.com': 'icloud.com',
  'iclud.com': 'icloud.com',
};
```

### Disposable email services (~25)

```js
const DISPOSABLE_DOMAINS = new Set([
  'mailinator.com', 'mailinator.net',
  'inboxorigin.com',
  '10minutemail.com', '10minutemail.net',
  'guerrillamail.com', 'guerrillamail.net', 'guerrillamail.org',
  'tempmail.com', 'tempmail.net', 'temp-mail.org', 'temp-mail.io',
  'yopmail.com',
  'maildrop.cc',
  'throwawaymail.com', 'getairmail.com', 'mintemail.com',
  'sharklasers.com', 'fakeinbox.com',
  'trashmail.com', 'spamgourmet.com', 'dispostable.com',
  'mohmal.com', 'mailnesia.com', 'mytemp.email',
]);
```

### Deliberately NOT blocked

- `gomail.com` — real Vietnamese email service (could be legitimate Asian customer)
- `gmail.com`, `yahoo.com`, `hotmail.com`, etc. — real consumer providers (FBA sellers often use these for their business)

## Old fake leads — disposition

All 4 test-week leads (Elena, LOREN HETER, tyu7jy, Margaret Sartee) were moved to **Closed / Not Moving Forward** status on 2026-05-12 for record-keeping. They're not deleted, just out of the active pipeline.

## What happens to flagged leads going forward

David reviews the Flagged section in admin dashboard. Each lead shows the reason chips. He decides:
- **Real customer who typo'd email** → manually move to New Submissions, contact them
- **Spam** → trash via Delete button

Email notifications (`sendLeadNotification` cloud function) for flagged leads: behavior to confirm with Base44 — ideally either skipped or prefixed with 🚩 to keep inbox clean.

## Things to know if you need to update this protection

- **Honeypot is purely client-side.** Sophisticated bots that render the page can bypass. Server-side checks are the real defense.
- **Email validation lists are curated, not exhaustive.** Add new disposable domains as they appear. Run the weekly Friday review (see [06-roadmap.md](./06-roadmap.md)) to spot new patterns.
- **Don't add words to the disposable/typo list that could match real customers.** Examples deliberately kept out: `gomail.com`, `gmail.com`, generic words like `free` or `cheap`.
- **The frontend `emailValidation.js` is a mirror, not the source of truth.** Base44's server-side function is authoritative. Keep them in sync if you change one.
