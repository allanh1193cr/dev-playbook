## Milestone E2: visual design (added 2026-12-03 by the owner)

Owner's direction: "clean and minimal like Booksy", and attractive for every business type (barbershop, salon, nails, spa, clinic, vet) and for Impulsa360 itself. Booksy is a style reference only: no copying its name, logo, art, layouts or text.

Rules for both tasks:
- Restyle, don't rebuild. Keep every behaviour, text key, test id and role the existing tests use. The existing tests must still pass unchanged, except snapshot or class assertions that only exist because of the old look (list each such change in the report).
- Use Tailwind 4 theme tokens (`@theme` in `globals.css`) as the only source of colours, radii, shadows, spacing and fonts. No hard-coded hex values in components.
- Meet accessibility: 4.5:1 text contrast, visible focus rings, touch targets of at least 44 px, and `prefers-reduced-motion` respected.
- Fonts are self-hosted through `next/font` (no runtime call to Google). Icons come from one pinned icon library (for example `lucide-react`).
- Images:
  - Only images we are allowed to use commercially: free stock under a licence that allows commercial use without attribution (Unsplash or Pexels licence), or images made for us.
  - Record each file with its source URL and licence in `public/images/CREDITS.md`.
  - No real people's names; faces are fine only from licensed stock.
  - Optimise to WebP, at most 200 KB each, with `next/image` and explicit sizes.
- Visual check:
  - A Playwright script (`npm run screenshots`) captures every changed screen at 390 px and 1280 px into `screenshots/` (git-ignored). It runs on the isolated e2e stack.
  - The UX reviewer judges from these screenshots (design §11).
  - The owner signs off at the stop.
- Phone first. Light theme only in Phase 1. Dark mode is out of scope.

