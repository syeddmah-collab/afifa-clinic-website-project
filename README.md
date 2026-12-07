# Afifa Clinic website (design preview)

A physiotherapy clinic website for Dr. Afifa (DPT, GC University Faisalabad), serving Islamabad and Rawalpindi with clinic sessions and home visits.

This is the **frontend design preview**: one self-contained `index.html` with five pages (Home, Services, Home Visits, About, Contact), English and Urdu (full RTL), and light and dark mode. It is not the production app. The plan is to port it to Next.js, TypeScript, Tailwind and Framer Motion once the design is approved.

## Run it

Open `index.html` in a browser. Google Fonts needs an internet connection. To host it for free, enable GitHub Pages on the repository (Settings, Pages, deploy from branch, root).

## Placeholders to replace

Everything that needs real information is written in square brackets, so you can search for `[` to find it.

| What | Where in `index.html` |
|---|---|
| WhatsApp number (currently a dead placeholder) | `var NUMBER="920000000000"` in the script |
| Clinic open flag | `var CLINIC_OPEN=false` in the script. Set to `true` on opening day |
| Clinic address, hours, opening date | `[ADDRESS]`, `[HOURS]`, `[DATE]` |
| Bio, approach, registration, experience, languages | About page |
| Areas covered in each city, visit fee, equipment | Home Visits page |
| Pediatric conditions (wording must come from Afifa) | Services page |
| Phone, email, social links | Contact page and footer |
| FAQ answers (referral, what to bring) | Home page |
| Photos and logo | Photo placeholder boxes |

## Decisions so far

- One brand identity (sage green with a peach accent), with light and dark mode. A multi-theme studio is optional and postponed.
- WhatsApp is the single booking action, with pre-filled messages. No forms.
- Content is placeholder or clearly marked sample content. No fake testimonials, credentials or patient stories.

See `docs/project-notes.md` for the sitemap, audit status and next steps.

## Source conversation and preview

- [Original Claude conversation](https://claude.ai/share/3f943df4-56eb-4271-aa02-f9dda825d0ff)
- [Claude Code artifact preview](https://claude.ai/code/artifact/bb7174e3-6779-4637-bbcf-711e3c0aff33)
