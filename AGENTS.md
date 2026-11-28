# Authoring blocks against Gutenberg Control Blocks (GCB)

Each block has a tiny PHP/JSON schema in the theme and one React component
in your Next.js (or Astro, or any HTTP-SSR) frontend. The same component
renders both the editor preview and the public site — WordPress hits one
route on your frontend to get the HTML when an author edits, and your
frontend renders the same component for visitors.

Two ways to render a block:

1. **PHP `render.php`** — standard WP block. The plugin finds `render.php`
   by itself; leave `render` out of `block.json`.
2. **React component on your frontend** — drop the `render.php`. The plugin
   asks your frontend to render via its `/wordpress/render/[block]` route.

A block can use either; the plugin picks based on whether `render.php`
exists. See [README.md](./README.md) for the overall architecture.

## Old names (renamed in 1.3: old gcblite_ names still work)

GCB 1.3.1 moved its public names from `gcblite` to `gcb`. Code written against the old names keeps working
unchanged; use the new ones in anything new.

| Kind | New (use these) | Old (still work) | Notice when the old one is used |
|---|---|---|---|
| PHP functions | `gcb_number()`, `gcb_register_post_fields()`, … | `gcblite_number()`, `gcblite_register_post_fields()`, … (they keep the code; the new names wrap them) | the five `gcblite_register_*` setup calls: `_deprecated_function` (WP_DEBUG only). Render helpers and getters: none, ever (built `render.php` files call them) |
| Filters and actions | `gcb_block_dirs`, `gcb_icon_svg`, `gcb_register_control_types`, … | `gcblite_block_dirs`, … | none. Both names are one hook: add, remove, has_filter and the order at a priority work by either name, GCB's own callbacks included. `current_filter()` names the one fired (GCB fires `gcb_<x>`) |
| wp-config constants | `GCB_RENDER_SECRET`, `GCB_COMPONENT_SERVER_URL`, `GCB_REVALIDATE_SECRET`, … | `GCBLITE_RENDER_SECRET`, … | none (`GCB_` wins when both are set) |
| Plugin constants | `GCB_VERSION`, `GCB_PLUGIN_DIR`, `GCB_PLUGIN_URL`, `GCB_PLUGIN_FILE` | `GCBLITE_VERSION`, … | none |
| REST | `/wp-json/gcb/v1/…` (`BuilderAPI::GCB_NAMESPACE`) | `/wp-json/gcblite/v1/…` (same routes, same handlers; `BuilderAPI::NAMESPACE` keeps this value) | none |
| WP-CLI | `wp gcb scaffold`, `wp gcb eject-blocks`, … | `wp gcblite …` | a warning when run |
| Editor JS | `window.gcbControls`, `window.gcbEditor`, `window.gcb`, `window.gcbBuilder`, event `gcb:preview-rendered` | `window.gcbLiteControls`, `window.gcbLiteEditor`, `window.gcbLite`, `window.gcbLiteBuilder`, `gcblite:preview-rendered` (the same objects) | none |
| Abilities (GCB AI) | `gcb/list-blocks`, `gcb/check-blocks`, … | `gcblite/…` | described as deprecated |

