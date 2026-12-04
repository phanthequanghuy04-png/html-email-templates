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

## 2. What was NOT tested — and what changed on 2026-12-05

| Client / check | Status | Why / evidence |
|---|---|---|
| Gmail web (desktop) — delivery + content | ✅ **Tested 2026-12-05 01:56 (+07)** — see §2.1 | Both templates sent from the user's own Gmail to himself via the Gmail API; both arrived in the inbox and were read back with full content intact (headline, SUMMER30 code, prices, links, image URLs). **Visual rendering in Gmail web (desktop) was NOT screenshot-verified** — that still needs a browser opening Gmail web. (The Gmail **app** render WAS verified — see the next row and §2.2.) |
| Gmail app (Android) — visual rendering | ✅ **Tested 2026-12-05 02:06 (+07)** — see §2.2 | Real screenshots taken by the user on his own Android phone, in the Gmail app, of the two test emails sent 01:56. Both templates render correctly (header, hero image, headline, nav, prices). Screenshots: `screenshots/01-promo-gmail-app-android.png`, `screenshots/02-newsletter-gmail-app-android.png`. iOS Gmail app not tested (no iPhone). |
| Outlook.com | ❌ Not tested | No live browser access in this environment; needs a browser session logged in to Outlook.com |
| Outlook desktop (Windows, classic) | ❌ Not tested | No Windows machine; the VML button and ghost table — the two Outlook-specific pieces — are verified by code inspection only, not by a real Outlook render |
| Apple Mail | ❌ Not tested | No Apple device |
| Yahoo Mail | ❌ Not tested | No live browser access |
| PutsMail test send | ❌ Could not use | **PutsMail is retired.** `https://putsmail.com` (checked 2026-12-05) now shows "Litmus PutsMail has now been retired". The free no-signup send path in the original plan no longer exists |
| Litmus / Email on Acid / Parcel inbox previews | ❌ Not used | Paid tools; not purchased (free-only rule). Nothing in this repo claims "Litmus-tested" |

### 2.1 Gmail send test — what was actually done (2026-12-05 01:56 +07)

The PutsMail route is dead, so the test used the next free route that exists:
the user's own Gmail account, sending each template to himself.

- **Sent:** `01-promo-summer-sale` → subject `[TEST] Willow & Pine — Summer Sale 30% Off (HTML email test 2026-12-05)`, and `02-newsletter-monthly` → subject `[TEST] Monthly Newsletter (HTML email test 2026-12-05)`, both from `phanthequanghuy04@gmail.com` to `phanthequanghuy04@gmail.com` via the Gmail API (raw RFC 822 send of the exact template files, no edits). Both sends returned success and both messages appear in Sent + Inbox.
- **Delivered + read back:** both messages were re-read from the inbox minutes later. The Markdown body shows the full content intact: promo headline, `SUMMER30` code, struck-through old prices + new prices ($40→$28, $60→$42, $90→$63), all product/shop/unsubscribe links, and all image URLs. Newsletter: hero story, 3 product blocks, Team Updates / Events, footer links — all present.
- **Raw stored copy checked:** the raw message retrieved from Gmail is 20,564 bytes for the promo; it still contains all 7 `role="presentation"` tables, the VML `v:roundrect` button (×2), `mso-hide` preheader, `color-scheme` rules, `@media` queries and all inline `font-family: Arial` styles. **Caveat:** this is the message as Gmail *stores* it, not proof of how Gmail web *renders* it — Gmail's web UI rewrites HTML at render time, and that rewrite can only be checked by opening the message in Gmail web and screenshotting it.
- **What this proves:** Gmail accepts, delivers and preserves the templates' content and structure end-to-end (a real inbox test, not a code-only check). **What it does NOT prove:** pixel-level rendering in Gmail web/app, any Outlook rendering, or dark-mode rendering inside Gmail. Those still need a browser/device check (see §4). — **Update 02:06: the Gmail app render IS now proven — see §2.2 below. Gmail web (desktop) rendering and Outlook remain unproven.**

### 2.2 Gmail app render — screenshots from the user's own phone (2026-12-05 02:06 +07)

The user opened the two test emails (sent 01:56) in the Gmail app on his own Android phone and sent screenshots. Both are saved in `/screenshots/` — these are real Gmail app renders, not local Chromium renders:

| File | What it shows | Result |
|---|---|---|
| `01-promo-gmail-app-android.png` (945×2048) | Promo, Gmail app, Android phone (Vietnamese Gmail UI) | ✅ Pass — "WILLOW & PINE / SMALL-BATCH HOME GOODS · EST. 2019" header, hero waterfall image (600×280) and headline "The Summer Sale is…" all render correctly |
| `02-newsletter-gmail-app-android.png` (945×2048) | Newsletter, Gmail app, Android phone | ✅ Pass — "Willow & Pine" header, nav (Shop / New arrivals / Journal / Our story), greeting "Hi {{first_name}},", headline "Monthly Product Updates — December" and intro text all render correctly |

- **The `{{first_name}}` placeholder is visible raw in the newsletter screenshot** — that is expected: the plain HTML template uses `{{first_name}}` as a sample placeholder with an ESP merge-tag note in the code. On a real send, the ESP replaces it (the Mailchimp variant uses `*|FNAME|*`). It is not a rendering defect.
- **What this proves:** both templates render correctly in the Gmail app on Android (real client, real inbox, remote images loading). **What it does NOT prove:** Gmail web on desktop (different rendering path), Gmail app on iOS, dark mode inside the Gmail app, or any Outlook/Apple Mail rendering. Those stay "Not tested" (see §4).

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

1. **Gmail app render — ✅ DONE 2026-12-05 02:06** (see §2.2; screenshots in `/screenshots/`). Still open: **screenshot the two test emails in Gmail web on desktop** (the messages sent 2026-12-05 01:56 are already sitting in the inbox of `phanthequanghuy04@gmail.com` — subjects start with `[TEST]`): open each in Gmail web on desktop, screenshot, and save as `01-promo-gmail-desktop.png` / `02-newsletter-gmail-desktop.png` in `/screenshots/`. Only then can the report claim "rendered in Gmail web".
2. Send both templates to a real **Outlook.com** inbox and screenshot them there (needs a browser session logged in to Outlook.com).
3. If possible, open in **Outlook desktop (Windows)** to verify the VML button and the 600 px ghost table for real — that is the one client where a code-only check is weakest.
4. Open in **Apple Mail** if an Apple device is available; otherwise keep this report's "Not tested" line.
5. After those screenshots exist, update this report's §2 table and the README's testing section — and only then write "tested in Gmail and Outlook" in a gig or proposal. (What is already true today: "sent to a real Gmail inbox and delivered with content intact" — see §2.1.)
