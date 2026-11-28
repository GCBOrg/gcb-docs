# hotspots

> On the site: https://gutenbergcontrolblocks.com/docs/fields/hotspots.html

_Reference, generated from the plugin source:_

No doc in the plugin covers `hotspots` on its own page yet. What follows is read from the code.

- **Type:** `hotspots`
- **Stored attribute type:** `object`
- **Editor component:** `src/controls/HotspotsControl.jsx`
- **Config keys the component reads:** `fields`
- **Value:** `{ image: {id, url, alt}, pins: [ {_id, point:{x,y}, …row fields} ] }` — one field holds the picture and its pins; `pins` is a [repeater](https://gutenbergcontrolblocks.com/docs/fields/repeater.html) whose `fields` you write, one of them a [point](https://gutenbergcontrolblocks.com/docs/fields/point.html).

For when to use `hotspots`, `pin-map` or `point`, see "Pins on a picture" in [Writing a block](https://gutenbergcontrolblocks.com/docs/guide/writing-blocks.html).
