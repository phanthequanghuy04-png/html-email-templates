# HTML Email Templates — hand-coded, Outlook-safe techniques

By **Quang Huy Phan** — Frontend Developer (React, TypeScript, Tailwind CSS,
Node.js), Hue, Vietnam.

**Live preview:** https://phanthequanghuy04-png.github.io/html-email-templates/ (each template opens as its own file — index page links both).

## What this demo proves (in 10 seconds)

1. **The code follows email rules, not web rules.** Table-based 600 px layout,
   nested tables, all important CSS inlined, MSO conditionals + 600 px ghost
   table + VML bulletproof buttons — built with Outlook-safe techniques (Outlook desktop rendering not yet tested — see TEST-REPORT.md)
   (classic Outlook on Windows uses the Word rendering engine: no flex, no
   grid, no `max-width`).
2. **It renders with images blocked.** Live text, not one big image: headline,
   prices, discount code and buttons are all real text, and every image has
   alt text. Screenshots in `/screenshots/` prove it.
3. **A client can edit it without touching code.** Every editable spot is
   marked with `<!-- EDIT TEXT HERE -->`, `<!-- REPLACE IMAGE URL HERE -->`
   or `<!-- EDIT LINK HERE -->`, and the newsletter's product blocks are
   wrapped in `<!-- REPEATABLE BLOCK START/END -->` comments for copy/paste.

## Edit text, images or links in 5 minutes

1. **Text** — open the `.html` file, search for `EDIT TEXT HERE`, change the
   text right below the comment.
2. **Images** — search for `REPLACE IMAGE URL HERE`, swap the `src` URL
   (keep the same size: hero 600×280, promo products 180×180, newsletter
   blocks 200×150) and update the `alt` text.
3. **Links** — search for `EDIT LINK HERE`, change the `href`.
4. **Add a product to the newsletter** — copy one whole
   `REPEATABLE BLOCK START … END` section and paste it after the matching
   `END` comment.

No build step, no dependencies, no JavaScript. One `.html` file per template.

## Templates

| # | Template | Files | Size |
|---|---|---|---|
| 01 | **Promotional — "Summer Sale, 30% Off"** (fictional brand Willow & Pine) | `promo-summer-sale.html` (generic) + `promo-summer-sale-mailchimp.html` (Mailchimp-ready: `mc:edit` regions, `*\|FNAME\|*`, `*\|UNSUB\|*`, `*\|ARCHIVE\|*`) | 19 KB / 21 KB |
| 02 | **Newsletter — "Monthly Product Updates"** (same fictional brand) | `newsletter-monthly.html` + `newsletter-monthly.txt` (plain-text version) | 25 KB / 2 KB |

Both are under 100 KB (Gmail clips messages over ~102 KB, hiding the footer
and the unsubscribe link).

## What each template contains

- **01 Promo:** hidden preheader · "View in browser" link · hero image 600×280
  + live-text headline · dashed discount-code block (`SUMMER30`, "Ends Sunday,
  11:59 PM") · bulletproof VML "Shop the Sale" button · 2-column product row
  (3 products: 180×180 image, name, struck-through old price + new price,
  "Shop now" button) stacking to 1 column on mobile · footer with visible
  unsubscribe, fake address and social icons with alt text.
- **02 Newsletter:** header + text nav · greeting with a `{{first_name}}`
  sample placeholder (with a note: replace it with your platform's merge tag
  before sending) · hero story + "Read more" VML button · 3 repeatable
  product blocks · 2-column Team Updates / Events stacking on mobile · footer
  with unsubscribe, preferences and address.

Both: 600 px table layout, `role="presentation"`, all CSS inlined
(`<style>` holds only resets, the mobile media query and dark-mode rules),
MSO ghost table + `PixelsPerInch 96`, dark mode via `color-scheme` +
`prefers-color-scheme` + `[data-ogsc]`. No flex/grid/float, no JavaScript, no
external CSS, no CSS variables, web-safe fonts with fallbacks.

## Screenshots

Real renders of the actual HTML files (headless Chromium, 2026-12-05) —
desktop, mobile (375 px), images-blocked, and dark mode, 4 per template:

![Promo — desktop](screenshots/01-promo-chromium-desktop.png)
![Newsletter — desktop](screenshots/02-newsletter-chromium-desktop.png)

Full set in [`/screenshots/`](screenshots/) — files are named by template and
render (`chromium-desktop`, `chromium-mobile`, `chromium-images-blocked`,
`chromium-dark-mode`).

> These are local browser renders of the HTML files, **not** Gmail/Outlook
> screenshots. See [`docs/TEST-REPORT.md`](docs/TEST-REPORT.md) for the honest
> test status. Update 2026-12-05: both templates were **sent to a real Gmail
> inbox and delivered with all content intact** (see TEST-REPORT §2.1), and
> **both render correctly in the Gmail app on Android** — real screenshots
> from my phone, 2026-12-05 02:06 (see TEST-REPORT §2.2). Gmail web (desktop)
> *visual rendering* is still un-screenshot-verified, and Outlook desktop /
> Apple Mail remain untested. Nothing here claims "Litmus-tested".

## What I can do for your email

- **$15** — one responsive template coded from your Figma/JPG design
  (table-based, inline CSS, Outlook-safe techniques), 2 days.
- **$30** — template + Mailchimp/Klaviyo setup (editable regions, merge tags,
  import help), 3 days.
- **$50** — two templates, or template + matching email signature, 4 days.

2 revisions included; free render-bug fixes for 7 days after delivery. I work
from your design (Figma/JPG/PDF) — no design-from-scratch, no AMP for Email,
no dynamic Liquid/Klaviyo flows (yet).

## Repo structure

```
html-email-templates/
├── 01-promo-summer-sale/
│   ├── promo-summer-sale.html            # generic version
│   ├── promo-summer-sale-mailchimp.html  # Mailchimp-ready version
│   └── README.md
├── 02-newsletter-monthly/
│   ├── newsletter-monthly.html
│   ├── newsletter-monthly.txt            # plain-text version
│   └── README.md
├── screenshots/                          # 8 real local renders
├── docs/
│   └── TEST-REPORT.md                    # honest test report
└── README.md
```

## Notes

- **"Willow & Pine" is a fictional brand** created for this demo; the address
  (14 Meadow Lane, Portland, OR 97205) is fake, links point to `example.com`,
  and placeholder photos are from Picsum / Icons8 — replace them with your
  own brand, links and hosted photos before sending.
- No Litmus/Email on Acid was used (paid tools); testing was done with
  scripted code checks, live URL checks, local Chromium renders, a real
  Gmail send test (both templates delivered to a real inbox, content verified
  on read-back), and real Gmail app screenshots from my phone — see the test
  report for the full, honest account.
