# number

> On the site: https://gutenbergcontrolblocks.com/docs/fields/number.html

Numeric input with up/down spinners. Stores a number (not a string), with optional min, max, step and decimals (the precision it prints with).

**Type:** `number` · **Stored attribute type:** `number`

## Stored value

number

## Supports

- Min / max bounds and step increments
- Coerces empty input to `0` so consumers always see a number

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `min` | `number` |  | Minimum allowed value. |
| `max` | `number` |  | Maximum allowed value. |
| `step` | `number` | `1` | Increment for the spinner / arrow keys. |
| `decimals` | `integer` |  | The precision the field prints with, as a count of decimals read off the sample in the design ("5.0" is 1, "4.95" is 2, "14,395" is 0). The render passes it to gcb_number(); without it a value prints with the decimals it was stored with, and a default stored as a number prints "5", not "5.0". |

## Gotchas

- The field always holds a number: an empty field shows and saves `0`, never `null` or an empty string. If you need "unset", pair it with a boolean toggle.
- Min/max are advisory — bound-checks happen via the underlying control but not enforced server-side. Validate again on save if it matters.

## Example

```json
{ "id": "ctrl_columns",
  "type": "number",
  "label": "Columns",
  "attributeKey": "columns",
  "default": 3,
  "min": 1,
  "max": 6,
  "parentPanelId": "panel" }
```

## A number with decimals

Set `decimals` and a matching `step` for a value such as a rating:

```json
{ "id": "ctrl_rating",
  "type": "number",
  "label": "Rating",
  "attributeKey": "rating",
  "default": 5.0,
  "decimals": 1,
  "step": 0.1 }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
