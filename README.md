# Gutenberg Control Blocks: documentation

The docs for [Gutenberg Control Blocks](https://gutenbergcontrolblocks.com) (GCB), a professional, code-first WordPress plugin for building custom Gutenberg blocks. These are the same pages as https://gutenbergcontrolblocks.com/docs/, as plain markdown, for Gutenberg Control Blocks 1.3.1.

## How you build a block

A block is a folder in your theme's `blocks/` folder with three plain files:

| File | What it is |
|---|---|
| `block.json` | WordPress's standard block metadata. Leave out `attributes` and `render`: GCB supplies both. |
| `block.fields.json` | The fields your client can change: a type, a label and the attribute each saves to. |
| `render.php` | The template. It reads `$attributes` and marks what is edited on the page with `data-gcb-field`. |

The editor draws the block from the same template your visitors get, so editing is 1:1 with the page. There is no React to write and no build step.

### You don't register the block

- **Do not** call `register_block_type()`.
- **Do not** add anything to `functions.php`.
- **Do not** add a `render` key to `block.json`.

GCB looks in the active theme's `blocks/` folder each time WordPress loads and registers every folder that has a `block.json` and a `block.fields.json`. The folder name is the block's name: `blocks/callout/` is `gcb/callout`.

### Or keep the template in your own front end

For a headless site, keep `block.json` and `block.fields.json` in the theme, leave `render.php` out, and write the template as a component in your React, Vue, Svelte or other front end, with the same `data-gcb-field` markers. The block editor asks your front end to draw the block. Headless is optional.

## Start here

- [Quickstart](docs/quickstart.md)
- [Build a block in three files](https://gutenbergcontrolblocks.com/guides/custom-gutenberg-block-tutorial/), a tutorial with every file
- [Example blocks](https://github.com/GCBOrg/gcb-examples) to read and copy
- [AGENTS.md](AGENTS.md), the guide for AI coding agents, and [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt)

## Getting started

- [Overview](docs/index.md): GCB gives developers complete control over Gutenberg block development while delivering a premium editing experience for clients.
- [Quickstart](docs/quickstart.md): A GCB block is just typed fields plus some markup.
- [How GCB works](docs/how-it-works.md): Use WordPress to visually manage your components.
- [CLI scaffolding](docs/cli.md): Everything the visual builder does, the command line does too. wp gcb scaffold writes the same block files into your theme, through the exact same scaffolder the admin UI calls, so the output is identical either way.
- [Using GCB with AI agents](docs/ai.md): GCB needs nothing special to work with a coding agent such as Claude Code: a block is a folder of plain files (block.json, block.fields.json, render.php), so an agent writes them like any other code.
- [Licences and updates](docs/licences.md): Your blocks never stop working.

## Building blocks

- [Blocks & attributes](docs/blocks.md): A GCB block is three files in a folder:
- [Writing a block](docs/guide/writing-blocks.md): Each block has a tiny PHP/JSON schema in the theme and one React component in your Next.js (or Astro, or any HTTP-SSR) frontend.
- [Lists, InnerBlocks and the Repeater](docs/guide/lists.md): Not everything that appears more than once is a list a person adds to.
- [InnerBlocks, the repeater and areas](docs/blocks/inner.md): The InnerBlocks repeater repeats whole blocks of inner content.
- [Defaults & placeholders](docs/blocks/defaults.md): When a client inserts your block, you rarely want it to appear empty.
- [Design tokens](docs/blocks/tokens.md): GCB reads your theme's design tokens — the colours, font sizes and spacing defined in theme.json — so a field can offer your design system as its choices instead of free-typed values.
- [Conditional logic](docs/guide/conditional-logic.md): Every control supports a conditionalLogic block that hides it unless its rules pass against sibling attribute values:
- [Show field sets only when conditions match](docs/conditional-registration.md): Add a displayWhen clause to any structured-field config to gate when the field set appears.
- [Validation](docs/guide/validation.md): Any field can carry a validation rule.
- [Drawing on a block in the editor](docs/guide/editor-overlays.md): A block's preview is server-rendered and knows nothing of its children, and no JS runs in it.
- [Collection queries](docs/guide/collection-queries.md): Section blocks like a "Featured Projects" grid or a testimonial carousel all follow the same shape: pick a post type, choose between "latest N" and "this exact list, in this order".
- [Eject to plain WordPress](docs/eject.md): Eject turns GCB blocks into one standalone plugin of native Gutenberg blocks that works with GCB switched off, or on a WordPress site that never had GCB.

## Fields

- [Field reference](docs/fields/index.md): Every entry in block.fields.json declares one Inspector control.
- [text & textarea](docs/fields/text.md): The simplest fields. text is a single-line input and textarea a multi-line one.
- [richtext](docs/fields/richtext.md): Tiptap-backed rich text editor.
- [wysiwyg](docs/fields/wysiwyg.md): Backwards-compat alias for richtext.
- [heading-level](docs/fields/heading-level.md): A compound control — a text input for the heading text plus a dropdown that picks the heading level (h1..h6, p, div, span).
- [email](docs/fields/email.md): Single-line input with type="email" so mobile keyboards show the @-key and browsers do basic validation.
- [number](docs/fields/number.md): Numeric input with up/down spinners.
- [code](docs/fields/code.md): Monospace textarea for code snippets.
- [select](docs/fields/select.md): Dropdown single-select.
- [radio](docs/fields/radio.md): Single-select shown as a vertical list of radio buttons.
- [toggle / toggle-group](docs/fields/toggle.md): Two field types, each its own control. toggle is an on/off switch that stores a boolean. toggle-group is a single-select segmented control that stores the chosen option's value as a string.
- [checkbox / checkbox-group](docs/fields/checkbox.md): Two related field types. checkbox is a single tick box that saves true or false. checkbox-group is a list of tick boxes, one per option, that saves the values ticked; use it when authors pick zero or more options from a fixed list.
- [button-group](docs/fields/button-group.md): Multi-select shown as a row of pressable buttons.
- [url](docs/fields/url.md): URL picker with a custom display label and an "open in new tab" toggle.
- [page-link](docs/fields/page-link.md): An alias for the url control: the same picker and the same stored value.
- [date](docs/fields/date.md): Date picker.
- [datetime](docs/fields/datetime.md): Date + time picker.
- [image](docs/fields/image.md): Media library image picker.
- [gallery](docs/fields/gallery.md): Multi-image picker with per-item focal point, size, repeat, and fixed-background settings.
- [file](docs/fields/file.md): Non-image attachment picker (PDFs, documents, archives, etc.).
- [icon](docs/fields/icon.md): Visual picker over the WP 7.0+ icon registry.
- [oembed](docs/fields/oembed.md): URL input with a live embed preview underneath.
- [embed](docs/fields/embed.md): A third-party widget — the snippet a provider gives you (Trustpilot, Calendly, Typeform, Elfsight…), pasted as it is.
- [color](docs/fields/color.md): Colour picker that takes its palette from the active theme.json.
- [background](docs/fields/background.md): What a box is painted with — a colour, a gradient, a picture, or a video playing behind its contents — one field, either/or.
- [size](docs/fields/size.md): CSS length input with a unit dropdown (px, em, rem, %, vh, vw).
- [spacing](docs/fields/spacing.md): Preset spacing scale (None / S / M / L, or your theme's spacing tokens) with a custom-value escape hatch.
- [range](docs/fields/range.md): Slider control for numeric or token-bound values.
- [layout](docs/fields/layout.md): How a list's items sit on a wide screen — an advanced "cards per row".
- [triggers](docs/fields/triggers.md): What a Layout's boxes do as the page scrolls, written as a small script: a box that stays on the screen, a slider that changes with the words being read, boxes that fade, move, scale, rotate or blur.
- [path](docs/fields/path.md): A line a person shapes, with stops along it and a box of content set off from each stop: a road with places on it, a journey, a curved timeline.
- [layers](docs/fields/layers.md): A card of one shape with things laid over each other on it, each at its own place and its own depth: a product card with its name, a photo and a badge standing off it.
- [marks](docs/fields/marks.md): A block's brand marks: the blobs, the stamp, the note the site's style draws, placed on the block's band by a person on a popout canvas.
- [point](docs/fields/point.md): Where something sits on the image round it — a hotspot pin, a label on a photo.
- [hotspots](docs/fields/hotspots.md): The hotspots field type, read from the plugin code.
- [pin-map](docs/fields/pin-map.md): A picture you click to place the block's repeater children on — touchpoints on a site map, hotspots on a product shot.
- [google-map](docs/fields/google-map.md): Address autocomplete plus a draggable map marker.
- [post-object](docs/fields/post-object.md): Pick one or many posts (or any custom post type).
- [relationship](docs/fields/relationship.md): Pick several posts and drag them into order.
- [taxonomy](docs/fields/taxonomy.md): Term picker for any taxonomy.
- [user](docs/fields/user.md): WordPress user picker.
- [query-loop](docs/fields/query-loop.md): A paginated server-side query over a post type.
- [repeater](docs/fields/repeater.md): A list of rows in the sidebar: each row a small form (its fields), with Add, remove and drag to reorder.
- [message](docs/fields/message.md): Display-only Inspector note.
- [Panels: group, panel, tools-panel](docs/fields/panels.md): Structural types that group fields into sidebar panels.
- [Adding your own field type](docs/guide/custom-field-types.md): A theme or plugin can add a field type without touching GCB.

## Structured fields

- [Post fields (CPT meta)](docs/post-fields.md): GCB's field system isn't just for blocks.
- [Options pages](docs/options-fields.md): Options-page typed fields.
- [Taxonomy term fields](docs/taxonomy-fields.md): Taxonomy term-meta typed fields.
- [User profile fields](docs/user-fields.md): User profile typed fields — wp_usermeta surface.
- [Fields and post types in JSON files](docs/fields-in-json.md): Autoloader for structured-field JSON schemas.

## Headless rendering

- [Headless rendering](docs/headless.md): GCB is built for a headless setup: WordPress holds the content, a React frontend (Next.js, Astro, Remix — anything that can run a component server) renders it.
- [Rendering with a React component](docs/guide/react-rendering.md): render.php is optional.
- [Block parser](docs/headless/parser.md): WordPress stores a page as a sequence of HTML comments wrapped around their rendered HTML.
- [Block registry](docs/headless/registry.md): A registry maps a block name (string) to a React component.
- [Collection helper](docs/headless/collection.md): A "section block" usually wants to render a strip of records pulled from a CPT — a projects grid, a testimonial slider, a brands logo wall.
- [Deploy](docs/headless/deploy.md): GCB splits cleanly across hosts: WordPress sits wherever WP traditionally sits (Kinsta, Pressable, WP Engine, a $5 VPS); the React component server sits wherever Next.js / Astro / Remix sits (Vercel, Netlify, Cloudflare, self-hosted Node).

## Reference

- [REST API routes](docs/reference/rest-api.md): Every REST route GCB registers, read from its register_rest_route() calls.
- [PHP functions](docs/reference/php-functions.md): Every global gcblite_* function the plugin defines, with its signature as written in the code and the first paragraph of its docblock.
- [Actions and filters](docs/reference/hooks.md): Every gcblite_* (and gcb_*) action and filter the plugin fires, found by reading its do_action() and apply_filters() calls.
- [JavaScript API](docs/reference/javascript.md): The globals GCB puts on window in the editor for themes and plugins to use, read from src/.
- [wp-config constants](docs/reference/constants.md): Constants GCB reads when they are defined, usually in wp-config.php.

## About these files

They are generated from the plugin's own documentation on each release, so please don't edit them here. If something is wrong or unclear, open an issue. GCB itself is a paid plugin: https://gutenbergcontrolblocks.com/#pricing
