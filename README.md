# Playa Caracol Rentals — Landing Page

A production-ready Next.js 15 / React 19 / TypeScript landing page for
long-term beachfront stays at Playa Caracol, Chame, Panama. Built with
Tailwind CSS and Framer Motion, inspired by (but not copied from) the
`PC_Luxury.pdf` brand presentation.

## Design direction

- **Palette** — deep teal (`#0E3A3C`), sand beige (`#F1E9D8`), soft white
  (`#FBF9F4`), and a single warm dune-gold accent (`#B98D4B`) used sparingly
  for CTAs, labels, and highlights.
- **Type** — `Fraunces` (display serif) for headlines, `Manrope` (sans) for
  body and UI, `Space Mono` for eyebrow labels and data readouts (prices,
  drive times), echoing the logistics-heavy, editorial feel of the source
  brochure.
- **Signature motif** — `HorizonLine`, a single ridge silhouette that reads
  as jagged mountain peaks on the left and softens into ocean swell on the
  right. It's used as the divider between every section, making "Between
  the Mountain and the Sea" a literal, recurring visual thread rather than
  just a headline.

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

> Note: this project was generated in an offline sandbox without package
> registry access, so dependencies have not been installed or build-tested
> here. Run `npm install` locally (or `npm run build`) before deploying —
> the code follows standard Next.js 15 App Router conventions and should
> install and build cleanly.

## Structure

```
src/
  app/
    layout.tsx        Root layout, fonts, SEO metadata
    page.tsx           Assembles all sections
    globals.css         Tailwind base + design tokens/utilities
  components/
    sections/           One component per landing page section
    ui/                  Reusable pieces (Header, Footer, cards, CTA, motif)
  lib/
    data.ts             Accommodations, amenities, audiences, nav, CTA link
```

## Photography

All imagery is real Playa Caracol photography, extracted directly from the
`PC_Luxury.pdf` brand deck (not stock placeholders) and saved to
`public/images/`. Each file was matched to its section using the page it
appeared on in the source PDF:

| File | Source | Used in |
|---|---|---|
| `hero-chame-mountains.jpg` | p.4 — Chame aerial | Hero background |
| `location-portrait.jpg` | p.10 — beachfront | Location section |
| `amenities-portrait.jpg` | p.28 — ocean/comfort | Amenities section |
| `lifestyle-beachfront.jpg` | p.24 — beachfront hotel | Lifestyle section |
| `tides-townhomes.jpg` | p.11 | Tides Townhomes card |
| `residences-villas.jpg` | p.13 | Residences & Villas card |
| `brisas-del-mar.jpg` | p.14 | Brisas del Mar card |
| `olas-del-mar.jpg` | p.16 | Olas del Mar card |
| `ventanas-del-mar.jpg` | p.18 | Ventanas del Mar card |
| `surfside-condos.jpg` | p.20 | Surfside Beachfront Condos card |
| `sanctuary.jpg` | p.22 | Sanctuary card |

Images were re-encoded to JPEG (quality 84, longest edge capped at 2000px)
for web performance. If higher-resolution originals or a broader photo
library become available, swap files in `public/images/` (keep the same
filenames) or update the `image` fields in `src/lib/data.ts` and the
`backgroundImage` paths in the section components.

## Primary CTA

All booking CTAs link to `https://www.playacaracolrentals.com` (see
`bookingUrl` in `src/lib/data.ts` — update there to change site-wide).
