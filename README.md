# @midvash/emdash-plugin-bible

> 🌐 **English** · [Português (BR)](./README.pt-BR.md) · [Español](./README.es.md)

Auto-detects Bible references in your EmDash site content and renders verse tooltips on hover. Verse text comes from the public [Midvash API](https://api.midvash.com) — no auth required.

Made by [Midvash](https://midvash.com). Prefer WordPress? See the sibling plugin: [midvash/bible-wordpress-plugin](https://github.com/midvash/bible-wordpress-plugin).

## Installation

```bash
npm install @midvash/emdash-plugin-bible
```

```js
// astro.config.mjs
import { biblePlugin } from "@midvash/emdash-plugin-bible";
import emdash from "emdash/astro";

export default defineConfig({
  integrations: [
    emdash({
      plugins: [biblePlugin()],
      // ...rest of your config
    }),
  ],
});
```

That's it. The plugin auto-injects its tooltip script + styles into your public pages through EmDash's `page:fragments` hook — no `<script>`/`<link>` tags to add — as long as your layout renders EmDash's `<EmDashHead />` and `<EmDashBodyEnd />` components (the standard EmDash setup).

> **Two editions: trusted (npm) × store.** Install via npm + `astro.config` (in-process, **trusted**) for the full plugin, like [@jdevalk/emdash-plugin-seo](https://github.com/jdevalk/emdash-plugin-seo). The EmDash Marketplace (plugins.emdashcms.com) installs a **sandboxed** edition, and EmDash only lets trusted plugins inject scripts/styles into pages, so the store edition has no hover tooltip.
>
> | | Trusted (npm) | Store (sandboxed) |
> |---|---|---|
> | Hover tooltips on public pages (`page:fragments`) | ✅ | ❌ |
> | **Insert verse** panel in the editor | ❌ | ✅ |
> | JSON routes (`/lookup`, `/passages`, `/versions`), settings page, `scan` MCP tool | ✅ | ✅ |
>
> **Insert verse** (store edition): open a saved post, page or project, open the **Bible verse** panel beside the editor, type a reference (`Salmos 23`, `John 3:16-18`) and pick a version. The passage is added as a quote **at the end of the text** (EmDash's draft patch replaces the whole field and has no cursor position), followed by the reference and the version credit (CC BY versions require it), linked to midvash.com when the `showReadMore` setting is on. The editor previews the change; nothing is saved until you save. It works on entries already saved once, in the `posts`, `pages` and `projects` collections, on their Portable Text `content` field (the EmDash templates' layout).

### Manual injection (layouts without EmDash components)

If your layout doesn't render `<EmDashHead>` / `<EmDashBodyEnd>`, inline the snippets yourself:

```astro
---
import { getBibleByMidvashSnippets } from "@midvash/emdash-plugin-bible/runtime";
import { getPluginSetting } from "emdash";
const { js, css, enabled } = await getBibleByMidvashSnippets(getPluginSetting);
---
{enabled && (
  <>
    <style is:inline set:html={css}></style>
    <script is:inline set:html={js}></script>
  </>
)}
```

### Real `<a>` links for SEO (recommended)

The whole point of this plugin is **SEO** — references in your blog content
should become real `<a href>` anchors that pass link equity to **midvash.com**.

> **Two layers, both produce real anchors:**
> 1. **SSR middleware (recommended)** — wraps references in the SSR HTML
>    before it ships, so Googlebot sees the links on first render. Lowest
>    risk of a crawler missing them.
> 2. **Client fallback (automatic, since v0.3.0)** — if you forget to wire
>    the middleware, the client script *still* renders the references as
>    real `<a href>` elements (not `<span>`) on first paint. Modern
>    Googlebot runs JS, so the links are picked up — but the SSR path is
>    safer (no JS dependency, no rendering wave).

Add the middleware:

```ts
// src/middleware.ts
import { sequence } from "astro:middleware";
import { bibleLinkifier } from "@midvash/emdash-plugin-bible/middleware";

export const onRequest = sequence(bibleLinkifier());
```

That's it. Both paths emit identical anchors:

```html
<a class="midvash-ref"
   href="https://midvash.com/pt-br/almeida-livre/joao/3/16"
   title="João 3:16"
   data-ref="João 3:16"
   rel="noopener">João 3:16</a>
```

**SEO contract:**
- ✅ No `rel="nofollow"` — link equity passes.
- ✅ No `target="_blank"` — same-tab navigation (crawlers prefer it; users on
  desktop ctrl/cmd-click for new tab, mobile users two-tap, see "Mobile" below).
- ✅ `title="<reference>"` — explicit label for crawlers and assistive tech.
- ✅ **Scoped to article content.** Since v0.3.0 the SSR linkifier skips page
  chrome (`<nav>`, `<header>`, `<footer>`, `<aside>`) and non-content widgets
  (`<title>`, `<option>`, `<button>`, `<svg>`, …). Sitewide-repeated links
  would read as over-optimization, so the plugin avoids them by default.

**Trade-off:** the middleware rewrites the HTML body of every page
(`response.text()` → transform → new `Response`). v0.3.0 added a fast-path
that returns the original string when no reference candidate exists, so the
overhead on chrome/empty pages is near-zero — but pages with text still pay
a streaming-parse cost. It composes with other middlewares via
`sequence(...)`.

### Mobile / touch behavior

Since v0.3.0, on touch devices (`pointer: coarse`):

- **First tap** on a reference opens the tooltip (navigation blocked).
- **Second tap** on the same reference lets the click through, so the user
  reaches midvash.com.
- **Tap outside** closes the tooltip.

This preserves the SEO link (Googlebot still follows it) while fixing the
"tap navigates the user off the page" bug.

## Configuration

Open `/_emdash/admin/plugins/bible-by-midvash/settings` in the EmDash admin. On
EmDash **0.30+** the plugin also declares a `settingsSchema`, so the admin shows
an auto-generated **Configure** form as well — both UIs read and write the same
stored settings, so use whichever you prefer. Key settings:

- **Language** — pt-BR / en / es (controls which book names are recognized **and the tooltip UI language**)
- **Default version** — any openly licensed translation in pt-BR / en / es (Bíblia Livre, ONBV, KJV, BSB, WEB, RVR1909, …), the ones the live [Midvash API](https://api.midvash.com/v1/versions) serves, or one of the eight **licensed from API.Bible** (marked ©): ARA, ARC, NAA, NTLH, NVT, NLT, The Message and NTV. api.midvash.com serves those only to the Midvash plugins (a key in the code, `X-Midvash-Plugin-Key`), a short passage at a time (one chapter, up to 25 verses); the plugin caches it for at most 7 days, shows the publisher's full notice plus "Text provided by API.Bible" in the tooltip, and the visitor's browser reports the view to API.Bible (FUMS: one request to `fums.api.bible` with the passage's token and two random ids; bots never report). Their text cannot be inserted into a post. A site that still has a version without an open license saved (NVI, NIV, RVR1960…) switches on its own to the free version the API serves in its place. The tooltip badge names the version that was actually served, and the footer shows its credit (title and license), which CC BY versions require.
- **Versions for other languages** — on multilingual sites, each page follows its locale (`Astro.currentLocale`): a page in the main language uses **Default version**, an English/Spanish/Portuguese page in another language uses its own version setting and links to that language on midvash.com
- **CSS selectors** — where references are detected (default: `article`, `.prose`, `.post-content`, `main`)
- **Tooltip theme** — auto / parchment (light) / warm night (dark) / sepia
- **Colors & style** — off by default (references inherit your site's link styles); enable **Use custom colors** to override
- **Cache** — duration in seconds (default: 30 days)

## Supported formats

| Format | Example |
| ------------------- | ------------------- |
| Single verse | `John 3:16` |
| Alt. separator | `John 3.16` |
| Range | `John 3:16-18` |
| Whole chapter | `Psalm 23` |
| Abbreviation | `Gn 1:1` |
| Numbered (spaced) | `1 Corinthians 13:4` |
| Numbered (no space) | `1Co 13:4` |

Book names are recognized in Portuguese, English and Spanish (Latin abbreviations are universal).

## Endpoints

All routes are served under `/_emdash/api/plugins/bible-by-midvash/`.

| Route | Description |
| --------------------- | -------------------------------------- |
| `GET /lookup?ref=...` | Resolve a reference (public, JSON, cached 5 min on EmDash 0.30+) |
| `GET /passages?refs=` | Batch-resolve refs (`;`-separated) in one upstream call (public, JSON) |
| `GET /versions?lang=` | List available versions (public, JSON, cached 1 h on EmDash 0.30+) |
| `GET /settings` | Read settings (admin) |
| `POST /settings/save` | Persist settings (admin) |
| `POST /scan` | Detect references in a text (admin, `plugins:manage`) |

The tooltip script + styles are delivered by the `page:fragments` hook (not a route) — EmDash plugin routes always return JSON, so they can't serve JS/CSS assets.

On EmDash **0.30+** the `scan` route is also exposed as an **MCP tool**, so an
admin-connected AI agent can detect Bible references in arbitrary text through
the CMS's MCP endpoint. Pass `includeText: true` to also get each verse's text
(resolved in one batched API call).

**Performance:** the client pre-warms every reference on a page in a single
`/passages` batch call once the browser is idle, so the first hover is instant.
Whole-chapter references (e.g. `Psalm 23`) now render their text too — the client
backfills the joined verses when the API's chapter response omits `text`.

## Visual identity

The tooltip uses the [Midvash](https://midvash.com) palette: Honey Deep (`#B17027`) for links, Parchment (`#FBF5E8`) for the light background, Warm Night (`#302A21`) for the dark background. Typography: Literata for the verse, Figtree for the UI (with `Georgia, serif` / `system-ui` fallbacks).

## Development

```bash
npm install
npm run typecheck   # tsc --noEmit
npm test            # vitest
npm run check       # typecheck + tests
npm run build       # compile src/ → dist/ (ESM + .d.ts) for npm
```

Source lives in `src/` (TypeScript); tests and typecheck run against it directly. `npm run build` (tsdown) produces the published `dist/`.

## Marketplace bundle

The plugin bundles into a valid EmDash Marketplace tarball:

```bash
npm run bundle:validate   # build + validate the manifest, no tarball
npm run bundle            # build + produce .emdash-bundle-tmp/<id>-<version>.tar.gz
```

`emdash-plugin bundle` (from `@emdash-cms/plugin-cli`) reads the identity and trust contract from `emdash-plugin.jsonc`, probes the backend for routes and hooks to write `manifest.json`, bundles `src/plugin.ts` into a single `backend.js`, and checks it against the marketplace size caps. Publish with `emdash-plugin publish`.

> **Note:** the store bundle is built from `src/plugin.ts`, the **sandboxed** edition: it has no `page:fragments` hook (EmDash never runs it for sandboxed plugins), so it has no hover tooltip, and adds the **Insert verse** editor panel instead (see [Two editions](#installation)). The trusted npm install uses `src/trusted.ts` = the same backend + the tooltip hook.

## Links

- 🌐 [midvash.com](https://midvash.com) — the project behind the data
- 📖 [Midvash API](https://api.midvash.com) — public Bible API (no auth)
- 🧩 [WordPress version](https://github.com/midvash/bible-wordpress-plugin) — same feature for WordPress

## License

[MIT](./LICENSE) © [Midvash](https://midvash.com)

## The Midvash ecosystem

Part of [**Midvash**](https://midvash.com) — a daily devotional with the depth of Bible study. Everything is open and interlinks:

| | |
|---|---|
| 📖 **Reader (web)** | [midvash.com](https://midvash.com) — 9 languages |
| 📱 **iOS app** | [App Store](https://apps.apple.com/app/id6775930176) |
| 📱 **Android app** | [Google Play](https://play.google.com/store/apps/details?id=com.midvash.mobile) |
| 🔌 **API** | [api.midvash.com](https://api.midvash.com) · [`bible-api`](https://github.com/midvash/bible-api) |
| 🤖 **MCP server** | [mcp.midvash.com](https://mcp.midvash.com) · [`bible-mcp`](https://github.com/midvash/bible-mcp) |
| 🧩 **WordPress plugin** | [midvash.com/wordpress-plugin](https://midvash.com/wordpress-plugin) · [`bible-wordpress-plugin`](https://github.com/midvash/bible-wordpress-plugin) |
| 🧩 **EmDash plugin** | [midvash.com/emdash-plugin](https://midvash.com/emdash-plugin) · [`bible-emdash-plugin`](https://github.com/midvash/bible-emdash-plugin) |
| 🌐 **Chrome extension** | [midvash.com/chrome-extension](https://midvash.com/chrome-extension) · [`bible-chrome-extension`](https://github.com/midvash/bible-chrome-extension) |
| 📦 **Open data** | [`bible-data`](https://github.com/midvash/bible-data) · [`bible-data-js`](https://github.com/midvash/bible-data-js) · [`bible-cross-references`](https://github.com/midvash/bible-cross-references) |

<sub>Free & open, built by [Midvash](https://midvash.com) · [midvash.com](https://midvash.com)</sub>

