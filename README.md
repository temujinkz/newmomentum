# Momentum

Site for Momentum, a small design and engineering studio in Santa Clara that redesigns websites and builds AI automations. Minimal, type-led, four pages: Index, Work, Process and About.

![Momentum homepage](docs/screenshot.jpg)

<img src="docs/work.jpg" alt="Momentum work page with SwiftBox, Articulate AI and Qapal" width="720">

## Stack

- [Next.js 16](https://nextjs.org/) (App Router, static pages) with TypeScript
- Tailwind CSS 4
- Inter Display, self-hosted

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # static production build
npm run typecheck
```

## Structure

```
app/
  page.tsx           Index
  work/page.tsx      selected work (SwiftBox, Articulate AI, Qapal)
  process/page.tsx   how an engagement runs
  about/page.tsx     the studio
components/
  main-nav.tsx       top navigation
  site-footer.tsx    location + live local time
  local-time.tsx
public/work/         case-study images
```

The earlier single-file version of this site lives in [temujinkz/Momentum](https://github.com/temujinkz/Momentum).
