# Post fields (CPT meta)

> On the site: https://gutenbergcontrolblocks.com/docs/post-fields.html

GCB's field system isn't just for blocks. The same typed controls can attach to a custom post type. The author edits structured fields next to (or instead of) the post body; you read the result from REST as typed JSON.

Useful for content that's a *record*, not a page — testimonials, brands, team members, projects, FAQ items. The CPT is just rows; the fields are the columns.

## Register fields on a CPT

In your theme's `functions.php`:

```php
add_action('init', function () {
    register_post_type('testimonial', [
        'label'        => __('Testimonials', 'mytheme'),
        'public'       => true,
        'show_in_rest' => true,
        'supports'     => ['title'],   // no 'editor' — fields-only
    ]);

    if (function_exists('gcb_register_post_fields')) {
        gcb_register_post_fields('testimonial', [
            'controls' => [
                ['type'         => 'textarea',
                 'attributeKey' => 'quote',
                 'label'        => __('Quote', 'mytheme'),
                 'validation'   => ['required' => true, 'minLength' => 10]],

                ['type'         => 'text',
                 'attributeKey' => 'author_name',
                 'label'        => __('Author name', 'mytheme'),
                 'validation'   => ['required' => true]],

                ['type'         => 'image',
                 'attributeKey' => 'author_image',
                 'label'        => __('Author headshot', 'mytheme')],
            ],
        ]);
    }
});
```

## What the author sees

Where the fields show depends on whether the post type has a body:

- **A record with no body.** Leave `editor` out of `supports`, as above. Each post is a title and a *Fields* meta box with the controls you declared. The record is the data, not a wrapped document.
- **A record with a body.** Put `editor` in `supports`. The block editor body is kept, and the fields show in the editor's sidebar, beside the page being written.

To choose yourself, set `surface` (see below).

## REST exposure

Every field is automatically registered as REST `meta` with its typed schema. You can read it via:

```bash
curl "https://example.com/wp-json/wp/v2/testimonial?per_page=10&_embed=1"
```

Response:

```json
[
  {
    "id": 42,
    "title": { "rendered": "Maya Hernández" },
    "meta": {
      "quote":        "The editor preview and the live site are the same component...",
      "author_name":  "Maya Hernández",
      "author_image": {
        "url":   "https://example.com/wp-content/uploads/.../maya.jpg",
        "alt":   "Maya Hernández",
        "width": 200,
        "height":200
      }
    }
  }
]
```

> `gcb_register_post_fields` automatically enables `custom-fields` support on the CPT — without that, WP core suppresses `meta` from REST responses even for registered fields. You don't need to add it to your `supports` array.

## Config keys

### `controls`

Required. Same shape as a block's `block.fields.json` controls array. See the [Field reference](https://gutenbergcontrolblocks.com/docs/fields/index.html).

### `surface`

Optional (default `'auto'`). Where the fields show on the post-edit screen.

| Value | What it does |
| --- | --- |
| `'auto'` | The editor sidebar when the post type supports `editor`, and its body is kept. A meta box when it does not. |
| `'sidebar'` | The editor sidebar. The post type must support `editor`. |
| `'metabox'` | A classic meta box, which is wider and suits pictures and long lists. The block editor body is removed, unless you also pass `'has_body' => true`. |

### `has_body`

Optional. With `'surface' => 'metabox'`, `true` keeps the block editor body, with the meta box below it. Use it for a hybrid: record data plus a free-form body, such as a project with structured details and a long case study, when you want the fields in a meta box. With `'auto'` you do not need it: a post type that supports `editor` keeps its body.

## Consume

Each field is post meta, under its `attributeKey`.

```jsx
export default async function Testimonials() {
  const res = await fetch(
    `${process.env.WP_URL}/wp-json/wp/v2/testimonial?per_page=6&_fields=id,title,meta`
  );
  const items = await res.json();

  return items.map((t) => (
    <blockquote key={t.id}>
      <p>{t.meta.quote}</p>
      <cite>{t.meta.author_name}</cite>
    </blockquote>
  ));
}
```
```php
<?php
use GCBLite\Blocks\Queries\Collection;

// Attributes first, then the post type.
$items = Collection::query($attributes, 'testimonial');
foreach ($items as $t):
  $quote  = get_post_meta($t->ID, 'quote', true);
  $author = get_post_meta($t->ID, 'author_name', true);
?>
  <blockquote>
    <p><?php echo esc_html($quote); ?></p>
    <cite><?php echo esc_html($author); ?></cite>
  </blockquote>
<?php endforeach; ?>
```

> `Collection::query()` is for a block that lists the records. Its first argument is that block's own attributes: it reads `source` ("latest" or "manual"), `count`, and `post_ids` (a list of post IDs) from them, so one helper covers both ways of choosing. See [Collection helper](https://gutenbergcontrolblocks.com/docs/headless/collection.html).

## From the authoring guide

### Post-fields: GCB controls on a custom post type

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
