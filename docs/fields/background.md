# background

> On the site: https://gutenbergcontrolblocks.com/docs/fields/background.html

What a box is painted with — a colour, a gradient, a picture, or a video playing behind its contents — one field, either/or. A four-way switch over the matching picker; every pick is kept, so switching from a picture to a colour and back loses nothing. A picture may sit on a colour (a transparent pattern on green): the colour paints under it. Tag the BOX, not an <img> inside it.

**Type:** `background` · **Stored attribute type:** `object`

## Stored value

object — { kind: "color" | "gradient" | "image" | "video", color?: string (hex or palette slug), gradient?: string (CSS gradient), image?: { url, alt, id, size?: cover|contain|auto, customWidth?, repeat?, isFixed?, focalPoint? }, video?: { link?: string (YouTube, Vimeo or a file address), file?: { url, id }, poster?: { url, id }, autoplay?: bool, loop?: bool, phones?: "play" | "poster", pause?: bool } }

## Supports

- Colour — the theme palette or a custom colour, as the color control.
- Gradient — the theme gradients or a custom one, as the color control with gradients.
- Image — the media library, set to cover, contain or tile, fixed or scrolling, with a focal point; and a colour under it. A tiled picture takes a width and repeats; turn Repeat off to paint it once.
- Video — a YouTube, Vimeo or file address, or an uploaded video; a poster; play by itself (always muted — a background never makes a sound), loop, a pause button, and on phones play it or show the poster. Its poster paints the box, on the page and in the editor; the video itself is the render's to lay over the box (see Render). A hero that moves on the real page is this, not a picture.
- Render — `\GCBLite\Contract\Fields::background_video($value)` says what plays (src, poster, autoplay, loop, phones, pause) or null. GCB stores the choice and paints the poster; it has no video player and loads no script from another server. Lay your own `<video>` over the box from those values, or call `gcb_media_bg_video($value, $key)`, which the GCB AI add-on provides (without the add-on that call prints nothing and the poster stays).
- Render — `\GCBLite\Contract\Fields::background_style($value, $scrim = null)` gives the inline style for the box; `$scrim = [color, strength]` is laid as the top layer over a picture (words over a picture need one); the editor computes the base style from `styleOf()`.

## Config options

| Option | Type | Default | Description |
|---|---|---|---|
| `default` | `object` | `{ kind: "color", color: "" }` | What a new block starts with. A build seeds it from the design: the box's own colour, gradient or backdrop picture. |
| `kinds` | `array` | `all four` | Which kinds the switch offers: any of "color", "gradient", "image", "video". A kind already stored is still shown. |

## Gotchas

- The value is the whole object, never a bare colour string — though a bare string is read as one (a colour, or a gradient when it holds "gradient(").
- The box it paints must be the element tagged with the field; the control adds no markup, the render path sets the style.

## Example

```json
{ "id": "ctrl_backdrop",
  "type": "background",
  "label": "Background",
  "attributeKey": "backdrop",
  "default": { "kind": "color", "color": "#fff2e8" } }
```

Every field also takes the [keys common to all fields](https://gutenbergcontrolblocks.com/docs/fields/index.html#keys-every-field-takes).
