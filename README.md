# donteburney.com

Personal site and client-intake page for Donte Burney. Static HTML/CSS/JS — no build
step, no server, no `.env`. Hosted on GitHub Pages from the `main` branch.

| | |
|---|---|
| Repo | `digitalartcrew/donte-burney` |
| Live URL | https://www.donteburney.com |
| Host | GitHub Pages, source = `main` branch, root (`/`) |
| Custom domain | `CNAME` file → `www.donteburney.com` |
| Deploy | `git push origin main` (Pages rebuilds in ~30–60s) |

---

## Current status

Infrastructure is **already live and verified**:

- Pages build status: `built`, source `main` / root
- DNS: `www` → `digitalartcrew.github.io`, apex → the four GitHub Pages A records
- HTTPS certificate approved (covers apex + www), **HTTPS enforced**
- `https://www.donteburney.com` returns `200`

So "deploying" is done — this is about **switching the site from demo mode to
operating mode**. The inquiry form and the legal pages are now finished (steps 1 and
3 below). **One thing is still blocking a fully operating site: the booking URL in
step 2 is empty, so no client can book or pay.** Analytics (step 4) is genuinely
optional.

Until the booking URL is set, that CTA degrades to an honest "not switched on yet"
notice rather than a broken link, so the site is safe to leave as it is.

---

## Go-live checklist

### 1. Wire the inquiry form to a backend — ✅ **done**

Live endpoint: `https://formspree.io/f/xzegvwor` (`index.html:1916`). Because the
`YOUR_FORM_ID` sentinel is gone, the page no longer uses the `mailto:` fallback — it
does a real `fetch()` POST with a loading state, success panel, and an error message
that falls back to email.

**Fields the backend receives:** `first_name`, `last_name`, `email`, `phone`,
`company`, project details, budget, plus hidden metadata — `inquiry_id`,
`submitted_at`, `page_url`, `referrer`, `utm_source/medium/campaign/term/content`,
`selected_package`, `submission_intent`, `inquiry_status`. A honeypot field
(`_gotcha`) filters spam — leave it in place.

Formspree's free tier caps at 50 submissions/month. Confirm the destination address
on the Formspree dashboard is `admin@aimylife.org`, and that you completed their
verification email on the first submission.

---

### 2. Turn on booking + payment — ⚠️ **still outstanding**

`googleCalendarBookingUrl` at **`index.html:2457`** is still an empty string, so the
"Choose a time & pay" CTA and the inline scheduler are hidden. Visitors currently see:
*"Online self-booking isn't switched on yet. Submit your project inquiry and I'll send
you a payment and scheduling link directly."*

That fallback is honest and safe, but **no one can book or pay until this is set.**

**Do this:**

1. In Google Calendar → **Create → Appointment schedule**. Duration 60 minutes, set
   your availability, and under **Booking form / Payments** connect Stripe with a
   **$150** fee. (Paid bookings require a Google Workspace plan that supports them —
   if your account can't take payment, use Calendly, Cal.com, or Square Appointments;
   any public booking URL works here.)
2. Publish the schedule and copy the public booking page URL.
3. Set it in `SITE_CONFIG`:

   ```js
   var SITE_CONFIG = {
     googleCalendarBookingUrl: 'https://calendar.app.google/YOUR_SCHEDULE_LINK',
     businessEmail: 'admin@aimylife.org',
     consultationPrice: '$150'
   };
   ```

   That one value activates the booking CTA, the inline scheduler embed, and the
   booking link on the post-submission success panel, and hides the "not switched on
   yet" notice.

**Configure the booking provider to match the published policy** (section 5 of
`consultation-policy.html`): 24-hour cancellation/reschedule window, and a
confirmation email carrying the Google Meet link.

`SITE_CONFIG` (`index.html:2456`) is this site's stand-in for an env file. It is
served to the browser in plain text — **public, non-secret values only**. Never put
an API key, Stripe secret, or webhook token here.

---

