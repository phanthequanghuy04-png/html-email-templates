# Template 01 — Promotional email: "Summer Sale — 30% Off"

A hand-coded, table-based promotional email for a fictional home-goods shop
(**Willow & Pine** — fictional brand, demo only). Built to render correctly in
Outlook (including classic Outlook on Windows), Gmail and Apple Mail.

## Files

| File | What it is |
|---|---|
| `promo-summer-sale.html` | Generic version — paste into any email platform (19 KB) |
| `promo-summer-sale-mailchimp.html` | Mailchimp-ready version — same design + `mc:edit` regions and merge tags (21 KB) |

Both files are under 100 KB (Gmail clips messages over ~102 KB).

## What's inside

- 600 px table-based layout, nested tables, `role="presentation"`,
  `cellpadding="0" cellspacing="0" border="0"` on every table
- All important CSS inlined; `<style>` holds only resets, the mobile media
  query and dark-mode rules
- MSO conditionals + 600 px ghost table + `PixelsPerInch 96` for Outlook
- Bulletproof VML button ("Shop the Sale") for classic Outlook
- Hero image 600×280 (absolute URL, alt text, width/height), live-text headline
- 2-column product row with 3 products (180×180 image, name, struck-through
  old price + new price, small button) — stacks to 1 column on mobile
- Discount code block (`SUMMER30`) with a dashed border; expiry as plain text
  ("Ends Sunday, 11:59 PM") — no JavaScript
- Hidden preheader, visible unsubscribe link, fake postal address, social
  icons with alt text
- Dark mode via `color-scheme`, `@media (prefers-color-scheme: dark)` and
  `[data-ogsc]` (Outlook app)
- No flex/grid/float, no JavaScript, no external CSS, no CSS variables,
  web-safe fonts with fallbacks

## Edit in 5 minutes (no coding needed)

1. **Text** — search for `<!-- EDIT TEXT HERE -->` and change the text right
   below it (headline, subtext, code, product names, prices, footer).
2. **Images** — search for `<!-- REPLACE IMAGE URL HERE -->` and swap the
   `src` URL. Keep the same pixel size (hero 600×280, products 180×180) and
   update the `alt` text to describe the new image.
3. **Links** — search for `<!-- EDIT LINK HERE -->` and change the `href`
   (buttons, products, unsubscribe, social icons).
4. **Discount code** — change `SUMMER30` and the "Ends Sunday" line in the
   dashed code block.

## Mailchimp version

Import: Mailchimp → Campaigns → Email templates → Code your own → Paste in
code. Editable regions use `mc:edit` (headline, subtext, code block, each
product name/price); the greeting uses `*|FNAME|*`, "View in browser" uses
`*|ARCHIVE|*`, unsubscribe uses `*|UNSUB|*`, and the footer address uses
`*|LIST:ADDRESS|*`. Product rows are marked `mc:repeatable` so you can
duplicate them in the editor.

## Images

Placeholder photos come from Picsum (`picsum.photos`) and social icons from
Icons8 — both hotlinked by absolute URL. Replace them with your own hosted
product photos before sending to real customers.

## Testing

See [`../docs/TEST-REPORT.md`](../docs/TEST-REPORT.md) for exactly what was
tested (local Chromium renders: desktop, mobile, images-blocked, dark mode)
and what is still pending (real Gmail / Outlook / Apple Mail checks).
