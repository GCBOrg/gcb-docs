# Actions and filters

> On the site: https://gutenbergcontrolblocks.com/docs/reference/hooks.html

_Reference, generated from the plugin source:_

Every `gcblite_*` (and `gcb_*`) action and filter the plugin fires, found by reading its `do_action()` and `apply_filters()` calls. Add to them from a theme or plugin with `add_action()` / `add_filter()` as usual.

| Hook | Type | Fired in |
|---|---|---|
| [`gcb_block_dirs`](#gcb_block_dirs) | filter | `includes/Blocks/BlockLoader.php:313`<br>`includes/Eject/Standalone/Source.php:53` |
| [`gcb_block_fields`](#gcb_block_fields) | filter | `includes/Blocks/BlockLoader.php:598` |
| [`gcb_block_html`](#gcb_block_html) | filter | `includes/Blocks/BlockLoader.php:509` |
| [`gcb_blocks_raw`](#gcb_blocks_raw) | filter | `includes/RestAPI/RawBlocksField.php:94` |
| [`gcb_brand_marks`](#gcb_brand_marks) | filter | `includes/Blocks/BrandMarks.php:49` |
| [`gcb_builder_block_roots`](#gcb_builder_block_roots) | filter | `includes/RestAPI/BuilderAPI.php:317` |
| [`gcb_close_wp_front`](#gcb_close_wp_front) | filter | `includes/Frontend/Headless.php:138` |
| [`gcb_control_types`](#gcb_control_types) | filter | `includes/Fields/ControlTypes.php:169` |
| [`gcb_custom_icons`](#gcb_custom_icons) | filter | `includes/Icons/IconCollection.php:121` |
| [`gcb_editor_preview_html`](#gcb_editor_preview_html) | filter | `includes/RestAPI/RenderAPI.php:439` |
| [`gcb_eject_class_roots`](#gcb_eject_class_roots) | filter | `includes/Eject/Standalone/Helpers.php:119` |
| [`gcb_eject_search_dirs`](#gcb_eject_search_dirs) | filter | `includes/Eject/Standalone/Source.php:41` |
| [`gcb_eject_site_css`](#gcb_eject_site_css) | filter | `includes/Eject/Standalone/Package.php:741` |
| [`gcb_embed_hosts`](#gcb_embed_hosts) | filter | `includes/Render/embed.php:46` |
| [`gcb_expose_blocks_raw`](#gcb_expose_blocks_raw) | filter | `includes/RestAPI/RawBlocksField.php:50` |
| [`gcb_focus_field_attribute`](#gcb_focus_field_attribute) | filter | `includes/FocusField/helpers.php:48` |
| [`gcb_force_component_server`](#gcb_force_component_server) | filter | `includes/RestAPI/RenderAPI.php:338` |
| [`gcb_frontend_url`](#gcb_frontend_url) | filter | `includes/Assets/EditorAssets.php:99`<br>`includes/Frontend/Url.php:43` |
| [`gcb_google_maps_api_key`](#gcb_google_maps_api_key) | filter | `includes/Integrations/GoogleMapsKey.php:58` |
| [`gcb_headless_links`](#gcb_headless_links) | filter | `includes/Frontend/Headless.php:48` |
| [`gcb_icon_block_roots`](#gcb_icon_block_roots) | filter | `includes/Icons/DrawnIcons.php:536` |
| [`gcb_icon_sources`](#gcb_icon_sources) | filter | `includes/Icons/IconSources.php:36` |
| [`gcb_icon_svg`](#gcb_icon_svg) | filter | `includes/Eject/Standalone/carried.php:36`<br>`includes/Render/text.php:131` |
| [`gcb_kit_dirs`](#gcb_kit_dirs) | filter | `includes/Eject/Standalone/Kit.php:27` |
| [`gcb_offered_blocks`](#gcb_offered_blocks) | filter | `includes/Blocks/BlockExamples.php:251` |
| [`gcb_post_card`](#gcb_post_card) | filter | `includes/Render/card.php:38` |
| [`gcb_post_type_schema`](#gcb_post_type_schema) | filter | `includes/PostTypes/Schema.php:25` |
| [`gcb_preview_allowed_html`](#gcb_preview_allowed_html) | filter | `includes/Rendering/PreviewSanitizer.php:161` |
| [`gcb_public_user_field_value`](#gcb_public_user_field_value) | filter | `includes/User/Registrar.php:178` |
| [`gcb_query_loop_kit_args`](#gcb_query_loop_kit_args) | filter | `includes/Blocks/Queries/QueryLoop.php:232` |
| [`gcb_register_control_types`](#gcb_register_control_types) | action | `includes/Fields/ControlTypes.php:120` |
| [`gcb_render_helper_files`](#gcb_render_helper_files) | filter | `includes/Eject/Standalone/Helpers.php:71` |
| [`gcb_render_secret`](#gcb_render_secret) | filter | `includes/Frontend/Secret.php:52` |
| [`gcb_revalidate_paths`](#gcb_revalidate_paths) | filter | `includes/RestAPI/CacheRevalidator.php:127` |
| [`gcb_settings_after_form`](#gcb_settings_after_form) | action | `includes/Admin/Settings.php:410` |
| [`gcb_user_is_public`](#gcb_user_is_public) | filter | `includes/User/Registrar.php:205` |
| [`gcb_validation_post_types`](#gcb_validation_post_types) | filter | `includes/RestAPI/ValidationAPI.php:60` |
| [`gcblite_google_maps_api_key`](#gcblite_google_maps_api_key) | filter | `includes/Integrations/GoogleMapsKey.php:48` |

## gcb_block_dirs

Filter. Called as:

```php
apply_filters('gcb_block_dirs', []);
```

Register extra individual block dirs for THIS request. A companion plugin (e.g. Each entry is an absolute path to a single block dir (the folder that holds block.json), NOT a blocks/ root.

- **@param** array<int,string> $extra_dirs absolute block-dir paths

## gcb_block_fields

Filter. Called as:

```php
apply_filters('gcb_block_fields', $data, $block_dir);
```

what GCB itself adds to a block's fields (BrandMarks: its marks field, when the block may wear them)

## gcb_block_html

Filter. Called as:

```php
apply_filters('gcb_block_html', $html, $attributes, $block);
```

what GCB itself adds to every block's output (BrandMarks: its marks), on the page and in the editor's preview

## gcb_blocks_raw

Filter. Called as:

```php
apply_filters('gcb_blocks_raw', (string) $post_obj->post_content, $post_obj);
```

Filters the raw block source published for one post.

- **@param** string   $raw  post_content as stored.
- **@param** \WP_Post $post The post.

## gcb_brand_marks

Filter. Called as:

```php
apply_filters('gcb_brand_marks', $list);
```

Fired in: the site's marks, from its theme; [] when it has none

## gcb_builder_block_roots

Filter. Called as:

```php
apply_filters('gcb_builder_block_roots', []);
```

Register extra block roots (e.g. a draft-workspace theme). Each entry must be ['dir' => '/abs/.../blocks', 'kind' => 'draft', 'editable' => true].

## gcb_close_wp_front

Filter. Called as:

```php
apply_filters('gcb_close_wp_front', true);
```

Fired in: template_redirect: WordPress's own pages say OK, and no more, to anyone who can't edit.

## gcb_control_types

Filter. Called as:

```php
apply_filters('gcb_control_types', self::$registered);
```

Add field types without calling gcb_register_control_type(). Same entry shape: type => ['shape' => …, 'doc' => …, 'script' => …]. Entries for built-in types are ignored.

- **@param** array $registered The types registered so far.

## gcb_custom_icons

Filter. Called as:

```php
apply_filters('gcb_custom_icons', []);
```

Custom icons for the site's gcb collection.

- **@param** array $icons name => { label: string, content: svg string, style?: 'line' } 'line' — a stroke icon (stroke="currentColor"-style paths): GCB keeps it a line through the registry (line_icon_svg) and ships its CSS (LINE_ICON_CSS).

## gcb_editor_preview_html

Filter. Called as:

```php
apply_filters('gcb_editor_preview_html', $html, $block_type->name, $prepared);
```

Fired in: Execute the block's render.php via WP's own render callback.

## gcb_eject_class_roots

Filter. Called as:

```php
apply_filters('gcb_eject_class_roots', $roots);
```

Fired in: Where a class of ours is, by its first namespace: GCBLite\X\Y is <this plugin>/includes/X/Y.php. Another plugin adds its own on `gcb_eject_class_roots` (GCB AI: GCBPro → its includes/, so a built render's \GCBPro\AI\QueryItem::value(…) is carried as a function too).

## gcb_eject_search_dirs

Filter. Called as:

```php
apply_filters('gcb_eject_search_dirs', $dirs);
```

Fired in: The folders a slug is looked for in, in order: a site's kept blocks (wp-content/gcb-site/), then the theme's and its parent's. Another plugin adds its own on `gcb_eject_search_dirs` (GCB AI: its workspace's home root and the GCB theme's live and draft blocks).

## gcb_eject_site_css

Filter. Called as:

```php
apply_filters('gcb_eject_site_css', '');
```

Fired in: The site's button styles, for a render that draws a site button: whatever a plugin that keeps them answers on `gcb_eject_site_css` (GCB AI: its SiteButtons, from the site's settings); none without one.

## gcb_embed_hosts

Filter. Called as:

```php
apply_filters('gcb_embed_hosts', $hosts);
```

Fired in: The hosts a widget's script may load from. Exact host names, lowercase. Add a provider with `add_filter('gcb_embed_hosts', fn ($h) => array_merge($h, ['widget.example.com']));`.

## gcb_expose_blocks_raw

Filter. Called as:

```php
apply_filters('gcb_expose_blocks_raw', $wanted);
```

Whether to publish the raw block source as `blocks_raw` in the REST API. Defaults to true only when a front-end address is set.

- **@param** bool $wanted

## gcb_focus_field_attribute

Filter. Called as:

```php
apply_filters('gcb_focus_field_attribute', $default);
```

Fired in: The configured attribute name. Resolution order:

## gcb_force_component_server

Filter. Called as:

```php
apply_filters('gcb_force_component_server', false);
```

Fired in: Demo / authoring override for render path selection.

## gcb_frontend_url

Filter. Called as:

```php
apply_filters('gcb_frontend_url', null);
```

Fired in: Resolved frontend URL. Empty string = unconfigured.

## gcb_google_maps_api_key

Filter. Called as:

```php
apply_filters('gcb_google_maps_api_key', '');
```

Legacy filter — kept for back-compat with any third-party hooks written against the old GCB plugin. The empty-string default matters here: existing call-sites in EditorAssets pass '' as the second arg, so we don't want to short-circuit on the empty default.

## gcb_headless_links

Filter. Called as:

```php
apply_filters('gcb_headless_links', true);
```

## gcb_icon_block_roots

Filter. Called as:

```php
apply_filters('gcb_icon_block_roots', $roots);
```

Fired in: The blocks roots whose drawings are this site's: the active theme's blocks/, and whatever another plugin adds on `gcb_icon_block_roots` (GCB AI adds its maintain-mode live folder and its draft workspace).

## gcb_icon_sources

Filter. Called as:

```php
apply_filters('gcb_icon_sources', []);
```

Fired in: Every source there is, id → source. WordPress's own first.

## gcb_icon_svg

Filter. Called as:

```php
apply_filters('gcb_icon_svg', '', (string) $name);
apply_filters('gcb_icon_svg', '', $name);
```

Fired in: An icon's drawing. The stored value is {source, name} (or, from older data, a bare name). Then WordPress's own registry — wp_get_icon on 7.1, the registry itself on 7.0, the same two steps GCB's icon-list-item takes — and last the drawing the block was built with.

## gcb_kit_dirs

Filter. Called as:

```php
apply_filters('gcb_kit_dirs', []);
```

Fired in: The kit folders: this plugin's, then every other a plugin adds on `gcb_kit_dirs` (the kit Registry's).

## gcb_offered_blocks

Filter. Called as:

```php
apply_filters('gcb_offered_blocks', null);
```

Fired in: a theme lists the ones that suit it, `add_filter('gcb_offered_blocks', fn () => ['gcb/accordion', 'gcb/tabs', …])`; the others are left out of the + list (a page that has one already still shows it). Unfiltered, every one is offered. A block that only lives inside another (a row of an Accordion) goes with its parent. The theme's own blocks are always offered.

## gcb_post_card

Filter. Called as:

```php
apply_filters('gcb_post_card', null, $post, $args);
```

a site's own card, if it has one

## gcb_post_type_schema

Filter. Called as:

```php
apply_filters('gcb_post_type_schema', $schema, $post_type);
```

Fired in: @return array the type's schema as above, or [] for a type with no fields and no public taxonomies

## gcb_preview_allowed_html

Filter. Called as:

```php
apply_filters('gcb_preview_allowed_html', $tags);
```

Filters the tags and attributes allowed in front-end-rendered block previews. Anything you add can be sent by a compromised front end, so never add script, iframe, object, embed, form, use, foreignObject or event attributes.

- **@param** array $tags kses-style allow-list: tag => [ attribute => true ].

## gcb_public_user_field_value

Filter. Called as:

```php
apply_filters('gcb_public_user_field_value', $value, $control, $user_id);
```

Fired in: The values anyone may read: get_values() for the controls marked `"public": true` (or in a group marked so), and no other. The opposite way round from an options page's `"private"`: a person's fields stay theirs unless the theme says a field is for show (gcb_get_public_user_fields). A field its conditionalLogic hides is left out, a repeater keeps only its public sub-fields when any says, and each value passes through gcb_public_user_field_value.

## gcb_query_loop_kit_args

Filter. Called as:

```php
apply_filters('gcb_query_loop_kit_args', [], $post_type, (array) $_GET);
```

Fired in: Read the current page + active filters + fragment flag from the request. render.php calls this so the same template serves the initial server page (full markup) and the REST fragment requests (items + pager only).

## gcb_register_control_types

Action. Called as:

```php
do_action('gcb_register_control_types');
```

Fired in: Fires on `init` at priority 4, just before blocks are registered and typed — register field types here:

## gcb_render_helper_files

Filter. Called as:

```php
apply_filters('gcb_render_helper_files', []);
```

Fired in: Render helper files that are not this plugin's: another plugin adds the path of a file of plain, guarded functions on `gcb_render_helper_files` (GCB AI: the video player helper, gcb_media_html and its kin), and Eject carries from it as it does from includes/Render.

## gcb_render_secret

Filter. Called as:

```php
apply_filters('gcb_render_secret', null);
```

## gcb_revalidate_paths

Filter. Called as:

```php
apply_filters('gcb_revalidate_paths', $paths, $post);
```

Fired in: POST the paths to the front end's revalidate route, if revalidation is set up.

## gcb_settings_after_form

Action. Called as:

```php
do_action('gcb_settings_after_form');
```

## gcb_user_is_public

Filter. Called as:

```php
apply_filters('gcb_user_is_public', $public, $user_id);
```

Fired in: Is this user shown to whoever asks? Core's rule for its users endpoint (WP_REST_Users_Controller::get_item_permissions_check): a user with published posts in a post type shown in REST is public, any other only to someone who may list or edit users. `gcb_user_is_public` changes the rule, e.g. every member of a marketplace public.

## gcb_validation_post_types

Filter. Called as:

```php
apply_filters('gcb_validation_post_types', []);
```

Fired in: Guard the saves of each post type named through the gcb_validation_post_types filter.

## gcblite_google_maps_api_key

Filter. Called as:

```php
apply_filters('gcblite_google_maps_api_key', null);
```

New canonical filter first.