### 3. Legal pages — ✅ **published**

All three pages are finished and live-ready: draft banners removed, every
`[DECISION NEEDED]` and `[LAWYER REVIEW]` placeholder replaced with real clauses,
`robots` switched from `noindex` to `index, follow`, and all three added to
`sitemap.xml`.

**Policies now in force** — these are published commitments, so changing one means
editing the page *and* the matching FAQ answer in `index.html`:

| Policy | Position |
|---|---|
| IP ownership | Transfers to the client in full on payment in full; Donte retains pre-existing tools/libraries, licensed perpetually as embedded |
| Portfolio rights | May display completed work unless the client opts out in writing; nothing confidential or pre-launch |
| Consultation fee | Non-refundable; credited in full against any project started within 6 months |
| Reschedule / cancel | Free reschedule with 24h notice (twice); full refund if cancelled ≥24h ahead; no refund inside 24h or for no-shows |
| Review period | 10 business days after delivery; unlimited free correction rounds for in-scope defects; fresh 10 days after each correction |
| Scope changes | Written change request required; $150/hour or a fixed quote; in-scope fixes never charged |
| Warranty | 30 days after acceptance; otherwise "as is" |
| Liability cap | Total fees paid for that engagement; no consequential damages |
| Cancellation | 10 business days' written notice; client pays for completed requirements only |
| Milestones | Projects over $25,000 split into milestones, invoiced on acceptance |
| Third-party costs | Client holds all accounts directly; pass-through at cost only with prior written approval |
| Payment terms | Net 14; ACH / card / Zelle; 1.5%/month late interest |
| Data retention | 3 years from last contact; 7 years for engagement and tax records |
| Privacy rights | Access, correct, delete, port, object, withdraw consent — granted to everyone regardless of jurisdiction, 30-day response |
| Governing law | State of Hawaii; courts in Honolulu; 30-day good-faith resolution period first |

**Honest limitation:** these pages are carefully drafted plain-language terms using
conservative, widely-used wording — they are **not** attorney-reviewed, and no
document can make itself enforceable. The privacy rights section deliberately grants
every right to everyone rather than determining whether GDPR or CCPA applies to you,
which is the usual way to stay on the right side of both without a jurisdictional
analysis. If a single engagement ever gets large enough that losing a dispute would
genuinely hurt, that is the moment to have a lawyer look at sections 11–14 of
`terms.html` — not a reason to delay launching.

**"Last updated" dates are now pinned** to `December 16, 2026` in the markup. They
used to be generated with `new Date()`, which re-stamped them to the current day on
every page view — misleading on a legal document. Update them by hand when you change
a policy.

---

### 4. Analytics — optional

The page already emits tracking events through a `track()` helper
(`index.html:2464`) that **no-ops safely when no analytics tool is present**. Events:
`service-card`, `pricing-card`, `cta`, `booking-open`, `portfolio-link`,
`experience-link`, `social-link`, `email-click`, `project_inquiry_started`,
`project_inquiry_completed`. Only non-identifying metadata is sent — never names,
emails, phones, or free-text project details.

To switch it on, uncomment one of the two blocks in the commented-out ANALYTICS
section (`index.html:159–189`) and replace `G-XXXXXXXXXX` (GA4) or `GTM-XXXXXXX`
(Tag Manager) with your real ID. If you use GTM, also paste its companion
`<noscript>` iframe immediately after `<body>`.

**If you enable analytics, you must update the privacy policy.** `privacy.html:90`
currently states that no analytics is enabled and promises the policy will name the
provider *before* it goes live. Edit that bullet in the same commit that switches
analytics on, and bump the "Last updated" date.

---

### 5. Deploy

```bash
git add -A
git commit -m "Go live: form backend, booking URL, published legal pages"
git push origin main
```

GitHub Pages rebuilds automatically from `main`. Allow 30–60 seconds, then hard-reload
(`Cmd+Shift+R`) — the HTML is served with a short cache but browsers hold onto it.

