# JavaScript API

> On the site: https://gutenbergcontrolblocks.com/docs/reference/javascript.html

_Reference, generated from the plugin source:_

The globals GCB puts on `window` in the editor for themes and plugins to use, read from `src/`.

### `window.gcbLiteControls`

Where a field type's editor component is registered, for every GCB field editor on the page (the block editor, the post-fields meta box and the sidebar panel). Loaded by the `gcblite-control-hub` script.

| Method | Description |
|---|---|

### `window.gcbLiteEditor`

The editor bridge: what a block's own `editor.js` draws its overlay through (see [Drawing on a block in the editor](https://gutenbergcontrolblocks.com/docs/guide/editor-overlays.html)).

| Member | Description |
|---|---|
| `canvas` | The canvas document — for an overlay that needs it outside a render. |
| `version` | The bridge's version: overlays can check for what they need. |

The `ctx` an overlay's render receives has: `clientId`, `doc`, `element`, `block`, `children`, `selectedId`, `select`, `update`, `rerender`.

### Window events

| Event | `detail` | Dispatched in |
|---|---|---|
| `gcblite:preview-rendered` | `clientId`, `blockName` | `src/hooks/usePHPPreview.js` |
