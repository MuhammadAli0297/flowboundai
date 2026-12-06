# Flowbound.ai

**Marketing site for Flowbound, an AI supply chain product for small business teams**, positioned as
the fast alternative to an SAP implementation. Live at [www.flowbound.ai](https://www.flowbound.ai).

[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)](https://astro.build)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)](https://www.flowbound.ai)

![Flowbound.ai homepage](.github/screenshots/home-hero.png)

| | |
|---|---|
| ![Reorder page with the stock gauge widget](.github/screenshots/reorder.png) | ![Services page with the signal relay widget](.github/screenshots/services.png) |
| **A capability page.** The hero panel is a live widget (a stock gauge draining to its reorder point), not a stock photo. | **Services.** A relay widget cycles through every real capability and its canonical readout. |
| ![Homepage capability grid](.github/screenshots/home-c1.png) | ![Blog index with category-colored cards](.github/screenshots/blog.png) |
| **Bento capability grid.** One featured tile, four quiet ones, a scroll-linked diagram below. | **Blog.** 56 posts, 7 categories, each with its own color identity and filterable pills. |

<img src=".github/screenshots/mobile-home.png" alt="Homepage on a phone" width="260">

## At a glance

- **195 statically built routes**, a homepage, a product page, seven capability pages, three narrative
  service pages, a 56-post blog, and per-post generated share images.
- **Zero JavaScript framework runtime.** Every interaction is vanilla TypeScript, Canvas, SVG or CSS.
- **14 purpose-built animated widgets**, each modeling something specific to its page (a stock gauge, a
  carrier race, a supplier hub, a pricing ladder), none reused across pages.
- **Built solo, end to end:** architecture, design system, copywriting, SEO, and production deploys.
- **No test suite by design**, replaced by a documented, repeatable verification process (below).

## What this is

A static, server-render-free marketing site (Astro, `output: "static"`). No backend, no CMS. The
interesting engineering is in what that constraint forces: hand-written animation, a real content
pipeline for SEO copy, and a verification process that stands in for tests on a project that has none.

## Engineering highlights

**A full visual rebuild done as a design process, not a reskin.** The site moved from one visual
system to another across 18 reviewed checkpoints, page by page, on a long-lived branch, with nothing
shipped until each page was approved. The direction was mocked up first (five rounds, including real
sRGB contrast math on every color pair) and only then built. One round was rejected because the palette
read as too close to another site the owner runs, so it was repicked rather than retinted. The shared
chrome (nav, footer, buttons, accordion, tiles) is one set of CSS primitives, so a change lands
everywhere at once.

**Accessibility treated as math, not taste.** A scroll-linked text effect first dimmed words with
`opacity`, which measured 1.4:1 contrast against the 4.5:1 WCAG AA minimum. It was rebuilt with
`color-mix()` between two independently checked colors. A click-to-replay animation passed every test
under `prefers-reduced-motion: no-preference` and silently did nothing under the real setting, so
automatic scroll-triggered motion respects the preference while an explicit click on a replay button
does not. Both bugs are documented with their root cause.

**Bugs found by measuring, not eyeballing.** A heading font that was silently wrong sitewide (a
base-layer rule beat the inherited class) was found with a computed-style check. A CSS `transition`
shorthand that fought a Tailwind utility on the same element, a `text-decoration` that cannot be
animated and made a staggered strike-through snap on all at once, an `IntersectionObserver` that never
fired because `clip-path` collapsed the observed element, and a footer link overflowing at exactly
768px were each reproduced with a script before being fixed.

**A real, diagnosed SEO bug.** Google Search Console flagged "Alternate page with proper canonical tag"
across the blog. The cause was two independent mismatches: canonicals pointed at the domain that
redirects away from itself, and were missing the trailing slash the routing requires. After fixing both,
a repeatable check compares every canonical tag in `dist/` against the sitemap and requests every
internal link against the preview server.

**A repeatable SEO content pipeline.** Every blog post goes through the same process: competitor article
research against top-ranking pages, a gap analysis, a snippet-targeted outline, a draft in a consistent
voice, an accuracy check against the product's own capability data, and internal links woven into
sentences. A script then checks each post against standing rules (title and description length, a
build-enforced excerpt cap, minimum link counts, every internal link resolving) before the build runs.
Posts have named `Person` bylines, `FAQPage` and `BlogPosting` schema, a unique share image generated at
build time (satori and resvg), and 8 carry a hand-built SVG diagram with numbers matched to the post's
worked example.

**Performance and scope discipline.** An earlier WebGL hero (three.js) was imported lazily so its chunk
never touched first paint, then retired entirely during the redesign in favor of lighter widgets, and the
built output was grepped to confirm nothing still ships it. Fonts are self-hosted. Scroll effects share
one `IntersectionObserver` and one scroll-progress helper instead of per-component listeners.

**Data-driven where it matters, hand-authored where it doesn't.** `src/data/services.ts` is the single
source of truth for the services dropdown, the `/services` page, the mobile menu, and that page's JSON-LD
at once. One-off pages stay plain authored components instead of being forced into a schema.

## AI-assisted engineering workflow

This project is built with [Claude Code](https://claude.com/claude-code) as a primary development tool,
and that is documented on purpose. [`CLAUDE.md`](CLAUDE.md) is the working spec: every architectural
decision, every real bug and its root cause, and every explicit constraint, updated after each session and
read at the start of the next. It is long because the project is real.

The workflow is closer to running a rigorous code review than "vibe coding": a constraint is stated once
and expected to hold (no em dashes anywhere, contrast checked against real WCAG math), UI changes are
verified in a real browser instead of trusted from a green build, no change reaches production without
explicit approval, and mistakes are recorded with their root cause so the same class of bug does not recur.

## Tech stack

| | |
|---|---|
| Framework | [Astro](https://astro.build) 7, static output, no client-side framework runtime |
| Language | TypeScript, strict mode |
| Styling | Tailwind CSS 3, a custom design system (`bold-*` color tokens, shared component classes in `src/index.css`) |
| Animation | Hand-written TypeScript, Canvas 2D and SVG, CSS motion, `IntersectionObserver` scroll reveals, no animation library |
| Content | Astro Content Layer API, Markdown blog posts, schema-validated in `src/content.config.ts` |
| Share images | `satori` and `@resvg/resvg-js`, one generated per post at build time |
| Fonts | Hanken Grotesk, Instrument Serif, IBM Plex Mono, self-hosted `.woff2`, no font CDN |
| Linting and types | [oxlint](https://oxc.rs), `@astrojs/check` |
| Deployment | Vercel, auto-deploy on push to `main` |

## Run locally

```bash
npm install
npm run dev
```

Open the local URL Astro prints (defaults to `http://localhost:4321`).

## Build, lint, and verify

```bash
npm run build     # `astro check` (type check) then `astro build`
npm run preview   # serve the production build locally
npm run lint      # oxlint
```

There is no test suite. For a UI change, `astro check` and `astro build` passing is not enough: verify with
a real headless-browser screenshot against `npm run preview`, including an explicit
`reducedMotion: "no-preference"` run so live animation is actually exercised.

## Pages

| Route | Notes |
|---|---|
| `/` | Homepage: glass-panel hero, bento capability grid, scroll-linked "how it works" diagram |
| `/product`, `/how-it-works`, `/services` | One-off pages, each with its own hero widget |
| `/reorder`, `/demand-forecasting`, `/inventory-tracking`, `/shipping-optimization`, `/supplier-coordination`, `/wholesale-account-management`, `/pricing` | Capability pages on one shared template, each with a distinct widget |
| `/ask-flowbound`, `/customer-service`, `/quality-monitoring` | Whole-service narrative pages |
| `/blog`, `/blog/[slug]`, `/blog/tags/[tag]` | Paginated index with sitewide search and filters, posts, tag archives |
| `/rss.xml`, `/og/[slug].png` | Feed and generated share images |

## Blog

- Posts are Markdown in `src/content/blog/`, with a required `category` (a fixed list in
  `src/data/blogCategories.ts`), freeform `tags`, an SEO `description`, and a short card `excerpt` whose
  length is enforced by the build.
- `/blog` shows 9 posts per page. Every post is rendered into every page's HTML so search and category
  filters match the whole blog. See `src/scripts/blogFilter.ts`.
- Scroll position and filter state survive a trip into a post and back.

## Project structure

```
src/
├── pages/          One file per route
├── layouts/        BaseLayout.astro: shared shell (nav, footer, fonts, SEO)
├── components/     Nav, Footer, homepage sections, logo, SEO and breadcrumb components
├── data/           services.ts (drives /services + nav + JSON-LD), nav.ts, blogCategories.ts
├── content/blog/   Markdown posts
├── scripts/        Vanilla TS: widget drivers, scroll-reveal system, filters, menus
└── lib/            Small shared helpers (tag slugs, FAQ parsing, OG fonts and icons)
public/fonts/       Self-hosted fonts
```

See [`CLAUDE.md`](CLAUDE.md) for the full architectural log and [`BRAND_GUIDELINES.md`](BRAND_GUIDELINES.md)
for the original brand and copy system.

## Status and known gaps

- Flowbound is at pilot stage, so there are no customer logos or stats on the site, by choice. Invented
  numbers would break the project's own accuracy rule.
- Pilot request buttons open a `mailto:` link to a Gmail inbox. A real tracked signup form and analytics
  are the next planned step.
- `/404` is intentionally still on the previous design system.

## License

Proprietary. All rights reserved. Source is public for portfolio purposes; not licensed for reuse.