Check the build if something looks stale:

```bash
gh api repos/digitalartcrew/donte-burney/pages/builds/latest --jq '.status, .error.message'
```

Do **not** delete the `CNAME` file — removing it drops the custom domain and GitHub
Pages reverts to `digitalartcrew.github.io/donte-burney`.

---

## Post-deploy verification

Run through this on a phone and a desktop browser:

- [ ] `https://www.donteburney.com` loads over HTTPS; `http://` and the apex
      `donteburney.com` both redirect to `https://www.`
- [ ] Submit the inquiry form end to end → success panel appears → **the email
      actually lands in your inbox**
- [ ] Submit with JS-visible errors (blank required fields) → inline validation blocks it
- [ ] "Choose a time & pay" opens the booking page; the inline scheduler embed renders
- [ ] Complete one real test booking and confirm the $150 charge and the Google Meet
      link in the confirmation (refund yourself afterward)
- [ ] Footer links to `resume.html`, `privacy.html`, `terms.html`,
      `consultation-policy.html` all resolve
- [ ] All three legal pages show "Last updated: December 16, 2026" and no draft banner
- [ ] The FAQ answers on IP ownership, the consultation credit, third-party accounts
      and change-request pricing match what the legal pages say
- [ ] `admin@aimylife.org` is the only email shown anywhere on the site
- [ ] `https://www.donteburney.com/sitemap.xml` and `/robots.txt` load
- [ ] Paste the URL into iMessage/LinkedIn — the preview card shows the title,
      description, and `img/dontesmile.jpeg`
- [ ] Open DevTools console — no errors

Then submit the sitemap in [Google Search Console](https://search.google.com/search-console)
for the `www.donteburney.com` property and request indexing of `/`.

---

## Local preview

No build step. Either open `index.html` directly, or serve it so relative paths and
the sitemap behave like production:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## Optional hardening (not blocking launch)

- **Tailwind build.** The page loads the Tailwind Play CDN (`index.html:199`), which
  is convenient but ships a large bundle and can flash unstyled content. For a
  production build:
  ```bash
  npx tailwindcss -i ./src/input.css -o ./dist/site.css --minify
  ```
  then replace that `<script>` with `<link rel="stylesheet" href="dist/site.css">`.
- **Custom 404.** Pages currently has no `custom_404`. Add a `404.html` at the repo
  root and it's picked up automatically.
- **Image weight.** `img/` holds full-size `.JPG`/`.HEIC` originals. Convert the ones
  the page actually uses to WebP and resize to their display size — this is the
  single biggest remaining performance win.
- **Backups.** Formspree's free tier caps at 50 submissions/month and keeps limited
  history. If volume grows, forward submissions into a spreadsheet or CRM.

---

## File map

```
index.html                  Main site — hero, services, pricing, 4-step inquiry form,
                            booking panel, SITE_CONFIG, all page JS (single file)
resume.html                 Full resume
privacy.html                Privacy policy          published, indexed
terms.html                  Terms of service        published, indexed
consultation-policy.html    Consultation & refund   published, indexed
styles.css                  Styles for the legacy scroll sections
app.js                      Horizontal sticky-scroll behavior
sitemap.xml                 All five indexed URLs
robots.txt                  Allow all + sitemap pointer
CNAME                       www.donteburney.com — required by GitHub Pages
img/                        Photos, certificates, favicon, OG image
```

## Quick reference — the three values to change

| What | File:line | Status |
|---|---|---|
| Form endpoint | `index.html:1916` | ✅ `https://formspree.io/f/xzegvwor` |
| Contact email | `index.html:2458` | ✅ `admin@aimylife.org` (matches all visible links) |
| Legal pages | `privacy` / `terms` / `consultation-policy` | ✅ published and indexed |
| **Booking URL** | **`index.html:2457`** | ⚠️ **still `''` — nobody can book or pay** |
| Analytics ID | `index.html:175` / `189` | optional, still commented out |
