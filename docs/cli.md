# CLI scaffolding

> On the site: https://gutenbergcontrolblocks.com/docs/cli.html

> **Renamed in 1.3: old `gcblite_` names still work.** GCB's public names moved from `gcblite` to `gcb`: functions (`gcb_number()`), hooks (`gcb_block_dirs`), wp-config constants (`GCB_RENDER_SECRET`), REST (`/wp-json/gcb/v1/…`), WP-CLI (`wp gcb …`) and editor globals (`window.gcbControls`). Code that uses the old names keeps working; the full list is under "Old names" in the plugin's README.md.

Everything the visual builder does, the command line does too. `wp gcb scaffold` writes the same block files into your theme, through the exact same scaffolder the admin UI calls, so the output is identical either way. Reach for it when you're in a terminal, scripting a setup, running in CI, or piping a spec in from another process (an AI agent, a generator, anything).

> Requires [WP-CLI](https://wp-cli.org/). Run from anywhere inside your WordPress install. Blocks land in the **active theme**'s `blocks/{name}/` by default.

## Quickest start

Give it a name and a comma-separated list of controls:

```bash
wp gcb scaffold hello-world \
  --title="Hello World" \
  --controls="name:text:Name,intro:textarea:Intro"
```

That writes the block's folder, then prints where the files went:

| File | What it is |
| --- | --- |
| `blocks/hello-world/block.json` | The block's metadata, named `gcb/hello-world`. |
| `blocks/hello-world/block.fields.json` | Your controls. Written only when the block has fields. |
| `blocks/hello-world/render.php` | A starter template that reads the fields. Delete it if the block renders from your own frontend. |
| `blocks/hello-world/style.css` | An empty stylesheet for the block, already named in `block.json`. |

## The `--controls` format

Each control is `attributeKey:type:Label`, entries joined by commas:

```
name:text:Name,intro:textarea:Intro,cta:url:Call to action
```

- **`attributeKey`** (required) — the key you'll read when rendering.
- **`type`** — any control type (`text`, `textarea`, `url`, `image`, `select`, …). Defaults to `text` if omitted.
- **`Label`** — the Inspector label. Defaults to a title-cased version of the key (`hero_text` → "Hero Text") if omitted.

So `name:text` and `name:text:Name` produce the same control; `name` alone gives you a text control labelled "Name".

## Options

| Flag | What it does |
| --- | --- |
| `<name>` | Block slug — lowercase, hyphenated. Required unless you pass `--spec` or `--stdin`. |
| `--title=<title>` | Display title. Defaults to a title-cased `<name>`. |
| `--description=<text>` | Block description. |
| `--icon=<dashicon>` | [Dashicon](https://developer.wordpress.org/resource/dashicons/) name, without the `dashicons-` prefix. Default `admin-generic`. |
| `--category=<cat>` | Block category. Default `widgets`. |
| `--controls=<csv>` | Controls in the `attributeKey:type:Label` format above. |
| `--spec=<file>` | Read a JSON spec from a file (see below). |
| `--stdin` | Read a JSON spec from stdin — the path built for agents/pipes. |
| `--force` | Overwrite an existing block directory. |
| `--dry-run` | Print the resolved `block.json` and the files it *would* write, without touching disk. |

Always safe to preview first:

```bash
wp gcb scaffold hello-world --controls="name:text" --dry-run
```

## JSON specs (files & pipes)

For anything past a couple of simple controls, describe the block as JSON. The shape:

```json
{
  "block_name": "hello-world",
  "meta": {
    "title": "Hello World",
    "description": "A friendly greeting block.",
    "icon": "smiley",
    "category": "widgets"
  },
  "gcb": {
    "controls": [
      { "id": "ctrl_name",  "type": "text",     "label": "Name",  "attributeKey": "name",  "default": "world" },
      { "id": "ctrl_intro", "type": "textarea", "label": "Intro", "attributeKey": "intro",
        "validation": { "maxLength": 200 } }
    ]
  }
}
```

`block_name` is the only required key; `meta` and `gcb` fill in defaults if omitted. `meta` may also carry `supports` and `attributes`, which go into `block.json` as they are. A spec with no `icon` gets `admin-generic`, the same as the `--icon` flag. Because `gcb.controls` is the same array that lands in `block.fields.json`, you get the full control vocabulary here — defaults, validation, conditional logic, groups — not just the three fields the inline `--controls` shorthand exposes.

Point at a file:

```bash
wp gcb scaffold --spec=./hello-world.json
```

Or pipe it in on stdin — handy when the spec is generated rather than stored:

```bash
cat hello-world.json | wp gcb scaffold --stdin

# or straight from a generator / agent
echo '{"block_name":"hello-world","gcb":{"controls":[
  {"attributeKey":"name","type":"text","label":"Name","default":"world"}
]}}' | wp gcb scaffold --stdin
```

## After scaffolding

You've got the folder and its files — same state as clicking **+ New** in the admin. From here it's identical to the [Quickstart](https://gutenbergcontrolblocks.com/docs/quickstart.html): add or refine fields (in the file or the visual builder, your choice), then write the block's markup in the starter `render.php`, or delete that file and render from your own frontend. See step 4 of the Quickstart.

> Driving GCB from an AI agent rather than a shell? The same `--stdin` path works for piped specs, and with the GCB AI add-on agents can also introspect and render blocks over the WP Abilities API — see [AI workflows](https://gutenbergcontrolblocks.com/docs/ai.html).

## From the authoring guide

### Scaffolding

```bash
# Single command, no boilerplate.
wp gcb scaffold team-grid --title="Team Grid" --controls="heading:text,intro:textarea"

# Or pipe a JSON spec from an AI:
cat spec.json | wp gcb scaffold --stdin
```

Spec shape:

```json
{
  "block_name": "team-grid",
  "meta": { "title": "Team Grid", "icon": "groups", "category": "widgets" },
  "gcb": {
    "controls": [...]
  }
}
```

## Commands in the code

_Reference, generated from the plugin source:_
