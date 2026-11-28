# checkbox / checkbox-group

> On the site: https://gutenbergcontrolblocks.com/docs/fields/checkbox.html

Two related field types. `checkbox` is a single tick box that saves `true` or `false`. `checkbox-group` is a list of tick boxes, one per option, that saves the values ticked; use it when authors pick zero or more options from a fixed list.

**Type:** `checkbox`, `checkbox-group` (each its own control, covered on this page) · **Stored attribute type:** `boolean` (checkbox), `array` (checkbox-group)

## Stored value

boolean (`checkbox`, default `false`) or array of strings (`checkbox-group`: the ticked options' `value`s)

## Supports

- `checkbox`: one on/off choice with its label beside the box
- `checkbox-group`: multi-select from a fixed list of options, shown as a column of tick boxes
- Default selection via `default` (an array for `checkbox-group`)

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `options` | `{ value, label }[]` |  | `checkbox-group` only. The choices. Required. |
| `default` | `string[]` |  | `checkbox-group`: pre-selected values, empty if omitted. `checkbox`: `true` or `false`. |

## Gotchas

- For single-select use `toggle-group` or `radio`. For the same multi-select shown as a row of buttons, use [`button-group`](https://gutenbergcontrolblocks.com/docs/fields/button-group.html): it saves the same array.
- Use `checkbox-group` for a list. A plain `checkbox` with `options` still shows a single tick box and saves a boolean.

## Example

```json
{ "id": "ctrl_categories",
  "type": "checkbox-group",
  "label": "Show categories",
  "attributeKey": "categories",
  "default": ["design"],
  "options": [
    { "value": "design",      "label": "Design" },
    { "value": "engineering", "label": "Engineering" },
    { "value": "product",     "label": "Product" }
  ],
  "parentPanelId": "panel" }
```

## Consume

```jsx
export default function Filters({ attributes }) {
  const cats = Array.isArray(attributes.categories) ? attributes.categories : [];
  return (
    <ul>
      {cats.map((c) => <li key={c}>{c}</li>)}
    </ul>
  );
}
```
```php
<?php
$cats = is_array($attributes['categories'] ?? null) ? $attributes['categories'] : [];
?>
<ul>
  <?php foreach ($cats as $c): ?>
    <li><?php echo esc_html($c); ?></li>
  <?php endforeach; ?>
</ul>
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
