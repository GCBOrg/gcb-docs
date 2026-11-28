# Block registry

> On the site: https://gutenbergcontrolblocks.com/docs/headless/registry.html

A registry maps a block name (string) to a React component. Walk the parsed tree, look each block up, render it. That's the whole dispatch layer.

## Define

```js
// components/registry.js
import SaasBanner       from './SaasBanner';
import SaasProjects     from './SaasProjects';
import SaasTestimonials from './SaasTestimonials';

export const WP_BLOCK_REGISTRY = {
  'gcb/saas-banner':       SaasBanner,
  'gcb/saas-projects':     SaasProjects,
  'gcb/saas-testimonials': SaasTestimonials,
};
```

## The renderer

A simple recursive component that walks the tree and dispatches:

```jsx
import { WP_BLOCK_REGISTRY } from './registry';

export function BlockRenderer({ blocks = [] }) {
  return blocks.map((block, i) => {
    if (!block.blockName) {
      // Freeform HTML or core blocks we don't override — pass through.
      return <div key={i} dangerouslySetInnerHTML={{ __html: block.innerHTML }} />;
    }

    const Component = WP_BLOCK_REGISTRY[block.blockName];
    if (!Component) return null; // or fall back to plugin render

    return (
      <Component
        key={i}
        attributes={block.attrs}
        innerBlocks={block.innerBlocks}
      />
    );
  });
}
```

## Handling core blocks

For core blocks like `core/columns` or `core/heading`, you can either:

1. **Render via your own components** — register them in the same registry. The gcb-next-starter does this for `core/columns` so it emits Bootstrap grid markup.
2. **Pass through** — render `innerHTML` as-is. Works for prose blocks but breaks for blocks whose markup needs your theme's classnames.
3. **Ask the plugin to render** — for any `gcb/*` block your registry doesn't cover, post it to the plugin's render-batch endpoint, which runs the block's `render.php` (see below).

> The starter uses option 3 as a fallback — anything not in the registry is rendered by the plugin and the HTML is dangerously set into a wrapper div. That way you can adopt blocks one at a time.

## Asking the plugin to render

`POST /wp-json/gcb/v1/render-batch` renders `gcb/*` blocks to HTML. Send the blocks, each with a `clientId` of your choosing so you can match the answers:

```json
{
  "blocks": [
    { "clientId": "a1", "blockName": "gcb/hero", "attributes": { "heading": "Hello" }, "innerBlocks": [] }
  ]
}
```

The response holds one result for each `clientId`:

```json
{
  "success": true,
  "results": {
    "a1": { "success": true, "html": "<section>…</section>", "wrapperAttributes": {}, "blockName": "gcb/hero" }
  }
}
```

A block that could not be rendered comes back as `{ "success": false, "error": "…" }`.

In gcb-next-starter, `renderBlocksViaPlugin()` wraps this call. It takes an array of `{ clientId, blockName, attributes, innerBlocks? }` and returns a plain map of `clientId` to HTML:

```js
import { renderBlocksViaPlugin } from '@/lib/wpRestClient';

const html = await renderBlocksViaPlugin([
  { clientId: 'a1', blockName: 'gcb/hero', attributes: { heading: 'Hello' } },
]);
// html.a1 === '<section>…</section>'
```
