# apartment.ag-renovations.co.uk

Google Ads landing page for complete flat (apartment) refurbishments. Same family as the kitchen page (forest greens,
mint, brass, DM Sans) with its own centrepiece: a floor plan of a flat that changes through the stages of the work.

No build step: plain HTML and one CSS file. Edit, then push.

## What's in this repo

| Path | What it is |
|---|---|
| `index.html` | The page, including all scripts. The master copy: edit here only. |
| `css/apartment.css` | All styles. The top part is the kitchen page's theme; the apartment-only styles are at the end, under "apartment page (v1)". If you change this file, bump `css/apartment.css?v=` in `index.html` in the same commit. |
| `images/optimized/` | Andrius's photo, the award photo, commercial client photos, accreditation marks, partner logos. |
| `images/on-site/` | The on-site photo of one of our fitters (shown in "The works" step). |
| `images/reviews/` | Stevie Downard's four flat photos from their Google review (`full/` for the photo viewer, `low/` for the card). |
| `images/placeholders/` | Placeholder images. No longer used by the gallery; `review-photo.webp` may still be. |
| `images/videos/` | Poster frames for the three YouTube videos in the gallery (taken from the videos' own thumbnails). |
| `images/kitchens/` | Three kitchen projects copied from the kitchen page (Ealing, Kensal, Croydon), same files. |
| `images/bathrooms/` | Three bathroom projects copied from the bathroom page (Aldersbrook = Project-01, Hounslow = Project-06, Poplar = Project-08), renamed by area. |
| `images/flats/` | Created by the photo script for real flat photos. |
| `images/og-image.jpg` | The preview image shown when the link is shared (1200 x 630). |
| `optimize_flat_photos.py` | Converts raw photos to AVIF and WebP at four sizes, removes all metadata including GPS, and writes a ready gallery tile. |
| `make_staging.py` | Writes the staging copy next to this folder (tracking off, noindex, form sends nothing). |
| `CNAME`, `robots.txt` | Production only. |

## How the page works

- **Section order (Dec 2026 conversion pass):** hero, one contract, the floor plan, our work, reviews, the process,
  before you start, accountability, the enquiry form, questions, closing. Results and reviews come before the process;
  the two planning points (moving out, building approvals) come after it.
- **Hero:** a small line saying what the page is in the words people search for ("London flat & apartment
  renovation"), the headline, then three tap options ("Where are you with the flat?"). A tap records the answer and
  jumps straight to step 2 of the enquiry form. Under the options: the Google rating and one line from HMM's review,
  word for word, linking down to the reviews. The arched frame shows the finished floor plan (original line art,
  labelled as an illustration), so the hero needs no photo. On phones and tablets the headline and the options come
  first and the drawing after them, so the options are on the first screen.
- **Calling:** the header phone number is a round call button on phones, and the phone bar at the bottom has "Call"
  next to "Book a free site visit". Every `tel:` link counts as the phone conversion (live site only).
- **A way to book** closes the one contract, floor plan, gallery, reviews and before-you-start sections (`.cta-foot`).
- **Reviews on phones** are one swipe row, each quote cut to a few lines; the full text opens on Google.
- **Beside the form:** three ticks under the button (free site visit, itemised proposal, no obligation) and the
  opening of Luke Holland's review, word for word, under the form.
- **Enquiry form:** three steps (where they are with the flat, preferred start, contact details). It posts to the same
  Zapier hook as the bathroom and kitchen pages with `project_type=Apartment Refurbishment` and
  `lead_source=Google Ads Apartment Landing Page`. The two answers are sent as `project_stage` and `start_timeline`,
  and also written at the top of `message`, so they reach the CRM even if the Zap only maps the original fields.
- **Conversion:** the Ads form conversion (same action as the bathroom and kitchen pages) fires only on a confirmed
  2xx from Zapier. On failure the visitor sees a "call us" message and nothing is counted. Phone taps count as the
  phone conversion only on `apartment.ag-renovations.co.uk`.
- **GA4 events** for funnel analysis: `form_step`, `contract_toggle`, `plan_select` and `plan_tour` (the floor plan),
  `gallery_open`, `video_play`, `cta_click`.
- **Gallery ("Our work across London"):** three groups of three tiles: video tours, kitchens, bathrooms. There are not
  yet enough whole-flat photos, so the kitchen and bathroom projects come from the kitchen and bathroom pages. A video
  tile shows a still; the YouTube player (privacy-enhanced `youtube-nocookie.com`) loads only when the visitor taps
  it, inside the same viewer as the photos, and is removed when the viewer closes.
- **The floor plan ("How a flat is rebuilt, stage by stage"):** seven stages (strip-out, new layout, electrics,
  plumbing and heating, plastering, kitchen and bathrooms, floors and carpentry, decorating and handover). The first
  time it is seen, the flat as it is draws itself; then the stages play like stories (pausable, with arrows, and
  tap-to-advance on phones). Walls coming down are dashed brass, new walls draw in, and the services fade once they
  are plastered over. Room labels are hidden on small phones; the caption carries the story there.
- **Before you start:** two cards, moving out and building approvals, with small line drawings that draw once.
- **The drawing line:** one fine line runs down the page margins as the visitor scrolls, as on the kitchen page.
  Give any new section an `id` and add it to the `sides` lists in the thread script.
- Everything stays still for visitors who have reduced motion switched on.

## Confirmed facts this page uses (Nov 2026)

- Direct quotes typically 10-15% lower than through a matching service: applies to full refurbishments (Andrius).
- Plastering, carpentry, flooring, kitchens, bathrooms and decorating by our own team. Electrical work by NICEIC
  certified electricians and gas by Gas Safe registered engineers, coordinated by us. The page does not say who does
  plumbing.
- Clients cannot live in the flat during the work. Clients usually change the layout, so the flat is stripped out at
  once.
- Approvals from the freeholder or managing agent are the client's responsibility; for an additional cost we can
  appoint an agent to handle them.
- No response-time promise and no standard duration anywhere on the page.

## Before the first launch

1. **Placeholders:** none left (the three gallery placeholders were replaced by videos, kitchens and bathrooms).
   `(Select-String -Path index.html -Pattern "PLACEHOLDER").Count` must return `0` before launch.
2. **Subdomain:** `apartment.ag-renovations.co.uk` is a working name until the Keyword Planner check ("flat" vs
   "apartment"). It appears in `CNAME`, the canonical and `og:` tags, the schema `image`, and the phone-conversion
   hostname check in the script.
3. **Review figures** checked live on the day: the page shows Google 5.0 from 64 and Trustpilot 4.8 from 53, checked
   on 8 December 2026. The Google figure appears in three places (under the hero options, the hero trust row and the
   reviews section) and the Trustpilot figure in the reviews section; change them together.
4. **Photo rights:** every gallery photo and video is real A&G work that A&G has the right to use; every review photo has the
   reviewer's permission (Stevie Downard: four photos). Areas only on captions, never streets or postcodes.
5. **Wording written for this page, to confirm:** "doors, frames and skirting" (floors and carpentry stage), "Most
   London flats are leasehold" (before you start), and "Most of our full refurbishments include layout changes" (FAQ).
6. **Review wording:** Helen, E14's quote was read from a low-resolution screenshot; check it word for word against
   Google. Replace each review card's link with that review's own share link (marked `REVIEW LINK`).
7. **Zap mapping:** confirm the CRM files `Apartment Refurbishment` as "Complete apartment or home refurbishment".
8. **Test the live form once before any campaign points here**, with "TEST" in the message, and confirm it reaches the
   CRM labelled as an apartment enquiry.

## Adding flat projects

The gallery shows one tile per project: the cover photo, the project name, a short line and the photo count. Tapping
a tile opens that project's photos only. Pick 5 to 9 photos per project with no near-duplicates.

1. Put the chosen photos in `photos-raw/<area>/` (git-ignored), e.g. `photos-raw/fulham/`, renamed so the cover photo
   sorts first. iPhone RAW (.DNG) and HEIC are fine.
2. `pip install pillow rawpy pillow-heif`, then `python optimize_flat_photos.py fulham "Flat in Fulham"`.
3. Add a "Flats" group to the gallery (an `<h3 class="gal-group">Flats</h3>` and its own `<div class="ptiles">`,
   after "Video tours"), paste the generated `project-fulham.html` inside it, write the cover alt text and the short
   line, then deploy as usual. Once there are three flats, the kitchen and bathroom groups can be cut back.

## Reviews on the page

Seven Google reviews, chosen because they are about flats or whole homes: Stevie Downard (featured, with four photos
of the flat), HMM, Marco Pisoni, Helen E14, Gou Run, Sarah Dawkins and Luke Holland. The other six are text only until
those clients' photos are available.

Review text is quoted word for word. Where "…" appears, a passage was left out: staff names other than Andrius, any
mention of the platform the client booked through, and lines that don't fit a flat refurbishment (Helen's "I didn't
have to move out even for one night", a house project; Stevie's em dash sentence opener, per the no-em-dash rule).
Reviews from people who share Andrius's surname, and from Mindaugas, are not used.

To give a text-only review its photos, copy the photo button from Stevie's card (`<button class="rphotos">`) into that
card, above its `REVIEW LINK` comment, and point it at the new photos in `images/reviews/`.

## Every deploy (staging, then live)

1. Edit `index.html` (and `css/apartment.css` if needed) in this folder.
2. `python make_staging.py`, then commit and push the staging repo. Review at
   `https://a-g-renovations-ltd.github.io/apartment-landing-page-staging/` on desktop and phone.
3. In this folder: `git remote -v` must show `A-G-Renovations-Ltd/apartment-landing-page`.
4. `git status`, then `git log --oneline -3` and note the top hash as your rollback point.
5. Checks before pushing: `hooks.zapier.com` appears exactly once; `AG_STAGING = false`; no `noindex`; `CNAME` reads
   the chosen subdomain; `robots.txt` says `Allow: /`; PLACEHOLDER count is 0 (for launch).
6. Commit, push, wait about 3 minutes, check in a private window.

## Domain safety

Do not verify `ag-renovations.co.uk` at organisation level while any A&G page lives outside the A-G-Renovations-Ltd
organisation: it takes those pages offline. Leave GitHub Pages switched off on the production repo until launch day,
because the `CNAME` file points Pages at the subdomain before its DNS record exists. Launch-day DNS at one.com is one
new record only (`apartment` CNAME to `a-g-renovations-ltd.github.io`); no existing record changes.
