# Freebuff Platform Suitability Analysis

Date: 2026-12-24
App: Jazz Funk Song Chord Progression Creator (`jazz_funk_creator/`)
Target: Freebuff Sites (Cloudflare Worker, OpenNext build of Next.js)

## Verdict

**Suitable and deployed to preview.** The app is a single client-side page with no backend, no database, no auth and no secrets. It now meets the Freebuff Sites rules, builds for Workers, and runs on the preview environment.

- Site: Jazz Funk Chord Generator
- Site ID: `d3c1b49f-f0c0-48c5-959a-62ab4b3db384` (also saved in `site.json`)
- Preview URL: https://jazz-funk-chord-generator-jmtzel-preview.freebuff.site
- Production URL (not deployed yet): https://jazz-funk-chord-generator-jmtzel.freebuff.site

## Current state of the app

| Area | Status |
| --- | --- |
| Server runtime | None. No API routes, server actions or middleware. Good. |
| Data | None stored. All data is hard-coded in `lib/music-theory.ts`. Good. |
| Auth / secrets | None needed. Good. |
| PDF export | Client-side `jsPDF` in `lib/pdf-generator.ts`. Works in the browser. Good. |
| Fonts / images | `next/font/google` Inter and `images.unoptimized: true`. No runtime image service needed. Good. |
| Versions | Next.js 16.4.6, React 19.3.1, React DOM 19.3.1, TypeScript 5.9, ESLint 9. Good. |
| Lint | `npm run lint` runs `eslint .` with `eslint.config.mjs` (flat config, `eslint-config-next` 16.4.6). 0 errors, 10 warnings. Good. |
| Build | `npm run build` uses Turbopack and passes. The app has one static route, `/`. Good. |
| Mobile | Checked at 320 to 414 px wide. No horizontal scroll. Tap targets are at least 44 px tall. Selection cards are real buttons. Good. |
| PWA / install | `public/manifest.webmanifest` (standalone, 192 and 512 icons, maskable 512 icon), `public/sw.js` (offline app shell), `components/pwa-register.tsx`, theme colour `#2563eb`, Apple touch icon and meta tags. Good. |

## What changed on 2026-12-24

1. **Upgraded Next.js and React.** Next.js 14.2.28 / React 18.2.0 became Next.js 16.4.6 / React 19.3.1. Removed `@next/swc-wasm-nodejs`. Replaced `zod` 3 with `zod` 4 (needed by the ESLint plugin). Added `"engines": { "node": ">=20.9.0" }`.
2. **Replaced `next lint`.** Next.js 16 removed `next lint`. The `lint` script is now `eslint .`.
3. **Removed `output: 'export'` and `outputFileTracingRoot` from `next.config.js`.** The Freebuff Sites build uses OpenNext, which needs the normal Next.js server build in `.next/standalone`. Static export and a parent tracing root both break that build.
4. **Mobile layout fixes.** Stepper fits on small screens, no duplicate headings, lead sheet header and chord chart stack on a phone, buttons are easier to tap.
5. **Prepared for Freebuff Sites.** `sites_setup {action:"prepare_next", projectDirectory:"jazz_funk_creator"}` created `freebuff.open-next.config.ts`, `freebuff.wrangler.jsonc` and `freebuff-sites-build/`. Those are generated files; do not edit them by hand.
6. **Added PWA support.** App manifest (`public/manifest.webmanifest`), home-screen icons in `public/icons/`, theme colour and meta tags in `app/layout.tsx`, and an offline service worker (`public/sw.js`) registered by `components/pwa-register.tsx`. Bump the `CACHE` name in `public/sw.js` when the app changes so old cached files are dropped.

## Important version constraint

`prepare_next` installs `@opennextjs/cloudflare` 1.20.12 and `wrangler` 4.148.0, and it resets those entries in `package.json` on each run. Adapter 1.20.12 fails on Next.js 16.5: the Worker builds, but every request returns 500 with `ReferenceError: e is not defined` in `load-manifest.external.js`. Adapter 1.21 fixes this, but Freebuff does not use it.

Therefore Next.js is pinned to **16.4.6** (the newest 16.4 release). Do not run `npm install next@latest` or allow a caret range on `next`. Next.js 16.4.6 is above the Freebuff minimum of 16.4.1 and works with adapter 1.20.12.

