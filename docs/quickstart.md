# Quickstart

> On the site: https://gutenbergcontrolblocks.com/docs/quickstart.html

A GCB block is just typed fields plus some markup. This guide gets one on the page. The fields are identical however you decide to render, the only choice is where the HTML comes from.

> You'll need WordPress 6.8 or later and PHP 7.4 or later, with the block editor and a theme you can edit.

## 1. Install the plugin

1. Buy a licence on the [pricing page](/#pricing). The page you land on after checkout has your **licence key** and a **Download** button for the plugin zip. The key is also emailed to you.
2. In wp-admin, go to *Plugins → Add New Plugin → Upload Plugin*, choose the zip, and click **Install Now**, then **Activate**.
3. Go to *Settings → GCB Licence*, paste your key and click **Activate**. The key turns on updates; local and staging sites (`localhost`, `*.test`, `*.local`, `staging.*`, `dev.*`) don't count towards your limit.

The zip is already built, so there's nothing to compile.

## 2. Create the block

A block is a folder in your theme with two files, `block.json` (WP's standard metadata) and `block.fields.json` (your Inspector controls). You don't write them by hand, you scaffold them, and you can do that from the admin UI, the command line (`wp gcb scaffold`), or an AI agent. They all hit the same scaffolder and produce identical files in your **active theme** (or a location you configure).

> Prefer the terminal or an agent? `wp gcb scaffold` writes the same files from the command line — see [CLI scaffolding](https://gutenbergcontrolblocks.com/docs/cli.html) — and with the GCB AI add-on agents can drive GCB through the WP Abilities API, see [AI workflows](https://gutenbergcontrolblocks.com/docs/ai.html). **This guide uses the admin UI.**

Head to **Gutenberg Control Blocks → Blocks** and click **+ New**, then give your block a name (we'll use "Hello World").

![Gutenberg Control Blocks → Blocks: every block schema in your active theme, with a + New button to create one.](/images/docs/blocks-list-new-block.png)

That's it, GCB writes the folder and both files for you. You don't register the block: there's no `register_block_type()` call and nothing to add to `functions.php`. GCB registers every folder in the theme's `blocks/` folder that has both files, whether the builder wrote it or you did. They're plain files, version-controlled and editable by hand if you ever want to, but you rarely need to, the builder fills in `block.fields.json` as you add fields next.

## 3. Add your fields

In the builder, pick a control type from the searchable list, then set its properties on the right, `label`, `attributeKey` (the name you'll read when rendering), `default`, validation, and anything else that control supports. Add a **Name** text field and an **Intro** textarea.

![The field builder: choose a control type on the left, edit its typed properties on the right.](/images/docs/field-builder.png)

As you build, GCB writes `block.fields.json` for you. What you just created comes out as:

```json
{
  "controls": [
    { "id": "panel", "type": "group", "label": "Hello settings" },

    { "id": "ctrl_name",
      "type": "text",
      "label": "Name",
      "attributeKey": "name",
      "default": "world",
      "parentPanelId": "panel" },

    { "id": "ctrl_intro",
      "type": "textarea",
      "label": "Intro",
      "attributeKey": "intro",
      "validation": { "maxLength": 200 },
      "parentPanelId": "panel" }
  ]
}
```

That's the same JSON you'd write by hand, so **use the builder, the file, or both**, and switch any time. The file is the source of truth either way.

## 4. Render it

So far everything's been identical for everyone. This is the one fork in the road: **where does the block's HTML come from?** It'll depend on what language your using - see examples in the tabs for building in PHP or JS.
**I'm building in PHP**
Add a `render.php` to the block folder. GCB finds it by itself, so leave `render` out of `block.json`: that way GCB also wraps your file, and an error in one block cannot break the whole page. Your HTML reads attributes straight off `$attributes`, that's the whole job.

```php
<?php
/**
 * $attributes is an associative array of typed values matching the
 * attributeKeys you set in the field builder.
 */
$name  = $attributes['name']  ?? 'world';
$intro = $attributes['intro'] ?? '';
?>
<section class="hello">
  <h2>Hello, <?php echo esc_html($name); ?>.</h2>
  <?php if ($intro): ?>
    <p><?php echo esc_html($intro); ?></p>
  <?php endif; ?>
</section>
```
**I'm building my frontend in JS**
Leave `block.json` without a `render` line, there's no PHP file. The block's HTML comes from your own frontend (React, Vue, Astro, anything that speaks HTTP). Read the same attributes, return your markup:

```jsx
// components/Hello.jsx
export default function Hello({ attributes = {} }) {
  const { name = 'world', intro = '' } = attributes;
  return (
    <section className="hello">
      <h2>Hello, {name}.</h2>
      {intro && <p>{intro}</p>}
    </section>
  );
}

// Register in your block registry, under the block's name.
// GCB blocks are always named gcb/{folder name}:
export const WP_BLOCK_REGISTRY = {
  'gcb/hello-world': Hello,
  // ...
};
```

## 5. Use it

Open the block editor for any page. Insert a new block, search for "Hello World". You'll see the rendered output with its default values, and the Inspector sidebar showing the two fields you added.

Edit the fields, the preview updates. Save the page and view it on the public site: same render, same markup. That's the parity.

> Next: read the [Field reference](https://gutenbergcontrolblocks.com/docs/fields/index.html) to see every control type and what shape of value it stores, or [Post fields](https://gutenbergcontrolblocks.com/docs/post-fields.html) to add typed fields to your CPTs.
