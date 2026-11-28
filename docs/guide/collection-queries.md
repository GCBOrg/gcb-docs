# Collection queries

> On the site: https://gutenbergcontrolblocks.com/docs/guide/collection-queries.html

## Collection query attrs (for blocks that show a list of CPT posts)

Section blocks like a "Featured Projects" grid or a testimonial carousel
all follow the same shape: pick a post type, choose between "latest N"
and "this exact list, in this order". `GCBLite\Blocks\Queries\Collection`
runs the right WP_Query so each block doesn't reinvent the wheel.

**Block.fields.json controls.** Give the block three controls (the full
JSON is on the [Collection helper](https://gutenbergcontrolblocks.com/docs/headless/collection.html) page):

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
