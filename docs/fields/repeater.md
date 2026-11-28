# repeater

> On the site: https://gutenbergcontrolblocks.com/docs/fields/repeater.html

A list of rows in the sidebar: each row a small form (its `fields`), with Add, remove and drag to reorder. Stored as an array of rows. For like items with a few simple values (stats, logos, links). Not the same as the `<repeater>` marker, which makes child blocks on the canvas.

**Type:** `repeater` · **Stored attribute type:** `array`

## Stored value

array of objects — one per row, each `{ _id, ...sub-field values }` (`_id` is stable across reorders)

## Supports

- Sub-fields of any registered control type (text, textarea, image, url, icon …)
- min / max rows, addButtonLabel, collapsedTitle (the sub-field shown in a row's header)
- Typing a text sub-field on the canvas (data-gcb-row / data-gcb-subfield)

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `fields` | `array` |  | The controls of ONE row, each with its own attributeKey (unique within the row). |
| `addButtonLabel` | `string` |  | The Add button's label. |
| `collapsedTitle` | `string` |  | Which sub-field names a row in its header. |
| `min / max` | `number` |  | Row limits (max null = unlimited). |
| `followsInnerBlocks` | `boolean` | `false` | Keep one row for each block placed directly inside this block, beside the rows a person adds. A row is added when a block is, named after it, and goes when the block is removed. Such a row has `kind: "block"` and `block`, the block's place among the inner blocks, counted from 0. |
| `canvas` | `string` |  | With `followsInnerBlocks`: `"card"`, `"stage"` or `"scene"` adds a button that opens a small canvas, where each row is a box to drag into place and resize. The place is kept on the row as `across`, `down` and `width`, each 0 to 100. `"scene"` adds a timeline. |

## Gotchas

- The `<repeater allowedblocks=... />` marker in render.php is a different thing: it makes CHILD BLOCKS on the canvas (rich items, each its own block). Use the field for simple rows, the marker for rich items — see [Lists, InnerBlocks and the Repeater](https://gutenbergcontrolblocks.com/docs/guide/lists.html).
- In render.php read rows defensively: `(array) ($attributes[$key] ?? [])`, and each row `(array) $row` — WordPress can hand an empty value over as an object.

## Example

```json
{
  "id": "stats", "attributeKey": "stats", "type": "repeater", "label": "Stats",
  "addButtonLabel": "Add stat", "collapsedTitle": "value",
  "fields": [
    { "id": "value", "attributeKey": "value", "type": "text", "label": "Figure" },
    { "id": "label", "attributeKey": "label", "type": "text", "label": "Caption" }
  ],
  "default": [ { "_id": "s1", "value": "100+", "label": "Cars in stock" } ]
}
```

## A list of rows in the sidebar

`type: "repeater"` stores an array of rows; each row is shaped by `fields`. The sidebar shows the rows with Add, remove and
drag to reorder. In `render.php`, loop over the rows and print each one:

```php
<?php foreach ((array) ($attributes['stats'] ?? []) as $row): $row = (array) $row; ?>
  <div class="stat">
    <strong><?php echo esc_html($row['value'] ?? ''); ?></strong>
    <span><?php echo esc_html($row['label'] ?? ''); ?></span>
  </div>
<?php endforeach; ?>
```

## Not the `<repeater>` marker

The marker printed in `render.php` — `<repeater allowedblocks='["gcb/card"]' addbuttonlabel="Add card" />` — makes child
blocks on the canvas instead: each item is its own block with its own fields. Which to use is covered in [Lists, InnerBlocks and the Repeater](https://gutenbergcontrolblocks.com/docs/guide/lists.html).

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
