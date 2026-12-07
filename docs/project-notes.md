# Project notes

## Sitemap
1. Home: hero, trust strip, services preview, clinic, how it works, home visits, about preview, FAQ, final call to action
2. Services: six services (back and neck pain, sports and muscle injuries, post-surgery rehabilitation, stroke and neurological recovery, pediatric physiotherapy, elderly care and mobility)
3. Home Visits: coverage (Islamabad, Rawalpindi), who it helps, how a visit works, how to prepare
4. About: bio, credentials, approach
5. Contact: clinic or home booking cards, other contact details, message tips, map placeholder
6. Later: FAQ as its own page, blog or tips, team page

## Stack plan
Next.js with TypeScript, Tailwind (logical properties for RTL) and Framer Motion. Routes `/en` and `/ur`. Content (services, team, FAQ) kept in data files, not in the layout. Frontend first, no backend until the frontend is final.

## Design audit status
Fixed in the preview:
- Mobile menu (Contact was unreachable on phones)
- Hero button no longer contradicts "Opening soon"
- Per-page titles, focus moved on page change, skip link, 44px tap targets
- Goniometer animation stops after 4.5 seconds with a replay button
- Urdu back-arrow direction

Still open (planned for the Next.js port as design tokens):
- Contrast: step numerals (2.8:1), faint borders (1.3:1 to 1.7:1), card vs page background (1.1:1), muted text on the home-visits band end (4.48:1)
- Spacing scale (4/8px), type scale (about 9 steps), radii (12/20/32 plus pill)
- Home service cards lift on hover but are not links
- Pills mean four different things (status, label, filter, city)
- WhatsApp glyph used inconsistently
- Real photography to replace the template feel
- Real routes (the preview uses a hash router, so pages have no URLs for Google)

## Before launch
- Replace the placeholder WhatsApp number
- Get real content, photos and logo from Afifa
- Native Urdu review of all copy
- Lighthouse and accessibility checks
