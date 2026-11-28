# Collection helper

> On the site: https://gutenbergcontrolblocks.com/docs/headless/collection.html

A "section block" usually wants to render a strip of records pulled from a CPT — a projects grid, a testimonial slider, a brands logo wall. Authors should pick between "latest N" and "manually picked". One helper handles both, on each side:

- **In PHP**, the plugin's `GCBLite\Blocks\Queries\Collection::query()`.
- **In JavaScript**, `getCptCollection()`. It is not part of the plugin: it comes with [gcb-next-starter](https://github.com/wordpress-gcb/gcb-next-starter), the example Next.js frontend, in `lib/wpRestClient.js`. Copy it from there, or write your own against the WordPress REST API.

Both read the same three attributes from the block.

## Signature

```php
// Attributes first, then the post type, then optional limits.
GCBLite\Blocks\Queries\Collection::query(
    array $attributes,        // source, count, post_ids
    string $post_type,
    array $options = []       // default_count (6), max_count (100)
): array;                     // WP_Post[], possibly empty
```

```ts
async function getCptCollection(
  postType: string,
  attrs: {
    source?:    'latest' | 'manual';
    count?:     number;
    post_ids?:  number[];
  } = {}
): Promise<RestEntity[]>;
```

`post_ids` is a list of post IDs. The PHP helper also takes what a `post-object` or `relationship` field saves, `{ post_type, ids }`, and reads its `ids`.

## Usage

```jsx
import { getCptCollection } from '@/lib/wpRestClient';

export default async function Projects({ attributes }) {
  const items = await getCptCollection('project', {
    ...attributes,
    post_ids: attributes.picked?.ids || [],
  });

  return (
    <div className="row">
      {items.map((p) => (
        <article className="col-md-4" key={p.id}>
          <img src={p.meta.cover?.url} alt={p.title.rendered} />
          <h3>{p.title.rendered}</h3>
        </article>
      ))}
    </div>
  );
}
```
```php
<?php
use GCBLite\Blocks\Queries\Collection;

$attrs = $attributes;
$attrs['post_ids'] = (array) ($attributes['picked']['ids'] ?? []);

$items = Collection::query($attrs, 'project', [
  'default_count' => 6,
  'max_count'     => 100,
]);
?>
<div class="row">
  <?php foreach ($items as $p):
    $cover = get_post_meta($p->ID, 'cover', true);
  ?>
    <article class="col-md-4">
      <img src="<?php echo esc_url($cover['url'] ?? ''); ?>"
           alt="<?php echo esc_attr(get_the_title($p)); ?>" />
      <h3><?php echo esc_html(get_the_title($p)); ?></h3>
    </article>
  <?php endforeach; ?>
</div>
```

## The two modes

### `source: "latest"`

The newest `count` posts, by date. In JavaScript that is `?per_page={count}&orderby=date&order=desc`. The default count is 6, and it is held between 1 and 100; in PHP, `default_count` and `max_count` change those two numbers. Use this for "newest posts/projects/brands" strips.

### `source: "manual"`

The posts in `post_ids`, in the author's own order. In JavaScript that is `?include[]={ids...}&orderby=include`. Pair it with a `post-object` field to let authors curate the list.

## Pairs with this block.fields.json

```json
{ "id": "ctrl_source",
  "type": "toggle-group",
  "attributeKey": "source",
  "default": "latest",
  "options": [
    { "value": "latest", "label": "Latest" },
    { "value": "manual", "label": "Pick" }
  ] },

{ "id": "ctrl_count",
  "type": "number",
  "attributeKey": "count",
  "default": 6,
  "validation": { "min": 1, "max": 24 },
  "conditionalLogic": {
    "enabled": true,
    "rules": [{ "field": "source", "operator": "==", "value": "latest" }]
  } },

{ "id": "ctrl_picked",
  "type": "post-object",
  "attributeKey": "picked",
  "multiple": true,
  "postType": "project",
  "conditionalLogic": {
    "enabled": true,
    "rules": [{ "field": "source", "operator": "==", "value": "manual" }]
  } }
```

## Caching

`getCptCollection()` calls `fetch(url, { next: { revalidate: 30 } })` — Next.js will cache the response for 30 seconds. Editor changes appear within that window. Tune the revalidate value per route if you need faster or slower freshness.
