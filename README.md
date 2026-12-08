# NOIR Studio

A premium, minimalist, cinematic website for **NOIR Studio** — a fictional
independent game development studio that makes atmospheric indie games with
strong storytelling, immersive environments, memorable characters, and
thoughtful gameplay.

> **Note:** NOIR Studio, its games, characters, team members, and journal
> articles are fictional — original content created for this website. Nothing
> here represents a real studio, real people, or real released games.

## Design

- **Palette:** `#0B0B0B` background, `#141414` secondary, `#F0EEE9` primary
  text, `#92918B` secondary text, `#292929` borders, muted silver / warm
  gray accent.
- **Typography:** modern sans-serif for interface elements, elegant
  serif-italic for selected headlines, monospaced labels for metadata.
- **Character:** minimalist, editorial, cinematic, timeless. No excessive
  gradients, no glassmorphism, no rounded cards, no decorative clutter.
  Animations are deliberate, smooth, and restrained, and the site respects
  `prefers-reduced-motion`.

## What is inside

- **Homepage** — full-screen cinematic hero ("Worlds worth getting lost
  in."), studio introduction, featured games, philosophy, development
  journal preview, contact section.
- **Games** — four games, each with its own detail page:
  - *The Hollow Tide* (2025, Exploration Adventure, Released, 6–8 hours,
    PC · Mac · PS5 · Switch)
  - *Emberfall* (2023, Narrative RPG, Released, 18–24 hours,
    PC · PS5 · Xbox Series X|S)
  - *Vesper* (2026, Atmospheric Puzzle, In Development, PC · Switch
    announced)
  - *Ashen Signal* (2021, Psychological Mystery, Released, 4–5 hours,
    PC · Mac)
- **Game detail pages** — story, gameplay features, info bar (runtime,
  engine, platforms), screenshot gallery with lightbox, trailer modal,
  linked characters, back-to-games link.
- **Characters** — four full profiles: Mara Venn (The Hollow Tide),
  Ilya Sorin (Emberfall), Noor Haddad (Vesper), Elias Ward (Ashen Signal),
  each with artwork, biography, personality, traits, and abilities.
- **Journal** — three complete development articles with categories,
  dates, and reading times ("Designing silence", "Vesper dev diary",
  "What two years of Emberfall taught us about endings").
- **About** — studio philosophy and principles, five team members, and
  contact information.

## Functionality

The site is fully interactive:

- Hash-routed pages (`#/`, `#/games`, `#/game/<slug>`, `#/characters`,
  `#/character/<slug>`, `#/journal`, `#/journal/<slug>`, `#/about`) with
  active navigation states and a mobile menu.
- Genre filter on the Games page and category filter on the Journal page,
  both with live result counts.
- Gallery lightbox with previous/next buttons and arrow-key navigation.
- Trailer modals, Escape-to-close on all overlays, focus trapping, focus
  return, and background scroll locking while an overlay is open.
- Keyboard-accessible controls, focus-visible outlines, and
  `prefers-reduced-motion` support.

## How to run

There is no build step. Open `index.html` in any modern browser, or serve
the folder with any static file server, e.g.:

```sh
python3 -m http.server
```

then open <http://localhost:8000>.

## Technical notes

- This snapshot is a **single self-contained `index.html`** (about 1.3 MB).
  The site's twelve original painterly artworks are embedded once in the
  file as base64 data URIs (in an `IMG` array referenced throughout the
  page) and recompressed for this copy (max 1600 px on the long edge,
  WebP quality 75), so the page works fully offline except for fonts.
- The only external dependency at runtime is Google Fonts (Instrument
  Serif + Manrope); if it is unreachable, the page falls back to system
  serif/sans fonts.
- The original concept brief asked for Next.js App Router, TypeScript,
  Tailwind CSS, shadcn/ui, Motion, and Supabase. This snapshot is instead
  a static single-page build: vanilla JavaScript with in-page (hash)
  routing and no backend. The trailer is an animated teaser built from
  each game's artwork, not a hosted video file.
- Content data (games, characters, articles, team) lives in JavaScript
  data arrays at the top of the page's script, separate from the rendering
  code.

## Configuration before publishing

All contact/social destinations live in one place, the `SITE_CONFIG`
object in `index.html`:

- Email: `hello@noirstudio.games` (general) and
  `press@noirstudio.games` (press) — rendered as working `mailto:` links.
- Social links (X, YouTube, Instagram) are intentionally **unconfigured
  (`null`)**. They render as plain dimmed "Not configured" text, never as
  links. Replace each `null` with the studio's real account URL before
  publishing — do not invent handles.

## License

No license file is included in this repository.
