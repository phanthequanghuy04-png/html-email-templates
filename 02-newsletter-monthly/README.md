# Template 02 — Monthly newsletter: "Monthly Product Updates"

A hand-coded, table-based monthly newsletter for a fictional home-goods shop
(**Willow & Pine** — fictional brand, demo only). Same email-safe rules as
Template 01, with reusable blocks a non-technical client can copy/paste.

## Files

| File | What it is |
|---|---|
| `newsletter-monthly.html` | The newsletter (25 KB, under the 100 KB Gmail clip limit) |
| `newsletter-monthly.txt` | Plain-text version — same content, for clients that prefer text and for deliverability |

## What's inside

- 600 px table-based layout, nested tables, `role="presentation"`,
  `cellpadding="0" cellspacing="0" border="0"` on every table
- All important CSS inlined; `<style>` holds only resets, the mobile media
  query and dark-mode rules
- MSO conditionals + 600 px ghost table + `PixelsPerInch 96` for Outlook
- Hero story (image 600×280 + headline + summary) with a bulletproof VML
  "Read more" button
- **3 repeatable product blocks** — each wrapped in
  `<!-- REPEATABLE BLOCK START -->` … `<!-- REPEATABLE BLOCK END -->`
  comments, so the client can copy/paste a whole block to add another product
- 2-column "Team Updates / Events" section that stacks to 1 column on mobile
- Footer with unsubscribe, preferences, website, archive and a fake postal
  address
- Hidden preheader, alt text on every image, web-safe fonts with fallbacks
- Dark mode via `color-scheme`, `@media (prefers-color-scheme: dark)` and
  `[data-ogsc]` (Outlook app)
- No flex/grid/float, no JavaScript, no external CSS, no CSS variables

## Edit in 5 minutes (no coding needed)

1. **Text** — search for `<!-- EDIT TEXT HERE -->` and change the text right
   below it.
2. **Images** — search for `<!-- REPLACE IMAGE URL HERE -->` and swap the
   `src` URL. Keep the same pixel size (hero 600×280, product blocks 200×150)
   and update the `alt` text.
3. **Links** — search for `<!-- EDIT LINK HERE -->` and change the `href`.
4. **Add another product** — copy everything between one
   `<!-- REPEATABLE BLOCK START -->` and its matching
   `<!-- REPEATABLE BLOCK END -->` and paste it right after that END comment,
   then change the image, title, text and link.
5. **First-name greeting** — the template says `Hi {{first_name}},`.
   `{{first_name}}` is a SAMPLE placeholder: before sending, replace it with
   your platform's merge tag — `*|FNAME|*` in Mailchimp,
   `{{ first_name }}` in Klaviyo, `{{ person.first_name }}` in
   ActiveCampaign. Never send with the placeholder still in it.

## Plain-text version

`newsletter-monthly.txt` mirrors the HTML content with all links spelled out.
Most email platforms let you paste it as the plain-text part when you import
the HTML.

## Images

Placeholder photos come from Picsum (`picsum.photos`) — hotlinked by absolute
URL. Replace them with your own hosted photos before sending to real
subscribers.

## Testing

See [`../docs/TEST-REPORT.md`](../docs/TEST-REPORT.md) for exactly what was
tested (local Chromium renders: desktop, mobile, images-blocked, dark mode)
and what is still pending (real Gmail / Outlook / Apple Mail checks).
