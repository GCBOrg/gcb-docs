# InnerBlocks, the repeater and areas

> On the site: https://gutenbergcontrolblocks.com/docs/blocks/inner.html

The **InnerBlocks repeater** repeats whole *blocks* of inner content. It's what you reach for when each repeated item is a self-contained chunk with its own structure and its own markup — a block in its own right, not just a row of fields. The same page covers the plain `<InnerBlocks>` area and [multiple InnerBlocks areas in one block](#several-innerblocks-areas).

**Good for:**

- **Cards** — a grid of cards, each with an image, heading, body, and link.
- **Accordions** — a list of expandable panels, each holding a title and rich content.
- **Feature grids** — repeating feature items, each with an icon, heading, and description.
- **Tabs, slides, FAQs, team members** — anything where each item is itself content with its own editable body.

> Looking to repeat a small *set of fields* instead — rows of data like links, stats or address lines? That's a different tool: the [repeater **field**](https://gutenbergcontrolblocks.com/docs/fields/repeater.html), which stores an array on a single attribute. This page is about repeating whole **blocks**.

When each item is itself a block, you don't store an attribute at all. The children live in the parent's `innerBlocks`, and you mark *where* they render with a `<Repeater>` (or `<InnerBlocks>`) tag — the parent template never hard-codes the children.

**Everything about the children lives on that one marker.** Which child types are allowed, how many to seed, the min/max, the Add-button label — they're all attributes on the `<Repeater>` tag, right where the children render. There's no second place to keep in sync: `block.fields.json` stays purely your *own* fields, and the marker owns the children.

The parent's `block.fields.json` is just its regular fields — nothing repeater-specific:

```json
{
  "controls": [
    { "id": "panel", "type": "group", "label": "Header" },
    { "id": "ctrl_heading", "type": "text", "label": "Heading", "attributeKey": "heading", "default": "" }
  ]
}
```

The parent renders its own fields, then drops the marker — carrying the child rules as attributes — where the children belong:

```php
<?php
$heading = $attributes['heading'] ?? '';
$wrap = get_block_wrapper_attributes(['class' => 'gcb-feature-trio']);
?>
<section <?php echo $wrap; ?>>
  <?php if ($heading) : ?><h2><?php echo esc_html($heading); ?></h2><?php endif; ?>
  <div class="grid">
    <Repeater
      allowedBlocks='["gcb/feature-item"]'
      editLayout="grid"
      addButtonLabel="Add feature"
      min="1"
      defaultChildren="3"
    />
  </div>
</section>
```
```jsx
import Repeater from './Repeater';

export default function FeatureTrio({ attributes = {}, innerBlocks = [] }) {
  const { heading = '' } = attributes;
  return (
    <section className="gcb-feature-trio">
      {heading && <h2>{heading}</h2>}
      <div className="grid">
        <Repeater
          blocks={innerBlocks}
          allowedBlocks={['gcb/feature-item']}
          addButtonLabel="Add feature"
          min={1}
          defaultChildren={3}
        />
      </div>
    </section>
  );
}
```

The child block (`gcb/feature-item`) is an ordinary GCB block with its own `block.fields.json` — `icon`, `title`, `body` fields — and its own `render.php` / component.

Because you named it in `allowedBlocks`, GCB scopes it to this parent using WordPress's native [`parent` block setting](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-registration/#parent) — so `gcb/feature-item` only appears in the inserter *inside* a feature-trio, never on its own. That's standard WP block nesting; GCB just wires it up from the marker so you don't hand-maintain a `parent` array in each child's `block.json`.

> `<Repeater>` is sugar for WordPress's [`<InnerBlocks>`](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-block-editor/#innerblocks) with an add-button affordance. Use `<InnerBlocks />` directly when you want a freeform slot rather than a repeating list of one child type.

### What the marker tag actually does

The same `<Repeater>` / `<InnerBlocks>` tag is swapped for different things depending on context — that's how one template serves both the editor and the public site:

