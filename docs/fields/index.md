# Field reference

> On the site: https://gutenbergcontrolblocks.com/docs/fields/index.html

Every entry in `block.fields.json` declares one Inspector control. The `type` picks the React component shown in the editor. The `attributeKey` picks the WP attribute name your React component receives.

Every control accepts the common keys `id`, `attributeKey`, `label`, `helpText`, `default`, `parentPanelId`, `conditionalLogic`, `validation`.

**GCB has 42 field types.** The code also accepts 8 other names, marked in the tables below and not counted: aliases (`wysiwyg`, `heading`, `relationship`), a placeholder (`page-link`), the display-only `message`, and the panel types `group`, `panel`, `tools-panel`. Each page below is built from the field's doc in the plugin (`schemas/controls/`); a page marked *from the code* is generated where no doc exists yet.

## Text

Words a person types.

| Type | What it is |
|---|---|
| [`text`](https://gutenbergcontrolblocks.com/docs/fields/text.html) | The simplest fields. text is a single-line input and textarea a multi-line one. |
| [`textarea`](https://gutenbergcontrolblocks.com/docs/fields/text.html) (on the `text` page) | The simplest fields. text is a single-line input and textarea a multi-line one. |
| [`richtext`](https://gutenbergcontrolblocks.com/docs/fields/richtext.html) | Tiptap-backed rich text editor. |
| [`wysiwyg`](https://gutenbergcontrolblocks.com/docs/fields/wysiwyg.html) | *Alias.* An alias of richtext: the same editor, storing the same HTML. |
| [`heading-level`](https://gutenbergcontrolblocks.com/docs/fields/heading-level.html) | A compound control — a text input for the heading text plus a dropdown that picks the heading level (h1..h6, p, div, span). |
| [`heading`](https://gutenbergcontrolblocks.com/docs/fields/heading-level.html) (on the `heading-level` page) | *Alias.* An older name for heading-level. |
| [`email`](https://gutenbergcontrolblocks.com/docs/fields/email.html) | Single-line input with type="email" so mobile keyboards show the @-key and browsers do basic validation. |
| [`number`](https://gutenbergcontrolblocks.com/docs/fields/number.html) | Numeric input with up/down spinners. |
| [`code`](https://gutenbergcontrolblocks.com/docs/fields/code.html) | Monospace textarea for code snippets. |

## Choices

One or several from a fixed list, or on/off.

| Type | What it is |
|---|---|
| [`select`](https://gutenbergcontrolblocks.com/docs/fields/select.html) | Dropdown single-select. |
| [`radio`](https://gutenbergcontrolblocks.com/docs/fields/radio.html) | Single-select shown as a vertical list of radio buttons. |
| [`toggle`](https://gutenbergcontrolblocks.com/docs/fields/toggle.html) | Two field types, each its own control. toggle is an on/off switch that stores a boolean. toggle-group is a single-select segmented control that stores the chosen option's value as a string. |
| [`toggle-group`](https://gutenbergcontrolblocks.com/docs/fields/toggle.html) (on the `toggle` page) | Two field types, each its own control. toggle is an on/off switch that stores a boolean. toggle-group is a single-select segmented control that stores the chosen option's value as a string. |
| [`checkbox`](https://gutenbergcontrolblocks.com/docs/fields/checkbox.html) | Two related field types. checkbox is a single tick box that saves true or false. checkbox-group is a list of tick boxes, one per option, that saves the values ticked; use it when authors pick zero or more options from a fixed list. |
| [`checkbox-group`](https://gutenbergcontrolblocks.com/docs/fields/checkbox.html) (on the `checkbox` page) | Two related field types. checkbox is a single tick box that saves true or false. checkbox-group is a list of tick boxes, one per option, that saves the values ticked; use it when authors pick zero or more options from a fixed list. |
| [`button-group`](https://gutenbergcontrolblocks.com/docs/fields/button-group.html) | Multi-select shown as a row of pressable buttons. |

## Links and dates

Addresses, dates and times.

| Type | What it is |
|---|---|
| [`url`](https://gutenbergcontrolblocks.com/docs/fields/url.html) | URL picker with a custom display label and an "open in new tab" toggle. |
| [`page-link`](https://gutenbergcontrolblocks.com/docs/fields/page-link.html) | *Placeholder.* An alias of url: the same field, storing the same value. |
| [`date`](https://gutenbergcontrolblocks.com/docs/fields/date.html) | Date picker. |
| [`datetime`](https://gutenbergcontrolblocks.com/docs/fields/datetime.html) | Date + time picker. |

## Media

Pictures, files, icons and embedded content.

| Type | What it is |
|---|---|
| [`image`](https://gutenbergcontrolblocks.com/docs/fields/image.html) | Media library image picker. |
| [`gallery`](https://gutenbergcontrolblocks.com/docs/fields/gallery.html) | Multi-image picker with per-item focal point, size, repeat, and fixed-background settings. |
| [`file`](https://gutenbergcontrolblocks.com/docs/fields/file.html) | Non-image attachment picker (PDFs, documents, archives, etc.). |
| [`icon`](https://gutenbergcontrolblocks.com/docs/fields/icon.html) | Visual picker over the WP 7.0+ icon registry. |
| [`oembed`](https://gutenbergcontrolblocks.com/docs/fields/oembed.html) | URL input with a live embed preview underneath. |
| [`embed`](https://gutenbergcontrolblocks.com/docs/fields/embed.html) | A third-party widget — the snippet a provider gives you (Trustpilot, Calendly, Typeform, Elfsight…), pasted as it is. |

## Design

How a block looks: colour, size, spacing and what paints it.

| Type | What it is |
|---|---|
| [`color`](https://gutenbergcontrolblocks.com/docs/fields/color.html) | Colour picker that takes its palette from the active theme.json. |
| [`background`](https://gutenbergcontrolblocks.com/docs/fields/background.html) | What a box is painted with — a colour, a gradient, a picture, or a video playing behind its contents — one field, either/or. |
| [`size`](https://gutenbergcontrolblocks.com/docs/fields/size.html) | CSS length input with a unit dropdown (px, em, rem, %, vh, vw). |
| [`spacing`](https://gutenbergcontrolblocks.com/docs/fields/spacing.html) | Preset spacing scale (None / S / M / L, or your theme's spacing tokens) with a custom-value escape hatch. |
| [`range`](https://gutenbergcontrolblocks.com/docs/fields/range.html) | Slider control for numeric or token-bound values. |

## Layout and motion

Where a list's items sit, what they do as the page scrolls, and shapes drawn on a block.

| Type | What it is |
|---|---|
| [`layout`](https://gutenbergcontrolblocks.com/docs/fields/layout.html) | How a list's items sit on a wide screen — an advanced "cards per row". |
| [`triggers`](https://gutenbergcontrolblocks.com/docs/fields/triggers.html) | What a Layout's boxes do as the page scrolls, written as a small script: a box that stays on the screen, a slider that changes with the words being read, boxes that fade, move, scale, rotate or blur. |
| [`path`](https://gutenbergcontrolblocks.com/docs/fields/path.html) | A line a person shapes, with stops along it and a box of content set off from each stop: a road with places on it, a journey, a curved timeline. |
| [`layers`](https://gutenbergcontrolblocks.com/docs/fields/layers.html) | A card of one shape with things laid over each other on it, each at its own place and its own depth: a product card with its name, a photo and a badge standing off it. |
| [`marks`](https://gutenbergcontrolblocks.com/docs/fields/marks.html) | A block's brand marks: the blobs, the stamp, the note the site's style draws, placed on the block's band by a person on a popout canvas. |

## Places on a picture

Pins and points set on an image.

| Type | What it is |
|---|---|
| [`point`](https://gutenbergcontrolblocks.com/docs/fields/point.html) | Where something sits on the image round it — a hotspot pin, a label on a photo. |
| [`hotspots`](https://gutenbergcontrolblocks.com/docs/fields/hotspots.html) | Read from the code (no doc yet). *From the code.* |
| [`pin-map`](https://gutenbergcontrolblocks.com/docs/fields/pin-map.html) | A picture you click to place the block's repeater children on — touchpoints on a site map, hotspots on a product shot. |
| [`google-map`](https://gutenbergcontrolblocks.com/docs/fields/google-map.html) | Address autocomplete plus a draggable map marker. |

## Content from the site

Posts, terms, users and queries.

| Type | What it is |
|---|---|
| [`post-object`](https://gutenbergcontrolblocks.com/docs/fields/post-object.html) | Pick one or many posts (or any custom post type). |
| [`relationship`](https://gutenbergcontrolblocks.com/docs/fields/relationship.html) | *Alias.* An alias of post-object with multiple: true forced on: the same picker. |
| [`taxonomy`](https://gutenbergcontrolblocks.com/docs/fields/taxonomy.html) | Term picker for any taxonomy. |
| [`user`](https://gutenbergcontrolblocks.com/docs/fields/user.html) | WordPress user picker. |
| [`query-loop`](https://gutenbergcontrolblocks.com/docs/fields/query-loop.html) | A paginated server-side query over a post type. |

## Structure

Lists of rows, notes and panels that organise the sidebar.

| Type | What it is |
|---|---|
| [`repeater`](https://gutenbergcontrolblocks.com/docs/fields/repeater.html) | A list of rows in the sidebar: each row a small form (its fields), with Add, remove and drag to reorder. |
| [`message`](https://gutenbergcontrolblocks.com/docs/fields/message.html) | *Display only.* A note in the sidebar. |
| [`group`](https://gutenbergcontrolblocks.com/docs/fields/panels.html) | A sidebar panel that groups fields; stores nothing. *From the code.* |
| [`panel`](https://gutenbergcontrolblocks.com/docs/fields/panels.html) | A sidebar panel that groups fields; stores nothing. *From the code.* |
| [`tools-panel`](https://gutenbergcontrolblocks.com/docs/fields/panels.html) | A sidebar panel that groups fields; stores nothing. *From the code.* |

## Keys every field takes

_Reference, generated from the plugin source:_

| Key | Type | Description |
|---|---|---|
| `id` | string | Unique within the block. Used to wire `parentPanelId` references. **Required.** |
| `type` | string | The field type: one of the types below, or one a theme or plugin registered. **Required.** |
| `label` | string |  **Required.** |
| `attributeKey` | string | Required for non-group controls. Becomes the WP block attribute name. |
| `attributeType` | `string` / `number` / `boolean` / `object` / `array` / `integer` |  |
| `default` |  | Default value matching `attributeType`. |
| `options` | array | Choices for select / radio. Each is `{label, value}`. |
| `controlsGroup` | string | Inspector tab: `settings` (the default), `styles`, or `advanced` (the Advanced panel of WordPress, for what only the person setting the block up needs). |
| `parentPanelId` | string | Nests this control under a `group`-type control with this `id`. |
| `helpText` | string |  |
| `placeholder` | string |  |
| `validation` | object | Author-side validation rules. Enforced client- and server-side. Keys: `required`, `minLength`, `maxLength`, `min`, `max`, `pattern`. |
| `conditionalLogic` | object | Show this control only when another control matches a value. Shape: { field, operator, value }. |

_From `schemas/gcb.schema.json` (`$defs.control`)._

To add a type of your own, see [Adding your own field type](https://gutenbergcontrolblocks.com/docs/guide/custom-field-types.html).
