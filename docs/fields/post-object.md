# post-object

> On the site: https://gutenbergcontrolblocks.com/docs/fields/post-object.html

Pick one or many posts (or any custom post type). Stores `{ post_type, ids[] }` — the chosen post type alongside the IDs. Omit `postType` to let the editor pick which post type to use at edit time.

**Type:** `post-object` · **Stored attribute type:** `object`

## Stored value

`{ post_type: string, ids: number[] }` — always the canonical shape. Legacy stored values (bare IDs, or returnFormat object) are still read correctly.

## Supports

- Single or multi-select via the `multiple` flag
- Any post type (built-in or CPT) via `postType`
- Open-ended mode: omit `postType` to let the editor user pick the post type at edit time
- Pairs with `conditionalLogic` for latest/manual section-block patterns

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `postType` | `string` |  | Optional. Lock the field to one (or comma-separated multiple) post type slugs. When omitted, the editor user picks via a dropdown at edit time. Stored value always carries the chosen post type alongside the IDs. |
| `multiple` | `boolean` | `false` | Allow selecting more than one. With `true` the saved ids array can have multiple entries; with `false` it has exactly one. |
| `postStatus` | `string` | `publish` | Which post statuses the picker lists. One status, or several as a comma list such as `"publish,draft"`. |
| `taxonomy` | `string` |  | Pre-filter the results to posts in certain terms: the taxonomy's REST base, such as `categories`. Used together with `taxonomyTerms`. |
| `taxonomyTerms` | `string` |  | The term IDs to pre-filter by, as a comma list, in the taxonomy named by `taxonomy`. |
| `enablePostTypeFilter` | `boolean` | `false` | Show a post type dropdown in the picker, when more than one post type is allowed. Only with `multiple: true`. |
| `enableTaxonomyFilter` | `boolean` | `false` | Show a dropdown in the picker for each taxonomy listed in `filterTaxonomies`. Only with `multiple: true`: the picker for a single post has a search box and no filters. |
| `filterTaxonomies` | `{ slug, label }[]` |  | The taxonomies the picker can filter by. `slug` is the taxonomy's REST base, such as `categories`; `label` is the dropdown's name. |

## Gotchas

- The value is always `{ post_type, ids }`, also for a single post. Read the IDs from `ids`.
- Switching post type in the open-ended picker clears the selected IDs — they don't translate across post types.
- The relationship control is a thin alias: it's post-object with `multiple: true` forced. Same shape, same picker.

## Example

```json
// Schema-locked: post type fixed to brand.
{ "id": "ctrl_post_ids",
  "type": "post-object",
  "label": "Brands",
  "attributeKey": "post_ids",
  "multiple": true,
  "postType": "brand",
  "parentPanelId": "panel" }

// Open-ended: editor picks the post type.
{ "id": "ctrl_featured",
  "type": "post-object",
  "label": "Featured content",
  "attributeKey": "featured",
  "parentPanelId": "panel" }
```

## Pair with conditional logic

A common pattern for a section that lists posts: a `source` toggle picks between "latest" and "manual", and the post-object only shows when source == manual:

```json
{ "id": "ctrl_post_ids",
  "type": "post-object",
  "attributeKey": "post_ids",
  "multiple": true,
  "postType": "project",
  "conditionalLogic": {
    "enabled": true,
    "rules": [{ "field": "source", "operator": "==", "value": "manual" }]
  } }
```

## Consume

Read the chosen IDs from `ids` and fetch the posts in that order.

```jsx
export default async function Brands({ attributes }) {
  const ids = attributes.post_ids?.ids || [];
  if (!ids.length) return null;

  // "brand" is the post type's REST base.
  const res = await fetch(
    `${process.env.WP_URL}/wp-json/wp/v2/brand?include=${ids.join(',')}&orderby=include&per_page=${ids.length}`
  );
  const items = await res.json();

  return (
    <div className="row">
      {items.map((b) => (
        <div className="col-lg-3" key={b.id}>
          <h3>{b.title.rendered}</h3>
        </div>
      ))}
    </div>
  );
}
```
```php
<?php
$picked = (array) ($attributes['post_ids'] ?? []);
$ids    = array_filter(array_map('intval', (array) ($picked['ids'] ?? [])));
if (!$ids) return;

$items = get_posts([
  'post_type'      => $picked['post_type'] ?? 'brand',
  'post__in'       => $ids,
  'orderby'        => 'post__in',
  'posts_per_page' => count($ids),
]);
?>
<div class="row">
  <?php foreach ($items as $b): ?>
    <div class="col-lg-3">
      <h3><?php echo esc_html(get_the_title($b)); ?></h3>
    </div>
  <?php endforeach; ?>
</div>
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
