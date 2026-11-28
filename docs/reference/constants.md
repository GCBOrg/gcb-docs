# wp-config constants

> On the site: https://gutenbergcontrolblocks.com/docs/reference/constants.html

_Reference, generated from the plugin source:_

Constants GCB reads when they are defined, usually in `wp-config.php`. Found by reading the plugin's `defined()` checks; the description is the docblock of the code that reads it.

```php
// wp-config.php
define('GCBLITE_COMPONENT_SERVER_URL', 'https://your-frontend.example.com');
```

| Constant | Read in |
|---|---|
| [`GCB_EDITOR_PREVIEW`](#gcb_editor_preview) | `includes/RestAPI/RenderAPI.php:389` |
| [`GCB_LICENCE_API`](#gcb_licence_api) | `includes/Licence/gcblite-licence.php:23`<br>`includes/Licence/gcblite-licence.php:30` |
| [`GCB_PLUGIN_FILE`](#gcb_plugin_file) | `gutenberg-control-blocks.php:24` |
| [`GCBLITE_EDITOR_PREVIEW`](#gcblite_editor_preview) | `includes/RestAPI/RenderAPI.php:386` |
| [`GCBLITE_LICENCE_API`](#gcblite_licence_api) | `includes/Licence/gcblite-licence.php:23`<br>`includes/Licence/gcblite-licence.php:26` |

## GCB_EDITOR_PREVIEW

Where it is first read (`includes/RestAPI/RenderAPI.php:389`):

```php
    if (!defined('GCB_EDITOR_PREVIEW')) {
        define('GCB_EDITOR_PREVIEW', true);
    }
}
```

## GCB_LICENCE_API

Where it is first read (`includes/Licence/gcblite-licence.php:23`):

```php
if ( ! defined( 'GCBLITE_LICENCE_API' ) && defined( 'GCB_LICENCE_API' ) ) {
	define( 'GCBLITE_LICENCE_API', GCB_LICENCE_API ); // 1.3.1: the new name, read first
}
if ( ! defined( 'GCBLITE_LICENCE_API' ) ) {
```

## GCB_PLUGIN_FILE

Where it is first read (`gutenberg-control-blocks.php:24`):

```php
    define('GCBLITE_PLUGIN_FILE', defined('GCB_PLUGIN_FILE') ? GCB_PLUGIN_FILE : __FILE__);
}
define('GCBLITE_PLUGIN_URL', plugin_dir_url(__FILE__));
/* 1.3.1: the GCB_ names, the ones the docs give. GCB's own code reads GCBLITE_*, which are always defined (above),
```

## GCBLITE_EDITOR_PREVIEW

Where it is first read (`includes/RestAPI/RenderAPI.php:386`):

```php
if (!defined('GCBLITE_EDITOR_PREVIEW')) {
    define('GCBLITE_EDITOR_PREVIEW', true);
}
if (!defined('GCB_EDITOR_PREVIEW')) {
```

## GCBLITE_LICENCE_API

Where it is first read (`includes/Licence/gcblite-licence.php:23`):

```php
if ( ! defined( 'GCBLITE_LICENCE_API' ) && defined( 'GCB_LICENCE_API' ) ) {
	define( 'GCBLITE_LICENCE_API', GCB_LICENCE_API ); // 1.3.1: the new name, read first
}
if ( ! defined( 'GCBLITE_LICENCE_API' ) ) {
```
