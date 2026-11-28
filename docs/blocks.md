# Blocks & attributes

> On the site: https://gutenbergcontrolblocks.com/docs/blocks.html

A GCB block is three files in a folder:

- `block.json` — the standard WordPress block metadata (name, title, category). Name the block `gcb/{slug}`, where the slug is the folder's name.
- `block.fields.json` — the Inspector: a `controls` array that becomes the block's typed attributes. This is the GCB-specific piece.
- `render.php` and/or a React component — how the saved attributes turn into markup.

The block's attributes are *derived from* `block.fields.json` — you don't hand-write an `attributes` map in `block.json`. Every control with an `attributeKey` becomes one attribute, typed automatically from the control type.

These are ordinary WordPress block attributes — GCB just generates them for you and merges them into the block's metadata via core's [`block_type_metadata`](https://developer.wordpress.org/reference/hooks/block_type_metadata/) filter, then registers the block with [`register_block_type()`](https://developer.wordpress.org/reference/functions/register_block_type/). Nothing here is GCB-proprietary: `block.json` is [WordPress's block metadata format](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/), and the generated types are [standard block attribute types](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/).

## A block, end to end

A minimal hero. The `block.fields.json` declares four fields:

```json
{
  "controls": [
    { "id": "panel", "type": "group", "label": "Content" },
    { "id": "ctrl_eyebrow", "type": "text",    "label": "Eyebrow", "attributeKey": "eyebrow", "default": "" },
    { "id": "ctrl_heading", "type": "text",    "label": "Heading", "attributeKey": "heading", "default": "" },
    { "id": "ctrl_body",    "type": "wysiwyg", "label": "Body",    "attributeKey": "body",    "default": "" },
    { "id": "ctrl_image",   "type": "image",   "label": "Image",   "attributeKey": "image" }
  ]
}
```

That produces these WordPress attributes automatically:

| `attributeKey` | Stored type | Why |
| --- | --- | --- |
| `eyebrow` | `string` | `text` control |
| `heading` | `string` | `text` control |
| `body` | `string` | `wysiwyg` control |
| `image` | `object` | `image` control stores `{ url, alt, width, height, focalPoint, … }` |

Then you render those attributes — in PHP, React, or both:

```php
<?php
/** @var array $attributes */
$eyebrow = $attributes['eyebrow'] ?? '';
$heading = $attributes['heading'] ?? '';
$image   = $attributes['image']   ?? null;

$wrap = get_block_wrapper_attributes(['class' => 'gcb-hero']);
?>
<section <?php echo $wrap; ?>>
  <?php if ($eyebrow) : ?><p class="eyebrow"><?php echo esc_html($eyebrow); ?></p><?php endif; ?>
  <?php if ($heading) : ?><h1><?php echo esc_html($heading); ?></h1><?php endif; ?>
  <?php if ($image && !empty($image['url'])) : ?>
    <img src="<?php echo esc_url($image['url']); ?>" alt="<?php echo esc_attr($image['alt'] ?? ''); ?>">
  <?php endif; ?>
</section>
```
```jsx
export default function Hero({ attributes = {} }) {
  const { eyebrow = '', heading = '', image } = attributes;
  return (
    <section className="gcb-hero">
      {eyebrow && <p className="eyebrow">{eyebrow}</p>}
      {heading && <h1>{heading}</h1>}
      {image?.url && <img src={image.url} alt={image.alt || ''} />}
    </section>
  );
}
```

Same field, same key, same source of truth — `render.php` reads `$attributes['heading']`, the React component reads `attributes.heading`.

## How control types map to attribute types

You rarely set a stored type yourself. The control type decides it:

- **string** — `text`, `textarea`, `email`, `code`, `wysiwyg`, `richtext`, `select`, `radio`, `toggle-group`, `oembed`, `embed`, `color`, `date`, `datetime`, `size`, `spacing`, `triggers`
- **number** — `number`, `range`
- **boolean** — `toggle`, `checkbox`
- **array** — `checkbox-group`, `button-group`, `gallery`, `repeater`, `marks`
- **object** — `image`, `file`, `url`, `page-link`, `icon`, `heading-level`, `post-object`, `taxonomy`, `query-loop`, `google-map`, `point`, `hotspots`, `pin-map`, `background`, `layout`, `path`, `layers`
- **no attribute** — `group`, `panel` and `tools-panel`, which only lay out the sidebar

`message` is display only: it shows a note and never saves a value.

A `user` field is typed by its own settings: a number for one user, an array with `multiple: true`, an object for one user with `returnFormat: "object"`.

You can set the type yourself with `attributeType` on a control when you need to.

`attributeType` takes `string`, `number`, `integer`, `boolean`, `array` or `object`. The types GCB always stores in one shape ignore it: `button-group`, `page-link`, `query-loop`, `taxonomy`, `point`, `hotspots`, `pin-map`, `background`, `layout`, `path`, `layers`, `marks`, `triggers`, and any field type you register with a shape of its own.

For the exact stored shape of any control (what keys an `image` or `url` object holds, etc.), see the [field reference](https://gutenbergcontrolblocks.com/docs/fields/index.html).

## Defaults

A control's `default` becomes the attribute's [`default`](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/#default). This is standard WordPress behaviour: the editor only persists values that *differ* from the default, so on render you merge saved attributes over defaults. On a JavaScript frontend, read every block's defaults from `GET /wp-json/gcb/v1/blocks` and merge the saved attributes over them; in PHP the registered default fills in `$attributes['key'] ?? $default` automatically. See [Defaults & placeholders](https://gutenbergcontrolblocks.com/docs/blocks/defaults.html) for seeding fields and inner blocks.

## Inner blocks

Blocks can nest. A "feature trio" parent that holds repeated "feature item" children is the canonical case — see [Inner blocks & the repeater pattern](https://gutenbergcontrolblocks.com/docs/blocks/inner.html).
