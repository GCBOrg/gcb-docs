# Deploy

> On the site: https://gutenbergcontrolblocks.com/docs/headless/deploy.html

GCB splits cleanly across hosts: WordPress sits wherever WP traditionally sits (Kinsta, Pressable, WP Engine, a $5 VPS); the React component server sits wherever Next.js / Astro / Remix sits (Vercel, Netlify, Cloudflare, self-hosted Node). The two only need HTTPS reachability between them.

## Environment variables

```bash
# .env.local on the Next.js side
NEXT_PUBLIC_WP_URL=https://wp.yoursite.com
```

On the WordPress side, in *Settings → Gutenberg Control Blocks*, turn on *This site uses a separate front end* and set the *Front-end URL* — for production, this is the public Vercel / Netlify URL. You can also set it in `wp-config.php` with `GCB_COMPONENT_SERVER_URL`, or with the `gcb_frontend_url` filter.

### Which value wins

Each headless setting can come from three places. The first one that gives a value is used:

1. a constant in `wp-config.php`,
2. a filter,
3. the settings page.

| Setting | Constant | Filter |
|---|---|---|
| Front-end URL | `GCB_COMPONENT_SERVER_URL` | `gcb_frontend_url` |
| Render secret | `GCB_RENDER_SECRET` | `gcb_render_secret` |
| Clear the front end's cache on save | `GCB_REVALIDATE_ENABLED` | none |
| Revalidation endpoint | `GCB_REVALIDATE_URL` | none |
| Revalidation secret | `GCB_REVALIDATE_SECRET` | none |
| Google Maps API key | `GCB_GOOGLE_MAPS_API_KEY` | `gcblite_google_maps_api_key` |

The older `GCBLITE_…` constant names still work. A setting that a constant or filter decides is shown read-only on the settings page, marked "Set in wp-config.php" or "Set in code", and a key or secret set that way is never sent to the browser. Keeping secrets in `wp-config.php` means they never live in the database.

Turning *This site uses a separate front end* off stops WordPress using the URL and secrets saved on the settings page, without deleting them. It does not switch off a URL that comes from the constant or the filter.

### The render cache

WordPress caches each block's HTML from your front end. Three things bypass that cache, any one of them is enough:

- `WP_DEBUG` is on,
- *Disable render cache* is on in the settings (the whole site),
- `?gcblite_no_cache=1` on the address, for one request, for someone signed in who can edit posts.

Bypassing affects reads only: saving a post still adds its blocks to the cache.

## The route your frontend serves

For a block with no `render.php`, WordPress asks your frontend for the block's HTML and puts the answer into the block editor preview:

```
GET {frontend}/wordpress/render/{slug}?attrs={the block's attributes, as JSON}
```

`{slug}` is the block's name without `gcb/`. Answer with the block's markup inside a `<wp-block-wrapper data-block-name="{slug}" data-cache-timestamp="{time}">` element. WordPress keeps what is inside the wrapper and drops the rest of the page; a response without the wrapper is treated as a failure, and one without the timestamp is shown but not cached.

Set a shared secret (`GCB_RENDER_SECRET` in `wp-config.php`, or *Render secret* in the settings) and WordPress sends it with every request in the `x-gcblite-render-secret` header. Refuse requests that do not carry it.

## Pattern 1 — Vercel + WP-on-anything

- WP at `wp.yoursite.com` (managed host).
- Next.js at `yoursite.com` (Vercel).
- One DNS record points at each.

Editors log into WP at `wp.yoursite.com/wp-admin`. Public visitors land on the Vercel-hosted Next.js site, which fetches content from the WP REST API. No proxy, no rewrites, no shared infrastructure between the two.

> Make sure WP's REST endpoints are reachable from Vercel (firewall allowlist if your host has one). Editor preview also needs Vercel to be reachable from WP's server (PHP-to-Node round trip).

## Pattern 2 — Shared origin via reverse proxy

Put WP under `yoursite.com/wp/` and the Next.js app at `yoursite.com/`. Easier for the WP admin (same-origin cookies, no CORS), at the cost of host coupling.

## Caching strategy

- `getPageBySlug / getPostBySlug / getCptCollection` use `revalidate: 30` by default. Tune per call.
- `getBlockDefaults` uses `revalidate: 300` (schemas barely change).
- The three helpers above come with gcb-next-starter; set the same values on your own `fetch` calls if you write your own.

## Revalidate on save

GCB can tell your frontend to refresh a page the moment it is published or updated, so visitors don't wait for a cache to run out. Set it up in *Settings → Gutenberg Control Blocks*, or in `wp-config.php`:

```php
define('GCB_REVALIDATE_SECRET',  'long-random-string');
define('GCB_REVALIDATE_URL',     'https://yoursite.com/api/revalidate');
define('GCB_REVALIDATE_ENABLED', true);
```

Only the secret is required. Without a URL, GCB calls `/api/revalidate` on your frontend URL. Without the enabled switch, it is on as soon as there is a frontend URL and a secret; set it to `false` to turn it off.

When a published post is saved, WordPress sends a `POST` to that URL with the JSON body `{ "paths": ["/", "/about"] }` and the secret in the `x-gcblite-revalidate-secret` header. Your route checks the secret and revalidates each path. WordPress does not wait for the answer, so saving stays fast.

The paths are `/` and the post's own address, without a trailing slash. Change them with the `gcb_revalidate_paths` filter:

```php
add_filter('gcb_revalidate_paths', function ($paths, $post) {
    if ($post->post_type === 'project') {
        $paths[] = '/work/';
    }
    return $paths;
}, 10, 2);
```

## SSRF posture

The plugin's render endpoints proxy POST requests to your configured component server URL. Treat this as one trusted relationship: only the URL the admin configured is callable. If you fork the plugin to add multi-tenancy or accept the URL from request input, pin allowed hosts and block private/loopback ranges.
