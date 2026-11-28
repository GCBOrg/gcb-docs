# toggle / toggle-group

> On the site: https://gutenbergcontrolblocks.com/docs/fields/toggle.html

Two field types, each its own control. `toggle` is an on/off switch that stores a boolean. `toggle-group` is a single-select segmented control that stores the chosen option's `value` as a string.

**Type:** `toggle`, `toggle-group` (each its own control, covered on this page) · **Stored attribute type:** `boolean` (toggle), `string` (toggle-group)

## Stored value

boolean (`toggle`) or string (`toggle-group`)

## Supports

- Simple on/off boolean via `toggle`
- Single-select segmented control via `toggle-group`
- Pairs naturally with `conditionalLogic` to gate other fields

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `options` | `{ value, label }[]` |  | `toggle-group` only. The choices shown as segments. Required for `toggle-group`. |
| `default` | `boolean or string` |  | For `toggle` a boolean; for `toggle-group` the pre-selected `value` (should match one of the options or no segment will be active). |
| `isBlock` | `boolean` | `true` | `toggle-group` only. The segments stretch to fill the sidebar's width. Set `false` to keep each segment as wide as its label. |

## Gotchas

- For multi-select use `checkbox-group` (alias: `button-group`). The two are picked by the SHAPE of the saved value, not by visual style.

## Example

```json
{ "id": "ctrl_pinned",
  "type": "toggle",
  "label": "Pin to top",
  "attributeKey": "is_pinned",
  "default": false,
  "parentPanelId": "panel" }
```

## A toggle-group

```json
{ "id": "ctrl_source",
  "type": "toggle-group",
  "label": "Source",
  "attributeKey": "source",
  "default": "latest",
  "options": [
    { "value": "latest", "label": "Latest" },
    { "value": "manual", "label": "Pick" }
  ],
  "parentPanelId": "panel" }
```

## Consume

```jsx
export default function Collection({ attributes }) {
  const source = attributes.source === 'manual' ? 'manual' : 'latest';
  // ... branch on `source`
}
```
```php
<?php
$source = ($attributes['source'] ?? 'latest') === 'manual' ? 'manual' : 'latest';
// ... branch on $source
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
