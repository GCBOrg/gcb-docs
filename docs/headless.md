# Headless rendering

> On the site: https://gutenbergcontrolblocks.com/docs/headless.html

GCB is built for a headless setup: WordPress holds the content, a React frontend (Next.js, Astro, Remix — anything that can run a component server) renders it. The same React components power both the WordPress block editor preview AND the public site.

## The end-to-end flow

1. **Edit in WP** — author drops blocks on a page. Each block's `block.fields.json` renders an Inspector panel; values save as typed WP attributes.
2. **Persist as block markup** — WP writes the page as a sequence of HTML comments: `<!-- wp:gcb/foo {...} /-->`.
3. **Fetch via REST** — your Next.js frontend fetches the page, reads its `blocks_raw` field (added by GCB) or falls back to `content.rendered`.
4. **Parse** — use `@wordpress/block-serialization-default-parser` to turn block markup into a tree of `{ blockName, attrs, innerBlocks }`. See [Block parser](https://gutenbergcontrolblocks.com/docs/headless/parser.html).
5. **Dispatch** — walk the tree and look up each block in your `WP_BLOCK_REGISTRY`. Render the matching React component with the parsed attributes. See [Block registry](https://gutenbergcontrolblocks.com/docs/headless/registry.html).
6. **Section blocks fetch their own data** — a brands strip block hits the brand CPT collection; a blog grid block hits `/wp/v2/posts`. `getCptCollection(postType, attrs)` mirrors the plugin's PHP Collection helper. See [Collection helper](https://gutenbergcontrolblocks.com/docs/headless/collection.html).

## What the plugin gives you, and what your frontend brings

The plugin is the WordPress side: the fields, the saved attributes, and the REST routes your frontend reads (see [REST API routes](https://gutenbergcontrolblocks.com/docs/reference/rest-api.html)).

The JavaScript helpers these pages use (`getPageBySlug`, `getBlockDefaults`, `getCptCollection`, `renderBlocksViaPlugin` and the `BlockRenderer` component) are not in the plugin. They come with [gcb-next-starter](https://github.com/wordpress-gcb/gcb-next-starter), the example Next.js frontend. Fork it, copy the helpers into your own project, or write your own against the REST routes.

## Why this matters

The classic Gutenberg setup has two render paths: an `edit.js` for the editor and a `save.js` (or PHP `render.php`) for the frontend. They drift. The editor previews one thing, the public site renders another, and the editor lies about what readers will see.

GCB collapses both into a single React component. The plugin SSRs your component server's output INTO the editor preview, so the preview IS the live site, fed by the live attributes. No `edit.js` to maintain.

> This is the differentiator vs. WordPress 7's declarative inspector controls. The inspector surface alone is becoming commoditised. The editor/frontend parity story is the moat.

## Read on

- [Block parser](https://gutenbergcontrolblocks.com/docs/headless/parser.html) — turning block markup into a tree.
- [Block registry](https://gutenbergcontrolblocks.com/docs/headless/registry.html) — dispatching to React components.
- [Collection helper](https://gutenbergcontrolblocks.com/docs/headless/collection.html) — fetching CPT records from inside a section block.
- [Deploy](https://gutenbergcontrolblocks.com/docs/headless/deploy.html) — Vercel + WP-on-Kinsta and other patterns.
