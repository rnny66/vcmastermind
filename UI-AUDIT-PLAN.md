# UI Audit Plan — 2026-11-10

Findings from a full audit of the 14 public pages (detector scan of HTML and CSS,
rendered checks at 1440 / 1024 / 768 / 390px, keyboard checks of the mobile menu
and testimonial dialog). Executed on 2026-11-10; ticked items are done and unticked items carry a note.
Judgment calls made during execution are listed at the bottom.

Health score: **15/20 (Good)** — Accessibility 2, Performance 3, Theming 3,
Responsive 4, Implementation integrity 3.

## Phase 0 — Fix now

- [x] **Expired Emerging Manager early bird.** "Early bird until Sunday, 8 November"
  is still live. Update or remove in `masterminds/masterminds-overview.html:111` and
  `masterminds/emerging-manager.html:66, 68, 120, 131, 501, 513`. Needs a decision on
  what the current EM pricing message should be.
- [ ] **Investment Manager early bird ends 15 November** (`investment-manager.html:722`,
  `masterminds-overview.html:137`). Diarise the follow-up so it does not go stale too.
  _Open: Still live and correct today; expires 15 November 2026._

- [x] **Other expired dates.** SLIM "apply by 7 September 2026" (`slim/slim-en.html:88`,
  `slim/slim-nl.html:88`); CVC "Pilot Program · Starting August 2026" with August /
  September / October month labels (`corporate-venture.html:100, 145, 155, 309–324,
  543, 565`); IM "Starts September 2026 · Tuesday, September 22nd"
  (`investment-manager.html:362`).
- [x] **Broken testimonial card on the coaching page.** `1-1-coaching.html:188` lacks the
  photo and `.testimonial-card-copy` wrapper the homepage uses; the quote renders in a
  120px column at 1440px.
- [x] **Facilitator bios squeezed on desktop.** On EM, IM and CVC each bio runs in a
  204px column inside a 376px card (20+ lines of four words).
- [x] **Cookie banner covers the hero CTA at 390px** on home, coaching, EM, CVC and SLIM.

## Phase 1 — Before next release (WCAG AA / compliance)

- [x] **Site-wide contrast.** `--color-taupe` measures 3.5–4.1:1 and `--color-accent`
  text 1.9–2.2:1 (headline `<em>`, section labels, badges); footer text ~4.25:1.
  Execute the ready spec in `DEFERRED-WORK.md` → "High #2 — Color contrast".
- [x] **NextGen palette** (`masterminds/nextgen-womens-capital-circle.css`, not covered
  by the spec above): `#8a7a6c` 3.2–3.7:1, `#c56f4d` 2.4–3.3:1, white on `#c56f4d`
  hover 3.6:1.
- [x] **Cookie banner prominence.** Accept is a solid orange button, Decline a text link.
  Give Decline equal visual weight (EDPB / Dutch AP guidance). `css/consent.css`.

- [ ] **Testimonial videos have no captions** (`testimonials.html:321`, no `<track>`).
  WCAG 1.2.2 (A). Needs transcripts or caption files from the client.
  _Closed 2026-11-11: client decision, captions not needed._
- [x] **Privacy page contents links are 19px tall on mobile.** Pad to at least 24px.

## Phase 2 — De-template the design ("AI slop" pass)

Patterns that make the site read as generated rather than authored. Trade-off: the
labels, italic emphasis, and uppercase buttons aid scanning, so removing them means
headings and spacing must carry structure — do the copy rewrite (2b) alongside the
stripping (2a), and trial on `index.html` first before rolling out.

### 2a. Strip and tidy (CSS/markup, no copy changes)

- [x] **Kicker labels above every heading.** Remove those that only restate the heading
  ("Services", "About", "Testimonials", "Next Steps"); keep only labels that add
  information ("Cohort 3 open", "By application"). Counts per page (section-label /
  kicker classes): index 4, 1-1-coaching 6, emerging-manager 8, investment-manager 9,
  corporate-venture 9, mothers-in-capital 11, slim-en 7, slim-nl 7, others 0–1.
- [x] **Boxed eyebrow chip above the H1** (`.hero-badge`, flagged on 10 pages). Drop the
  box treatment; where the content is real status, render it as plain text.
- [x] **Italic orange emphasis word in every headline** (2–5 per page; SLIM pages have
  5). Keep on the homepage hero and at most one or two other headlines. Note: this was
  deliberately kept as a brand device in the earlier pass — confirm before removing.
- [x] **Pulsing green status dot** (`styles.css:276–289`, used on investment-manager and
  corporate-venture). Replace with plain status text, or at minimum stop the pulse
  and stop it under `prefers-reduced-motion`; replace hard-coded `#2ecc40`.
- [x] **Coloured left-border side tabs** (`styles.css:424`,
  `nextgen-womens-capital-circle.css:219`). Replace with a treatment from the brand's
  offset-frame vocabulary.
- [ ] **Uppercase tracked labels everywhere** (23 `text-transform: uppercase` rules in
  `styles.css`). Keep for nav and small meta text; consider sentence case for buttons.
  _Open: Left as is: the plan only says to consider it._
