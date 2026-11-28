# spacing

> On the site: https://gutenbergcontrolblocks.com/docs/fields/spacing.html

Preset spacing scale (None / S / M / L, or your theme's spacing tokens) with a custom-value escape hatch. Stores either a preset key or a CSS length string.

**Type:** `spacing` · **Stored attribute type:** `string`

## Stored value

string — one of `"none" | "small" | "medium" | "large"` (or the slug of a spacing token when `tokenGroup` is set), OR a CSS length like `"2rem"` when the custom escape hatch is used.

## Supports

- Toggle-group of presets (defaults: None / S / M / L)
- Custom CSS-length input with validation
- Configurable preset list
- Theme spacing tokens as the presets, via `tokenGroup` (see [Design tokens](https://gutenbergcontrolblocks.com/docs/blocks/tokens.html))

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `presets` | `{ value, label }[]` | `[{ value: "none", label: "None" }, { value: "small", label: "S" }, { value: "medium", label: "M" }, { value: "large", label: "L" }]` | Override the preset toggle group. |
| `tokenGroup` | `string` |  | A token group, such as `"spacing:presets"` for the theme's spacing sizes. The group's tokens become the presets, in place of `presets`, and the saved value is the chosen token's slug. |
| `tokenKeys` | `string[]` |  | With `tokenGroup`: the slugs of the tokens to offer. Leave it out to offer the whole group. |

## Gotchas

- Stored value is EITHER a preset key (`"medium"`, or a token slug with `tokenGroup`) OR a CSS length (`"2rem"`). The renderer must map preset keys to your spacing scale before applying; a token slug maps to `var(--wp--preset--spacing--{slug})`.
- Custom values must match `^(\d*\.?\d+)(px|rem|em|%|vw|vh|vmin|vmax)?$` — invalid input is rejected with an inline warning.

## Example

```json
{ "id": "ctrl_gap",
  "type": "spacing",
  "label": "Section gap",
  "attributeKey": "gap",
  "default": "medium",
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
