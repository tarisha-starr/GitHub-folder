# Event schema fixes for couplestherapy.co.nz (17 Dec 2026)

Search Console flagged two Events warnings (non-critical):

- **Missing field "performer"**: all four event pages.
- **Missing field "validFrom" (in "offers")**: Hold Me Tight, early bird offer.

Each file here is the full, corrected `<script type="application/ld+json">` block
for one page, copied from the live site with only these fields added:

| File | Page | Script id on the page |
|---|---|---|
| hold-me-tight.html | /events/hold-me-tight/ | ct-hold-me-tight-event-schema |
| new-chapter-retreat.html | /new-chapter-retreat/ | ct-new-chapter-event-schema |
| valentines-retreat.html | /valentines-retreat/ | ct-valentines-event-schema |
| wanaka-retreat.html | /wanaka-retreat/ | ct-wanaka-schema (FAQ and Event together) |

What was added:

- `performer`: Tarisha Tourok (linked to the site's `#tarisha` Person) and Mark Hastings.
- Hold Me Tight early bird offer: `validFrom` 2026-10-19 (the day the page went live).

## To apply

In WordPress, open each page, find the HTML / code block holding the script with
the id above, and replace the whole block with the file's contents. Then in
Search Console, open the Events report and click **Validate fix**.
