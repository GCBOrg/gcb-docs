# embed

> On the site: https://gutenbergcontrolblocks.com/docs/fields/embed.html

A third-party widget — the snippet a provider gives you (Trustpilot, Calendly, Typeform, Elfsight…), pasted as it is. The render prints its markup and loads its `<script src>` when the host of that script is a known widget provider; any other script, inline code and HTML comments are dropped.

**Type:** `embed` · **Stored attribute type:** `string`

## Stored value

string — the provider's snippet, markup and script tags as pasted

## Supports

- Monospace textarea the snippet is pasted into
- A `<script src>` from a known widget host (the `gcb_embed_hosts` filter) is enqueued in the footer once per page, its async / defer kept
- The markup passes wp_kses. The tags kept are div, span, a, p, iframe (https only), img and blockquote. The attributes kept on them are class, id, style, href, target, rel, src, width, height, title, allow, allowfullscreen, loading, alt and any data-* attribute

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `rows` | `number` | `8` | Height of the textarea, in rows. |
| `helpText` | `string` |  | One-line description shown below the input. Defaults to a line on what to paste. |

## Gotchas

- Inline `<script>` code never runs, and neither does a script from a host off the list — add a provider through the `gcb_embed_hosts` filter.
- Render it with `gcb_embed($attributes["key"] ?? null, $fallback)`, never by echoing the value.
- The widget draws itself in the browser; the block editor's preview shows its markup only.

## Example

```json
{ "id": "ctrl_reviews",
  "type": "embed",
  "label": "Trustpilot widget",
  "attributeKey": "reviews",
  "parentPanelId": "panel" }
```

## Consume

```php
<?php
// render.php — the snippet's markup, its provider's script enqueued once
echo gcb_embed($attributes['reviews'] ?? null);
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