## How to build and deploy again

Run from the repo root:

1. `sites_setup {action:"prepare_next", projectDirectory:"jazz_funk_creator"}`
2. `sites {action:"deploy", siteId:"d3c1b49f-f0c0-48c5-959a-62ab4b3db384", environment:"preview", manifestPath:"jazz_funk_creator/freebuff-sites-build/manifest.json", requestId:"<new id>"}`
3. Check with `sites {action:"inspect"}` that `published` is true.

To test before deploy, run from `jazz_funk_creator/`:

```bash
npx wrangler dev --config freebuff.wrangler.jsonc --port 8791 --ip 127.0.0.1
```

Use a new `requestId` for each deploy. Production stays unpublished until the user says yes.

## Remaining gaps (not hosting blockers)

- **Unused dependencies.** `package.json` still lists many packages the app never imports: most Radix primitives, `formik`, `yup`, `react-hook-form`, `@hookform/resolvers`, `@tanstack/react-query`, `framer-motion`, `embla-carousel-react`, `react-select`, `react-datepicker`, `react-day-picker`, `date-fns`, `dayjs`, `cmdk`, `vaul`, `sonner`, `react-hot-toast`, `cookie`, `dotenv`, `lodash`, `webpack`, and others. `components/ui/` has about 50 primitives; the app uses only a few. Pruning reduces install time, bundle size and upgrade breakage.
- **Old deploy files are removed.** The GitHub Pages workflow (`.github/workflows/nextjs.yml`), `jazz_funk_creator/Dockerfile` and `jazz_funk_creator/.gcloudignore` expected a static `out/` folder and no longer matched the build. They were deleted. Freebuff Sites is the only deploy target. The old `jazz_funk_creator/out/` folder may still exist locally; it is stale and gitignored.
- **`tsconfig.tsbuildinfo`** is tracked. Add `*.tsbuildinfo` to `.gitignore` and untrack it.
- **`lib/types.ts`** is leftover expense template code (`Expense`, `EXPENSE_CATEGORIES`). Nothing imports it. Safe to delete.
- **Missing chord voicings.** Several mood progressions use chords with no entry in `CHORD_VOICINGS`; those chords appear in the chart but have no voicing card. Examples: `Bbmaj9#11`, `A7alt`, `F#m11`, `Bbsus4`, `Csus4`, `Bbm9`, `Eb13`, `Bbmaj9`, `Bmaj9`, `F#sus2`, `E13sus4`, `C#sus4`, `Ebsus4`, `Absus2`, `G#m11b5`, `C#7alt`, `Ab13#11`.
- **No `README.md`.** Optional.
- **"Song inspiration" input** from the product brief is not implemented. Out of scope.

## What was checked

- `npm run lint`: passes, 0 errors, 10 unused-variable warnings.
- `npm run build`: passes with Next.js 16.4.6 and Turbopack.
- Local Worker (`wrangler dev` with `freebuff.wrangler.jsonc`): `/` returns 200, a JS chunk returns 200, a missing path returns 404.
- Preview deploy: state `succeeded`, `published: true`. The preview URL returns 200.
- Production deploy: state `succeeded`, `published: true`, home page returns 200.
- Preview in a browser at 390 px wide: mood, skill and results screens work through the full flow. No page errors, no console errors, no horizontal scroll.
- PDF download on the production site in a browser at 390 px wide: the button creates `jazz-funk-leadsheet-groovy-<timestamp>.pdf`. The file is a valid 3-page PDF (`%PDF-1.3`, 12 KB, ends with `%%EOF`) with the title, mood, skill level, tempo, song structure, chords and voicings. A copy from that test is at `lead-sheet-test.pdf`.
- PWA on production: `/manifest.webmanifest` (200, `application/manifest+json`), `/sw.js` (200, `text/javascript`) and all four icons (200, `image/png`). HTML has the manifest link, `theme-color`, `mobile-web-app-capable`, `apple-mobile-web-app-capable` and `apple-touch-icon`.
- Offline test (preview and production, 390 px wide): after the first visit the service worker controls the page. With the network set to offline, a new fetch fails, but the page reloads from the cache, shows the mood screen, and the mood selection still works.
- Not checked: real iOS or Android devices, the browser's own install prompt, sign-in (not needed).
