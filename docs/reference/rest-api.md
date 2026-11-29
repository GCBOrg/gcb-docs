# REST API routes

> On the site: https://gutenbergcontrolblocks.com/docs/reference/rest-api.html

_Reference, generated from the plugin source:_

Every REST route GCB registers, read from its `register_rest_route()` calls. Methods come from the `methods` key (`WP_REST_Server::READABLE` is `GET`, `CREATABLE` is `POST`, `DELETABLE` is `DELETE`); access comes from each route's `permission_callback`.

| Method | Route | Access | Source |
|---|---|---|---|

Source paths are under the plugin's `includes/` folder.

## Notes from the code

## Fields added to WordPress's own routes

### `blocks_raw`

Exposes a post's raw block markup (the source with block comments) as a public REST field on pages and posts.

Added with `register_rest_field()` to the post-type routes under `/wp-json/wp/v2/`. Source: `includes/RestAPI/RawBlocksField.php`.
