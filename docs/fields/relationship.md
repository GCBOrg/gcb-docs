# relationship

> On the site: https://gutenbergcontrolblocks.com/docs/fields/relationship.html

**Alias, not a field type of its own.** An alias of `post-object` with `multiple: true` forced on: the same picker.

Pick several posts and drag them into order. It is `post-object` with `multiple: true` always on: the same picker and the same stored value.

**Type:** `relationship` (alias) · **Stored attribute type:** `object`

## Stored value

`{ post_type: string, ids: number[] }`: the post type, and the chosen post IDs in the order they were arranged.

## Supports

- Multi-select with drag to reorder
- Every `post-object` option: post type, post status, a taxonomy pre-filter and filters in the picker

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `postType` | `string \| string[]` |  | Post type slug to search. Several as a comma list or an array. Leave it out and the person editing picks the post type. |
| `enablePostTypeFilter` | `boolean` | `false` | Show a post type dropdown in the picker, when more than one post type is allowed. |
| `enableTaxonomyFilter` | `boolean` | `false` | Show a dropdown in the picker for each taxonomy listed in `filterTaxonomies`. |
| `filterTaxonomies` | `{ slug, label }[]` |  | The taxonomies to filter by. `slug` is the taxonomy's REST base, such as `categories`. |

## Gotchas

- The value is an object, not a list of IDs. Read the IDs from `ids`.
- It works the same as `post-object` with `multiple: true`. Use whichever name reads better in your `block.fields.json`.

## Example

```json
{ "id": "ctrl_related",
  "type": "relationship",
  "label": "Related projects",
  "attributeKey": "related",
  "postType": "project",
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