- [x] **Icon + heading + paragraph card rows** on the homepage and EM "For First &
  Second-Time Fund Builders". Vary at least one into a non-card layout.

- [x] **Homepage has no direct route to a conversation.** The closing section says "start
  with a conversation" but only repeats the two hero links. Add the discovery call.
- [x] **Long centre-aligned paragraphs on mobile** (homepage about block) and the mixed
  alignment in the EM hero details card. Left-align body copy at narrow widths.
- [ ] **Program pages share one skeleton** (same section order, numbered 01–05 cards,
  drop caps, checklist, pricing box). Needs a design direction per program before it
  can be executed; not a strip-and-tidy task.
  _Open: Not executed: needs a design direction per program._

### 2b. Copy pass (needs sign-off on wording)

- [x] **Generic headings → specific ones in the site's own voice.** Candidates:
  "Choose Your Path", "What Clients Say", "Everything You Need to Build with
  Confidence", "Secure Your Seat", "Find Your People", "Ready to Find Your Edge?".
  Models to match: "Led by a Practitioner, Not a Theorist", "Stop Building Your Fund
  Alone", the homepage hero question.
- [x] **"A … lab for next-generation …"** repeated on `investment-manager.html:308`,
  `masterminds-overview.html:138, 188`, `nextgen-womens-capital-circle.html:9, 75`.
- [x] **Stacked aphoristic fragments** on `masterminds/corporate-venture.html`
  ("The group engages. No advice-giving for the sake of it.").
- [x] **CTA vocabulary.** "Get Started" / "Sign Up" / "Sign up for Cohort 2" /
  "Apply Now" drift across nav and pages; the last commit standardised on
  "Apply Now" but EM and IM still say "Sign Up". Pick one per intent.
- Leave as is: "game-changer" — it is inside a client quote.

Keep: cream + deep-green palette, Cormorant/Outfit serif-sans pairing, photography,
offset frames. These are genuine brand choices.

## Phase 3 — Performance and polish

- [x] `euvc_logo.png` is 3890px wide for a small logo (`corporate-venture.html`). Resize.
- [x] Add `width`/`height` to logos (every page) and facilitator/testimonial photos
  (EM, IM, CVC, NextGen, SLIM, testimonials) to prevent layout shift.
- [x] Re-encode testimonial MP4s (26–70 MB each in `vid/`) to ~720p, 5–10 MB.
  `preload="none"` is already correct.
- [x] Raise sub-12px functional text at mobile widths to ~0.75rem: testimonial filters
  and categories (10.9px), overview filter labels and badges (11.5px), SLIM step tags
  (11.2px), NextGen roles (11.8px).
- [x] `.facilitator-linkedin` on `corporate-venture.html` is 73×22px on mobile; pad to
  ≥24px tall.
- [x] Homepage hero CTAs wrap to two lines at 1440px ("Explore 1:1 / Coaching").
- [x] Meta descriptions missing on 10 of 14 pages (already in `to-do.md`).
- [x] No `404.html`, `robots.txt` or `sitemap.xml`; no Open Graph tags on any page.
- [x] Mixed British and American spelling in page copy (program/programme,
  personalized/personalised). Client quotes stay as written.
- [x] `AGENTS.md` is stale: `mothers-in-capital.html` is live and linked from the
  overview; Emerging Manager is on cohort 3, not 2.

## Verified as fine (do not re-report)

No horizontal overflow at any tested width; one H1 and no heading-level skips per
page; skip links and `<main>` present; mobile menu Escape returns focus; testimonial
dialog uses native `showModal()` and returns focus; all `target="_blank"` links carry
`noopener`. False positives: testimonial dialog `<img>` without `src` (JS-filled),
Brevo `email_address_check` honeypot, homepage founder photo blank only in full-page
capture (lazy load).

## Judgment calls made during execution (review these)

- Emerging Manager: early bird wording removed; now "Cohort 3 open · applications open". Price unchanged at €2,490.
- SLIM (EN and NL): deadline line now says the September 2026 round has closed and points to the waitlist.
- Corporate Venture: all August / September / October dates removed; "dates shared with pre-applicants first".
- Investment Manager: "Cohort 1 started 22 September"; calls to action say "Apply for Cohort 2".
- Italic orange emphasis kept on H1s and closing headlines only; removed from three mid-page SLIM headings and one IM heading.
- New headings: "Two Ways to Work With Me", "What It's Like to Work With Anieke", "Start With a Conversation.",
  "What Three Months Inside Looks Like", "Join Cohort 3", "A Room of Peers for Each Stage of a VC Career".
- "lab for next-generation" replaced on the IM page and overview card; left on the NextGen page, where it reads as the program's own concept.
- Testimonial videos re-encoded to 720p: 172 MB to 64 MB in total. The 5-10 MB target would visibly degrade them.
- Image size attributes were not added on the NextGen page or the SLIM testimonial photos, where they distorted the layout.
- Mobile cookie banner is compact with equal buttons; it still overlaps the second hero button on the home page.
