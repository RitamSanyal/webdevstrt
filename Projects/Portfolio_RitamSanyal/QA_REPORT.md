# QA Report: Portfolio of Ritam Sanyal

## Status after fixes

- Fixed and verified locally: C1, H1, H2, H3, M1, L1.
- M2 was a false finding and has been removed. The subtitle text is already in index.html:58, so it is visible without JS.
- Not yet deployed. Re-test on the live site after deploy.

Scope: index.html, script.js, styles.css, vercel.json, _headers, and the live behaviour of the page in a headless browser served with the same security headers as production.

## How this was tested

Before fixes:
- Served the site locally on 127.0.0.1 with the headers from vercel.json applied, then loaded it in a real browser.
- Checked console and runtime errors: none on load, none after opening the certificate modal, none after an invalid form submission.
- Opened a certificate in the modal (desktop width) and inspected the iframe and a screenshot. The panel was blank.
- Filtered projects (ML / AI): hides the Web App card correctly.
- Checked all 8 nav anchors resolve to real section IDs.
- Submitted the contact form with an invalid email: validation path reached.
- Confirmed the PDF response headers with curl.
- `.env` is git-ignored and not tracked. Its contents were not read or printed.

After fixes:
- PDF responses now send SAMEORIGIN and the frame-friendly CSP. HTML still sends DENY.
- The certificate renders in the modal. Confirmed with a screenshot showing the Coursera certificate and the PDF toolbar.
- Enter on a focused card opens the viewer. Escape closes it and returns focus to the card.
- 15 clone cards are hidden from focus and assistive tech.
- With scripts disabled, the About section stays visible (opacity 1).
- No console errors on load or during the tested interactions.

Not tested: mobile hamburger menu on a real small viewport, screen readers, Firefox/Safari, touch behaviour on a real device, and a real Web3Forms submission (that would send an actual email).

## Critical

### C1. Certificate and degree PDFs do not display in the modal (FIXED)

Cause: every /assets/*.pdf response carried `X-Frame-Options: DENY`, and the CSP set `frame-ancestors 'none'`.

Fix applied: vercel.json and _headers have a `/assets/*.pdf` rule with `X-Frame-Options: SAMEORIGIN` and `frame-ancestors 'self'`. All other paths keep DENY.

Verify on the live site:

    curl -sI https://<your-domain>/assets/RITAM-SANYAL-Resume.pdf | grep -i 'x-frame\|frame-ancestors'

Then reopen a certificate in the browser.

## High

### H1. Certificate cards not keyboard accessible (FIXED)

Cards now have role="button", tabindex="0", and an aria-label. Enter and Space activate them. The cloned copies are aria-hidden with tabindex="-1".

### H2. Certificate modal lacked dialog semantics and focus management (FIXED)

- The modal has role="dialog", aria-modal="true", and aria-labelledby.
- The close control is a real button with an aria-label.
- Focus moves to the close button on open, stays inside the dialog, and returns to the trigger on close.
- Added an "Open in new tab" link in the modal header as a fallback.

### H3. Infinite certificate track fights touch scrolling (FIXED)

The track pauses while a finger is on the wrapper (touchstart/touchend/touchcancel).

## Medium

### M1. Scroll reveal hides content if JavaScript fails (FIXED)

A new js-enabled.js in the head adds a `js` class to the root element. The hidden state now applies only under `.js .reveal`. Verified with scripts disabled.

### M3. Duplicate headers config (NOT CHANGED)

`_headers` is Netlify's format and is ignored by Vercel. It is kept in sync with vercel.json for now. Decide whether to keep one of them.

### M4. Hero and experience content (NOT CHANGED, needs your input)

- The hero cycles through "Junior Software Developer" and "Full Stack Web Developer". Confirm both titles are the ones you want.
- "Delivered assigned tasks on time in an SDE-1 role" for an intern position reads oddly. Check it against the offer or experience letter.

### M5. Mobile menu not verified

The hamburger menu, slide-in panel, and body scroll lock were not tested. Test at 375px width.

## Low

### L1. Redundant code in certificate open path (FIXED)

Removed the no-op `newWin.opener = null` line. The `noopener,noreferrer` features already handle this.

### L2. Web3Forms access key is in the HTML

Acceptable: Web3Forms keys are designed to be public. Consider enabling domain restriction in the Web3Forms dashboard.

### L3. Honeypot is client-side only

Fine for this site, but do not rely on it alone. Web3Forms applies its own spam filtering.

### L4. Cooldown is session-only

The 60-second cooldown uses sessionStorage, so reloading resets it. This is a UX nudge, not abuse protection.

## Passed checks

- No console or uncaught errors on load or during the tested interactions.
- All 8 nav anchors match section IDs.
- Project filter shows and hides cards correctly.
- Contact form rejects an invalid email before sending.
- Certificate path validation in script.js blocks non-assets paths.
- Font Awesome is loaded with SRI and crossorigin.
- Global security headers present: X-Content-Type-Options, Referrer-Policy, HSTS, COOP, Permissions-Policy.
- Modal closes on backdrop click and on Escape (Escape now returns focus to the trigger).
