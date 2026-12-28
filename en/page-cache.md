# Page Cache

Mark a route with `->cache()` and its page is stored the first time it is rendered, then served from the cache until the data it shows changes. There are no cache keys to manage: the framework knows what each page read from the database, and a write forgets exactly the pages it affects. Available since framework 1.17 (with core 1.5 and database 1.12).

> **Warning** Use framework 1.18 or later. In 1.17, a cached page skipped the middleware of its route (API keys, rate limits), and one visitor's CSRF token could reach another. If you cannot update yet, set `PAGE_CACHE=false`.

```php
Route::get('/products/{id}', [ProductController::class, 'show'])->cache(ttl: 3600);
```

## Why

A page served from the cache skips the controller, the queries and the template. How much that saves depends on what the page costs to render:

| Page | Rendered | From the cache | |
|---|---:|---:|---:|
| A listing with 3 indexed queries | 129–216 µs | 30–46 µs | 4–5× |
| The same with a form (its CSRF token opens the visitor's session) | 278–568 µs | 106–200 µs | about 2.7× |
| 20 rows from one query, no layout | 66–130 µs | 30–45 µs | 2–3× |

Those are times inside the application. Over HTTP the listing served 2.4–3.2× more requests per second in classic mode, and 1.1–1.3× more in [worker mode](worker-mode.md), where rendering it is already fast. Measured with [`bin/page-cache.sh`](https://github.com/luany-ecosystem/luany-benchmarks#page-cache) on a laptop: compare the ratios, not the absolute times.

Pages with many or slow queries, relations or heavy templates gain the most. If one slow query is the problem, add its index first.

Projects created with skeleton 1.9 or starter 1.2 and earlier have a CSRF token in the layout (`<meta name="csrf-token">`). If your JavaScript does not read it, remove that line and pages are served without a session (see [CSRF](csrf.md#javascript-requests)).

## Turning it on

The cache is on by default; only routes marked `->cache()` use it. Routes without it pay nothing.

```php
Route::get('/', [HomeController::class, 'index'])->cache(ttl: 600);
Route::get('/products', [ProductController::class, 'index'])->cache(ttl: 600);
Route::get('/menu', [MenuController::class, 'show'])->cache(ttl: 600, tags: ['menu']);
```

- **`ttl`** (seconds, required, at least 1) is a safety net. Pages are normally forgotten long before it, when their data changes.
- **`vary`** keeps one page for each value of a cookie or header the page uses (see [Pages that depend on the visitor](#pages-that-depend-on-the-visitor)).
- **`tags`** are tags of your own, for data the database cannot see (see [Data the cache cannot see](#data-the-cache-cannot-see)).

The settings survive `luany route:cache` and `luany optimize`. In Portuguese ([luany/pt](portuguese.md)): `Rota::get(...)->cache(3600)` or `->cache(ttl: 600, etiquetas: ['menu'], variar: ['cookie:moeda'])`.

Middleware runs on every request, cached or not. The cache only replaces the route's action (the controller, its queries and the template).

The application's `connection` (luany/database 1.12 or later) is observed automatically. Without luany/database, pages are only forgotten by their TTL, their own tags and the commands below.

## What is stored

A page is stored only when nothing makes it personal:

| Condition | Why |
|---|---|
| `GET` | other methods change things; `HEAD` is answered from the stored page |
| Status 200 | errors and redirects are not pages to share |
| No cookie set by the response | a cookie is meant for one visitor |
| Nothing written to the database during the request | the page is the result of an action |
| No `Authorization` header | API clients see their own data |
| The visitor's session holds nothing but the CSRF token | see below |
| The action reads no cookie, header or address of the visitor, nor an attribute set by middleware that read one, except those named in `vary` | the page could depend on it |

Pages vary by scheme, host, path, query string, locale (the [Localization](localization.md) rules: the `app_locale` cookie, then `Accept-Language`) and HTML vs JSON (`Accept: application/json`).

### Pages that depend on the visitor

A page whose action reads `$request->cookie()`, `$request->header()` or `$request->ip()` is not stored, because the next visitor may have another value. Name the ones it depends on, and one page is kept for each value:

```php
Route::get('/prices', [PriceController::class, 'index'])
    ->cache(ttl: 600, vary: ['cookie:currency', 'header:X-Country']);
```

The same goes for middleware. When it reads a cookie, a header or the address, and the action uses a request attribute, the page is not stored: the attribute may come from what was read. Name the attribute, or the cookie it comes from:

```php
// The middleware does $request->setAttribute('currency', $request->cookie('currency', 'EUR'));
Route::get('/prices', [PriceController::class, 'index'])
    ->middleware(CurrencyMiddleware::class)
    ->cache(ttl: 600, vary: ['attribute:currency']);
```

> **Warning** Two things are not noticed, and the page is stored as if it were the same for everyone:
> - reading `$_COOKIE` or `$_SERVER` directly;
> - middleware that passes on what it read in another way: `config()`, a service of the container, a value shared with the views.
>
> Name the cookie or header in `vary`, or do not cache the page.

### Visitors with a session

Signed-in visitors, and visitors with flash messages, old form input, a cart or anything else in their session, always get a freshly rendered page. A visitor whose session holds only the CSRF token gets the shared page, so a visitor who was shown a form once still benefits from the cache.

### CSRF tokens

Pages may contain forms. While a page is being stored, `csrf_token()` and `csrf_field()` return a placeholder, random for each page, and touch no session. Every response, the one that stores the page and each one served from it, carries the visitor's own token in its place. A visitor without a session gets one, exactly as if the page had been rendered.

## How pages are forgotten

Every statement the application's connection runs is analysed: the ORM, the query builder and raw `query()` / `statement()` calls alike.

- A page remembers what it read:
  - whole tables (listings);
  - rows read by key (`find()`, `where('id', …)`, `id IN (…)`, `belongsTo` relations);
  - for any other condition, the whole table.
- A write forgets what it changed:
  - **creating** a product forgets the listings that show products, not each product's page;
  - **updating or deleting** product 1 forgets `/products/1` and the listings, not `/products/2`;
  - an **update or delete that is not by key** (`where('category_id', 3)->update(...)`) forgets every page that read products.
- **Transactions**: writes count once the outermost transaction commits; a rollback changes nothing.
- **Other processes**: a queue worker, a cron job or another PHP-FPM worker forgets the same pages, because the cache lives in files they all share.
- **Writes during a render**: if the data changes while a page is being rendered, that page is never served. It remembers the versions its data had *before* it read them.

Statements the analysis cannot follow (DDL, `CALL`, `MERGE`, writing CTEs) forget every page.

A test runs 10 000 random operations (views, ORM and query-builder writes, raw SQL, committed and rolled-back transactions, writes from another connection) and compares every page served with the database.

## Data the cache cannot see

Writes that do not go through the application's connection are invisible: a PDO you created yourself, another application writing to the same database, files, external APIs. For those:

- give the route tags of your own, and forget them when the data changes:

  ```php
  Route::get('/weather', [WeatherController::class, 'show'])->cache(ttl: 300, tags: ['weather']);

  // after fetching a new forecast
  page_cache()?->forget('weather');
  ```

- or forget everything: `page_cache()?->flush()`;
- and choose a TTL that is acceptable if both are forgotten.

`page_cache()` returns `null` when the cache is turned off.

## Commands that forget everything

luany/cli 1.19 and later forget every cached page after commands that change data or code outside the application:

| Command | Why |
|---|---|
| `luany migrate`, `migrate:rollback`, `migrate:fresh` | the schema and data changed |
| `luany db:seed` | seeders write through the CLI's own connection |
| `luany optimize` | run on every deploy: code and templates changed |
| `luany cache:clear` | clears compiled views and cached pages |

They write a new token to the cache's `epoch` file; every running process (classic or [worker](worker-mode.md)) stops serving the old pages at once. Writing any new content to that file from your own scripts does the same.

## Debugging

With `APP_DEBUG=true`, pages are checked but always rendered: templates change without changing data. The response says what production would do:

| Header | Meaning |
|---|---|
| `X-Luany-Cache: miss` | the page was rendered and stored |
| `X-Luany-Cache: hit (rendered anyway: debug mode)` | a valid stored page exists |
| `X-Luany-Cache: bypass` with `X-Luany-Cache-Reason` | not stored, and why: `status 404`, `sets a cookie`, `session holds data`, `wrote to the database`, `authorization header`, `reads cookie:currency`… |
| `X-Luany-Cache-Tags` | what the page depends on, e.g. `row:products:1, table:categories` |

```bash
curl -sI http://localhost:8000/products/1 | grep -i x-luany
```

## Settings

| `.env` | `config/cache.php` | Default | |
|---|---|---|---|
| `PAGE_CACHE` | `pages.enabled` | `true` | `false` turns the cache off |
| `PAGE_CACHE_PATH` | `pages.path` | `storage/cache/pages` | relative to the project, or absolute |
| `PAGE_CACHE_MAX_MB` | `pages.max_mb` | `256` | expired pages, then the oldest, are pruned above it |

In [worker mode](worker-mode.md), page bodies are also kept in memory (256 per process); whether they are still valid is always checked against the files.

If the directory cannot be written, the application goes on without the cache and the error is logged once. The CLI and the web server often run as different users: both must be able to write to it.

## Several servers

Every server must see the same cache directory, or a write handled by one server cannot forget the pages stored by another. Put `PAGE_CACHE_PATH` on storage the servers share, or turn the cache off (`PAGE_CACHE=false`) and cache at your CDN or proxy instead.

## Limits

- **Personal pages are not cached.** There is no per-user variant yet.
- **The analysis is SQL-based.** It is conservative: when in doubt, it forgets more than needed. Data written outside the application's connection needs your own tags, a flush or the TTL.
- **A first visit still creates a session** when the page has a CSRF token, as it would without the cache.
