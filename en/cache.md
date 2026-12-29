# Data Cache

`cache()` keeps values between requests: the result of a slow calculation, the answer of an external API. Available since framework 1.19. To keep whole pages, use the [page cache](page-cache.md).

```php
$rates = cache()->remember('rates', 3600, fn () => $api->rates());
```

The first call runs the function and stores the result. For the next hour, every request gets the stored value.

## Values that follow the database

With `watch: true`, the value is also forgotten when the data it was calculated from changes:

```php
$total = cache()->remember('orders.total', 3600, fn () => Order::query()->where('paid', 1)->count(), watch: true);
```

There is nothing to forget by hand. The framework sees which rows and tables the function read, and a write to one of them through the application forgets the value, in every process. The rules are those of the [page cache](page-cache.md#how-pages-are-forgotten).

Nothing is stored, and the function runs each time, where the reads cannot be watched: inside a transaction, with `PAGE_CACHE=false`, or with a PDO connection of your own.

## Methods

| Method | Effect |
| --- | --- |
| `remember($key, $ttl, $callback, watch: false)` | The stored value, or the result of the function, which is then stored. |
| `get($key, $default = null)` | The value, or the default. |
| `has($key)` | Whether there is a value. A stored `null` counts. |
| `put($key, $value, $ttl = null)` | Store. |
| `add($key, $value, $ttl = null)` | Store only if there is no value. Returns whether it did. |
| `pull($key, $default = null)` | The value, which is then forgotten. |
| `forget($key)` | Forget one value. |
| `increment($key, $by = 1, $ttl = null)` / `decrement(…)` | Add to an integer and return it. Simultaneous requests all count. The `$ttl` is for a number that starts now. |
| `flush()` | Forget every value, lock and stored page. |

`$ttl` is a number of seconds or a `DateInterval`. `null` keeps the value until it is forgotten.

Values can be anything `serialize()` accepts: numbers, strings, arrays, enums and most objects. Closures and connections are refused.

> **Warning** Values are shared by every visitor. When a value belongs to one user, put the user in the key: `"cart.{$userId}"`. Do not store HTML with a form in it: its CSRF token is one visitor's.

## Locks

A lock lets one process at a time do something, such as an import started twice:

```php
$lock = cache()->lock('import', seconds: 300);

if ($lock->acquire()) {
    try {
        $importer->run();
    } finally {
        $lock->release();
    }
}
```

- `acquire(wait: 5)` keeps trying for up to 5 seconds.
- The lock frees itself after `seconds`, in case the process stops. Give more time than the work can take.
- `release()` never frees a lock that has passed to another process.

## With the page cache

A page stored with `->cache()` that used a value is forgotten when the value changes, and does not outlive it. The exception is the result of `increment()` and `decrement()`: a page that shows it keeps the old number. Read it with `get()` if the page must follow it.

## Settings

| `.env` | `config/cache.php` | Default | |
| --- | --- | --- | --- |
| `CACHE_STORE` | `default` | `file` | `file`, or `array` (in memory, for tests) |
| `CACHE_PATH` | `data.path` | `storage/cache/data` | relative to the project, or absolute |

`luany cache:clear` forgets the values in `CACHE_PATH`, or in `storage/cache/data` (cli 1.21). It does not read `data.path` from `config/cache.php` nor know a store of your own: use `cache()->flush()` for those.

Tests that extend [`Testing\TestCase`](testing.md) start with an empty cache.

If the directory cannot be written, the error is logged once and the cache behaves as empty. `increment()` and locks throw instead, because they have no answer to give.

### Another store

Files are shared by every process of one server. With several servers, or to use Redis, implement `Luany\Framework\Cache\Store` (five methods) and bind it in a provider:

```php
$app->singleton('cache.store', fn () => new RedisStore($redis));
```

## PSR-16

`cache()` implements `Psr\SimpleCache\CacheInterface`, and the container gives it to any class that asks for the interface. Unlike the standard, it accepts any character in a key.
