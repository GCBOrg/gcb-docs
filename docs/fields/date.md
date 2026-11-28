# date

> On the site: https://gutenbergcontrolblocks.com/docs/fields/date.html

Date picker. Author clicks a button to open a calendar popover (or modal in metabox contexts). Stores the chosen day as an ISO string. For a date and a time of day, use `datetime`.

**Type:** `date` · **Stored attribute type:** `string`

## Stored value

string — the chosen day as an ISO date followed by a time part, like "2026-05-28T00:00:00", or an empty string when cleared. Only the date is meaningful.

## Supports

- Calendar popover with Clear button
- Works in both sidebar (popover) and metabox (modal) variants

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `helpText` | `string` |  | One-line description shown below the picker. |

## Gotchas

- The stored string carries a time part, which you can ignore. Take the first 10 characters for the date alone: `substr($value, 0, 10)` in PHP, `value.slice(0, 10)` in JavaScript.
- No min/max date config — if you need bounded dates, enforce in your render code or filter saved values server-side.

## Example

```json
{ "id": "ctrl_publish_at",
  "type": "date",
  "label": "Publish date",
  "attributeKey": "publish_at",
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
