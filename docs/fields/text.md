# text & textarea

> On the site: https://gutenbergcontrolblocks.com/docs/fields/text.html

The simplest fields. `text` is a single-line input and `textarea` a multi-line one. Each is its own field type; they take the same options and both store a single string.

**Type:** `text`, `textarea` (each its own control, covered on this page) · **Stored attribute type:** `string`

## Stored value

string

## Supports

- Plain string values, no formatting
- Validation rules (required, minLength, maxLength, pattern), with your own wording for the messages
- Placeholder text and inline help

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `default` | `string` |  | Initial value if the author hasn't edited the field. |
| `placeholder` | `string` |  | Greyed-out hint shown when the input is empty. |
| `helpText` | `string` |  | One-line description shown below the input. |
| `validation.required` | `boolean` |  | The field must be filled in. |
| `validation.requiredMessage` | `string` |  | Your own wording for the message shown when a required field is empty. |
| `validation.minLength` | `number` |  | Minimum character count. |
| `validation.maxLength` | `number` |  | Maximum character count. |
| `validation.pattern` | `string (regex)` |  | Regex the value must match. |
| `validation.patternMessage` | `string` |  | Your own wording for the message shown when the value does not match `pattern`. |

## Gotchas

- Validation rules work on block fields and on post, options, term and user fields. For what the author sees when a rule fails, and when saving is stopped, see [Validation](https://gutenbergcontrolblocks.com/docs/guide/validation.html).

## Example

```json
{ "id": "ctrl_eyebrow",
  "type": "text",
  "label": "Eyebrow",
  "attributeKey": "eyebrow",
  "default": "",
  "placeholder": "e.g. New in beta",
  "validation": { "maxLength": 60 },
  "parentPanelId": "panel" }
```

## Consume

```jsx
export default function MyBlock({ attributes }) {
  const { eyebrow = '' } = attributes;
  return eyebrow ? <span className="eyebrow">{eyebrow}</span> : null;
}
```
```php
<?php
$eyebrow = $attributes['eyebrow'] ?? '';
if ($eyebrow): ?>
  <span class="eyebrow"><?php echo esc_html($eyebrow); ?></span>
<?php endif; ?>
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
