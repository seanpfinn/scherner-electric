# Scherner Electric — redesign proposal

[![Scherner social preview: the headline rises, a panel door springs in, the main breaker and fourteen circuits switch on as their labels are written in marker, a ticker runs and the mobile tab bar rises last](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **schernerelectric.com**, the website of Scherner Electric Inc., a licensed and insured master electrician at 2790 Milburn Avenue, Baldwin, NY 11510, serving Nassau and Suffolk Counties since 1968 (516-623-5160, schernerelectricinc@gmail.com).

## Concept

**The circuit directory.** Every electrical panel has a directory inside its door: numbered circuits, labeled by hand in marker. Scherner's site becomes that directory.

- **Hero:** the client's own gold-van photo behind the headline in their own words, **The gold standard *in electrical service.*** Beside it, a gold-trimmed panel door springs in; the main breaker snaps on, then all 14 of Scherner's services switch on one by one as their labels are written in, and the readout counts the years on Long Island (computed from 1968).
- **"What's going on at your place?"** The flat grid of 14 service cards becomes five situation tabs, each a "circuit": *Something's not right* (troubleshooting, emergency, outlets/GFCI), *Adding something new* (EV, mini-split, dedicated circuits, generator), *Upgrading the house* (panel, surge, lighting), *Building or outdoors* (renovations, pool/landscape) and *For a business* (commercial, industrial). Hero chips jump straight to the matching tab. Every service links to its existing page, and each tab has a "good to know" card from the site's own FAQs (the burning-smell safety note sits on the *Something's not right* tab).
- **Panel check (set piece, near the end):** seven breakers, one for each warning sign in Scherner's FAQ ("older or undersized service, limited breaker space, frequent tripping, overheating, or plans for large new loads"). Flip the ones that sound like your house and the readout answers: keeping up, worth a look, or time to talk about a service upgrade. Flagging heat, buzzing or a burning smell jumps straight to the safety instructions from the emergency page. The breakers switch on in sequence when the section scrolls into view.

**Carried over from the live brand:** the diamond emblem (the S over a grounding symbol, redrawn as clean vector geometry from `scherner-logo.png`), the italic "Scherner" / spaced "ELECTRIC INC." lockup, the gold `#FFC400` and near-black palette, the gold van photos and the "Local. Licensed. Ready to work." sticker, and the site's own lines: "The gold standard in electrical service", "When the gold van arrives, quality work begins", "Safe. Reliable. Up to code.", "Straight answers. Before we start.", "Don't wait. Call today."

**Type:** Saira (87.5% width, 800, with a 700 italic for the gold accents, echoing the italic wordmark and van lettering), Instrument Sans for body and UI, Martian Mono (75% width) for circuit numbers and labels, and Permanent Marker only inside the decorative panel directory. The live site is set entirely in Arial.

**Page order:** hero → proof band → the gold van & the Scherner standard → recent work → services by situation → Google reviews → panel check → free estimate form → FAQ → contact → footer.

## Audit summary (live site, December 2026)

The current site is a recent single-page build with good fundamentals (indexable, unique titles and descriptions on service pages, `Electrician` and `FAQPage` JSON-LD). The issues are mostly about how it reads and converts:

1. **Service headings break mid-word on desktop.** On the 14-card grid, titles split letters onto a new line ("INSTALLATIO / N", "TROUBLESHO / OTING") because the cards are narrow and the heavy all-caps Arial can't wrap. It's the main services section, so it reads as broken. → Situation tabs with sentence-case titles that wrap normally.
2. **Fourteen equal cards, one long scroll.** Every service has the same weight, so a homeowner with a tripping breaker and a facility manager scroll the same wall of cards, next to a mostly empty left column. → Five situation tabs (a swipe row on phones), each with 2–4 services and a relevant FAQ answer.
3. **The estimate form is a third-party iframe.** The Housecall Pro form is off-brand (blue button, its own type), asks for Country and State, carries a marketing-texts consent checkbox and reCAPTCHA, and a second hidden booking iframe and floating widget load on every visit. → A six-field on-brand form (name, phone, optional email, town, situation, details). Keep Housecall Pro behind it if it feeds their scheduling.
4. **No license numbers anywhere.** "Licensed & insured master electrician" appears throughout, but no Nassau or Suffolk license number is shown, and Long Island homeowners look for them. → Add them to the utility strip and footer (confirm the numbers and the counties' advertising rules).
5. **Typography is all Arial, mostly heavy caps.** Arial 900 uppercase headings everywhere and dark-gold `#9B7200` headline text on cream (about 4:1). → A real display face, sentence-case accents, and a darker text gold `#7E5C00` (5.7:1 on cream).
6. **"Text now" buttons on desktop.** `sms:` links do nothing useful on most desktop browsers, yet "Text now" sits beside "Call now" in the header and hero. → Call first everywhere; texting lives in the phone sheet and contact block.
7. **Review count is hardcoded.** "5.0 · 127 Google reviews" will drift as reviews come in. → Keep the link to Google; update the number at launch or pull it from the Google Business Profile.
8. **Thin gallery.** Four project photos, three of them pool jobs, for a company with 14 services. → The redesign keeps the four with rewritten alt text; panel, EV charger and lighting jobs are the most valuable additions.
9. **Accessibility basics:** no skip link, an untitled hidden iframe, gray card copy close to the 4.5:1 line. → Skip link, labeled landmarks, 0 axe violations (below).
10. **Heavy social image:** `og.png` is 2.2 MB. → A 140 KB 1200×630 JPEG plus an 8-second mp4 preview.

## What's in the redesign

- Utility strip (labeled `aside`), sticky header with Free estimate and the phone number, working mobile menu.
- Hero with the circuit-directory set piece, situation chips and a trust row (licensed & insured, same-day when available, since 1968, 5.0 on Google).
- Proof band, the gold van section (both van photos, the Scherner standard, years computed from 1968), recent work (4 photos, rewritten alt text), situation tabs, reviews (featured quote plus six), panel check, estimate form, 7-question FAQ, contact block with a map link and towns, footer with every service page.
- **Mobile tab bar** (≤980px): emblem · Services · Work · Call (sheet with call and text) · **Free estimate** pill ("Estimate" under 430px), with scroll-spy on Services and Work. It rises in after the panel finishes switching on, stays visible through the footer, and the footer is padded so it never covers content.

## Spacing, type, accessibility & performance

- Spacing tokens 8/12/16/24/32/48/64px and one fluid section padding, `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.04`, `--track-label:.1em`; `text-wrap: balance` on headings and `pretty` on paragraphs. Minimums: 16px body on phones, 13px eyebrows, 12px micro-labels.
- **Color:** gold `#FFC400` is a fill and a text color only on dark backgrounds (12:1); text gold on light is `#7E5C00`; muted text `#55585A` passes 4.5:1 on both paper tones.
- **axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390.** Skip link is the first Tab stop; tabs use `role=tablist` with arrow/Home/End keys and switch `aria-orientation` to horizontal on phones; panel-check breakers are `aria-pressed` buttons with an `aria-live` readout; the menu and call sheet move focus in and return it on Escape (each Escape handler scoped to its own open state); 44px controls; form chips in a `fieldset`/`legend`.
- **No layout shift:** the tab panels and the panel-check readout reserve the height of their tallest state (measured on load, fonts ready and resize). Verified: switching tabs or flipping breakers never moves the next section.
- **Load sequence:** header slides down → headline lines rise from padded masks → lede, CTAs and chips fade up → panel springs in → main breaker → 14 circuits switch on as labels write in → tab bar rises last. Gated on `load` + `document.fonts.ready` + 250ms with a 4s fallback; reduced motion shows the finished panel at once; without JS everything is visible.
- One `backdrop-filter` (sticky header), one rAF-throttled scroll handler using `getBoundingClientRect()` (scroll-spy and the panel-check trigger), a pre-tinted SVG grain, no blend modes, only the font weights used. `content-visibility` isn't used.
- Verified at 1440, 390 and 360px: no horizontal overflow, no console errors, tab bar visible at the hero, mid-page and footer (with and without reduced motion) and hidden on desktop, exactly one selected tab-bar item in Services and Work and none elsewhere.

## Notes before launch

- **Photos are Scherner's own, hotlinked** from `schernerelectric.com` (`van-hero.webp`, `van-angle.webp`, `jonathan-van.webp`, `recent-work-*.jpeg`). At launch, move them to the new host and add resized variants with `srcset`.
- **Logo:** the emblem is redrawn as vector geometry from `scherner-logo.png` (the diamond, the S, the vertical stroke and the three-bar ground symbol), and the lockup is outlined from Saira and Martian Mono. Swap in the master artwork if the company has one, then regenerate the favicon and app icons.
- **The OG video uses the panel set piece, not the van photo:** the client's photos couldn't be pulled into the build environment. Re-cut it with the hero photo once the originals are in hand.
- **No invented claims.** Every service description, FAQ answer, review, town and phrase comes from the live homepage and service pages. Reviews are quoted as published on the site.
- **Confirm before launch:** Nassau and Suffolk license numbers for the header and footer; the current Google rating and review count; business hours (not published anywhere, so none are shown); whether "same-day appointments" should stay in the trust row (the FAQ says "may be available"); whether the family/founder story behind "since 1968" can be told; whether Jonathan should be named in the van photo caption.
- **Form:** demo submit handler. Wire it to the office inbox, or post into Housecall Pro so leads keep landing in their scheduling.

## Files

- `index.html` — the page (inline CSS/JS; Google Fonts is the only external request besides Scherner's own photos)
- `logo.svg` (outlined lockup, `currentColor` wordmark), `emblem.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`
- `og/og-video.html` — 1200×630 composition driven by a deterministic `render(t)`; `og/og-video.mp4` (8 s, 60 fps H.264); `og/og-image.jpg` (final frame); `og/og-preview.gif`

## Social preview & metadata

Beats: the logo drops in → "The gold standard *in electrical service.*" rises → the panel door springs in → main breaker on → 14 circuits switch on as the labels are written → the years count to today → a ticker runs (licensed & insured, since 1968, services, 516-623-5160) at exactly 1px per frame → the mobile tab bar rises last.

- Live URL: https://scherner-electric.vercel.app
- `og:url` and the canonical point at the preview deploy, so Facebook and LinkedIn don't re-scrape the old site. **At launch, find-and-replace `https://scherner-electric.vercel.app` with `https://www.schernerelectric.com`** in `index.html`.
- `og:image` (1200×630 JPEG) and `og:video` (mp4) with full dimensions and alt text; Twitter `summary_large_image`.
- JSON-LD `@graph`: `WebSite`, `WebPage`, `ImageObject`, `VideoObject`, `Electrician` (address, phone, email, founding year, map, six towns plus both counties in `areaServed`, all 14 services in the offer catalog linked to their existing pages, Facebook and Instagram) and `FAQPage` matching the on-page FAQ. No self-serving rating or review markup.
