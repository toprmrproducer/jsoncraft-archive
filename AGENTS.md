# JSONCraft

Free, fully client-side JSON formatter, minifier, and validator with a collapsible tree
view, monetized via Google AdSense. This is a **deliberate single-purpose site** — one
keyword-matched domain per tool is the whole SEO strategy. Do NOT add other tools, a
multi-tool nav, or links out to sibling projects (anyconvert, scriptflow, vitalcalc,
etc). If a second tool idea comes up, it gets its own standalone project/domain, not a
page here.

## What it does

One page (`/`): paste raw JSON, then either:
- **Format / Beautify** — pretty-print with 2-space indentation.
- **Minify** — strip all whitespace.
- Invalid JSON shows a precise error message with line and column.
- Valid JSON also renders a **collapsible tree view** (expand/collapse per node, or
  Expand all / Collapse all) so you can explore nested structures visually.
- **Copy** button on the output textarea.

Everything is computed client-side with plain TypeScript in an inline `<script>` — no
upload, no backend, no API key, no per-use cost.

## Stack

- **AstroJS** (static output) + **Tailwind v4** (`@tailwindcss/vite` plugin, imported in
  `src/styles/global.css`)
- Plain TypeScript in a `<script>` block — no extra dependencies. This tool needs zero
  packages beyond Astro + Tailwind (no parser library, no worker, no wasm).
- **@astrojs/sitemap** for `sitemap-index.xml`.
- **Netlify** hosting.

## Design system (mandatory — do not deviate)

Premium cream/gold aesthetic, deliberately NOT the generic white/cyan AI-tool look:

- Background: `#FAF6EC` (warm cream)
- Card/surface: `#FFFFFF`, border `#E8DFC8` (warm, not gray)
- Headings text: `#2B2013` (warm espresso brown, not pure black)
- Body text: `#5C4F3D` (warm brown-gray)
- Accent/CTA/links/active state: `#C9982E` (warm gold), hover `#B8860B` (darker gold)
- Fonts: **Fraunces** (Google Font, soft-serif/display) for all headings — loaded via
  `<link>` in `Layout.astro`'s `<head>`, `font-display: swap`. **Inter** (Google Font)
  for body/labels/buttons/UI. Headings use weight 600–700 with slightly negative
  letter-spacing for a tightened, premium look.
- Generous whitespace, soft shadows only (never harsh), rounded-xl/2xl corners, no
  gradients, no dark mode toggle — cream-only is the whole point.

Tokens live in `src/styles/global.css` under `@theme` (`--color-cream`,
`--color-surface`, `--color-border-warm`, `--color-espresso`, `--color-brown`,
`--color-gold`, `--color-gold-dark`, `--font-display`, `--font-body`). Prefer the
arbitrary-value Tailwind classes (`text-[#2B2013]` etc.) already used throughout
`src/pages/*.astro` and `src/layouts/Layout.astro` to stay consistent with the existing
code rather than introducing a second token naming scheme.

## Structure

- `src/layouts/Layout.astro` — shared shell: simple header (brand name only, no nav to
  other tools by design), footer (About/Privacy/FAQ + copyright), SEO meta tags.
- `src/pages/index.astro` — the tool. Input textarea → Format/Minify → error box or
  valid indicator → output textarea with Copy → collapsible tree view with Expand
  all/Collapse all.
- `src/pages/about.astro`, `privacy.astro`, `faq.astro`, `404.astro` — required
  AdSense-eligibility pages, linked from both the homepage body and the footer.
- `public/robots.txt`, `public/ads.txt` (placeholder — replace with the real AdSense
  publisher line once approved), `public/favicon.svg`, `public/favicon.ico`.

## JSON logic (source of truth, ported from anyconvert's json-formatter.astro)

- Parse via `JSON.parse`; on `SyntaxError`, `describeParseError()` converts a
  `"position N"` V8 error into a friendly `(line L, column C)` suffix by walking the raw
  input up to that character offset (engines that already report `"line N"` natively
  are passed through unchanged).
- Format = `JSON.stringify(parsed, null, 2)`. Minify = `JSON.stringify(parsed)`.
- Tree view: `renderTreeNode()` recursively builds DOM nodes for objects/arrays
  (collapsible via a `▾`/`▸` toggle button, one per container) and primitives (string /
  number / boolean / null), with per-depth left-border indentation.
- Copy button writes `jsonOutput.value` to the clipboard via
  `navigator.clipboard.writeText`, with a silent catch for insecure-context/unsupported
  browsers (button text still flips to "Copied!" only on success).

## Security

Any user-controlled or computed text routed through `innerHTML` (object/array key
labels, string primitive values in the tree view) goes through the `escapeHtml()`
helper first. `escapeHtml()` is declared at the top of the `<script>` block in
`src/pages/index.astro`, before any renderer that calls it.

## Dev / test

- `npm run dev` — runs on port **4345** (anyconvert owns 4325-ish territory; siblings in
  the 4340s and 4350s are: vitalcalc 4340, hueforge 4341, luckytoss 4342, reel-clarity
  4343, clarity-lens 4344, wordtally 4358, tagsmith 4359, qrsmith 4350, reelshift 4333 —
  4345 was free at time of creation). Keep JSONCraft on its own port since sibling tool
  projects may be running concurrently.
- Test by filling `#json-input` with real JSON (both valid and intentionally-broken),
  clicking `#format-btn` / `#minify-btn`, and reading `#json-output`'s value, the
  error/valid box visibility, and the `#tree-view` rendered nodes — standard form
  interaction, no file picker or worker complexity involved.

## iCloud sync hygiene

This project lives in iCloud Drive (`~/iCloud/website/jsoncraft`). `node_modules` is
renamed to `node_modules.nosync` with a symlink back to `node_modules` so iCloud does
not try to sync build-tool dependency trees (it chokes on the file count). `dist/` and
`.astro/` are device-local and already gitignored.

`tsconfig.json`'s `exclude` array includes **both** `"node_modules"` and
`"node_modules.nosync"` — `tsc`/`astro check` does not recognize the `.nosync` suffix as
implicitly excluded, so without the explicit entry `astro check` crashes trying to
type-check into the dependency tree.

## Deploy

Netlify site `jsoncraft` (or whatever suffixed name Netlify assigned if that name was
taken — check `.netlify/state.json` for the actual site ID/URL). Deployed via:

```bash
source ~/.claude/credentials/netlify.env
export NETLIFY_AUTH_TOKEN=$NETLIFY_API_KEY
netlify deploy --prod --dir=dist
```

Run `npm run build` first and confirm no errors before deploying.

## Single-purpose site strategy

This is intentional, not an oversight: JSONCraft has no nav or footer links to any
other tool, no shared multi-tool homepage, and no "AnyConvert" branding anywhere. The
strategy across this site family is one narrow, keyword-matched tool per domain (this
one: JSON formatting/validation), each independently indexable and rankable, rather
than one big multi-tool hub. Do not merge this back into anyconvert or add tool-switcher
UI.
