# Validation

> On the site: https://gutenbergcontrolblocks.com/docs/guide/validation.html

Any field can carry a `validation` rule. The same rules work on a block's fields (`block.fields.json`) and on the fields you add to post types, options pages, terms and users. The rules and their messages come from one place (`src/validation.js` in the editor, mirrored by `GCBLite\PostFields\Validator` on the server), but what happens when a rule fails depends on where the field is. This page covers both.

```json
{
  "type": "text",
  "attributeKey": "subtitle",
  "label": "Subtitle",
  "validation": {
    "required": true,
    "requiredMessage": "Subtitle is required.",
    "minLength": 3,
    "maxLength": 80,
    "pattern": "^[A-Z]",
    "patternMessage": "Must start with a capital letter."
  }
}
```

## The rules

| Rule | Applies to | Fails when | Message |
|---|---|---|---|
| `required` | any field | the value is empty | "{Label} is required.", or your own: `requiredMessage`, or `"required": { "message": "…" }` |
| `minLength` | text values | fewer characters | "Must be at least {n} characters." |
| `maxLength` | text values | more characters | "Must be {n} characters or fewer." |
| `pattern` | text values | the regular expression does not match | "Value does not match the required format.", or your own `patternMessage` |
| `min` / `max` | numbers, and text that reads as a number | below or above | "Must be at least {n}." / "Must be {n} or less." |

- `pattern` is a bare regular expression, with no delimiters. An invalid pattern is ignored rather than blocking a save.
- **Empty is not checked.** Only `required` looks at an empty field; the other rules apply once something is filled in. Empty means `null`, `""`, an empty list, an image with nothing picked, a link with no address, a heading with no text, or a post / term picker with nothing chosen. `false`, `0` and `"0"` are values, not empty.
- **Length counts what is stored.** A `richtext` (or `wysiwyg`) field stores HTML, so `minLength` and `maxLength` count the HTML, tags included: `<p>Hello</p>` is 12 characters, not 5. Leave room for the markup, or limit a plain `text` / `textarea` instead.
- **A `repeater` field** is checked by its own `min` and `max` (the number of rows: "{Label} needs at least {n} entries." / "{Label} allows at most {n} entries.") and by the rules on its sub-fields, row by row ("Row 2, Title: Title is required.").
- **Hidden fields are skipped.** A field hidden by its [`conditionalLogic`](https://gutenbergcontrolblocks.com/docs/guide/conditional-logic.html), or sitting in a panel that is hidden, is not checked: a client can't fix what they can't see, so it never blocks a save.

## Block fields: the save is refused

On a block, rules are checked in the editor as your client works, and WordPress will not save the page while any block breaks one.

- **In the sidebar.** Each field that breaks a rule gets a red ring with its message underneath, as soon as the value is wrong. The panel holding it opens by itself.
- **On the canvas.** The block shows a red banner across its top edge naming the block and the fields: "Hero: Heading, Intro need fixing." It sits over the block, so it never pushes the design about.
- **On save.** Update or Publish is refused, and one notice says why: "Saving failed. Hero: Heading, Intro need fixing." When several blocks need fixing it says how many ("Saving failed. 3 blocks need fixing."). The notice's **Find the block** button selects the first one and scrolls to its banner. Nothing is written: the saved page stays as it was until the fields are fixed, then saves as normal.

This is the same guard that enforces a `<Repeater>` marker's `min` and `max` (see [InnerBlocks, the repeater and areas](https://gutenbergcontrolblocks.com/docs/blocks/inner.html)); one block can be refused for both at once.

How it works: the editor reports each block's errors to the server as they change (`POST /gcb/v1/validation-state`, kept for five minutes), and a `rest_pre_insert_{post_type}` filter refuses the save with a `gcblite_validation_error`. That covers posts, pages and, in the Site Editor, templates and template parts. For a custom post type edited in the block editor, add it with the `gcb_validation_post_types` filter, from your theme's `functions.php` or a plugin:

```php
add_filter( 'gcb_validation_post_types', fn( $types ) => [ ...$types, 'case_study' ] );
```

Autosaves are never blocked. A block is checked when at least one of its fields has a `validation` key.

## Post type fields

Fields on a post type ([Post fields](https://gutenbergcontrolblocks.com/docs/post-fields.html)) are shown in one of two places, and each enforces the rules its own way.

**In a meta box** (a post type without the block editor, or `'surface' => 'metabox'`):

- When your client clicks Publish or Update, the fields are checked first. If any fail, the form is not sent: a notice at the top of the box lists each field and its message (click one to jump to it), each field shows its message, and the page scrolls to the first.
- The server checks again on save, in case the browser check was skipped. The values are always saved, so nothing typed is lost. If the post was being published (or scheduled) it is **set back to draft**, and the next screen says: "The post couldn't be published because some fields need attention", lists the fields, and adds "We've saved your changes as a draft."

**In the block editor's sidebar** (a post type with the editor, the default):

- Required fields are marked, and the save goes through WordPress's REST API, where the fields are checked. A failing save is **refused** with the first field's message, which WordPress shows as its save-failed notice. Nothing is saved and the post's status does not change.

## Options, term and user fields

- **Options pages:** an invalid save is refused and nothing is stored. Back on the page, a notice says "Nothing was saved. Some fields need attention:" and lists each field with its message.
- **Term and user fields:** the values are saved, and the rules are checked on save. When a field fails, the screen that follows shows a notice above the fields, "Your changes were saved, but some fields need attention:", listing each field with its message. It shows once.

## Config validation (registration time)

Separate from the values your client enters, GCB checks each block's `block.fields.json` itself when the block is registered. With `WP_DEBUG` on, an invalid block gives a warning naming the exact field, and `wp gcb scaffold` refuses an invalid spec before writing anything. The messages are listed below.

## Validator messages

_Reference, generated from the plugin source:_

The messages `GCBLite\Validation\BlockGcbValidator` gives when a `block.fields.json` is wrong, read from the code. Each names the path of the control it is about (for example `controls[2].attributeKey`).

- block.fields.json must be an object.
- `controls` must be an array.
- `allowed_blocks` must be `null` or an array of block names.
- Each entry must be a string.
- Control must be an object.
- `{required}` is required and must be a non-empty string.
- Duplicate control id `{id}`.
- `attributeKey` is required for non-group controls.
- `attributeKey` must start with a letter and contain only letters, digits, and underscores.
- `attributeType` must be one of: 
- `parentPanelId` references unknown control `{control}`. Must match a structural control's `id` (group / panel / tools-panel).
- `decimals` belongs to a number or range control: it is how many decimals the number prints with.
- `decimals` must be a whole number of zero or more: the count of decimals the field prints with ("5.0" is 1, "4.95" is 2, "14,395" is 0).
- `options` must be an array.
- Each option must be `{label, value}`.

Unknown types are refused, with the nearest real type suggested: "Unknown control type `x`. Did you mean `y`? Use a built-in type or register your own with gcblite_register_control_type()."
