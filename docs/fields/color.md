# color

> On the site: https://gutenbergcontrolblocks.com/docs/fields/color.html

Colour picker that takes its palette from the active theme.json. Shows as a small swatch that opens a popover with a Color tab and a Gradient tab.

**Type:** `color` · **Stored attribute type:** `string`

## Stored value

string — the colour itself, such as "#5956E9" (the hex of a palette colour, or a custom one), or a CSS gradient such as "linear-gradient(...)". Empty when cleared.

## Supports

- Theme palettes — colours from `settings.color.palette` and gradients from `settings.color.gradients` in theme.json appear automatically.
- Gradients — a second tab lets the author pick a CSS gradient. It is saved in the same attribute as the colour, and picking one replaces the other. Set `showGradients: false` for a colour-only field.
- Transparency and custom values — the author can set opacity and mix a custom colour or gradient unless you turn those off.
- A look of its element — bound to a CSS property (`data-gcb-look="<key>:<property>"` on the element, the properties in includes/Contract/look-props.json), the value paints that property as a style (`Contract\Fields::look_style`, src/controls/look-value.js) instead of printing as words.

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `showGradients` | `boolean` | `true` | Show the Gradient tab. Set `false` for a colour-only popover. |
| `enableAlpha` | `boolean` | `true` | Let the author set opacity. Set `false` for solid colours only. |
| `disableCustomColors` | `boolean` | `false` | Set `true` to offer the palette only, with no custom colour picker. |
| `disableCustomGradients` | `boolean` | `false` | Set `true` to offer the theme's gradients only, with no custom gradient editor. |
| `tokenKeys` | `string[]` |  | Palette slugs to offer, when the field should show part of the theme palette. Leave it out to offer every palette colour. |
| `tokenCustom` | `string[]` |  | Extra colours, as CSS colour values, added after the palette colours. |

## Gotchas

- The stored value is one string: a colour (`"#5956E9"`) or a gradient (`"linear-gradient(...)"`). Picking a palette colour saves its colour value, not its slug. Your render should accept either unless you set `showGradients: false`.
- For a colour and a gradient kept apart, use two fields: one with `showGradients: false`, and a second for the gradient.

## Example

```json
{ "id": "ctrl_accent",
  "type": "color",
  "label": "Accent",
  "attributeKey": "accent",
  "default": "#5956E9",
  "parentPanelId": "panel" }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
