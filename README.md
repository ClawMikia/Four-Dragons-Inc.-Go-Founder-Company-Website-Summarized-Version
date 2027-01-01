# Four Dragons Inc. Go (演劇)

A dragon-gaming entertainment empire founding document built on **Atatakasa (温かさ)** — warmth, dignity, and creator-first culture. It lives in Tokyo, Japan, with decentralized roots worldwide.

A fully responsive static company website with five navigation views (Home, Creations, Founder, Culture, Family) inside a single `index.html`. Open `index.html` in any modern browser — **no build step, no server required**.

## Pre-launch update

The company is planned, not yet operating. `update.js` and `update.css` add the offer cards, roadmap and "Work With Us" section, and override older wording from `script.js` (EN and Japanese). Where the notes below differ, this section is current.

- Set `CONTACT_EMAIL` and `SOCIAL_LINKS` at the top of `update.js`. Until then the page shows "Contact details coming soon".
- Edit the `OFFERS` list in `update.js` to add, remove or reorder offers.
- After publishing, set `og:image` in `index.html` to the full https:// address of the image.

## Features

- **Five views** anchored in one page: Hero, Our Creations, Content Standards, Founder Vision, The Four Pillars, Constitution, Culture, Atatakasa Aikido, Creative Philosophy, and Our Family.
- **Repositionable navigation** — Top / Left / Right layouts persisted in `localStorage`.
- **Mobile drawer** with scrim overlay, Escape key, scrim click, link click, and resize-close behavior.
- **Theme toggle** — Dark / Light, respects `prefers-color-scheme` and persists in `localStorage`.
- **Bilingual i18n** — English / 日本語 toggle with a full translation catalog in `script.js`.
- **Scroll-spy** via `IntersectionObserver` highlighting the active nav link.
- **Organization tree** — color-coded family org chart with hover tooltips.
- **Accessibility** — semantic HTML, ARIA attributes, `:focus-visible` ring, skip link, and `prefers-reduced-motion` support.

## Tech Stack

| Layer | File | Purpose |
|---|---|---|
| Markup | `index.html` | All page content and structure |
| Styling | `style.css` | Design tokens, themes, layout, components, responsiveness |
| Logic | `script.js` | Theme, navbar position, language, mobile drawer, scroll-spy, tooltips, i18n |
| Assets | `assets/` | Emblem, logo, favicons |

## Project Structure

```
Four-Dragons-Inc.-Go-Founder-Company-Website/
├── index.html        # page markup + all content
├── style.css         # design tokens, themes, layout, components, responsiveness
├── script.js         # interactivity + i18n catalog
├── .gitignore        # files excluded from version control
├── README.md         # this file
└── assets/
    ├── app_icon.png          # emblem (hero, nav, footer)
    ├── company_logo.png      # dragon-head logo (favicon/manifest)
    ├── apple-touch-icon.png  # iOS home-screen icon
    ├── favicon-32.png        # 32px favicon
    ├── favicon-192.png       # 192px Android favicon
    └── favicon-512.png       # 512px Android favicon
```

## Running

Double-click `index.html`, or serve the folder with any static server:

```bash
npx serve
# or
python -m http.server
# or
php -S localhost:8000
```

The site is static and needs no compilation or installation.

## Navigation

The primary navigation is **repositionable** and persists in `localStorage`:

- **Top** — horizontal sticky bar below the mobile bar (desktop default).
- **Left** — fixed sidebar on the left; `main` is pushed right.
- **Right** — fixed sidebar on the right; nav links read right-to-left.

A mobile **drawer** (burger menu) is always used below 960px. Opening it slides the nav in, dims the stage with a **scrim** overlay, and shows a close (✕) button. The drawer closes on: close button, scrim click, the **Escape** key, an in-page link click, or a viewport resize back above 960px.

At the foot of the nav live three live settings:

1. **Theme** — Dark / Light segmented radio group.
2. **Navbar position** — Top / Left / Right segmented radio group.
3. **Language** — EN / 日本語 toggle switch.

## Content Sections

Ten anchored sections in navigation order:

