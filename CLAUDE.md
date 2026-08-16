# It's Already Done Web Co — the business's own website

> **⚠️ Building a NEW client site? STOP and read the playbook first:**
> `C:\Users\flylo\Documents\Website Business\PLAYBOOK-building-client-sites.md`
> It contains the full pipeline (research → design → imagery → verify → ship →
> portfolio → pitch sheet), the quality bar, business rules, and every pitfall
> already hit once. Reusable tools live in `Website Business\tools\`.

## What this is

The service website for the user's website-building business: **It's Already
Done Web Co.** — websites for northeast Indiana small businesses, built
*before* the customer pays anything. This site is both the explanation of the
service and the proof of it (it has to look killer, since it sells design).

Business model (see `..\Website Business\` for private pricing docs):
- We build the site from public info, unprompted, and show it to the owner
- $99/month, no setup fee — hosting, domain & maintenance (model changed July
  2026; there is no $399 setup fee anymore)
- Updates requested by text/email, live within 2 business days
- Month-to-month, cancel anytime (service runs through the end of the paid
  month); client owns domain & content from day one, site source files free
  after six months of service (buyout quote before then)
- **Nolt's Marketplace is HIDDEN as of 2026-08-16 (Joe's call).** Repo
  `nolts-marketplace` was switched to PRIVATE, which took its GitHub Pages
  site offline (URL now 404s). Nothing was deleted — flip the repo back to
  public to restore it. On this site the folio card is commented out (search
  `HIDDEN 2026-08-16` in index.html) and the client packet under
  `Files for Nolts/` is untracked + gitignored (local copies intact).
- Flagship spec build / proof is now **Sandra D's Italian Garden** (repo
  `sandra-ds-italian-garden`) — it holds the hero mockup slot. NOT a client —
  no business has signed yet; every portfolio site is an uncontacted or
  in-progress prospect until Joe says otherwise. Joe tracks signed clients
  here as they land.

## Brand

- Name: **It's Already Done Web Co.** (short: Already Done)
- Domain: **alreadydoneweb.com** — purchased July 2026, registered at Porkbun,
  live as the GitHub Pages custom domain (HTTPS enforced, www works, old
  github.io URL redirects). Email: joe@ forwards to flylow3d@gmail.com via
  Porkbun forwarding + Gmail send-as; sarah@ also set up.
- Contact shown on site: joe@alreadydoneweb.com · (260) 449-1236 (real number — include on all contact references)
- Voice: confident, a little cheeky, zero agency jargon. The name is the
  pitch — every headline should sound like the work is finished because it is.
- Design: warm cream paper, Fraunces serif, sign-painter green + stamp red,
  red rubber-stamp motif done in CSS. (Original dark theme replaced July 2026.)
- Logo: green diamond with inscribed circle, corner notches, checkmark center
  (`assets/logo-diamond.png`, master). The geometry deliberately echoes the
  vintage **Greenlee Bros. trademark** — the user's family connection (see
  mrgreenlee.com). Previous round stamp logo kept as backup:
  `assets/logo-v1-circle.png`.

## Site structure

Single killer landing page, no build step, GitHub Pages:
- `index.html` — hero ("Your website? It's already done."), the 4-step
  workflow (build → show → decide → move in), Nolt's case study with device
  mockup, what's included, pricing ($399 + $99/mo), FAQ, contact CTA
- `css/style.css`
- `assets/` — Gemini-generated imagery (device mockups built from real
  screenshots of the Nolt's site via --ref)
- `print/` — business card: `business-card.html` (source of truth; edit +
  re-render via headless Chrome), `already-done-business-card-PRINT.pdf`
  (3.5×2 trim, ⅛" bleed, page 1 front / page 2 back), `preview.png`;
  `print/Payment/checkout-link-qr-code.png` — Square checkout QR
  (https://square.link/u/mhpktGnd), also copied to `..\Website Business\qr-payment.png`
  and embedded in every pitch sheet
- `Files for Nolts/` — assembled client packet (pitch + quick reference +
  agreement merged to one PDF). Sources live in `..\Website Business\`;
  re-render there and re-merge with pdf-lib to update

## Image generation

Same Node workflow as the Nolt's repo (`tools/gen_image.mjs`, key in `.env`,
gitignored — original source: fluxandthread repo):

```bash
node tools/gen_image.mjs "prompt" --out assets/x.png --ar 16:9 [--ref img.png]
```

Style anchor: dark studio scenes, soft green accent glow, photoreal devices.
Screenshots of finished client sites are the raw material — feed them as
`--ref` so mockups show REAL work, not lorem-ipsum fantasy UI.

## Deployment

- Repo: `flylow3d/already-done-web` (public) · GitHub Pages from main root
- Live: https://alreadydoneweb.com (custom domain since July 2026; the old
  https://flylow3d.github.io/already-done-web/ URL redirects to it)
- Relative links only.

## Session Log

### 2026-08-11 — Lily Pad: day/night twin designs + thelilypadboutique.com live
- Fixed mobile header clipping on the twilight site (padding shorthand was
  wiping .wrap's side padding) and got the real Facebook page URL from Joe
  (facebook.com/61590443773906) — all 4 site links updated, verified live.
- Pulled Jennifer's 9 public FB photos (shop is BRIGHT: pink walls, real
  crystal chandelier) into gitignored refs/ — NOT published, permission
  still pending. 4 rated site-worthy in refs/.../INDEX.md.
- Joe's call: keep twilight AND build a light twin. Shipped "sunlit pond"
  variant — cream/leaf-green/blush, drifting petals, armchair-on-lily-pad
  hero (Gemini, --ref'd to her real photos) + SVG armchair brand mark.
  Same copy, same honesty rules on both.
- Day/Night toggle in both headers (sun/moon pill, icons-only <900px),
  click-tested both directions. Day serves at root (Joe's pick), twilight
  at /night/, old /light/ path redirects.
- **thelilypadboutique.com is LIVE**: Joe purchased at Porkbun (his
  account, his ask), Joe entered the DNS records by hand after the Porkbun
  tab froze mid-automation (4 apex A records to GitHub + www CNAME, parking
  records deleted, MX/SPF kept). CNAME file + gh api set the Pages domain,
  HTTPS enforced, stale edge-cache 404 cleared with a rebuild. Both
  versions still noindex — unapproved concept at a real business address.
- Portfolio folio card repointed github.io -> thelilypadboutique.com/night/
  (card art is the twilight shot). Open with Jennifer: tell her Joe holds
  the domain for her, email .com confirm, photo permission, opening date.

### 2026-08-06 — The Lily Pad Boutique (spec #22, friend-of-Joe build)
- Joe brought this one himself: friend **Jennifer Davis** is opening The
  Lily Pad Boutique (home decor + outdoor decor + baby clothing) at
  313 W Main St, Gas City. Brief: gear the site to the feeling of their
  chandelier-over-the-pond Facebook brand art.
- Built + shipped `lily-pad-boutique` (first repo `the-lily-pad-boutique`
  got permanently wedged in GitHub's Pages deploy queue — uncancellable
  zombie run; republished under the shorter name, Joe deletes the dead
  repo himself) — new personality **enchanted
  twilight pond** (Great Vibes/Marcellus/Mulish, midnight indigo + gold +
  lily blush, CSS firefly animation, first build art-directed by the
  client's own artwork; Gemini imagery --ref'd to it). Gemini credits
  RESET for August — generation works again.
- Honesty: brand-new business, zero web footprint — no hours/phone/
  opening date asserted ("opening soon — follow Facebook"). FB email
  typo (`@yahoo.con`) NOT published; Joe to confirm .com with Jennifer.
  Site links an FB *search* until Joe supplies the real page URL.
- RDAP same-day: thelilypadboutique.com + 3 Gas City variants ALL free —
  the exact-match being available is the pitch hook (7+ same-name
  boutiques in other states outrank her).
- Portfolio: +1 folio card, count 20 → 21 shown. Pitch sheet (1-pager),
  how-to sheet, visit kit re-merged to 40 pages, pitch book to 20 pages.

### 2026-07-19 — Sandra D's Italian Garden: first structure-experiment build (#21)
- Joe asked for one more spec build with a *completely different structure*
  plus animations. Scouted 5 fresh verified targets (Auburn/Grabill/Garrett/
  Hamilton); Joe picked **Sandra D's Italian Garden** (Auburn's #1-rated
  restaurant; old domain dead & listed for sale — the pitch hook).
- Built and shipped `sandra-ds-italian-garden`: a one-page scroll-story
  ("an evening at Sandra D's") — no header, floating course-list dot nav,
  sticky course scenes, self-drawing 25-year timeline, count-up stats,
  review marquee, letter-stagger hero; all vanilla JS, reduced-motion safe.
- Honesty rules: NO prices (menu photo is c.2019), no reservations/alcohol
  claims (sources conflict), no personal email. Wine hallucinations edited
  out of imagery; Gemini hit its spend cap mid-fix so the last two text
  fixes were done with local PowerShell pixel surgery.
- Portfolio: +1 folio card, count 20 → 21. Pitch sheet (RDAP same-day:
  3 clean domains free; old exact-match = reseller, extra-cost row),
  how-to sheet, kit re-merged to 38 pages, pitch book 19.
- Tooling: `Website Business\tools\measure2.mjs` (fixed mobile measurer —
  CSS-readiness poll, fresh profile, target-by-URL); fonts moved to <link>
  (never @import — it blocks the whole stylesheet); playbook updated.
- Gemini credits are EXHAUSTED (monthly spend cap) — no image generation
  until Joe raises it at aistudio.google.com.

### 2026-07-17 — Six new spec builds (4 shipped) + Leo outreach draft
- Drafted the first-ever client outreach message (Facebook Messenger, Leo
  Barber Shop, domain-for-sale hook) — Joe to send. Channel research showed
  none of our spec targets publish a usable business email; FB/phone is the
  channel for this crowd.
- Scouted 9 verified new targets; Joe picked SIX new spec builds. Deep
  research + client CLAUDE.md written for all six.
- **Shipped live:** Jeny's Tacos (`jenys-tacos`, vibrant fiesta), Big D's
  Bait & Tackle (`big-ds-bait-and-tackle`, rugged lakeside outfitter),
  Waterloo Antique Mall (`waterloo-antique-mall`, nostalgic Americana),
  Addictions BodyArt (`addictions-bodyart`, neo-traditional flash art).
- **Also shipped same session after Joe topped up Gemini credits:** Cedar
  Creek Produce (`cedar-creek-produce`, sunny orchard almanac) and The Pet
  Social (`the-pet-social`, friendly modern rounded — KNOWING playbook
  exception: they have a Google Sites site on pet-social.com; pitch framed
  as a friendly upgrade of their own domain, decided by Joe). **All six
  builds live.**
- Portfolio on this site updated twice: 6 new .folio cards + screenshots,
  spec count 14 → 20. Pitch sheets + how-to sheets + PDFs for all six;
  visit kit re-merged to 36 pages; playbook registry/styles/pitfalls
  updated (measure.mjs timing fix, Python now at C:\Python314, absolute
  paths for Edge --print-to-pdf, check assets/ after Gemini batches).
