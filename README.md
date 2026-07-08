# Index Medica — Medical Prompt Library

A production-ready, bilingual (FR/EN) library of AI prompts for medical students — searchable,
filterable, and organized like a library card catalog. Built with **Next.js 16 (App Router)**,
**TypeScript**, and **Tailwind CSS**.

Live features:

- Modern landing page with an interactive hero demo
- Full-text search across titles, tags, specialties, and call numbers
- Filters: specialty (20), difficulty (3), study method (12), AI model (4), language (FR/EN)
- Featured and Trending sections
- Per-prompt detail pages (SSG, one static route per prompt) with full metadata and SEO tags
- Copy-to-clipboard on every prompt card and detail page
- Favorites system (persisted in `localStorage`, synced across the app via `useSyncExternalStore`)
- Dark mode (`next-themes`, respects system preference, no flash-of-wrong-theme)
- Fully responsive, mobile-first layout
- `sitemap.xml` and `robots.txt` generated automatically from the prompt database
- 55 sample prompts across all 10 categories and 20 specialties, ready to swap for your own data

---

## 1. Requirements

- Node.js **20.9.0+** (required by Next.js 16 — check with `node -v`; a `.nvmrc` is included)
- npm 9+ (or pnpm/yarn if you prefer — see note below)

## 2. Installation