Unchanged, because sites already store or send them: option, meta and transient names (`gcblite_options_{slug}`, …),
form and nonce names, REST error codes (`gcblite_validation_error`, …), the `x-gcblite-*` headers, script and style
handles, CSS classes and `data-gcblite-*` attributes, the `gcblite/area` block, the `gcblite_google_maps_api_key` filter,
the `GCBLite\` PHP namespace and the `gcblite` text domain.

One edge: a callback added on an old hook name moves to the new name the first time the hook runs, so
`remove_filter()` / `has_filter()` by the old name no longer find it after that; use the new name.

## Where blocks live

```
themes/{active-theme}/blocks/{block-name}/
├── block.json          # Standard WP block metadata
├── block.fields.json   # GCB controls config (optional)
├── render.php          # Server-side render (optional — see "Rendering with a React component")
└── style.css           # Frontend + editor styles (optional)
```

Block name = directory name. WP registers it as `gcb/{block-name}`. Never call `register_block_type()` for a GCB block or add anything to `functions.php`: GCB scans the theme's `blocks/` folder and registers each one itself.

## What you write

### `block.json`

Standard WP block metadata. Nothing GCB-specific in here:

```json
{
  "$schema": "https://schemas.wp.org/trunk/block.json",
  "apiVersion": 3,
  "name": "gcb/team-grid",
  "title": "Team Grid",
  "category": "widgets",
  "icon": "groups",
  "textdomain": "gcb",
  "attributes": {},
  "supports": {}
}
```

Rules:
- `supports`: `{}` unless the block wants WordPress's own design tools. The
  ones that work through `get_block_wrapper_attributes()` are safe on a
  `render.php` block **whose root element prints it** (the scaffold does):
  `align`, `anchor`, `className`, `spacing`, `color`, `typography`,
  `dimensions`, `shadow`. Both the canvas (its wrapper takes the rendered
  root's classes and style) and the page get them. Leave out `layout` (it lays out the
  block's direct children, which on the canvas are GCB's repeater wrappers),
  `html`, `lock` and anything `__experimental`. A block rendered by a React
  component gets the support's attributes as props but has to apply them
  itself — keep `{}` there unless it does.
- `attributes` should be `{}` — they're auto-generated from `block.fields.json`.
- Leave `render` out. The plugin finds `render.php` itself and wraps it, so an
  error in one block cannot break the whole page. A `render` key hands the file
  to WordPress and skips that safety net.

### `block.fields.json`

GCB-specific. Declares Inspector controls; the plugin auto-generates the
WP attribute defs from these.

```json
{
  "controls": [
    {
      "id": "panel_main",
      "type": "group",
      "label": "Main",
      "controlsGroup": "settings"
    },
    {
      "id": "ctrl_heading",
      "type": "text",
      "label": "Heading",
      "attributeKey": "heading",
      "controlsGroup": "settings",
      "parentPanelId": "panel_main"
    }
  ]
}
```

For controls: `id` is unique within the block; `attributeKey` is required for non-`group` types.

The schema file is at `schemas/gcb.schema.json` — point your editor at it via `$schema` in your `block.fields.json` for autocomplete (optional).

**Words first.** The editor shows the panel that holds a block's words (its `text`, `textarea`, `richtext`, `wysiwyg`,
`url`/`link` controls) first and opens it, because words are what people edit most. Other panels
keep the order you wrote. Put the words in their own panel. Settings that only matter in one mode get
`conditionalLogic`, so a choice that makes another meaningless hides it.

### IMPORTANT: picking the right control type

Get this wrong and the attribute ends up the wrong shape (e.g. array instead
of string), the component reads `undefined`, and the block looks broken.
Pick by **the shape of the saved value**, not by what looks nicest in the UI:

| You want…                                          | Control          | Stored type | Notes                                                  |
|----------------------------------------------------|------------------|-------------|--------------------------------------------------------|
| Free-text single line                              | `text`           | string      |                                                        |
| Free-text multi-line                               | `textarea`       | string      |                                                        |
| Rich text (bold, links, lists)                     | `wysiwyg`        | string      | HTML. Often better as InnerBlocks — see below.         |
| **On/off toggle**                                  | `toggle`         | boolean     | A real switch. Not a checkbox.                         |
| One-of-N from a small fixed set (≤4, visual)       | `toggle-group`   | string      | Segmented control. Single-value. Use for left/right.   |
| One-of-N from a larger set                         | `select`         | string      | Dropdown.                                              |
| One-of-N visible all at once                       | `radio`          | string      | Stacked radio buttons.                                 |
| **Many-of-N (checkbox column)**                    | `checkbox-group` | array       | Vertical list of checkboxes.                           |
| **Many-of-N (button row)**                         | `button-group`   | array       | Horizontal row of toggle buttons. SAME data shape as `checkbox-group` (multi-select / array). NOT single-value — use `toggle-group` for that. |
| Single boolean question                            | `checkbox`       | boolean     | When a `toggle` switch is the wrong affordance.        |
| Number                                             | `number`         | number      | Free-typed.                                            |
| Number on a fixed scale                            | `range`          | number      | Slider with min/max/step.                              |
| Colour                                             | `color`          | string      | The colour value (`#5956E9`), or a CSS gradient.       |
| Single image                                       | `image`          | object      | `{ id, url, alt, width, height, ... }`.                |
| Gallery of images                                  | `gallery`        | array       | `[{ id, url, alt, ... }, ...]`.                        |
| Other media (PDF, video, etc.)                     | `file`           | object      |                                                        |
| Linked post / page                                 | `post-object`    | object      | `{ post_type, ids }`.                                  |
| Linked URL                                         | `url`            | object      |                                                        |
| Date                                               | `date`           | string      | ISO date followed by a time part (`2026-05-28T00:00:00`); take the first 10 characters for the date alone. Opens a calendar in a popover/modal. |
| Date + time                                        | `datetime`       | string      | ISO datetime. Opens calendar + hour/minute picker (DateTimePicker). |
| **Heading (text + level)**                         | `heading-level`  | object      | Compound: text input + level select. Stored as `{ text, level }`. Default offers H1-H6 + P + DIV + SPAN; restrict via `levels: ['h2', 'h3']`. React: `const T = h.level; return <T>{h.text}</T>;`. |
| Icon picker                                        | `icon`           | object      |                                                        |
| Code snippet                                       | `code`           | string      |                                                        |

**Pins on a picture: `hotspots` or `pin-map`.** Both put numbered pins on an
image; they differ in where a pin's content lives.

