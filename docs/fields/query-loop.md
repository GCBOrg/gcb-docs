# query-loop

> On the site: https://gutenbergcontrolblocks.com/docs/fields/query-loop.html

A paginated server-side query over a post type. The block renders page 1 server-side; the front end fetches further pages from the GCB query REST endpoint. Use this for "show all of a CPT, paginated/filterable" — as opposed to `relationship`, where an editor hand-picks a fixed set.

**Type:** `query-loop` · **Stored attribute type:** `object`

## Stored value

object — the query config (postType, perPage, orderby, metaKey, order, pagination, filterTaxonomies)

## Supports

- Server-side WP_Query by post type
- Pagination (numbered pager or load-more button)
- Front-end taxonomy filtering (AND across facets, OR within a facet)
- Ordering (date / title / menu_order / rand / modified), or by one of the post's own fields (`meta_value`, `meta_value_num`)

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `postType` | `string` |  | The post type slug to query (usually the CPT the records live in). |
| `perPage` | `integer` | `12` | Records per page (1–100, capped at 100). |
| `orderby` | `string` | `date` | One of: date, title, menu_order, rand, modified, or, to order by one of the post's own fields, `meta_value` (as text) or `meta_value_num` (as a number). The last two need `metaKey`. |
| `metaKey` | `string` |  | The key of the field (post meta) that `meta_value` and `meta_value_num` order by, such as a post field's `attributeKey`. Lowercase letters, numbers, `_` and `-`. Without it those two orders fall back to date. The editor shows it as "Field key" under "Order by". |
| `order` | `string` | `DESC` | ASC or DESC. |
| `pagination` | `string` | `numbered` | `numbered` (page buttons), `loadmore` (a Load-more button), or `none`. |
| `filterTaxonomies` | `{ slug, label }[]` |  | Taxonomies the visitor can filter by (must belong to the post type). A filter shows on the front end for each one listed; leave it out for no filters. Only these are honoured by the endpoint. |

## Gotchas

- render.php must NOT write its own WP_Query. Call `GCBLite\Blocks\Queries\QueryLoop::render_items($config, fn($post) => "...")` — it owns the query, the current page, the active filters and the pager markup, so the same template serves page 1 (server) and pages 2+ (the REST fragment).
- The wrapper needs `data-block` (the block name) and `data-attrs` (wp_json_encode of $attributes) so view.js can fetch more pages from /gcb/v1/query.
- Unlike `relationship`, the editor does not pick individual records here — the query decides what shows. Use `relationship` when the client wants to curate an exact, ordered set.

## Example

```json
{ "id": "ctrl_query",
  "type": "query-loop",
  "label": "People",
  "attributeKey": "query",
  "postType": "team-member",
  "perPage": 12,
  "orderby": "title",
  "order": "ASC",
  "pagination": "numbered",
  "filterTaxonomies": [ { "slug": "department", "label": "Department" } ] }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
