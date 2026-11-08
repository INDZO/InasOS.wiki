## A browser-based developer workspace

InasOS presents a portfolio through an operating-system-inspired interface. The desktop uses a dock, launcher and movable windows. The mobile shell opens the same portfolio content in full-screen apps.

[Open InasOS](https://hamzagicinas.vercel.app/) · [Quick overview](https://hamzagicinas.vercel.app/overview) · [Browse source](https://github.com/INDZO/InasOS)

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/INDZO/INDZO/195bdf2ecf1fb9212a9635f8305c8b3f2fdd486a/assets/inasos-projects.gif">
  <img src="https://raw.githubusercontent.com/INDZO/INDZO/195bdf2ecf1fb9212a9635f8305c8b3f2fdd486a/assets/inasos-still.jpg" width="840" alt="InasOS desktop with the Projects app open, including search, filters and the dock">
</picture>

## Explore the interface

- **Projects:** open the Projects window from the dock and search or filter the collection.
- **Terminal:** run `help` to discover available commands.
- **Settings:** switch the theme or language. The live overview provides a direct reading path.

## Implementation

| Layer | Responsibility |
| --- | --- |
| Next.js, React and TypeScript | Application routes, shared app views and typed portfolio content. |
| Zustand | Window state, desktop state, mobile navigation and language. |
| Tailwind CSS and Framer Motion | Layout, theme styling and interaction motion. |

I built InasOS and used AI-assisted iteration to explore interface ideas and refine navigation across the desktop and mobile shells.

## Local development

With Node.js 20.9 or newer and npm, clone the public repository, run `npm ci`, then `npm run dev`. Open `http://localhost:3000`. The repo also provides `npm run lint` and `npm run build`.

[Portfolio content](https://github.com/INDZO/InasOS/tree/main/src/data) · [State stores](https://github.com/INDZO/InasOS/tree/main/src/store) · [Components](https://github.com/INDZO/InasOS/tree/main/src/components)