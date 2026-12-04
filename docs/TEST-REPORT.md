# Test Report — HTML Email Templates

**Date:** 2026-12-05
**Tester:** Quang Huy Phan (builder)
**Scope:** `01-promo-summer-sale` (generic + Mailchimp variant) and
`02-newsletter-monthly` (HTML + plain-text version).

> **Honesty note:** this report lists only what was actually tested. Nothing
> here claims Litmus, Email on Acid, or any paid inbox-preview test — none was
> used. Anything marked "Not tested" is genuinely untested, not assumed to pass.

## 1. What was tested — and passed

### 1.1 Automated code checks (2026-12-05, scripted, 60 checks — all passed)

Run against all 3 HTML files:

- File size under 100 KB (Gmail clips at ~102 KB):
  `promo-summer-sale.html` 19,874 bytes; `promo-summer-sale-mailchimp.html`
  20,958 bytes; `newsletter-monthly.html` 24,669 bytes.
- No `<script>`, no `display: flex/grid`, no `float:`, no external CSS
  `<link>`, no CSS `var()`, no `<section>`/`<main>` layout tags.
- Every `<table>` has `role="presentation"`, `cellpadding="0"`,
  `cellspacing="0"`, `border="0"` (7 tables in the promo, 11 in the
  newsletter).
- Every `<img>` has `alt`, `width` and `height` (7 images in the promo,
  4 in the newsletter).
- MSO conditionals + 600 px ghost table + `<o:PixelsPerInch>96</o:PixelsPerInch>`
  present in all files.
- Bulletproof VML button (`v:roundrect` + `w:anchorlock`) present in all files.
- Hidden preheader (`mso-hide: all`) present in all files.
- Dark mode: `color-scheme: light dark` meta + `:root`, `@media
  (prefers-color-scheme: dark)` and `[data-ogsc]` rules present in all files.
- 600 px container (`width="600"` + `max-width: 600px`) and a mobile media
  query (`max-width: 620px`) present in all files.
- Promo specifics: "30% off" + `SUMMER30`, hero `600×280`, 3 products at
  `180×180` with struck-through old price + new price, dashed code block,
  social icons with alt text, "View in browser" link, fake address.
- Mailchimp variant: 11 `mc:edit` regions, 2 `mc:repeatable` product rows,
  `*|FNAME|*` greeting, `*|UNSUB|*`, `*|ARCHIVE|*`, `*|LIST:ADDRESS|*`.
- Newsletter specifics: hero story + "Read more" button, 3 repeatable product
  blocks (`<!-- REPEATABLE BLOCK START/END -->` × 3), Team Updates / Events
  2-column section, 11 `<!-- EDIT TEXT HERE -->` comments, 4
  `<!-- REPLACE IMAGE URL HERE -->` comments, `{{first_name}}` sample
  placeholder with an ESP merge-tag note, footer unsubscribe / preferences /
  address, plain-text `.txt` version mirroring the HTML content.

### 1.2 Remote image URLs are live (2026-12-05, `curl`)

All 11 image URLs referenced by the templates returned **HTTP 200**:

- 8 Picsum photos (hero 600×280, 3 products 180×180, newsletter hero
  600×280, 3 blocks 200×150) — verified with `curl -L`, final status 200.
- 3 Icons8 social icons (Instagram, Facebook, X) — HTTP 200.

### 1.3 Local Chromium renders — 8 real screenshots (2026-12-05)

Rendered with headless Chromium (Playwright `chromium-1255`) from the actual
HTML files — 4 per template, in `/screenshots/`:

