# Page Cache

Mark a route with `->cache()` and its page is stored the first time it is rendered, then served from the cache until the data it shows changes. There are no cache keys to manage: the framework knows what each page read from the database, and a write forgets exactly the pages it affects. Available since framework 1.17 (with core 1.5 and database 1.12).

```php
Route::get('/products/{id}', [ProductController::class, 'show'])->cache(ttl: 3600);
```

## Why

A page served from the cache skips the controller, the queries and the template. In the application it costs about 20 µs, or about 100 µs when the page contains a CSRF token, because the visitor's session has to be opened:

| Page (in-process, p50) | Rendered | From the cache | |
|---|---:|---:|---:|
| A listing with 3 queries, with a CSRF token in the layout | 3.0 ms | 100 µs | about 30× |
| The same listing without the token | 2.8 ms | 20 µs | about 140× |
| 20 rows from one query, no layout | 130 µs | 18 µs | about 6–7× |

Measured with [`bin/page-cache.sh`](https://github.com/luany-ecosystem/luany-benchmarks) on a laptop: compare the ratios, not the absolute times. Projects created with skeleton 1.9 or starter 1.2 and earlier have a token in the layout (`<meta name="csrf-token">`); if your JavaScript does not read it, remove that line and pages are served without a session (see [CSRF](csrf.md#javascript-requests)).

The cheaper the page is to render, the smaller the gain. Pages with several queries, relations or heavy templates gain the most.

## Turning it on

The cache is on by default; only routes marked `->cache()` use it. Routes without it pay nothing.

```php
Route::get('/', [HomeController::class, 'index'])->cache(ttl: 600);
Route::get('/products', [ProductController::class, 'index'])->cache(ttl: 600);
Route::get('/menu', [MenuController::class, 'show'])->cache(ttl: 600, tags: ['menu']);
```

- **`ttl`** (seconds, required, at least 1) is a safety net. Pages are normally forgotten long before it, when their data changes.
- **`tags`** are tags of your own, for data the database cannot see (see [Data the cache cannot see](#data-the-cache-cannot-see)).

The settings survive `luany route:cache` and `luany optimize`. In Portuguese ([luany/pt](portuguese.md)): `Rota::get(...)->cache(3600)` or `->cache(ttl: 600, etiquetas: ['menu'])`.

The application's `connection` (luany/database 1.12 or later) is observed automatically. Without luany/database, pages are only forgotten by their TTL, their own tags and the commands below.

## What is stored

A page is stored only when nothing makes it personal:

| Condition | Why |
|---|---|
| `GET` or `HEAD` | other methods change things |
| Status 200 | errors and redirects are not pages to share |
| No cookie set by the response | a cookie is meant for one visitor |
| Nothing written to the database during the request | the page is the result of an action |
| No `Authorization` header | API clients see their own data |
| The visitor's session holds nothing but the CSRF token | see below |

Pages vary by scheme, host, path, query string, locale (the [Localization](localization.md) rules: the `app_locale` cookie, then `Accept-Language`) and HTML vs JSON (`Accept: application/json`). `HEAD` is served from the `GET` page, without the body.

### Visitors with a session

Signed-in visitors, and visitors with flash messages, old form input, a cart or anything else in their session, always get a freshly rendered page. A visitor whose session holds only the CSRF token gets the shared page, so a visitor who was shown a form once still benefits from the cache.

### CSRF tokens

Pages may contain forms. While a page is being stored, `csrf_token()` and `csrf_field()` return a placeholder and touch no session. Every response, the one that stores the page and each one served from it, carries the visitor's own token in its place. A visitor without a session gets one, exactly as if the page had been rendered.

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
| `X-Luany-Cache: bypass` with `X-Luany-Cache-Reason` | not stored, and why: `status 404`, `sets a cookie`, `session holds data`, `wrote to the database`, `authorization header`… |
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

## Several servers

Every server must see the same cache directory, or a write handled by one server cannot forget the pages stored by another. Put `PAGE_CACHE_PATH` on storage the servers share, or turn the cache off (`PAGE_CACHE=false`) and cache at your CDN or proxy instead.

## Limits

- **Personal pages are not cached.** There is no per-user variant yet.
- **The analysis is SQL-based.** It is conservative: when in doubt, it forgets more than needed. Data written outside the application's connection needs your own tags, a flush or the TTL.
- **A first visit still creates a session** when the page has a CSRF token, as it would without the cache.