| #  | Anchor | Purpose |
|---|---|---|
| 00 | Home / Hero | Full-viewport hero with animated glow, pulsing emblem, Tokyo tagline, founder name, and CTAs. |
| 01 | Our Creations | Grid of product categories Four Dragons makes, plus an Audience note (minors only; TV/connected platforms only). |
| 02 | Content Standards | Struck-through "never cross" lines and a positive "instead" list. |
| 03 | Founder Vision | Founder quote; Vision / Mission / Motto triad; leadership mindset blocks. |
| 04 | The Four Pillars | Champion the Mission, Be a Host, Embrace the Adventure, Be a Cereal Entrepreneur. |
| 05 | Constitution | Ten non-negotiable articles with vertical "Art. N" labels. |
| 06 | Culture | 15 value chips, a "We Reject" block, reframes, and a zero-tolerance statement. |
| 07 | Atatakasa Aikido | Warmth philosophy triad, inclusivity policy, and the "Weekend Ukemi" healing protocol. |
| 08 | Creative Philosophy | "No deadlines. Just great work" — the Leonardo da Vinci / Mona Lisa 16-year proof. |
| 09 | Our Family | Horizontal org tree (Founder → Co-Founders → VPs → Senpai leads → Creators/Testers/Support) plus Family Rules. |

## Interactive Features (`script.js`)

| Feature | How it works |
|---|---|
| Theme | `data-theme="dark\|light"` on `<html>`; saved to `localStorage` (`fourDragons.theme`). |
| Navbar position | `data-nav="top\|left\|right"`; saved to `localStorage` (`fourDragons.navPosition`). |
| Language | `data-lang="en\|ja"`; every `[data-i18n-key]` element rewritten from the in-script catalog; saved to `localStorage` (`fourDragons.language`). |
| Mobile drawer | Burger toggles `html.nav-open`; scrim + close button + Escape + link-click + resize close it. `aria-expanded` stays in sync. |
| Scroll-spy | `IntersectionObserver` over section anchors marks the matching nav link `.active`. |
| Footer year | `#year` set to `new Date().getFullYear()` at load. |
| Org tooltips | `.org-tooltip` injected on every `.org-card` with a role class; reveals on hover/focus. |
| Right-click guard | `contextmenu` prevented site-wide. |

## Design System

**Brand tokens** (`:root`):

```
--dragon-blue        #0703fc
--dragon-red         #fc0303
--font-display       'Cinzel', serif
--font-body          'Cinzel', 'Hiragino Mincho ProN', 'Yu Mincho', serif
--radius-s           8px
--radius-m           16px
--radius-l           28px
--nav-w              288px
--mobile-bar-h       60px
--ease               cubic-bezier(.22,1,.36,1)
```

Per-theme variables (`html[data-theme="dark\|light"]`) drive `--bg`, `--surface`, `--border`, `--text`, `--shadow`, etc.

**Responsive breakpoints:**

| Width | Effect |
|---|---|
| ≥ 960px | Top bar nav layout; `main` flush. |
| < 960px | Navbar becomes a drawer; mobile top bar and scrim appear. |
| < 860px | `.triad`, `.pillars`, `.family-rules` collapse to one column; `.org-tree` pinned wide. |
| < 520px | Body font drops; hero padding and emblem shrink. |

## Accessibility

- Semantic HTML (`<nav>`, `<main>`, `<section>`, `<article>`).
- ARIA throughout: `aria-label`, `aria-expanded`, `aria-controls`, `role="radiogroup"`, `role="radio"`, `aria-checked`, `aria-label` on the language switch.
- Visible `:focus-visible` ring in dragon-blue.
- `prefers-reduced-motion` honored — smooth scroll disabled and all animation/transition durations collapsed.

## Notes

- The site is intentionally **TV/connected-platform oriented**: Four Dragons content is delivered to minors via television only — handheld/mobile use by minors is out of scope.
- The organization tree is illustrative of the current family structure; roles are color-coded and expandable via tooltips.
- Content is bilingual (English / Japanese); the language toggle persists across visits.

## License

All rights reserved. © Four Dragons Inc. Go — Founder: Christopher Lee Cajes.