| File | What it shows | Result |
|---|---|---|
| `01-promo-chromium-desktop.png` | Desktop 1280 px, images on | ✅ Pass — 2-column product grid, dashed SUMMER30 box, button, footer all render |
| `01-promo-chromium-mobile.png` | Mobile 375 px | ✅ Pass — product row stacks to 1 column, button goes full-width, no horizontal overflow |
| `01-promo-chromium-images-blocked.png` | Desktop, all images blocked | ✅ Pass — headline, prices, code, buttons and alt text all still readable |
| `01-promo-chromium-dark-mode.png` | Desktop, `prefers-color-scheme: dark` | ✅ Pass — dark container (#262626), light headings; footer links readable (fixed during testing, see §3) |
| `02-newsletter-chromium-desktop.png` | Desktop 1280 px, images on | ✅ Pass — hero story, 3 product blocks, Team Updates / Events 2-column, footer all render |
| `02-newsletter-chromium-mobile.png` | Mobile 375 px | ✅ Pass — product blocks and Team/Events stack to 1 column, no overflow |
| `02-newsletter-chromium-images-blocked.png` | Desktop, all images blocked | ✅ Pass — all text, prices, links and alt text readable without images |
| `02-newsletter-chromium-dark-mode.png` | Desktop, dark mode | ✅ Pass — dark container, readable text and links |

**Method note (important):** headless Chromium in this environment cannot
reach the internet — its requests to the image hosts fail with
`net::ERR_TUNNEL_CONNECTION_FAILED` even through the machine's egress proxy
(`curl` reaches the same URLs fine, HTTP 200). So for the desktop / mobile /
dark-mode screenshots, the image requests were intercepted and fulfilled with
local copies of the **exact same files** (downloaded with `curl` from the
referenced URLs, byte-identical). The HTML files themselves still reference
the remote absolute URLs. These screenshots therefore prove the **layout,
stacking, live text and dark-mode CSS** of the real templates — they are NOT
screenshots of Gmail or Outlook.

## 2. What was NOT tested

| Client / check | Status | Why |
|---|---|---|
| Gmail web (desktop) | ❌ Not tested | No live browser / Gmail access in this build environment |
| Gmail app (Android / iOS) | ❌ Not tested | No device access in this environment |
| Outlook.com | ❌ Not tested | No live browser access in this environment |
| Outlook desktop (Windows, classic) | ❌ Not tested | No Windows machine; the VML button and ghost table — the two Outlook-specific pieces — are verified by code inspection only, not by a real Outlook render |
| Apple Mail | ❌ Not tested | No Apple device |
| Yahoo Mail | ❌ Not tested | No live browser access |
| PutsMail test send | ❌ Could not use | **PutsMail is retired.** `https://putsmail.com` (checked 2026-12-05) now shows "Litmus PutsMail has now been retired". The free no-signup send path in the original plan no longer exists |
| Litmus / Email on Acid / Parcel inbox previews | ❌ Not used | Paid tools; not purchased (free-only rule). Nothing in this repo claims "Litmus-tested" |

## 3. Issues found during testing — and fixed

1. **Dark-mode link contrast (promo, found 2026-12-05):** the "Browse all
   sale items" link and the footer links used dark green (`#2e4a3d`) on the
   dark container (`#262626`) — nearly unreadable. Fixed by adding a
   `.dm-link` class that switches to light sage (`#9db8a8`) in dark mode
   (both `prefers-color-scheme` and `[data-ogsc]` rules). Verified in the
   re-rendered dark-mode screenshot.
2. **Social icons too dark for dark mode (promo, found 2026-12-05):** the
   icons were dark green (`#2e4a3d`), invisible on a dark background. Changed
   to a mid sage-grey (`#7a8a80`) that reads on both light and dark
   backgrounds. Verified in both screenshots.

No other rendering defects were found in the local renders.

## 4. Still needed before claiming "tested in Gmail / Outlook"

1. Send both templates to a real inbox (Gmail's "send test email" flow, or
   any free SMTP) and open them in **Gmail web + Gmail app + Outlook.com**;
   take screenshots and replace/add them in `/screenshots/` with honest
   filenames (e.g. `01-promo-gmail-desktop.png`).
2. If possible, open in **Outlook desktop (Windows)** to verify the VML
   button and the 600 px ghost table for real — that is the one client where
   a code-only check is weakest.
3. Open in **Apple Mail** if an Apple device is available; otherwise keep
   this report's "Not tested" line.
4. After those screenshots exist, update this report's §2 table and the
   README's testing section — and only then write "tested in Gmail and
   Outlook" in a gig or proposal.