- **Editor preview** — swapped for a real WordPress `InnerBlocks` slot (the draggable, editable canvas region). On the React side, `<InnerBlocks />` with no `blocks` prop emits a lowercase `<innerblocks>` marker that the editor's parse step replaces.
- **Public render (PHP)** — `InnerBlocksReplacer` runs on the `render_block` filter, recursively renders each child via `render_block()`, and substitutes the result for the marker tag.
- **Public render (React)** — `BlockRenderer` passes the parsed `innerBlocks` array straight into `<Repeater blocks={innerBlocks} …>`, which recurses through `BlockRenderer` to render each child component.

So in PHP the children arrive pre-rendered as `$content` (and the marker is replaced), while in React you receive the structured `innerBlocks` array and render it yourself. Either way the parent template never hard-codes the children — they're authored on the canvas.

## `<Repeater>` options

Every attribute you can put on a `<Repeater>` marker (PHP) or pass as a prop to the `<Repeater>` component (React). All are optional.

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `allowedBlocks` | array with **one** block name | — | The child block this repeats. Give it a single-entry array (`["gcb/feature-item"]`) — that one type is what the Add button inserts and what seeding creates. A repeater repeats *one* kind of thing; if you want a slot that accepts arbitrary mixed blocks, use [`<InnerBlocks>`](#innerblocks-options) instead. With no `allowedBlocks` there's nothing to add or seed. |
| `editLayout` | string | `"carousel"` | How the editor lays the children out while they are edited: `grid`, `stacked`, `accordion`, `tabs`, `filmstrip`, `overflow` or `carousel`. It changes the editor only, never the page. Set it on every marker: left out, the children show one at a time with arrows, which suits few lists. `grid` shows them where your own markup and CSS put them, and is the usual choice. See [Lists, InnerBlocks and the Repeater](https://gutenbergcontrolblocks.com/docs/guide/lists.html). |
| `addButtonLabel` | string | `"Add item"` | Label on the Add button shown below the children in the editor. |
| `addButton` | `"none"` \| `"show"` | — | `"none"` hides the editor's Add button — for children added some other way (a field, a pattern). A block with a [`pin-map`](../controls/pin-map.md) field hides it for the repeater its pins create, since a card belongs where it is pinned; `"show"` keeps it. `min` seeding and `max` still apply. |
| `min` | number | `0` | Minimum children. The block seeds up to this on insert; delete below it and the save is **rejected** — both client-side (a notice naming the block, with a "Find the block" action) and server-side, in the post editor **and** the Site Editor. The server-side check covers posts, pages, templates and template parts; add your custom post types with the `gcb_validation_post_types` filter (see below). |
| `max` | number | `0` (unlimited) | Maximum children. At the cap, the Add button hides; saving over the cap is rejected the same way as `min`. |
| `defaultChildren` | number | `0` | How many children to seed when the block is first inserted. If `min` is higher, `min` wins. Ignored when a `template` is set (WP seeds that instead). |
| `template` | array (WP block template) | — | A starting inner-block template, in WP's `[ [ name, attrs ] ]` shape. When set, it drives the initial children (and `defaultChildren` is ignored). |

PHP marker attributes are strings/JSON; React props are real values:

```php
<Repeater
  allowedBlocks='["gcb/feature-item"]'  <!-- optional: restrict child types; first = what Add inserts -->
  editLayout="grid"                     <!-- how the editor lays the children out; set it on every marker -->
  addButtonLabel="Add feature"          <!-- optional: Add-button label -->
  addButton="none"                      <!-- optional: no Add button (children come from elsewhere) -->
  min="1"                               <!-- optional: minimum children, enforced -->
  max="6"                               <!-- optional: maximum children -->
  defaultChildren="3"                   <!-- optional: how many to seed on insert -->
/>
```
```jsx
<Repeater
  blocks={innerBlocks}                  // required on the frontend: the saved children to render
  allowedBlocks={['gcb/feature-item']}  // optional: restrict child types; first = what Add inserts
  addButtonLabel="Add feature"          // optional: Add-button label
  min={1}                               // optional: minimum children, enforced
  max={6}                               // optional: maximum children
  defaultChildren={3}                   // optional: how many to seed on insert
/>
```

To have `min` and `max` checked on the server for a custom post type as well, name it in the filter. GCB reads the filter as it loads, so add it from a must-use plugin (`wp-content/mu-plugins/`), not from your theme's `functions.php`:

```php
add_filter('gcb_validation_post_types', function ($types) {
    $types[] = 'project';
    return $types;
});
```

## `<InnerBlocks>` options

`<InnerBlocks>` is the freeform slot (no Add button, no min/max). Use it when the parent should accept arbitrary content rather than a repeating list of one child type.

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `allowedBlocks` | array of block names, or `"all"` | `"all"` | Restrict which blocks can be inserted into the slot. |
| `template` | array (WP block template) | — | Starting inner-block template. |
| `templateLock` | `"all"` \| `"insert"` \| `false` | `false` | WordPress's native [`templateLock`](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-templates/#locking): `"all"` locks the structure (no add/remove/move); `"insert"` allows moving but not adding/removing; `false` is fully editable. |

```jsx
<InnerBlocks
  allowedBlocks={['core/heading', 'core/paragraph', 'gcb/cta']}
  templateLock={false}
/>
```

On the frontend, `<InnerBlocks blocks={innerBlocks} />` / `<Repeater blocks={innerBlocks} />` render the children; with no `blocks` they emit the editor marker. The `allowedBlocks` / `template` / etc. options only apply in the editor — they're ignored on the public render, where the children already exist.

## Multiple InnerBlocks areas

Core Gutenberg gives a block one InnerBlocks area. A GCB block can have as many as its design needs: number each marker with `data-gcb-slot`, starting at `0`, and give each its own `allowedBlocks` (and, if you like, its own `template` and `templateLock`).

```php
<?php $wrap = get_block_wrapper_attributes(['class' => 'gcb-split-intro']); ?>
<section <?php echo $wrap; ?>>
  <div class="split-intro__words">
    <InnerBlocks data-gcb-slot="0" allowedBlocks='["core/heading", "core/paragraph"]' />
  </div>
  <img class="split-intro__photo" src="<?php echo esc_url($attributes['photo']['url'] ?? ''); ?>" alt="">
  <div class="split-intro__actions">
    <InnerBlocks data-gcb-slot="1" allowedBlocks='["core/buttons"]' />
  </div>
</section>
```

What your client gets:

- **Each area where it sits.** An area is edited in its own place in the design, not in a list under the block. An empty area shows a + that offers only the blocks that area allows.
- **Each area its own list.** Area 0 above takes headings and paragraphs, area 1 only buttons. Inside an area your client can add, move and remove any number of blocks.
- **The areas themselves are locked.** They belong to the design: your client can't move, remove or add an area, only fill it.

How it is stored: the editor gives each area a child block of its own, `gcblite/area`, with a `slot` attribute holding the marker's number, and the area's blocks go inside it. That block has no wrapper markup and is never in the inserter; on the page, `InnerBlocksReplacer` prints each area's blocks where its marker stands. A React frontend receives the areas as the block's `innerBlocks`, each a `gcblite/area` with `attrs.slot`.

**Existing content moves in by itself.** A block saved before it had areas (its blocks straight inside it) is arranged into areas when the page is next opened in the editor: when there is one block per area, block N goes into area N; otherwise every block goes into the first area. If you remove a marker from the template, that area's blocks move into the first area. Nothing is dropped, and the page shows the blocks in the same places before and after, so visitors see no change.

**Rules:**

- Areas start at two numbered markers. A single `<InnerBlocks>` is the plain InnerBlocks area described above.
- **Not with a `<Repeater>` in the same block.** A repeater's items are the block's own children (its seeding, `min` / `max` and Add button all count them), so a template that has a `<Repeater>` does not get areas. Its numbered `<InnerBlocks>` markers keep the older behaviour: the block's one list of children is edited in the first marker, and the page puts block N in marker N when the counts match. Put the repeater in a child block instead.

## Core container blocks (cover, group, columns)

Core WordPress containers don't use the marker tag; they carry an `innerContent` array where `null` entries are child slots. The React `BlockRenderer` reconstructs them by walking `innerContent`, filling each `null` with the next rendered child. If core blocks render unstyled in a headless setup, link the WordPress block-library stylesheet into your layout — the markup is correct but the `.wp-block-*` selectors are unstyled without it.