| Use | When | The pins are |
|---|---|---|
| `hotspots` | Each pin carries a few short fields (a title, a line of text) and nothing else. | Rows inside the one field — `{ image, pins: [{ point, … }] }`. Edited in the sidebar. |
| `pin-map` | Each pin opens a real card: its own block, with fields, an icon, rich content, its own canvas editing. | The block's repeater children. The field holds only the picture; each child holds its `point` (or, with `pointsKey`, a list of locations — 06a, 06b). Adding a pin adds a card. |
| `point` | One spot on an image the block already has (a focal point, a single marker). | One `{ x, y }`. |

Rule of thumb: if you would want to edit a pin's content on the canvas, or
give it more than three fields, it is a `pin-map`. Don't use both on one
block.

**Bias toward InnerBlocks for prose-y content.** If the field is going to
hold paragraphs of text — let alone paragraphs + lists + images — use a
free InnerBlocks slot in the React component instead of a `wysiwyg`
control. Authors get all of Gutenberg's tools, not a cramped Inspector
textarea. See "Rendering with a React component" below for how blocks emit
the `<innerblocks>` marker.

**Common AI mistakes to avoid:**

- Don't reach for `button-group` for left/right or on/off. It's a
  multi-select (same array shape as `checkbox-group`, just rendered as a
  row of toggle buttons). Use `toggle-group` (single-value segmented) or
  `toggle` (boolean switch).
- Don't use `checkbox` for "is this enabled" — `toggle` reads as a real
  switch and is the WP-native affordance for on/off.
- If a control should store a non-default `attributeType` (e.g. a `text`
  field that should be `number`), set it explicitly. The auto-detection
  has sensible defaults but they're per-control-type, not per-use-case.
- When in doubt, prefer fewer controls + an InnerBlocks slot in the
  component. WordPress is good at block authoring; the Inspector is best
  for short typed atoms.

### Lists: four ways, and which to choose

Not everything that appears more than once is a list a person adds to. Choose by what the content is:

1. **Separate fields** — a few things that are not the same kind (a heading and one button; two services drawn
   differently). One field each.
2. **A repeater field** — like items with a few simple values each (stats: a figure and a caption; logos; a row of
   links). `type: "repeater"` with `fields` for one row: the sidebar shows the rows, with Add, remove and drag to reorder.
   Stored as an array of rows, each `{ _id, …sub-fields }`. In `render.php` loop the rows (`(array) $attributes['stats']`,
   each row `(array) $row`); a text sub-field can be typed on the canvas (`data-gcb-row` / `data-gcb-subfield`, below).
3. **Child blocks** — like items rich enough to be blocks of their own (cards with a picture, an icon, words and a button;
   accordion items). The parent's `render.php` prints a `<repeater allowedblocks='["gcb/card"]' addbuttonlabel="Add card" />`
   marker; the editor turns it into an Add / reorder area on the canvas and the page renders the children there. Each child
   is its own block folder with its own `block.fields.json`. No `type: "repeater"` field is needed for this — the children
   are the data.
4. **Content that lives somewhere else** — a site's menu (WordPress's Navigation, edited in Appearance → Editor), its logo
   and name (Settings), its posts (a `query-loop` field). Read it; don't copy it into fields.

Worked examples of a list built from child blocks (Carousel, Tabs, Accordion) are among the example blocks at
https://gutenbergcontrolblocks.com/examples/. Download one and copy it into your theme's `blocks/` folder.

A repeater field and child blocks are two different things that share the word "repeater": the field is rows in the
sidebar; the marker is blocks on the canvas.

### How the editor shows the children: `editLayout` (always set it)