```bash
# 1. Unzip the project, then move into it
cd medical-prompt-library

# 2. Install dependencies
npm install

# 3. Run the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Using pnpm or yarn instead is fine — just delete `package-lock.json` if one is present and use
your tool's install command. No package here is npm-specific.

## 3. Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the local dev server with hot reload |
| `npm run build` | Production build (static generation for all 55 prompt pages) |
| `npm run start` | Serve the production build locally (run `build` first) |
| `npm run lint` | Run ESLint (flat config, `eslint.config.mjs`) |
| `npm run typecheck` | Run the TypeScript compiler with no output (`tsc --noEmit`) |

## 4. Project structure

```
medical-prompt-library/
├── app/
│   ├── layout.tsx            # Root layout — fonts, metadata, theme provider
│   ├── page.tsx               # Home: hero, stats, featured, trending, full library
│   ├── globals.css            # Design tokens (light/dark CSS variables) + base styles
│   ├── sitemap.ts             # Auto-generated sitemap from the prompt database
│   ├── robots.ts              # robots.txt
│   ├── not-found.tsx          # Custom 404
│   ├── loading.tsx            # Route-level loading skeleton
│   └── prompt/[slug]/
│       └── page.tsx           # Individual prompt page (SSG, generateMetadata, JSON-LD)
├── components/
│   ├── layout/                # Header, Footer, ThemeToggle
│   ├── home/                  # Hero, StatsBar, FeaturedSection, TrendingSection
│   ├── library/                # SearchBar, FilterPanel, PromptCard, PromptGrid, LibraryClient
│   ├── shared/                 # Badge, CopyButton, FavoriteButton, EmptyState
│   └── theme-provider.tsx
├── hooks/
│   ├── useFavorites.ts        # localStorage-backed favorites via useSyncExternalStore
│   └── useDebounce.ts
├── lib/
│   ├── types.ts                # MedicalPrompt, FilterState, and all union types
│   ├── constants.ts            # Filter option lists, site metadata
│   ├── utils.ts                 # cn(), search scoring, filterPrompts()
│   └── data.ts                  # 55 sample prompts + getFeaturedPrompts/getTrendingPrompts/etc.
├── public/
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.mjs
├── eslint.config.mjs
└── postcss.config.mjs
```

## 5. Editing the prompt database

Everything lives in **`lib/data.ts`** as a typed array of `MedicalPrompt` objects (shape defined
in `lib/types.ts`). To add a prompt: copy an existing object, give it a unique `id`, `slug`, and
`callNumber`, fill in the fields, and it will automatically appear in search, filters, and (if
`featured`/`trending` is set) the homepage sections. Static pages regenerate on the next build —
no other file needs to change.

Call numbers follow a library-catalog scheme: `[CATEGORY].[SPECIALTY].[SEQUENCE]`, e.g.
`MEM.PHA.008` (Memorization · Pharmacology · #008). Purely cosmetic — change the scheme freely.

## 6. Design system

- **Fonts:** Fraunces (display/headlines), Manrope (UI/body), IBM Plex Mono (prompt text, call
  numbers, metadata) — loaded via `next/font/google` in `app/layout.tsx`, self-hosted at build
  time (no runtime calls to Google's CDN, no layout shift).
- **Color tokens:** defined as CSS variables in `app/globals.css` (`--paper`, `--ink`, `--teal`,
  `--crimson`, `--amber`, etc.) and mapped into Tailwind in `tailwind.config.ts`. Both light and
  dark values live in the same file — edit them there to re-theme the whole site.
- **Card-catalog motif:** prompt cards use a call number, hole-punch marks, and ruled-index-card
  backgrounds (`.ruled-card` in `globals.css`) as the running visual metaphor for "library."

## 7. Deploying to Vercel

### Option A — Vercel CLI

```bash
npm install -g vercel
cd medical-prompt-library
vercel
```

Follow the prompts (link or create a project, confirm the detected framework is Next.js). Vercel
auto-detects `npm run build` and the `.next` output — no configuration needed. Run `vercel --prod`
to push to production once you're happy with the preview URL.

### Option B — Git + Vercel dashboard

1. Push this project to a GitHub/GitLab/Bitbucket repo.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Next.js** (auto-detected). Leave build command (`next build`) and output
   directory as default.
4. Deploy. Every push to your main branch redeploys automatically.

### Before you deploy

- Update `SITE.url` in `lib/constants.ts` to your real production domain — it's used in metadata,
  Open Graph tags, canonical URLs, and `sitemap.ts`.
- No environment variables are required for the app to run as shipped (all data is local/static).
- If this is an older/existing Vercel project (not a fresh one), check **Project Settings →
  Build and Deployment → Node.js Version** is 20.x or newer — see Troubleshooting below.

## 8. Troubleshooting

**`npm run build` fails on Vercel (or locally) with Next.js 16**

- **Node.js version.** Next.js 16 requires Node **20.9.0+**. This project pins that in
  `package.json`'s `engines` field and in `.nvmrc`, but if your Vercel project has an older
  Node.js Version selected under **Project Settings → Build and Deployment → Node.js Version**,
  that setting can override `engines` — set it to 20.x or newer there too.
- **Async `params`/`searchParams`.** Since Next.js 15, and mandatorily in Next.js 16, dynamic
  route `params` (and `searchParams`) are `Promise`s, not plain objects — every page/layout/
  `generateMetadata` that reads them must be `async` and `await params` before use. This project's
  `app/prompt/[slug]/page.tsx` already does this correctly; if you add new dynamic routes, follow
  the same pattern or you'll get silent `notFound()` calls (and, with `dynamicParams = false`, a
  failed build) instead of a clear compile error.
- **ESLint no longer runs inside `next build`** as of Next.js 16 — run `npm run lint` separately
  (or in CI) to catch lint errors; a clean `next build` does not guarantee clean lint output.

## 9. Notes on data and scope

- The 55 prompts are original sample content, not scraped or copied from any existing product —
  swap them for your own at any time via `lib/data.ts`.
- Favorites are stored per-browser (`localStorage`), not per-account — there's no backend or auth
  in this build. If you want favorites to sync across devices, the natural next step is swapping
  `hooks/useFavorites.ts` for calls to your own API/database.
- `npm audit` may report a low-severity advisory nested inside Next.js's own bundled `postcss`
  dependency (build-time only, not part of the shipped runtime bundle). It will clear on Next's
  next patch release — re-run `npm audit` after upgrading periodically.
