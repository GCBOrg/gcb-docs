# REST API routes

> On the site: https://gutenbergcontrolblocks.com/docs/reference/rest-api.html

_Reference, generated from the plugin source:_

Every REST route GCB registers, read from its `register_rest_route()` calls. Methods come from the `methods` key (`WP_REST_Server::READABLE` is `GET`, `CREATABLE` is `POST`, `DELETABLE` is `DELETE`); access comes from each route's `permission_callback`.

| Method | Route | Access | Source |
|---|---|---|---|
| GET | `/wp-json/gcbpro/v1/blocks` | Needs `manage_options` | `Eject/EjectAPI.php:33` |
| POST | `/wp-json/gcbpro/v1/eject-block` | Needs `manage_options` | `Eject/EjectAPI.php:39` |
| POST | `/wp-json/gcbpro/v1/eject` | Needs `manage_options` | `Eject/EjectAPI.php:47` |

Source paths are under the plugin's `includes/` folder.

## Notes from the code

### `GET /wp-json/gcbpro/v1/blocks`

### `POST /wp-json/gcbpro/v1/eject-block`

Arguments: `slug`, `name`.

### `POST /wp-json/gcbpro/v1/eject`

Arguments: `slug`, `slugs`, `package`, `dry_run`, `force`.

## Fields added to WordPress's own routes

### `blocks_raw`

Exposes a post's raw block markup (the source with block comments) as a public REST field on pages and posts.

Added with `register_rest_field()` to the post-type routes under `/wp-json/wp/v2/`. Source: `includes/RestAPI/RawBlocksField.php`.