> **These are editing views, not blocks.** `grid`, `stacked`, `accordion`, `tabs`, `filmstrip`, `overflow` and
> `carousel` below only arrange a list's items **in the WordPress admin**, so they are easy to edit. They add nothing to
> the page and nothing to the block inserter, and visitors never see them. `editLayout="accordion"` does not make an
> accordion on the site: what visitors see is whatever the block's own markup and CSS draw.
>
> The downloadable example blocks include a real Accordion, Carousel and Tabs
> (https://gutenbergcontrolblocks.com/examples/). Those are parts of the page. An editing view with the same name is a
> separate thing: any list can use any editing view.

**Why editing views exist.** A pure 1:1 visual editor breaks down at lists. A carousel on the canvas shows one slide, so
the other five can't be seen, compared or reordered. An accordion hides every answer but the open one. Tabs hide every
panel but the first. Gutenberg's own answer is to let anything be added anywhere, and that is how a page drifts away
from its design a few edits after launch.

The largest companies don't run their sites that way. Their design is fixed, and the people who edit are given a
structured place for each piece of content. GCB takes the same position, in two steps:

1. **Limit what can go in.** The marker says which blocks a list takes and how many (`allowedBlocks`, `min`, `max`). The
   person editing can't break the layout, because the layout isn't theirs to change.
2. **Show the items the way the editor expects from the front end.** Tabs are edited as a strip of tabs, an FAQ as rows
   that open, slides as a filmstrip, cards as the grid they sit in. Each item is easy to find, and it still looks like
   the thing it is on the page.

So the page stays the design's, and the admin is organised for the job of editing it. That is all `editLayout` does.

The `<Repeater>` marker says how its children are laid out **while they are edited** (the page is not affected — it
renders the children where the marker is). **Left out, the editor shows them as a carousel**, one card at a time with
arrows and dots, whatever the block draws — so a grid of cards, an FAQ or a list of services looks broken to the person
editing it. Set it on every marker:

```html
<Repeater allowedBlocks='["gcb/card"]' addButtonLabel="Add card" min="1" editLayout="grid" />
```

| `editLayout` | The editor shows | Use for |
|---|---|---|
| `grid` | the children where the block's own markup and CSS put them (WYSIWYG) | almost everything: cards in a grid, a row of stats, services, logos — the usual choice |
| `stacked` | every child as a numbered card, top to bottom | long lists whose page layout is hard to edit in (a timeline, a vacancy list) |
| `accordion` | every child as a collapsible row, one open | many long items: FAQs where each answer is long |
| `tabs` | one child at a time, with a tab strip | items the page shows as tabs |
| `filmstrip` | one big child with thumbnails beneath | slides that are mostly a picture |
| `overflow` | a strip of cards scrolled sideways | wide items in a row |
| `carousel` | one at a time with arrows (the default) | only a block that IS a one-slide-at-a-time carousel on the page |

(Any value not in the list behaves as `grid`.)

**A part that styles its items as its direct children needs the storyboard in the editor.** The editor wraps every
child block in elements of its own, so CSS like `.track > *` or `.accordion > .item` no longer reaches the children on
the canvas: a carousel's slides collapse into thin columns, an accordion's buttons lose their look. Use `editLayout="grid"`
and give the theme a small editor-only stylesheet (`.editor-styles-wrapper …`, loaded on `enqueue_block_assets` in the
admin) that shows the items the storyboard way — every slide at once (a grid of them), every answer open — looking as they
do on the page. See "Theme blocks: the `is-live` convention" below.

**A child's outer element gets the block's class** (`get_block_wrapper_attributes()`). If that element is also a kit part
(`data-gcb-kit="…"`), the class marks it as the design's own and the part's look stands aside (`data-gcb-own`). Make the
child's outer element a plain wrapper and put the part inside it — or let the outer element be an item the part looks
for by attribute (an accordion's `data-gcb-kit-item`), not the part itself.

### A child's number, and its parent's settings (block context)

A repeater's child is rendered on its own in the editor, so it can't count
its siblings in markup — and a CSS counter numbers the page, not the canvas.
Ask for context instead, the WordPress way, in the child's `block.json`:

```json
"usesContext": ["gcb/index", "gcb/count"]
```

and read it in `render.php`:

```php
$n = (int) ($block->context['gcb/index'] ?? 0) + 1;  // 0-based → 1, 2, 3 …
$of = (int) ($block->context['gcb/count'] ?? 0);     // the parent's children
```

The page fills them as WordPress renders the children; the editor sends them
with each preview, and re-renders a child when it moves. A parent's own
settings reach a child the same way through core's `providesContext` on the
parent (`"providesContext": { "my-kit/tint": "tint" }`) and `usesContext` on
the child. Only blocks that ask get context — the rest aren't re-rendered
when their siblings move.

### Adding your own field type

A theme or plugin can add a field type without touching GCB. Two
halves, both small:

**PHP — declare it** (on the `gcb_register_control_types` action, which
fires on `init` at 4 — GCB types every block's attributes at 5, so a type
registered later is stored as a string, and you get a `_doing_it_wrong`):

```php
add_action('init', function () {
    wp_register_script('my-timeline-control', plugins_url('timeline.js', __FILE__), ['wp-element', 'wp-components'], '1.0', true);
});
add_action('gcb_register_control_types', function () {
    gcb_register_control_type('timeline', [
        'shape'  => 'array',                            // string|number|integer|boolean|object|array
        'doc'    => __DIR__ . '/fields/timeline.md',   // same frontmatter as schemas/controls/*.md
        'script' => 'my-timeline-control',              // loaded wherever GCB's field editors are
    ]);
});
```

**JS — the editor component** (any script; GCB makes it load after the hub):

```js
window.gcbControls.register( 'timeline', function Timeline( { control, value, onChange, attributes } ) {
    // …same props as every GCB control
} );
```

Then `"type": "timeline"` works in any `block.fields.json`, in the block
editor, the post-fields meta box and the sidebar panel.

What registering buys: the attribute is typed as `shape`; the validator knows
the name (`BlockGcbValidator::known_types()`); and **with a `doc` the type joins
the control vocabulary** (`ControlDocs::list_types()`,
`Contract\Fields::control_types()`). Built-in names can't be taken, and a hub entry
only replaces a built-in or GCB's own control with `{ override: true }`. The
same entries can come from the `gcb_control_types` filter instead.

**Contract checks.** A field that needs something from the block around it
(a repeater child, a sibling field) can say so with `'check' => callable`:

```php
'check' => function (array $control, array $ctx) {
    // $ctx: block, controls (this block's), children (what its <Repeater>s allow),
    //       fields_of(callable: another block's controls)
    return $ctx['children'] ? [] : ['a timeline needs a <Repeater> of milestones.'];
},
```

Each message names what to fix. Problems are warned under `WP_DEBUG` as blocks
load, and returned by the `gcb/check-blocks` ability — call it after
creating or changing a block. Lite's own: `pin-map` (needs a child to place, and
the point field it writes) and `layout` (needs a repeater to lay out).

### Drawing on a block in the editor (overlays)

A block's preview is server-rendered and knows nothing of its children, and no
JS runs in it. When a block needs something drawn on the canvas from the block
store — pins on a map from its child cards, numbers on a timeline — give it its
own editor script and draw through the bridge:

```json
// block.json
"editorScript": "file:./editor.js"
```

```js
// editor.js — plain JS, no build step
window.gcbEditor.overlay( 'gcb/touchpoint-zoom', ( ctx ) => {
    const layer = ctx.element.querySelector( '.pins' );
    layer.querySelectorAll( '.pin' ).forEach( ( n ) => n.remove() );   // idempotent
    ctx.children.forEach( ( card ) => { /* draw from card.attributes */ } );
    // ctx.select( id ), ctx.update( id, attrs ), ctx.selectedId, ctx.doc, ctx.rerender()
} );
```

The render runs for each instance of the block on the canvas, and again when
its attributes, its children's attributes or the selection change, or when its
own or a child's preview is re-rendered — batched to one pass per frame. GCB's
editor bundle always loads first (your `editorScript` is added beside it, and
made to depend on it), and a block's own files are versioned by their modified
time, so an edit is never served stale.



A text/textarea/richtext sub-field of one row of a `repeater` field can be
typed on the canvas like a top-level field. Tag it with the row and the
sub-field as well as the field:

```php
<span data-gcb-field="locations" data-gcb-row="<?php echo esc_attr($row['_id']); ?>"
      data-gcb-subfield="area" data-gcb-field-type="text"><?php echo esc_html($row['area']); ?></span>
```

`data-gcb-row` is the row's `_id` (stable when rows are dragged), or its
index when a row has none. Only those words are masked from the preview's
refetch, so moving a pin or adding a row still refreshes the preview.
Render the element even when the value is empty, or there is nothing to
click into.

### IMPORTANT: discover the full control surface before using it

The table above tells you *which* control to pick. It does **not** list
every field a control stores. Rich controls like `image`, `gallery`,
`url`, `icon`, `spacing`, `size`, `post-object`, `relationship`, etc.
store **multi-field objects** with toggleable features (focal point,
size mode, custom width, isFixed, etc.).

If you build a component that reads only `image.url` and `image.alt`,
you have silently dropped focal-point, cover/contain, custom width,
fixed-background — every other feature the author can configure. The
block ships looking broken.

**Rule when using any control in `block.fields.json` or reading its
value in a React component:**

> **Before you write the code, read the field's own doc:
> `schemas/controls/{type}.md` in the plugin, which is that field's page in
> the [Field reference](/docs/fields).** It gives the stored shape, every
> key and every feature toggle.

Reading it costs one step; getting the shape wrong costs a
re-implementation.

When wiring a component:

1. Read the field's doc for the stored shape.
2. Honour **every documented field**, not just the obvious ones. If the
   control stores a focal point, your `<img>` should set `object-position`.
   If it stores `size`, set `object-fit`. If it stores `customWidth`, use
   inline width. If `isFixed`, set `background-attachment: fixed` when
   used as a background.
3. If a feature genuinely doesn't apply to this block's use case (e.g.
   the image is foreground-only so `isFixed` is meaningless), add a one-
   line comment explaining the omission. That way the next person doesn't
   wonder if it was forgotten.

Defaults reasonable when the field is absent (focal point defaults to
0.5/0.5; size defaults to `cover`; customWidth empty means no override).

### `render.php`

Standard WP render callback. Receives `$attributes`, `$content`, `$block` in scope:

```php
<?php
$heading = $attributes['heading'] ?? '';
$wrapper_attributes = get_block_wrapper_attributes(['class' => 'gcb-team-grid']);
?>
<div <?php echo $wrapper_attributes; ?>>
    <?php if ($heading) : ?>
        <h2><?php echo esc_html($heading); ?></h2>
    <?php endif; ?>
    <?php echo $content; ?>
</div>
```

Always `get_block_wrapper_attributes()` and echo it on the root element. Always escape dynamic values.

## What you do *not* write

- No `edit.js` / `save.js` — the plugin renders the Inspector UI from `gcb.controls`.
- No hand-written `attributes` in `block.json` — they're derived.
- No webpack config per block.

## Per-field validation (user input)

Every control supports a `validation` block that the meta-box and (in
future) the block Inspector enforce client-side, with a server-side mirror
that forces the post to `draft` on save if invalid:

```json
{
  "type": "text",
  "attributeKey": "subtitle",
  "label": "Subtitle",
  "validation": {
    "required": true,
    "requiredMessage": "Subtitle is required.",
    "minLength": 3,
    "maxLength": 80,
    "min": 0,
    "max": 100,
    "pattern": "^[A-Z]",
    "patternMessage": "Must start with a capital letter."
  }
}
```

- `required` can be a boolean OR `{ "message": "..." }`.
- `requiredMessage` is a top-level shorthand for a custom required text.
- `minLength` / `maxLength` apply to string values.
- `min` / `max` apply to numbers (and numeric strings).
- `pattern` is a bare regex (no delimiters); supply `patternMessage` to
  override the generic "does not match" error.

**Hidden by conditional logic = skipped.** If a required field is hidden
by its `conditionalLogic`, it is excluded from validation entirely — it
can't block save because the user can't see it.

**Server-side authority.** `GCBLite\PostFields\Validator` mirrors the JS
rules. If a post is saved with invalid required fields, status is forced
to `draft` and an admin notice lists each error. Add new rules to BOTH
`src/validation.js` and `includes/PostFields/Validator.php` — the JS-only
client check is just nice UX.

## Conditional logic (hide a field unless its rules pass)

Every control supports a `conditionalLogic` block that hides it unless its
rules pass against sibling attribute values:

```json
{
  "type": "textarea",
  "attributeKey": "extra_notes",
  "label": "Extra notes",
  "conditionalLogic": {
    "enabled": true,
    "operator": "and",
    "rules": [
      { "field": "show_extra", "operator": "==", "value": true },
      { "field": "count",      "operator": ">",  "value": 0 }
    ]
  }
}
```

Operators: `==`, `!=`, `>`, `<`, `>=`, `<=`, `contains` (string), `in`
(value-in-array). `operator: "and" | "or"` joins multiple rules; default
is `and`. Rules can reference any other control in the same form (cross-
panel is fine — useful for "show advanced field when upstream setting
matches").

## Post-fields: GCB controls on a custom post type

Themes (or other plugins) can attach the GCB control library to any
CPT as typed fields, REST-exposed via `meta`:

```php
register_post_type('testimonial', [
    'label'        => 'Testimonials',
    'public'       => true,
    'show_in_rest' => true,
    'supports'     => ['title'],   // no 'editor': a fields-only record
]);

gcb_register_post_fields('testimonial', [
    // 'surface' => 'metabox',   // 'auto' (default), 'sidebar' or 'metabox'
    'controls' => [ /* same shape as block.fields.json */ ],
]);
```

- The same control library (text, image, gallery, color, post-object, …)
  used in block Inspectors draws the fields.
- Each field becomes `meta.{attributeKey}` on the CPT's REST endpoint
  (`/wp/v2/{post_type}?_fields=id,title,meta`), suitable for a headless
  React frontend.
- Where the fields show follows the post type. With `editor` in `supports`
  the block editor body is kept and the fields show in the editor sidebar.
  Without it the record is fields only, in a meta box.
- `'surface' => 'metabox'` puts the fields in a classic meta box and removes
  the body; add `'has_body' => true` to keep the body above it.
- `validation` + `conditionalLogic` work here exactly as in blocks.

## Collection query attrs (for blocks that show a list of CPT posts)

Section blocks like a "Featured Projects" grid or a testimonial carousel
all follow the same shape: pick a post type, choose between "latest N"
and "this exact list, in this order". `GCBLite\Blocks\Queries\Collection`
runs the right WP_Query so each block doesn't reinvent the wheel.

**Block.fields.json controls.** Give the block three controls (the full
JSON is on the [Collection helper](/docs/headless/collection) page):

  - `source` — toggle-group: `latest` or `manual` (default `latest`)
  - `count`  — number, 1–100 (shown when `source = latest`)
  - `picked` — multi-select post-object picker (shown when `source = manual`)

Conditional logic hides whichever isn't relevant.

**render.php.** Resolve the attrs into a `WP_Post[]`. The helper reads
`source`, `count` and `post_ids`, a plain list of post IDs, so hand it the
picker's `ids`:

```php
use GCBLite\Blocks\Queries\Collection;

$attrs = $attributes;
$attrs['post_ids'] = (array) ($attributes['picked']['ids'] ?? []);

$projects = Collection::query($attrs, 'project', [
    'default_count' => 6,
    'max_count'     => 100,
]);

foreach ($projects as $project) {
    echo '<article>';
    echo '<h3>' . esc_html($project->post_title) . '</h3>';
    echo '<img src="' . esc_url(get_post_meta($project->ID, 'cover', true)['url'] ?? '') . '" alt="" />';
    echo '</article>';
}
```

Always returns an array (possibly empty) — no defensive `?: []`
needed. Manual mode preserves the author's chosen order. Latest mode
sorts by post_date DESC.

## Config validation (registration-time)

The plugin validates `gcb` configs at registration. With `WP_DEBUG` on, invalid blocks emit warnings naming the exact field. The scaffold CLI rejects invalid specs before writing anything.

Before reporting a block as done:
1. `block.json` parses and has `apiVersion: 3`, `name: "gcb/{slug}"`.
2. Every non-group control in `block.fields.json` has `attributeKey`. Every `parentPanelId` matches a group's `id`.
3. If using `render.php`: `php -l render.php` passes, and every attribute referenced has a matching control in `block.fields.json`.
4. If rendering via your Next.js frontend: a route at `/wordpress/render/{slug}` on that frontend returns the component wrapped in `<wp-block-wrapper data-block-name="{slug}">`.

## Rendering with a React component instead of render.php

`render.php` is optional. If it's absent, the plugin renders the block by
making a server-to-server request to a route on your Next.js (or Astro,
Express, anything HTTP) frontend. That route returns HTML for the component;
the plugin extracts it and hands it to the editor — same contract as
`render.php`, no CORS, no React bundle ever loaded inside wp-admin.

This is the headless mode: author the block with React (shadcn, dnd-kit,
anything), and treat WordPress as a CMS that holds typed fields.

**Why we built it.** Headless WordPress has always had one hard problem: the moment the front end moves to React, the
editor stops showing the page. People are left filling in forms and pressing Preview to see what they did. We had never
seen that solved with real visual editing, so we set out to solve it, and it took a lot of work: the block you see on
the canvas is your own React component, drawn by your front end, and you edit its words and pictures in place. As far as
we know it is the only headless Gutenberg editor that works this way: you edit visually in Gutenberg itself, 1:1 with
the site, and the only thing you build is your front end. There is no editor code and no second template.

Decoupling the front end is what we do, and security is the first reason. The site visitors reach is your front end,
not WordPress. WordPress can sit on its own address, behind a login or a firewall, with nothing public on it to attack:
no theme, no plugin page, no login form in front of the world. That matters more now than it ever has. The second
reason is that your front end is free to be built the way large companies build theirs, with their own components and
their own stack, while the people who edit keep the WordPress editor they already know.

The starter [gcb-next-starter](https://github.com/wordpress-gcb/gcb-next-starter)
repo implements this contract end-to-end. Treat it as the reference;
clone it and grow it into your real site, or copy from it into an
existing Next.js project.

### View, Preview and WordPress's own pages

Once the front-end URL is set, WordPress treats the front end as the site. There is nothing more to switch on:

- **View page** (the admin, the editor, the REST `link`) opens the page on the front end.
- **Preview** opens the front end too, at `/wordpress/preview/{id}`, with a signed link that expires after two hours.
  It shows the post as it is being written: a draft, or the unsaved changes to a published page. The starter has this
  route; it hands the link's token back to WordPress (`/wp-json/gcb/v1/preview/{id}`), which checks it.
- **Saving clears the front end's cache** for that page, so View shows what was just saved. This needs the revalidate
  secret set on both sides (`GCB_REVALIDATE_SECRET` in WordPress, `REVALIDATE_SECRET` on the front end); with that
  set it is on, and calls the front end's own `/api/revalidate`.
- **WordPress's own pages are closed.** A visitor who opens the WordPress address gets a plain `OK` and nothing else:
  no theme, no content, no feed. The admin, the login, the REST API and uploads work as before, and someone logged in
  who can edit still sees WordPress's own render (the Blocks page is one of those).

A site that shows some pages from WordPress itself turns these off: `add_filter('gcb_close_wp_front',
'__return_false')` keeps WordPress's pages open, `add_filter('gcb_headless_links', '__return_false')` keeps View
and Preview on WordPress.

### How to use it

1. Create `themes/{active-theme}/blocks/{block-name}/` with **just** a
   `block.json` and (optionally) a `block.fields.json`. Do not include
   `render.php`.

2. Tell WordPress where your frontend is, and make sure it can reach the
   frontend's `/wordpress/render/[block]` route. There is no default address:
   nothing is contacted until one is set. WordPress uses the first of these
   it finds:
   - `define('GCB_COMPONENT_SERVER_URL', 'https://your-frontend.example.com');`
     in `wp-config.php`,
   - `add_filter('gcb_frontend_url', fn() => 'https://...');`,
   - the address saved under Settings → Gutenberg Control Blocks.

3. The frontend's `/wordpress/render/[slug]?attrs={url-encoded-json}` route
   must return HTML wrapped in
   `<wp-block-wrapper data-block-name="{slug}" data-cache-timestamp="{ts}">…</wp-block-wrapper>`.
   The wrapper element is the contract — the plugin's HTML extractor finds
   the markers and discards everything else (doctype, scripts, styles).
   `data-cache-timestamp` is optional but recommended; the plugin uses it to
   invalidate the per-attribute cache when your frontend restarts.

4. The same React component renders both the editor preview and the public
   frontend. If you need different behaviour per context (e.g. lighter
   preview, heavier frontend with animation), export `{ admin, frontend }`
   instead of a single default — the admin route picks the admin variant.

5. Wire up the frontend's block registry so the slug after `gcb/` maps to a
   React component. In the starter that's
   `WP_BLOCK_REGISTRY['gcb/hero'] = Hero`.

### Mental model

```
Editor in wp-admin              WordPress              Your Next.js frontend
─────────────────────           ────────────           ──────────────────────────
useBlockProps()
  └─ usePHPPreview()
        ↓ apiFetch
   POST /gcb/v1/render-batch
        ↓
                          render_one()
                            ├─ render.php exists?
                            │    └─ run it locally
                            └─ otherwise:
                                 wp_remote_get
                                    ────────────→  GET /wordpress/render/{slug}
                                                            ↓
                                                       Renders React component
                                                       wrapped in <wp-block-wrapper>
                                    ←────────────  HTML
                                 HtmlExtractor::extract
                                 BlockWrapperParser::parse
        ↓ { html, wrapperAttributes }
   Editor injects HTML, applies wrapper attrs via useBlockProps
```

The same HTTP exchange happens for every attribute change (debounced into one
batch per tick). Cache hits skip the wp_remote_get round-trip.

### IMPORTANT: editor preview is static SSR — no client hydration

Your frontend renders the component once (server-side) and returns the HTML.
WordPress injects that HTML into the editor as a string; React **never
hydrates** in the editor. The public frontend hydrates as normal.

Concrete consequences when designing a block:

1. **Anything that requires JS to be visible will look broken in the editor.**
   Examples:
   - Radix accordion items render closed; clicking the trigger does nothing.
   - `useEffect` never fires.
   - Hover/focus state managed by JS never updates.
   - Animations that start on mount never play.

2. **Components that read context from a Provider crash if rendered standalone.**
   The editor calls each block's render endpoint *independently* — a child
   block is fetched on its own, not nested inside its parent. So if you use
   a library like Radix UI where `Accordion.Item` reads context from
   `Accordion.Root`, and you render only `Accordion.Item`, SSR returns 500.
   Fix: wrap the standalone component in its own provider (small overhead,
   nested providers in the public-frontend case are harmless).

3. **Use `forceMount` on collapsible Radix primitives.**
   `<RadixAccordion.Content forceMount>` ensures children are in the DOM even
   when closed. Otherwise the editor preview has empty panels by definition.

4. **Editor-only CSS overrides live in `/wordpress/editor.css`.**
   Your frontend publishes two stylesheets:
   - `/wordpress/styles.css` — frontend + editor canvas.
   - `/wordpress/editor.css` — editor only.
   For things like "force accordion open so the author can see the content",
   put the rule in `editor.css` (scoped under `.editor-styles-wrapper`).

5. **`<Repeater />` and `<InnerBlocks />` are marker tags, not actual rendering.**
   When the editor receives `<repeater>` or `<innerblocks>` in the SSR HTML,
   GCB's `parse-preview.js` swaps the marker for the real WP InnerBlocks
   UI (with Add button, drag-to-reorder, etc.). The marker mode is what
   surfaces the editor authoring affordances — your component should emit
   it when no `blocks`/`children`/`html` is passed.

If your block depends on JS to be useful (carousels, modals, complex
interactions), the editor preview will show the static state only. That's
usually fine for authoring; just don't fight it.

#### Theme blocks: the `is-live` convention

`render.php` blocks are in the same position: the canvas shows the server's
HTML and runs none of the block's `view.js`. A scroll-driven or animated
block (a pinned zoom, a scroll-stepped story, a reveal) therefore has two
layouts, and the class `is-live` picks between them:

- **Without `is-live` — the storyboard.** Everything visible at once, in
  reading order: every step stacked, every slide shown, nothing hidden
  behind scroll or a timer. This is what the canvas shows, what a reader
  without JS gets, and what an author edits in place.
- **With `is-live` — the experience.** Only `view.js` adds the class, as its
  first act (`el.classList.add('is-live')`); all the pinning, hiding,
  transforms and timing are written under `.is-live`.

```css
.my-story__step { margin-bottom: 2rem; }                        /* storyboard */
.my-story.is-live .my-story__step { position: absolute; opacity: 0; }
.my-story.is-live .my-story__step.is-active { opacity: 1; }
```

So the storyboard is the default and the experience is opt-in — the
editor never needs JS to show the content, and a broken script still
leaves a readable page. Editor-only help (step labels, pins drawn on the
canvas) goes in `.editor-styles-wrapper` rules and the block's
`editor.js` overlay (see "Drawing on a block in the editor").

## Scaffolding

```bash
# Single command, no boilerplate.
wp gcb scaffold team-grid --title="Team Grid" --controls="heading:text,intro:textarea"

# Or pipe a JSON spec from an AI:
cat spec.json | wp gcb scaffold --stdin
```

Spec shape:

```json
{
  "block_name": "team-grid",
  "meta": { "title": "Team Grid", "icon": "groups", "category": "widgets" },
  "gcb": {
    "controls": [...]
  }
}
```
