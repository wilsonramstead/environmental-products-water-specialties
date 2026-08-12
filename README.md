# Environmental Products Water Specialties — demo site

Water treatment & filtration — Venice / Sarasota County, FL. Tier 1 (Clean Slate),
recolored to a fresh-water aqua + mineral-green palette on clean white.

- **Live (branded):** https://wilsoninnovations.net/environmental-products-water-specialties/
- **Live (Pages):** https://wilsonramstead.github.io/environmental-products-water-specialties/
- **Phone (all display + tel/sms + JSON-LD):** (941) 493-0301
- **Address:** 2131 S Tamiami Trl, Venice, FL 34293
- **Rating shown:** 4.8 ★ across 20 Google reviews (≥4.4, shown)
- **Fonts (assigned):** Snowburst One (display) + Noto Serif Dogra (body)
- **Palette:** fresh aqua (#0e97ce / #0a6f9e / #08587e), mineral green accent (#14b39a / #0e8d7a), deep water navy (#0c2b3b / #082230), soft aqua tint (#eaf6fc)
- **Tier:** 1
- Self-contained `index.html` + `styles.css` + `script.js`, works from `file://` and with JS disabled

## Facts used (all real — verified via Google Places, MATCHED by phone + address)
- Phone (941) 493-0301 and address 2131 S Tamiami Trl MATCHED Places (place `ChIJmcI-z4xZw4gR8VoRugUEpbI`).
- Owner "Jeff" and installer "Jim" and office "Brenda" named naturally + in real reviews (no owner-personality section).
- Services (all grounded in real reviews AND the business's own equipment labels visible in their GBP photos —
  tanks read "Filters · Softeners · Aerators · Pumps · Pressure Tanks · Reverse Osmosis · Rentals & Salt Delivery"):
  whole-home filtration, water softeners, under-sink reverse-osmosis drinking water, well aerators, well pumps &
  pressure tanks, salt delivery, equipment rentals, free water testing, and service/repair.
- Hours: Mon–Fri 8 AM–5 PM, Sat & Sun closed.
- Reviews: 5 real Google reviews (Arnie, GSD handle, B handle, Susan, David). GSD's review is long and was split
  into two cards (RO/softener + office/Brenda). "Arnie K." — last initial corroborated by the matching GBP photo
  attribution "Arnie Klaus". Single-name/handle reviewers shown as given (Susan, David, G.S.D., B.).
- **No invented facts:** no email, no license number, no founding year, no pricing, no fabricated guarantees.
  "More than 5 years" / "5 months without problems" are quoted directly from reviews.

## Images — ALL business-owned / business-depicting (NO Unsplash used)
Source: Google Business Profile photos for this place, pulled via Places API, PIL re-encoded ≤350KB.
**No Unsplash candidates were used, so no Unsplash dedup grep was required** (self-hosted real photos only,
same precedent as pure-water-and-air-solutions and water-crest-systems). No phash warning on this index.

| asset | source GBP photo | use |
|-------|------------------|-----|
| assets/hero.jpg + assets/og.jpg | owner-attributed (Jeff Langieri) — wide shot of their branded blue EP filtration/softener tanks + salt tank installed at a home | hero background / og:image |
| assets/system.jpg | owner-attributed (Jeff Langieri) — vertical shot of the same style branded dual-tank + softener install | "Our work" showcase (tall) |
| assets/well.jpg | customer-attributed (Arnie Klaus, a real reviewer) — a full well system EP installed: J-Plus pump, pressure tank, aeration tank, branded EP filtration tanks | "Our work" showcase (wide) |
| assets/storefront.jpg | customer-attributed (Chuck Terry) — the actual Environmental Products storefront at 2131 S Tamiami Trl, Venice (EP sign + address visible) | Visit / service-area band |

All four images unambiguously depict THIS business (branded EP-labeled equipment / their own storefront and address).
Hero & primary showcase use the owner-attributed photos; the two customer-attributed photos depict the business's
own installed work and its storefront.

## Notes
- No fixed bottom mobile call bar (banned 8/3). The header "Call today" CTA is the persistent contact affordance —
  flush right always, alongside the hamburger; brand name ≤2 lines, never clipped.
- No owner-personality section. Real business phone in all display text + tel:/sms: links + JSON-LD.
- Tier-1 system: airy Snowburst One display headlines, one-shot blur/scale scroll reveals (rootMargin +12%,
  reduced-motion gated), layered soft shadows, gradient icon chips, alternating white / soft-aqua bands,
  glass hero trust chip, sheen-sweep primary CTA.
- Verified with puppeteer-core + Edge at 390 / 1366×768 / 1440×900 — zero horizontal overflow at all widths;
  full hero stack (eyebrow → headline → sub → CTA pair → glass trust chip) in-fold at 1440×900 AND 1366×768.
