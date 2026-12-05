# QA Report: Portfolio of Ritam Sanyal

Audit date: 2026-12-05 (IST). Previous audit state preserved in the Section 5 history and in the git log (last source commit 10323a2, 2026-10-27).

Scope: the static site in this directory (index.html, script.js, styles.css, js-enabled.js, vercel.json, _headers) and the live-behaviour checks run against a local static server.

Audit method: every finding in the previous version of this report was re-checked against the code. Runtime behaviour was exercised in a headless Chromium browser served from `python3 -m http.server` on 127.0.0.1. Header behaviour was checked by simulating Vercel's rule ordering against vercel.json. The live deployment was NOT tested in this audit.

Status of deployment: fixes from the previous round are committed in 10323a2 and 7784e0b. They are not yet confirmed on the live domain.

---

## Section 1 - Project Overview

Project name: Ritam Sanyal personal portfolio (static single-page site).

Technology stack:
- Plain HTML5, CSS3, and vanilla ES2015+ JavaScript. No framework, no bundler, no package.json, no build step.
- External resources: Google Fonts (Poppins), Font Awesome 6.4.0 from cdnjs with SRI, and the Web3Forms API (https://api.web3forms.com/submit) for the contact form.
- Hosting: Vercel (vercel.json is the active header config). _headers is a Netlify-format file that Vercel ignores (see M3).
- Node is used only to syntax-check JS. There is no test runner.

Architecture:
- index.html is the only page. Sections: header#home (hero), #about, #skills, #experience, #projects, #education, #certificates, #contact, footer.
- Navigation: fixed .navbar with ul#nav-menu (8 anchors). On viewports up to 768px, #nav-menu slides in from the right, toggled by button#hamburger-toggle.
- Certificates: .certificates-track is an infinite CSS marquee. script.js clones the 5 real cards 3 times (15 clones, aria-hidden, tabindex -1).
- Certificate modal: #cert-modal (role=dialog) containing iframe#pdf-viewer. Triggered by any element with data-pdf (certificate cards and the "View Degree" button).
- Contact form: #contact-form posts to Web3Forms with a hidden access_key, a honeypot checkbox (botcheck), and a 60-second sessionStorage cooldown.
- Scroll reveal: .reveal elements fade in via IntersectionObserver. js-enabled.js (loaded in head) adds class "js" to <html>, and CSS hides .reveal only under .js.

Important directories and files:
- ./ (root): index.html, script.js, styles.css, js-enabled.js, vercel.json, _headers, QA_REPORT.md
- assets/: Resume PDF, degree PDF, 4 Coursera/internship PDFs, experience letter PDF, Ritam.jpg
- .agents/ and skills/: agent tooling, git-ignored (.gitignore has *.agents* and *skills/*). Not part of the site.
- .env: contains a secret-like config. It is git-ignored and NOT tracked. Do not read or print it.

Git: repository root is /home/ritam/Documents/WebDev_Starting (branch main, tracking origin/main). This project lives under Projects/Portfolio_RitamSanyal/.

---

## Section 2 - QA Audit Summary

Audit date: 2026-12-05

| Status | Count |
|---|---|
| Open | 4 |
| Partially Fixed | 0 |
| Fixed | 7 |
| Obsolete | 1 |
| Duplicate | 0 |
| Unverifiable | 1 |
| Total reviewed | 13 |

Breakdown:
- Fixed: C1, H1, H2, H3, M1, M5, L1 (M5 fixed 2026-12-05, see Section 5)
- Open: M3, M4, L3, L4
- Obsolete: M2 (removed in the previous round as a false finding; kept here for traceability)
- Unverifiable: L2 (depends on Web3Forms dashboard settings that are not in the repo)

Note on severity: no Critical or High issue remains open. The remaining open items are Medium or Low.

---

## Section 3 - Outstanding Issues

Ordered by priority (see Section 8). Each entry lists the required fields.

### M4. Hero titles and experience wording need owner confirmation

1. ID: M4
2. Title: Hero subtitle titles and the Block-Stars internship entry do not match the experience letter
3. Severity: Medium
4. Current status: OPEN (blocked on owner input). The content is now verified against the source document; the wording decision belongs to Ritam.
5. Affected files and locations:
   - index.html line 58: `<p class="subtitle">Junior Software Developer</p>`
   - script.js line 258: `const phrases = ["Junior Software Developer", "Full Stack Web Developer"];`
   - index.html line 127: `<h3>Full Stack Developer Intern</h3>`
   - index.html line 128: `<p class="meta">Block-Stars Pvt. Ltd. | Mar 2025 – May 2025</p>`
   - index.html line 132: `<li>Delivered assigned tasks on time in an SDE-1 role</li>`
6. Description of existing behaviour (verified):
   - The hero cycles between "Junior Software Developer" and "Full Stack Web Developer". Both strings are defined in script.js and the first also appears statically in index.html.
   - The experience letter (assets/BlockStars_Experience_letter_Ritam.pdf, dated 22 April 2025) states: the internship ran from 17th March 2025 to 22nd April 2025, and "Ritam worked as a SDE Intern in the software developer department."
   - The site says "Full Stack Developer Intern" and "Mar 2025 – May 2025". The letter says "SDE Intern" and ends 22 April 2025.
   - The bullet "Delivered assigned tasks on time in an SDE-1 role" uses a level ("SDE-1") that the letter does not mention.
7. Expected behaviour: each job title, date range, and bullet must match the source document the owner will show an employer, or the owner must explicitly approve the difference.
8. Steps to reproduce: open assets/BlockStars_Experience_letter_Ritam.pdf (`pdftotext -layout` works) and compare with index.html lines 127-132.
9. Root cause: content drift between the portfolio copy and the letter. Not a code defect.
10. Dependencies: the hero typing effect (script.js section 8) reads the phrases array; index.html line 58 is the no-JS fallback for the same text. Both must change together.
11. Implementation instructions: see Section 4, entry M4. This entry requires an owner decision first.
12. Acceptance criteria:
    - AC1: the owner confirms the hero phrases and the experience title, date range, and bullet text in writing.
    - AC2: index.html line 58, script.js line 258, and the experience block contain the confirmed strings and nothing else.
    - AC3: the dates shown match the letter, or the owner approves the difference.
13. Required tests: grep-based check that the subtitle strings in index.html and script.js are identical. Manual check against the PDF.
14. Regression risks: the typing effect depends on the phrases array; keep it non-empty. Changing the hero text changes the no-JS fallback, so update both places.

Additional unverified item in this entry: the EI Systems dates ("Feb 2024 – Mar 2024", index.html line 141) and the certificate year "2024" (index.html line 239) were not checked against assets/EISystems_Internship_Certificate.pdf in this audit. Check them the same way.

---

### M3. Two header configurations; _headers is ignored on Vercel

1. ID: M3
2. Title: Duplicate security header config (vercel.json and _headers) with drift risk
3. Severity: Medium
4. Current status: OPEN. Both files currently contain the same values for the global CSP and the PDF rule, but nothing enforces that they stay in sync. The decision of which file to keep has not been made.
5. Affected files and locations:
   - vercel.json (lines 1-50): active config on Vercel.
   - _headers (lines 1-12): Netlify format. Vercel does not read it.
   - index.html line 8-9: a `<meta http-equiv="Content-Security-Policy">` tag with a third, different policy (see Description).
6. Description of existing behaviour (verified):
   - The global CSP string in vercel.json and _headers is byte-identical. The PDF rule (`/assets/*.pdf`, X-Frame-Options SAMEORIGIN, frame-ancestors 'self') is also identical in both.
   - The repository has no netlify.toml and no Netlify configuration, so _headers has no active consumer.
   - The meta CSP in index.html differs from the header CSP: it has no `frame-ancestors` (a meta tag cannot set it, so this is expected) and no `base-uri 'self'`. It also has no `X-Frame-Options`. The header and meta policies are therefore not equal, and a future edit to one may not reach the other.
7. Expected behaviour: exactly one authoritative header configuration for the deployment host. Any duplicate must be removed or clearly marked as non-authoritative. The meta CSP must be a documented subset that matches the header CSP for every directive that a meta tag supports.
8. Steps to reproduce: `grep -c "default-src" vercel.json _headers index.html` shows the policy in three places.
9. Root cause: the project was apparently moved from Netlify to Vercel and both config files were kept.
10. Dependencies: vercel.json is what C1's fix depends on. Do NOT delete vercel.json. Changing _headers has no runtime effect on Vercel.
11. Implementation instructions: see Section 4, entry M3.
12. Acceptance criteria:
    - AC1: exactly one of {vercel.json, _headers} remains, or _headers is kept only with an explicit comment stating it is not used on Vercel.
    - AC2: for the chosen host, a curl of the HTML page and of a PDF returns the same headers as in Section 5, C1 verification.
    - AC3: the meta CSP in index.html is either removed or documented as a subset, and every directive it contains matches the header CSP.
13. Required tests: `curl -sI` against the deployed URL for `/index.html` and `/assets/RITAM-SANYAL-Resume.pdf`. Until deployment, use the local simulation in Section 6.
14. Regression risks: deleting vercel.json removes C1's fix and all security headers. The meta CSP removal would leave the page without a CSP if the host does not send one.

---

### M3 supporting detail: header effective values (verified)

Simulating Vercel's rule order (later entries override earlier entries for the same key):

- /index.html: X-Frame-Options = DENY. CSP = the global policy with frame-ancestors 'none'.
- /assets/RITAM-SANYAL-Resume.pdf: X-Frame-Options = SAMEORIGIN. CSP = default-src 'self'; frame-ancestors 'self'; object-src 'self'; base-uri 'self';

This is the evidence that C1 is correctly fixed (see Section 5).

---

### L3. Honeypot is client-side only

1. ID: L3
2. Title: Honeypot spam check runs only in the browser
3. Severity: Low
4. Current status: OPEN (decision required: accept as documented, or add server-side filtering). No defect in the code itself.
5. Affected files and locations:
   - index.html lines 302-304: `<input type="checkbox" name="botcheck" id="botcheck" class="hidden-field" tabindex="-1" autocomplete="off" aria-hidden="true" />`
   - script.js lines 337, 342, 394-402 (client check) and line 440 (botcheck value sent to Web3Forms).
6. Existing behaviour (verified): the honeypot is a checkbox hidden with display:none !important (styles.css line 1059). If checked, the script shows a fake success message and does not send. A bot that does not execute JS, or that posts directly to the endpoint, bypasses the check. The `botcheck` value is also forwarded to Web3Forms, which applies its own filter.
7. Expected behaviour: the owner accepts the limitation in writing, or server-side filtering is enabled. The current client-side check should be documented as a UX-level filter only.
8. Steps to reproduce: none needed. Code inspection.
9. Root cause: design choice for a static site with no backend.
10. Dependencies: Web3Forms dashboard spam settings (see L2).
11. Implementation: no code change is required if the owner accepts the limitation. Record the acceptance in Section 7 and close this entry. If a change is wanted, rely on Web3Forms' own `botcheck` handling and do not add another client-side trick.
12. Acceptance criteria: the owner states a decision. If the decision is to keep the current setup, this entry is closed as "Accepted risk".
13. Required tests: none for acceptance. If code changes, the existing form flows in Section 6 must still pass.
14. Regression risks: none if no change is made.

---

### L4. Cooldown is session-only

1. ID: L4
2. Title: Contact form cooldown resets on reload or new tab
3. Severity: Low
4. Current status: OPEN (decision required: accept, or switch to a longer or server-side limit). Verified present in code.
5. Affected files and locations: script.js lines 351-366 (cooldown check) and 448-449 (timestamp write), using sessionStorage key "last_form_submission".
6. Existing behaviour (verified): the cooldown is stored in sessionStorage, so it survives a page reload in the same tab but not a new tab or a new browser session. It is a UX nudge, not abuse protection. The previous report already states this.
7. Expected behaviour: the owner accepts the limit, or the cooldown moves to localStorage (which persists across tabs but is still bypassable). Real abuse protection must come from Web3Forms.
8. Steps to reproduce: submit once, open a new tab, and submit again within 60 seconds. The second submission is allowed.
9. Root cause: design choice. sessionStorage was used intentionally.
10. Dependencies: none beyond the form.
11. Implementation: no change required if accepted. If changed to localStorage, update the key read at script.js line 353 and the write at line 449 together, and keep the 60-second constant.
12. Acceptance criteria: the owner states a decision. If the decision is to keep sessionStorage, close this entry as "Accepted limitation".
13. Required tests: none for acceptance. If changed, add a test per Section 6, T-L4.
14. Regression risks: localStorage would persist a failed-submission timestamp across sessions if the write happens before the response. Keep the write inside the success branch (script.js line 449), which is already the current design.

---

### L2. Web3Forms access key is in the HTML (UNVERIFIABLE from the repo)

1. ID: L2
2. Title: Public Web3Forms access key in index.html
3. Severity: Low
4. Current status: UNVERIFIABLE. The key is in the repo (index.html line 300). Whether domain restriction is enabled cannot be checked from files.
5. Affected files: index.html line 300 (`<input type="hidden" name="access_key" value="...">`). The key value is intentionally not repeated in this report.
6. Existing behaviour: the key is visible to anyone who views the page source. Web3Forms keys are designed to be public.
7. Expected behaviour: domain restriction is enabled in the Web3Forms dashboard so that submissions from other origins are rejected.
8. Steps to reproduce: none. View source.
9. Root cause: not applicable. Design of the service.
10. Dependencies: Web3Forms account settings (outside this repo).
11. Implementation: owner action in the Web3Forms dashboard. No repo change is required.
12. Acceptance criteria: the owner confirms that domain restriction is on for the production domain.
13. Required tests: manual. Submit once from the live domain and once from localhost, and confirm the second is rejected if restriction is on.
14. Regression risks: enabling domain restriction will block the local testing origin. Re-enable local testing deliberately if needed.

---

## Section 4 - Implementation Instructions for AI Agents

This section is written for an autonomous coding agent with no prior context. Required behaviour is stated as MUST. Suggested approaches are stated as SUGGESTED.

General rules for every task:
- The project has no build system, no package.json, and no test runner. Do not add a framework. Keep changes in plain JS/CSS/HTML.
- Do not read, print, or modify .env. Do not commit or push unless asked.
- Before editing, make a timestamped backup of any file you will change.
- Verify syntax after every JS change with `node --check script.js`.
- Verify behaviour with a headless browser against a local server (see Section 6).

---

### Entry M4 (Medium, priority 2, blocked on owner): hero and experience wording

Do NOT change the text until the owner confirms the wording. The owner is Ritam Sanyal.

Question the owner must answer, in writing:
1. Hero phrases. Current: "Junior Software Developer" and "Full Stack Web Developer". Keep both, or change?
2. Internship title. Current site: "Full Stack Developer Intern". Letter: "SDE Intern". Which title to show? The letter is the source document for an employer.
3. Internship dates. Current site: "Mar 2025 – May 2025". Letter: 17 March 2025 to 22 April 2025. Which dates to show?
4. Bullet "Delivered assigned tasks on time in an SDE-1 role". The letter does not say SDE-1. Reword to match the letter (for example "Delivered assigned tasks on time as an SDE Intern"), or remove?

After confirmation:
- Edit index.html lines 58, 127, 128, 132 and script.js line 258 to the confirmed strings. Keep the hero subtitle identical in both files.
- Also check the EI Systems dates against assets/EISystems_Internship_Certificate.pdf (index.html lines 141, 239). Report any mismatch to the owner before editing.

Verify: grep confirms identical hero strings in index.html and script.js. Manual check against the PDFs.

---

### Entry M3 (Medium, priority 3): choose one header config

Recommended decision (needs owner confirmation): keep vercel.json as the only authoritative config, because the site is served by Vercel. The owner must confirm whether Netlify is ever planned.

If confirmed:
- Delete _headers (keep a backup copy in the scratch area first).
- Do not delete or alter vercel.json. Its headers implement C1.
- Make the meta CSP in index.html line 8-9 a documented subset. Keep `frame-src 'self'` and `form-action` and `connect-src` consistent with vercel.json. Add a comment noting that the header policy is authoritative and that meta cannot set frame-ancestors.

If the owner wants to keep _headers for Netlify, add a first-line comment in _headers saying it is not used on Vercel, and keep its contents identical to vercel.json for the global and PDF rules.

Verify:
- `python3 -c "import json; json.load(open('vercel.json'))"` returns without error.
- Simulate rule order (see M3 supporting detail) and confirm the PDF and HTML effective values.
- After deployment, `curl -sI https://<domain>/index.html` and `curl -sI https://<domain>/assets/RITAM-SANYAL-Resume.pdf` show X-Frame-Options DENY and SAMEORIGIN respectively.

---

### Entry L3 and L4 (Low, priority 4): decisions only

No code change is required unless the owner asks for one. Record the owner decision in Section 7 and set the status to "Accepted" in the next audit.

---

### Entry L2 (Low, priority 4): owner action

Owner action in the Web3Forms dashboard only. No repo change.

---

## Section 5 - Completed and Verified Issues

Each entry lists the original problem, the implemented solution, the files, and the evidence obtained in this audit.

### C1. Certificate and degree PDFs did not display in the modal (FIXED)

- Original problem: every /assets/*.pdf response carried X-Frame-Options DENY and frame-ancestors 'none', so the iframe in the modal was blank.
- Implemented solution: a `/assets/(.*)\.pdf` rule in vercel.json (and the equivalent `/assets/*.pdf` block in _headers) sets X-Frame-Options SAMEORIGIN and frame-ancestors 'self'. It comes after the global `/(.*)` rule, so it overrides the global header for PDFs. All other paths keep DENY.
- Files: vercel.json lines 36-48; _headers lines 10-12.
- Verification evidence (this audit): Vercel docs state that for the same key, the later matching entry wins. A simulation of vercel.json rule order gives DENY for /index.html and SAMEORIGIN for the PDF. Live curl was NOT run in this audit (the site is not deployed to a URL checked here). Previous-round evidence: a modal screenshot showing the Coursera certificate, per the previous report. That screenshot was not re-taken in this audit.
- Remaining step: confirm on the live domain with curl (see M3 verification).

### H1. Certificate cards not keyboard accessible (FIXED)

- Original problem: cards were not focusable and did not respond to the keyboard.
- Implemented solution: certificate cards have role="button", tabindex="0", and an aria-label (index.html lines 211-243). Clones are aria-hidden with tabindex -1 (script.js lines 84-86). A keydown handler triggers click on Enter or Space for `.certificate-card[data-pdf]` (script.js lines 211-215).
- Files: index.html 211-243; script.js 84-86, 211-215.
- Verification evidence (this audit, headless browser): the original cards have tabindex 0 (5 found). The clones have aria-hidden and tabindex -1 (15 found). Focusing a card and pressing Enter opened the modal (confirmed).
- Not tested: Space key path in this audit.

### H2. Certificate modal lacked dialog semantics and focus management (FIXED)

- Original problem: the modal had no dialog role, focus did not move in or out, and there was no fallback link.
- Implemented solution: role="dialog", aria-modal="true", and aria-labelledby on #cert-modal (index.html line 255). The close control is a button with aria-label (index.html line 260). Focus moves to the close button on open (script.js line 190), stays inside via a focusin handler (script.js lines 218-223), and returns to the trigger on close (script.js lines 113-115). An "Open in new tab" link is in the modal header (index.html line 259).
- Files: index.html 255-266; script.js 104-127, 174-223.
- Verification evidence (this audit, headless browser):
  - Role=dialog and aria-modal=true confirmed. Focus on open lands on the close button (aria-label "Close certificate viewer").
  - Focus trap: when focus is programmatically moved to a nav link while the modal is open, focus is pulled back to the close button. This was confirmed with focus emulation enabled.
  - Escape closes the modal and returns focus to the originating card (confirmed: aria-label "Open Data Structures certificate").
  - Open-in-new-tab link href equals the PDF path (confirmed).
- Note on method: an earlier test in this audit appeared to show no trap. That was a harness artefact: the headless window did not have focus, so focusin events did not fire. Re-running with Emulation.setFocusEmulationEnabled confirmed the trap works. Future tests must enable focus emulation (see Section 6).

### H3. Infinite certificate track fights touch scrolling (FIXED)

- Original problem: the marquee kept moving under a finger on touch devices.
- Implemented solution: touchstart adds `.paused` to the track, and touchend and touchcancel remove it (script.js lines 91-99). CSS pauses animation for `.certificates-track.paused` (styles.css lines 309-312).
- Files: script.js 91-99; styles.css 302-312.
- Verification evidence: code inspection plus the CSS rule. Not tested on a real touch device. Remaining step: manual check on a phone (Section 6, M-T1).

### M1. Scroll reveal hid content when JavaScript failed (FIXED)

- Original problem: .reveal elements were hidden by default, so content vanished without JS.
- Implemented solution: js-enabled.js runs in head and adds class "js" to <html> (index.html line 22). The hidden state applies only under `.js .reveal` (styles.css lines 556-563) and under the reduced-motion override (lines 1069-1073).
- Files: js-enabled.js; index.html line 22; styles.css 556-563, 1069-1073.
- Verification evidence: code inspection; js-enabled.js passes `node --check`. The previous round verified the scripts-disabled case with a screenshot. That was not re-run in this audit.

### M5. Mobile menu: no body scroll lock, and closed links stay in the tab order (FIXED)

- Original problem: while the mobile menu was open, the page behind it still scrolled (scrollY went 0 to 400). While the menu was closed, its off-screen links (right:-375px) stayed in the keyboard tab order.
- Implemented solution: the mobile menu block in script.js (section 7, "Mobile Hamburger Menu Toggle") now uses one setMenuOpen(open) function that:
  - sets document.body.style.overflow to "hidden" on open and restores the saved previous value on close (the saved value is kept so the certificate modal's own lock is not clobbered);
  - sets navMenu.inert = !open, so closed links are out of the tab order and accessibility tree;
  - updates the hamburger .active class, the #nav-menu .active class, and aria-expanded.
  The menu closes on toggle click, on any nav link click, and on Escape. A matchMedia("(min-width: 769px)") listener re-syncs on every breakpoint crossing: the menu closes, the lock is released, and inert is set to !desktopMq.matches (so the nav is reachable above 768px and inert below it).
- Files: script.js, section 7 block (approx. lines 233-285). No CSS or HTML change.
- Backup of the pre-change file: /home/ritam/.hermes/cache/scratch/script.js.bak-M5-20261205T160536
- Verification evidence (headless Chromium, focus emulation on, cache disabled; the served script was checked to contain the fix before testing):
  - AC1 (scroll lock): at 375px, body overflow was "hidden" while open; scrollY stayed at 400 after scrollTo(0,400) with the menu open.
  - AC2 (restore on every close path): overflow returned to "" after toggle close, after Escape, and after nav link click; aria-expanded returned to "false" on link click.
  - AC3 (closed links unreachable): inert was true when closed and after toggle close; focusing a nav link while closed did not move focus into the menu.
  - AC4 (open links reachable): inert was false when open; a nav link accepted focus.
  - AC5 (desktop): at 1280px, inert was false, the menu was not active, overflow was unset, and a nav link accepted focus. Opening the menu and then crossing to 1280px closed it and released the lock.
  - Returning to 375px after desktop set inert back to true.
  - AC6 (certificate modal regression): modal open set overflow "hidden"; closing it restored "auto".
- Defects found and fixed during verification (kept for the record): (1) the first version applied the closed state only when crossing into desktop, so starting at 375px left links focusable; (2) the second version had the inert value inverted, making the desktop nav inert. Both were corrected and re-tested.
- Not verified: iOS Safari (it ignores body overflow for scroll locking, so scroll may still move on iOS); a real phone; screen readers. See Section 4 and Section 6 for these items.

### L1. Redundant code in certificate open path (FIXED)

- Original problem: a no-op `newWin.opener = null` line.
- Implemented solution: removed. The `window.open` call at script.js line 170 uses the "noopener,noreferrer" features.
- Verification evidence: grep for `newWin` and `opener` in script.js finds only line 170, which contains "noopener,noreferrer" and no assignment.

### M2. Subtitle text hidden without JS (OBSOLETE, removed)

- Original claim: the hero subtitle was missing without JS.
- Disposition: false finding, removed in the previous round. index.html line 58 contains the subtitle statically, so it is visible without JS. Kept here for traceability only.

---

## Section 6 - Testing and Verification

### Existing automated tests

None. The project has no package.json, no test directory, and no test runner. There are no automated tests to run.

### Checks that pass (executed in this audit)

- `node --check script.js`: passes.
- `node --check js-enabled.js`: passes.
- JSON validity of vercel.json: the file parsed when simulating header order in Python. Re-run with the command below to confirm.
- Headless browser checks (Chromium, local server on 127.0.0.1:8765), performed in this audit:
  - Page loads. Title is "Ritam Sanyal | Portfolio". Console and runtime errors were NOT captured in this audit (the check script did not subscribe to console events). Console-error checks remain unverified.
  - Mobile menu at 375px (after M5 fix): menu opens and closes by toggle, Escape, and link click; body overflow locked while open and restored on every close path; closed links inert, open links focusable; scrollY stays fixed while open. Full result list in Section 5, M5.
  - Desktop 1280px (after M5 fix): nav links reachable, menu not active, no scroll lock; crossing the breakpoint with the menu open closes it.
  - Certificate modal: opens with role dialog and aria-modal; focus to close button; iframe src set to the correct PDF; body overflow hidden while open and auto after close; Escape closes and restores focus to the card. Re-checked after the M5 change (no regression).
  - Keyboard: Enter on a card opens the modal.
  - Clones: 15 of 20 certificate cards are aria-hidden with tabindex -1.
  - Focus trap confirmed with focus emulation enabled.

### Checks that FAIL (defects confirmed in this audit)

- None open. The two defects found in the pre-fix audit (mobile menu scroll lock, closed-menu tab order) were fixed under M5 and re-tested (Section 5).

### Checks not performed in this audit (carried forward)

- Live deployment header check (curl against the production domain). Needs deployment and a URL.
- Real PDF rendering inside the modal (screenshot). Previous round recorded it; not re-taken here.
- Real touch device behaviour for H3.
- Scripts-disabled rendering for M1 (run with JavaScript disabled in the browser, confirm .reveal sections are visible).
- Screen reader behaviour (NVDA, VoiceOver, TalkBack). Not tested.
- Firefox and Safari. Not tested.
- Real Web3Forms submission. Not tested, because it sends a real email.
- Mobile menu at a real phone size and on iOS Safari (M5 scroll lock is not verified on iOS; see Section 5).


### Missing test coverage

- No automated browser test exists for any behaviour above. Recommended: add a small Playwright or Puppeteer script under a tests/ directory. This is SUGGESTED. It adds a dev dependency, so ask the owner before adding it.
- No automated header test. A small script that parses vercel.json and asserts the effective header for /index.html and for /assets/*.pdf would catch regressions of C1 and M3.

### Commands

Syntax checks:

    cd /home/ritam/Documents/WebDev_Starting/Projects/Portfolio_RitamSanyal
    node --check script.js
    node --check js-enabled.js

JSON check:

    python3 -c "import json; json.load(open('vercel.json')); print('vercel.json OK')"

Local server (run in the background, stop it by PID when finished):

    python3 -m http.server 8765 --bind 127.0.0.1 --directory "$PWD"

Live header check (after deployment; replace the domain):

    curl -sI https://<your-domain>/index.html | grep -i 'x-frame\|frame-ancestors'
    curl -sI https://<your-domain>/assets/RITAM-SANYAL-Resume.pdf | grep -i 'x-frame\|frame-ancestors'

Expected output: the HTML response shows X-Frame-Options: DENY and a CSP containing frame-ancestors 'none'. The PDF response shows X-Frame-Options: SAMEORIGIN and frame-ancestors 'self'.

### Headless browser test procedure (for T-M5, T-H2, T-H1)

Use Chromium with Emulation.setFocusEmulationEnabled(true) before any focus test. Without it, focus events do not fire in a background window.

- T-M5: at 375px (mobile=true), open the menu, call window.scrollTo(0,400), confirm scrollY unchanged after the fix. Close the menu, confirm no nav anchor is tabbable (after the fix).
- T-H2: open the modal, confirm focus on the close button, move focus to a nav link, confirm focus returns to the close button, press Escape, confirm focus returns to the card.
- T-H1: focus a card, press Enter, confirm the modal opens.

### Manual verification (automation is insufficient)

- M-T1: on a real phone, drag the certificates marquee and confirm it pauses while the finger is down.
- M-T2: on a real phone at 375px, open and close the hamburger menu, scroll behind it, and confirm the page does not move.
- M-T3: with a screen reader, open the certificate modal and confirm the dialog title "Certificate Viewer" is announced.

---

## Section 7 - Dependencies and Constraints

Runtime environment:
- No Node or Python runtime is needed to serve the site. It is static.
- Node is needed only for `node --check`. The machine has Node v26.8.1 (per the environment notes).
- Python 3 is used for the local test server (`python3 -m http.server`).

External dependencies loaded by the page:
- Google Fonts: https://fonts.googleapis.com and https://fonts.gstatic.com (allowed in CSP style-src and font-src).
- Font Awesome 6.4.0 from https://cdnjs.cloudflare.com with SRI integrity hash and crossorigin="anonymous" (index.html lines 17-19). Changing the file requires a new SRI hash.
- Web3Forms API: https://api.web3forms.com/submit (allowed in connect-src, form-action).

Hosting and headers:
- Host: Vercel. The active header config is vercel.json.
- The CSP must allow the external hosts above. Adding any new external host requires updating both vercel.json and the meta CSP in index.html line 9. Keep them consistent (see M3).
- frame-ancestors can only be set by HTTP header, not by a meta tag. The PDF rule depends on that.

Browser constraints:
- Mobile Chrome and Safari do not render PDFs in iframes. script.js line 165-172 opens the PDF in a new tab on mobile user agents or widths under 768px. Any change to this path must preserve that behaviour.
- iOS Safari ignores body overflow for scroll locking (relevant to M5).

Environment variables and secrets:
- .env exists at the project root, is git-ignored, and is not tracked. Its contents were NOT read in this audit and must not be printed.
- The Web3Forms access key is public by design and sits in index.html line 300 (see L2).

Content constraints:
- The assets folder contains personal documents (resume, degree, certificates, experience letter). Do not rename files without updating every reference: index.html lines 60, 74, 199, 211-243 and the data-pdf attributes.
- The cert path validator in script.js lines 149-156 accepts only paths starting with assets/ or ./assets/, ending in .pdf, and matching `^[a-zA-Z0-9_./() -]+\.pdf$`. Filenames with other characters (for example an apostrophe) are rejected. The current filenames use only allowed characters, including parentheses in "Coursera_AY9FSYNLZ2HT(SQL).pdf".

No database, no server-side code, no authentication, no API keys beyond the public Web3Forms key.

---

## Section 8 - Execution Priority

Priority order and reasons:

1. M5 (Medium): the only open defect confirmed by a reproducible runtime test. It affects keyboard and mobile users. It has no external blocker. Do first.
2. M3 (Medium): a config decision with a clear recommendation. Low risk once the owner confirms the host. Do after M5 or in parallel, since it is independent. Must not touch vercel.json's PDF rule.
3. M4 (Medium): content. Blocked on the owner. Start by asking the questions in Section 4, entry M4. It does not depend on code work.
4. L3 and L4 (Low): decisions only. Ask the owner and record the answer. No code is needed unless the owner requests it.
5. L2 (Low): owner action in the Web3Forms dashboard. No dependency on the code.

Dependencies between tasks:
- M5 has no dependency. It must not change the certificate modal's overflow logic (regression risk for H2).
- M3 depends on the owner confirming the hosting target. It must keep vercel.json's PDF rule (C1).
- M4 depends on the owner's answers. Changing the hero phrases must update both index.html line 58 and script.js line 258.
- L3, L4 depend on the owner's decision.
- L2 depends on the Web3Forms dashboard.

Items to run after deployment (not code tasks):
- The live header curl check (Section 6).
- The manual checks M-T1 to M-T3.

Open questions for the owner (ask before implementing):
1. Confirm the hero phrases and the internship title, dates, and bullet (M4).
2. Confirm Vercel is the only hosting target, so _headers can be removed (M3).
3. Accept the honeypot limitation (L3) and the session-only cooldown (L4), or request changes.
4. Confirm Web3Forms domain restriction is enabled (L2).
5. Confirm whether an automated test setup (Playwright) may be added (Section 6).

Unresolved uncertainties:
- Whether the live deployment serves the headers as simulated. Not checked.
- Whether the C1 PDF display works end to end on the live site. Previously screenshotted; not re-verified here.
- The EI Systems certificate dates, which were not checked against the PDF.
- Whether iOS Safari scroll behaviour is acceptable for M5 (see Section 4).
