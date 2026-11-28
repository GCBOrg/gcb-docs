# page-link

> On the site: https://gutenbergcontrolblocks.com/docs/fields/page-link.html

**Placeholder, not a field type of its own.** An alias of `url`: the same field, storing the same value. To pick a page from a list, use `post-object` with `postType: "page"`.

An alias for the `url` control: the same picker and the same stored value.

**Type:** `page-link` (placeholder) · **Stored attribute type:** `object`

## Stored value

{ url: string, text: string, opensInNewTab: boolean } — same as `url`

## Supports

- All `url` features (display text, opens-in-new-tab toggle)

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `default` | `object` |  | Initial value, e.g. `{ "url": "", "text": "Read more", "opensInNewTab": false }`. |

## Gotchas

- Today this is an alias for `url`. If you need to pick from existing site pages specifically, fall back to `post-object` with `postType: "page"`.

## Example

```json
{ "id": "ctrl_page",
  "type": "page-link",
  "label": "Linked page",
  "attributeKey": "page",
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
