# PHP functions

> On the site: https://gutenbergcontrolblocks.com/docs/reference/php-functions.html

_Reference, generated from the plugin source:_

Every global `gcblite_*` function the plugin defines, with its signature as written in the code and the first paragraph of its docblock. They are kept outside the plugin's namespace so a theme can call them from `functions.php` or a `render.php`.

Each one is wrapped in `if (!function_exists(...))`, so a site can load them without GCB (the render helpers are what a block's `render.php` calls).

## Standalone

### `gcblite_field()`

```php
gcblite_field($key, $type = 'text')
```

gcblite_field (the body's name; gcb_field is its wrapper): the field marks (data-gcb-field="…") a render prints through it — ours alone read them, so the

_Source: `includes/Eject/Standalone/carried.php:31`_

### `gcblite_icons_drawnicons_svg()`

```php
gcblite_icons_drawnicons_svg($name, $roots = null)
```

_Source: `includes/Eject/Standalone/carried.php:35`_

## Field types

### `gcblite_register_control_type()`

```php
gcblite_register_control_type($type, array $args)
```

- **@param** `string` `$type` 'my-field' — lowercase letters, digits and dashes; not a built-in name.
- **@param** `array` `$args` shape (required: string|number|integer|boolean|object|array), doc (absolute path to a schemas/controls-style.md file), script (handle of an editor script that calls gcbControls.register()).
- **@return** bool Whether it was registered.

_Source: `includes/Fields/helpers.php:35`_

## Licence

### `gcblite_licence_plugin_file()`

```php
gcblite_licence_plugin_file()
```

The plugin's main file. The plugin defines GCBLITE_PLUGIN_FILE (see README); without it, the usual layout gutenberg-control-blocks/gutenberg-control-blocks.php is assumed.

- **@return** string

_Source: `includes/Licence/gcblite-licence.php:41`_

### `gcblite_licence_basename()`

```php
gcblite_licence_basename()
```

"gutenberg-control-blocks/gutenberg-control-blocks.php": the key WordPress uses for the plugin in the update_plugins transient.

- **@return** string

_Source: `includes/Licence/gcblite-licence.php:62`_

### `gcblite_licence_slug()`

```php
gcblite_licence_slug()
```

"gutenberg-control-blocks": the slug the "View details" popup asks about.

- **@return** string

_Source: `includes/Licence/gcblite-licence.php:80`_

### `gcblite_licence_installed_version()`

```php
gcblite_licence_installed_version()
```

The installed version.

- **@return** string

_Source: `includes/Licence/gcblite-licence.php:98`_

### `gcblite_licence_site()`

```php
gcblite_licence_site()
```

This site's address, as the licence server counts it.

- **@return** string

_Source: `includes/Licence/gcblite-licence.php:123`_

### `gcblite_licence_get()`

```php
gcblite_licence_get()
```

The stored licence.

- **@return** array

_Source: `includes/Licence/gcblite-licence.php:148`_

### `gcblite_licence_save()`

```php
gcblite_licence_save( $changes )
```

Save the licence (merged into what's stored).

- **@param** `array` `$changes` Fields to change.
- **@return** array The licence as saved.

_Source: `includes/Licence/gcblite-licence.php:179`_

### `gcblite_licence_is_active()`

```php
gcblite_licence_is_active()
```

Whether updates are on. For the updater and the admin screens only (see the note at the top of this file).

- **@return** bool

_Source: `includes/Licence/gcblite-licence.php:199`_

### `gcblite_licence_request()`

```php
gcblite_licence_request( $path, $params )
```

Call the licence server.

- **@param** `string` `$path`   e.g. '/licence/activate'.
- **@param** `array` `$params` Sent as a form body.
- **@return** array|WP_Error The decoded JSON (with 'http_code'), or an error when the server can't be reached.

_Source: `includes/Licence/gcblite-licence.php:220`_

### `gcblite_licence_from_reply()`

```php
gcblite_licence_from_reply( $licence, $activated )
```

Turn a server reply's licence block into what we store.

- **@param** `array` `$licence`   The reply's 'licence' array.
- **@param** `bool` `$activated` Whether this site is on the licence.
- **@return** array

_Source: `includes/Licence/gcblite-licence.php:256`_

### `gcblite_licence_activate()`

```php
gcblite_licence_activate( $key )
```

Activate a key on this site.

- **@param** `string` `$key` The key as typed.
- **@return** array|WP_Error The stored licence, or why it failed.

_Source: `includes/Licence/gcblite-licence.php:291`_

### `gcblite_licence_deactivate()`

```php
gcblite_licence_deactivate()
```

Deactivate this site, freeing its place on the licence. The key is forgotten too.

- **@return** true|WP_Error

_Source: `includes/Licence/gcblite-licence.php:345`_

### `gcblite_licence_refresh()`

```php
gcblite_licence_refresh()
```

Ask the server for the licence's current state (read-only) and store it.

- **@return** array|WP_Error

_Source: `includes/Licence/gcblite-licence.php:383`_

### `gcblite_licence_forget_update_info()`

```php
gcblite_licence_forget_update_info()
```

Drop the cached update info, so the next update check asks the server again.

_Source: `includes/Licence/gcblite-licence.php:422`_

## includes

### `gcblite_licence_menu()`

```php
gcblite_licence_menu()
```

Add the screen under Settings.

_Source: `includes/Licence/includes/licence-admin.php:23`_

### `gcblite_licence_action_link()`

```php
gcblite_licence_action_link( $links )
```

A "Licence" link beside Deactivate on the Plugins screen.

- **@param** `array` `$links` The plugin's action links.
- **@return** array

_Source: `includes/Licence/includes/licence-admin.php:48`_

### `gcblite_licence_billing_url()`

```php
gcblite_licence_billing_url()
```

Where a customer renews or manages billing.

- **@return** string

_Source: `includes/Licence/includes/licence-admin.php:67`_

### `gcblite_licence_render_page()`

```php
gcblite_licence_render_page()
```

The settings screen.

_Source: `includes/Licence/includes/licence-admin.php:83`_

### `gcblite_licence_render_result()`

```php
gcblite_licence_render_result()
```

Show the outcome of the last activate/deactivate (kept for one page load).

_Source: `includes/Licence/includes/licence-admin.php:193`_

### `gcblite_licence_redirect()`

```php
gcblite_licence_redirect( $type, $text )
```

Remember an outcome and go back to the screen.

- **@param** `string` `$type` 'ok' or 'error'.
- **@param** `string` `$text` What to say.

_Source: `includes/Licence/includes/licence-admin.php:221`_

### `gcblite_licence_handle_activate()`

```php
gcblite_licence_handle_activate()
```

The Activate button.

_Source: `includes/Licence/includes/licence-admin.php:246`_

### `gcblite_licence_handle_deactivate()`

```php
gcblite_licence_handle_deactivate()
```

The Deactivate / Remove key buttons.

_Source: `includes/Licence/includes/licence-admin.php:271`_

### `gcblite_licence_notice()`

```php
gcblite_licence_notice()
```

A notice on the Dashboard, Plugins and Updates screens when updates are off. Never on every screen: the blocks still work, so this is a reminder, not an alarm.

_Source: `includes/Licence/includes/licence-admin.php:296`_

### `gcblite_updater_fetch()`

```php
gcblite_updater_fetch( $force = false )
```

Ask the licence server about the latest release. Cached for 6 hours (1 hour after a failure).

- **@param** `bool` `$force` Skip the cache.
- **@return** object|false

_Source: `includes/Licence/includes/licence-updater.php:31`_

### `gcblite_updater_inject()`

```php
gcblite_updater_inject( $transient )
```

Add GCB to WordPress's list of plugin updates.

- **@param** `object` `$transient` The update_plugins transient.
- **@return** object

_Source: `includes/Licence/includes/licence-updater.php:90`_

### `gcblite_updater_details()`

```php
gcblite_updater_details( $result, $action, $args )
```

The "View details" popup on the Plugins and Updates screens.

- **@param** `false|object|array` `$result` The result so far.
- **@param** `string` `$action` The plugins_api action.
- **@param** `object` `$args`   Its arguments.
- **@return** false|object|array

_Source: `includes/Licence/includes/licence-updater.php:141`_

### `gcblite_updater_after_upgrade()`

```php
gcblite_updater_after_upgrade( $upgrader, $extra )
```

After GCB updates, forget the cached release so the next check sees the new version as current.

- **@param** `WP_Upgrader` `$upgrader` The upgrader.
- **@param** `array` `$extra`    What was upgraded.

_Source: `includes/Licence/includes/licence-updater.php:180`_

### `gcblite_updater_renew_message()`

```php
gcblite_updater_renew_message( $plugin_data, $response )
```

On the Plugins screen, under "There is a new version": say why there's no update link.

- **@param** `array` `$plugin_data` The plugin's header data.
- **@param** `object` `$response`    The update item.

_Source: `includes/Licence/includes/licence-updater.php:201`_

## Options pages

### `gcblite_register_options_fields()`

```php
gcblite_register_options_fields($slug, array $config)
```

_Source: `includes/Options/helpers.php:21`_

### `gcblite_get_options()`

```php
gcblite_get_options($slug)
```

_Source: `includes/Options/helpers.php:37`_

## Post fields

### `gcblite_register_post_fields()`

```php
gcblite_register_post_fields($post_type, array $config)
```

_Source: `includes/PostFields/helpers.php:16`_

### `gcblite_render_post_fields()`

```php
gcblite_render_post_fields($post_id = null)
```

Render the registered post-fields for a post as an ACF-style label/value stack. Defaults to the current post in The Loop.

- **@param** `int|null` `$post_id`  Specific post ID, or null for current.

_Source: `includes/PostFields/helpers.php:40`_

## Render helpers (for render.php)

### `gcblite_post_card()`

```php
gcblite_post_card($post, array $args = []): string
```

- **@param** `\WP_Post|int|null` `$post` The post; null for a blank card (a place kept while editing).
- **@param** `array` `$args` 'taxonomy' => whose first term is the line under the title (default: category); 'level' => the title's tag, h2 to h6 (default h3); 'title' => a blank card's words.

_Source: `includes/Render/card.php:32`_

### `gcblite_embed_hosts()`

```php
gcblite_embed_hosts(): array
```

The hosts a widget's script may load from. Exact host names, lowercase. Add a provider with `add_filter('gcb_embed_hosts', fn ($h) => array_merge($h, ['widget.example.com']));`.

- **@return** string[]

_Source: `includes/Render/embed.php:34`_

### `gcblite_embed_script_src()`

```php
gcblite_embed_script_src(string $src): string
```

A script address as it will load — `//host/x.js` and `http://` made https — when its host is on the allow-list; '' otherwise.

_Source: `includes/Render/embed.php:73`_

### `gcblite_embed_load()`

```php
gcblite_embed_load(string $src, string $strategy = ''): string
```

Load one allowed widget script, once per address per request. Returns '' when it was enqueued (or already loaded); the `<script>` tag to print when wp_footer has already run and an enqueue would never print.

- **@param** `string` `$strategy` 'async', 'defer' or ''.

_Source: `includes/Render/embed.php:102`_

### `gcblite_embed_allowed_html()`

```php
gcblite_embed_allowed_html(): array
```

The wp_kses allow-list a widget's markup passes through.

_Source: `includes/Render/embed.php:134`_

### `gcblite_embed()`

```php
gcblite_embed($value, string $fallback = ''): string
```

A widget, ready to print: the stored snippet, else the drawn one ($fallback). Its allowed scripts are loaded (enqueued, or printed inline after wp_footer); every other script, every comment and anything the allow-list does not name is gone.

- **@param** `mixed` `$value`    the field's stored snippet
- **@param** `string` `$fallback` the snippet the block was built with

_Source: `includes/Render/embed.php:164`_

### `gcblite_gallery_pictures()`

```php
gcblite_gallery_pictures($value, array $fallback = array()): array
```

A gallery field's value as pictures: [[url, alt], …] — a stored id read through the media library, a url kept.

- **@param** `mixed` `$value`    the stored value
- **@param** `array` `$fallback` the design's own pictures, used when nothing is stored

_Source: `includes/Render/gallery.php:36`_

### `gcblite_gallery_slots()`

```php
gcblite_gallery_slots($value, string $html, array $fallback = array()): string
```

The drawn places filled with the field's pictures.

- **@param** `mixed` `$value`    the stored value
- **@param** `string` `$html`     what the design drew inside the field's box
- **@param** `array` `$fallback` the design's own pictures

_Source: `includes/Render/gallery.php:72`_

### `gcblite_value()`

```php
gcblite_value($v)
```

A stored value as PHP arrays all the way down: the editor hands arrays, the REST API hands objects.

_Source: `includes/Render/helpers.php:24`_

### `gcblite_sub()`

```php
gcblite_sub($v, $key)
```

One key of a stored value, or null — a hotspots field's `image`, say.

_Source: `includes/Render/helpers.php:48`_

### `gcblite_in_editor()`

```php
gcblite_in_editor()
```

Is this render for the editor or the REST API rather than a visitor?

_Source: `includes/Render/helpers.php:63`_

### `gcblite_fallback_url()`

```php
gcblite_fallback_url($fb)
```

A design-time address kept portable. The build writes `uploads:/2026/10/x.jpg` for a file in this site's uploads and `content:/themes/x/y.jpg` for one under wp-content, so a block moved to another host — a staging copy, a client's site — still finds its picture. Any other address is returned as it is.

_Source: `includes/Render/helpers.php:81`_

### `gcblite_image_url()`

```php
gcblite_image_url($v, $size = 'large')
```

A picture's address: the attachment at the stored id (older data stored a bare id), else the url the value carries (an external picture, a seeded one), else ''.

_Source: `includes/Render/helpers.php:106`_

### `gcblite_resolve_portable_urls()`

```php
gcblite_resolve_portable_urls($html)
```

Every portable address in a run of HTML put back on this site: `uploads:/…` and `content:/…` as the build writes them into a Repeater's template (the seeded items' pictures), resolved before the editor reads the template and seeds them into a post. Nothing else in markup starts with those words.

_Source: `includes/Render/helpers.php:130`_

### `gcblite_resolve_portable_value()`

```php
gcblite_resolve_portable_value($value)
```

A field value with every portable address in it put back on this site — any string that STARTS `uploads:/` or `content:/`, however deep in the value; text that only mentions one is left alone. For a control's `default`: the default went from block.fields.json into the block's registration and the editor's copy of the controls as written, and the canvas printed it as an <img> src no browser loads.

_Source: `includes/Render/helpers.php:166`_

### `gcblite_image_src()`

```php
gcblite_image_src($v, $size = 'large', $fallback = '')
```

What an <img>'s src prints: the picture, else the design's own (made portable), else — for a visitor only — a see-through pixel, so an empty slot prints no alt words over the page while the editor still shows a slot. A data: fallback goes through esc_attr: esc_url would strip it.

_Source: `includes/Render/helpers.php:190`_

### `gcblite_image_alt()`

```php
gcblite_image_alt($v, $fallback = '')
```

The alt a person wrote on the picture, else the design's.

_Source: `includes/Render/helpers.php:212`_

### `gcblite_image_style()`

```php
gcblite_image_style($v)
```

The inline style a person's picture settings add: focal point → object-position; size contain/auto → object-fit; a custom width; a zoom (capped at 3) that scales about the focal point and clips back to the picture's own box. Pure: returns the declarations, '' when nothing is set.

_Source: `includes/Render/helpers.php:232`_

### `gcblite_image_ratio()`

```php
gcblite_image_ratio($v)
```

width ÷ height of the file a picture value points at — its attachment's metadata, or an SVG's width/height or viewBox — 0.0 when it cannot be known (no attachment, no WordPress).

_Source: `includes/Render/helpers.php:282`_

### `gcblite_image_style_attr()`

```php
gcblite_image_style_attr($v, $own = '')
```

The whole ` style="…"` attribute, the design's own declarations first; '' when there is nothing to say. With the picture's shape as --r when it is known, and a person's Scale (80–125%) as --cm-scale: contain.css reads them for a list of logos, and nothing else does.

_Source: `includes/Render/helpers.php:340`_

### `gcblite_link_url()`

```php
gcblite_link_url($v)
```

A link field's address as a string, whatever shape the value arrived in.

_Source: `includes/Render/helpers.php:364`_

### `gcblite_link_href()`

```php
gcblite_link_href($v)
```

What href= prints.

_Source: `includes/Render/helpers.php:379`_

### `gcblite_link_target()`

```php
gcblite_link_target($v)
```

` target="_blank" rel="noopener noreferrer"` when the person asked for a new tab, else ''.

_Source: `includes/Render/helpers.php:393`_

### `gcblite_link_text()`

```php
gcblite_link_text($v, $fallback = '')
```

The words a person gave the link, else the words the design wrote.

_Source: `includes/Render/helpers.php:408`_

### `gcblite_any_set()`

```php
gcblite_any_set($attributes, array $keys)
```

Does any of these attributes hold something? An optional part renders only then. "Something" is a non-empty scalar, or a picture, link or icon value with an id, a url or a name.

_Source: `includes/Render/helpers.php:427`_

### `gcblite_resolve_post_portable_urls()`

```php
gcblite_resolve_post_portable_urls($data)
```

_Source: `includes/Render/helpers.php:454`_

### `gcblite_link_parts()`

```php
gcblite_link_parts($v, $fallback = '')
```

A url field in the three pieces a render prints: [href, the new-tab attributes, the words]. href is escaped, or '' when the field holds no address — so a render can leave the link out; the words are the person's, else $fallback, UNESCAPED (print them with esc_html). `[$href, $new, $text] = gcb_link_parts($attributes['link'] ?? null, 'Read more');`

_Source: `includes/Render/helpers.php:478`_

### `gcblite_theme_image()`

```php
gcblite_theme_image($path, $alt = '')
```

A picture the active theme ships, as an image field value with a portable address (`content:/themes/{theme}/…`) — for a Repeater template's seeded items, which the editor resolves to this site's address as it seeds them. $path is relative to the theme folder: gcb_theme_image('assets/img/logo.png', 'MG').

_Source: `includes/Render/helpers.php:499`_

### `gcblite_layout_count()`

```php
gcblite_layout_count($count, $default = 24)
```

How many items a list holds: the block's inner blocks (WordPress hands a WP_Block_List — Countable, never cast to an array: it has three properties of its own), a plain number, else $default — enough for any list a person is likely to draw.

_Source: `includes/Render/layout.php:27`_

### `gcblite_layout_css()`

```php
gcblite_layout_css($attributes, $key, $id, array $limits, $count = 24)
```

The `<style>` that places a grid's boxes as a person arranged them in the Layout control — or '' when nothing is stored, when they kept the drawn layout, when the value does not fit the control's limits, or where GCB's Contract\Fields is not loaded. The grid element carries `data-gcb-layout="$id"`; the rules address it by that mark (written twice, so they beat the design's own utility classes) and its boxes as its direct children.

- **@param** `array|object` `$attributes` the block's attributes
- **@param** `string` `$key`        the layout field's attribute key: 'layout', 'layout2', …
- **@param** `string` `$id`         the grid's mark, from wp_unique_id('gcb-l-'); letters, digits, - and _ only
- **@param** `array` `$limits`     the control's limits — cols, minItemPx, containerPx, gapPx (Fields::layout_limits)
- **@param** `int|object` `$count`      how many boxes: a number for a grid of fixed boxes, or the $block whose inner blocks are a list's items (gcb_layout_count)

_Source: `includes/Render/layout.php:59`_

### `gcblite_setting()`

```php
gcblite_setting($attributes, string $key, string $default, string $drawn = ''): string
```

The value a part's attribute prints: the stored word when it is safe, else the default; `drawn` means the drawing's own value. Attributes arrive as an array from the editor or an object from the REST API; a value that is not a string — an array, an object, a number — is not a safe word and falls to the default.

_Source: `includes/Render/settings.php:29`_

### `gcblite_heading_tag()`

```php
gcblite_heading_tag($attributes, $key, $drawn = 'h2')
```

The heading's tag: the chosen `<key>_level` when it is one of h1–h6, the drawn tag otherwise. Returns the bare tag name — it only ever comes from this whitelist, so it needs no escaping. The render keeps it in `$__gcb_h` so the close tag matches whatever the open tag printed.

_Source: `includes/Render/text.php:27`_

### `gcblite_rich_inline()`

```php
gcblite_rich_inline($html)
```

One paragraph in a line of text is its words: the sidebar's rich-text editor wraps what it holds in <p>, so a bold word typed in place came back as <p>…</p> inside the <h1>. Given html that is exactly one paragraph, returns its inside; anything else — two paragraphs, no paragraph — as it is. Takes html already run through wp_kses_post; the render shows that call so the escaping stays in view.

_Source: `includes/Render/text.php:47`_

### `gcblite_number()`

```php
gcblite_number($v, $group = true, $decimals = null)
```

A number prints as a number: grouped the way a person reads it (370,000 not 370000), at the FIELD'S precision when the control says one, else with the decimals the value was stored with.

_Source: `includes/Render/text.php:81`_

### `gcblite_icon_svg()`

```php
gcblite_icon_svg($value, $fallback_svg = '')
```

An icon's drawing. The stored value is {source, name} (or, from older data, a bare name). Then WordPress's own registry — wp_get_icon on 7.1, the registry itself on 7.0, the same two steps GCB's icon-list-item takes — and last the drawing the block was built with.

_Source: `includes/Render/text.php:125`_

### `gcblite_field()`

```php
gcblite_field($key, $type = 'text')
```

The attributes that make an element inline-editable on the canvas: GCB binds RichText (or the media picker) to the element that carries them. `<h2 class="x"` + `echo gcb_field('heading')` + `>` (written without an opening tag here: Eject bundles this file into one, and counts them). Escaped.

_Source: `includes/Render/text.php:161`_

### `gcblite_lines()`

```php
gcblite_lines($text)
```

A textarea's value as HTML: escaped, its line breaks kept as <br>.

_Source: `includes/Render/text.php:175`_

### `gcblite_rich()`

```php
gcblite_rich($html)
```

A richtext field's value as inline HTML: what wp_kses_post allows, one wrapping paragraph taken off.

_Source: `includes/Render/text.php:189`_

### `gcblite_rows()`

```php
gcblite_rows($text)
```

A textarea typed as rows, one per line: `Label | value` → [label, value] (a line with no bar → [line, '']); a line of three or more dashes → null, a rule between groups; blank lines are skipped. Unescaped — escape where it prints. For short lists an author types in the sidebar: menu links, select options, spec tables.

- **@return** array<int, array{0: string, 1: string}|null>

_Source: `includes/Render/text.php:209`_

## Taxonomy term fields

### `gcblite_register_taxonomy_fields()`

```php
gcblite_register_taxonomy_fields($taxonomy, array $config)
```

_Source: `includes/Taxonomy/helpers.php:21`_

### `gcblite_get_term_fields()`

```php
gcblite_get_term_fields($taxonomy, $term_id)
```

Convenience wrapper around get_term_meta that fills declared defaults for missing keys, matching the REST shape.

_Source: `includes/Taxonomy/helpers.php:41`_

## User profile fields

### `gcblite_register_user_fields()`

```php
gcblite_register_user_fields(array $config)
```

_Source: `includes/User/helpers.php:27`_

### `gcblite_get_user_fields()`

```php
gcblite_get_user_fields($user_id)
```

_Source: `includes/User/helpers.php:43`_

### `gcblite_get_public_user_fields()`

```php
gcblite_get_public_user_fields($user_id)
```

_Source: `includes/User/helpers.php:62`_
