# user

> On the site: https://gutenbergcontrolblocks.com/docs/fields/user.html

WordPress user picker. Pick one user, or several with drag to reorder. Stores user IDs, or `{ id, name }` objects when you ask for them.

**Type:** `user` · **Stored attribute type:** `object`

## Stored value

A user ID (number) for one user, or an array of IDs with `multiple: true`. With `returnFormat: "object"`, `{ id, name }` for one user or an array of them for several.

## Supports

- Single or multi-select (`multiple`, default `false`)
- Drag-to-reorder selected users (multi-select only)
- Search via `/wp/v2/users`

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `multiple` | `boolean` | `false` | Allow selecting more than one user. |
| `returnFormat` | `string` |  | `"id"` (default) or `"object"`. With `"object"` each saved user is `{ id, name }`. |

## Gotchas

- The default is one user. Set `multiple: true` for a team of authors.
- Search hits `/wp/v2/users` which only returns users with published content unless the current user can `list_users`. Editors may see different results than admins.

## Example

```json
{ "id": "ctrl_authors",
  "type": "user",
  "label": "Authors",
  "attributeKey": "authors",
  "multiple": true,
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
