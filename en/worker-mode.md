# Worker Mode

In worker mode the application boots once per process and serves request after request from memory, instead of booting on every request. Luany supports it on [FrankenPHP](https://frankenphp.dev) since framework 1.16, and comes with a test that proves nothing from one visitor reaches the next.

## Why

A classic PHP request loads Composer, reads the configuration, registers the routes and builds the services, and then throws all of it away. In worker mode that work happens once.

On the [public benchmark](https://github.com/luany-ecosystem/luany-benchmarks) (requests per second, same machine):

| Luany | `/json` | `/db` | `/view` |
|---|---:|---:|---:|
| 1.14, classic | 961 | 729 | 596 |
| 1.15, classic with `luany optimize` | 2 806 | 1 271 | 1 303 |
| 1.16, worker mode | 5 249 | 3 868 | 2 758 |

## Turning it on

The front controller of the skeleton and the starter (`public/index.php`, 1.16 and later) already has the worker branch:

```php
use Luany\Framework\Http\Worker;

$app = require dirname(__DIR__) . '/bootstrap/app.php';

if (class_exists(Worker::class) && Worker::active()) {
    Worker::run($app);
    return;
}

// … the classic path, unchanged
```

`Worker::active()` is true only when FrankenPHP runs the script as a worker, so the same file keeps working under php-fpm, Apache and `luany serve`. Projects created before 1.16 can copy this block.

### In development

```bash
luany serve --worker
```

It runs FrankenPHP in worker mode and restarts the workers when a file in `app/`, `bootstrap/`, `config/`, `routes/` or `lang/`, `.env` or `composer.lock` changes, so saving a file is enough. Templates need no restart: LTE recompiles a view when its source changes. Use luany/cli 1.18.1 or later: 1.18.0 also watched the compiled templates in `storage/`, so every new page restarted the workers. It needs the `frankenphp` binary on `PATH` (`curl https://frankenphp.dev/install.sh | sh`), or its path in `FRANKENPHP_BINARY`.

### In production

Point FrankenPHP's worker at `public/index.php`. With the official image:

```caddyfile
{
    frankenphp {
        worker /app/public/index.php
    }
}

:80 {
    root * /app/public
    php_server
}
```

The worker must be `public/index.php` itself: `php_server` sends every request to that file.

Run `luany optimize` on deploy as usual, then restart FrankenPHP so the workers load the new code: they keep the old code in memory until they restart.

### Limits

| Variable | Default | Effect |
|---|---|---|
| `LUANY_WORKER_MAX_REQUESTS` | `1000` | The worker exits after this many requests and FrankenPHP starts a new one. |
| `LUANY_WORKER_MAX_MEMORY` | `128` | Same, when memory passes this many megabytes. |

These limits keep a slow leak in application code from growing forever.

## What is reset after every request

After the response is sent, `Kernel::terminate()` closes the session and runs the [after-response jobs](request-lifecycle.md#6-sending-and-terminating). Then `Kernel::reset()` cleans up:

- **`scoped()` services are forgotten**: `auth` is scoped, so the logged-in user is looked up again for every request.
- **Services implementing `ResetsAfterRequest` are reset.** The session is closed and its id cleared; the translator goes back to the configured locale.
- **The template stacks are emptied**: sections, `@push` and components.
- **After-response jobs that did not run are dropped.**
- **An open database transaction is rolled back and logged.** With luany/database 1.11, a connection the server closed while idle is reopened on the next query.

What stays in memory, as intended: the configuration, the routes, the compiled templates, the database connection and the services that do not depend on the visitor.

## Your own code

Most code needs nothing. Watch out for state that belongs to one visitor but lives longer than the request.

**Container services that remember the visitor**: register them with `scoped()` instead of `singleton()`:

```php
$app->scoped(Cart::class, fn ($app) => new Cart($app->make('session')));
```

**Services you want to keep but clean up**: implement `ResetsAfterRequest`:

```php
use Luany\Framework\Contracts\ResetsAfterRequest;

class CurrentTenant implements ResetsAfterRequest
{
    private ?int $id = null;

    public function resetAfterRequest(): void
    {
        $this->id = null;
    }
}
```

**Static properties and other state**: reset them with a callback:

```php
$app->resetting(fn () => ReportFilters::clear());
```

## Proving it: StateLeakDetector

Nobody remembers every static property. `StateLeakDetector` checks for you. It boots the application once and plays your scenario three times: a warm-up, then different data, then the first data again. After each round it takes a fingerprint of:

- every static property and static variable of the `Luany\` and `App\` classes;
- every service the container built, walked property by property;
- PHP's session state.

Configuration, routes and caches come out the same after the second and the third round. Anything that still depends on the previous visitor does not, and the test fails with its exact path:

```
State leaked between requests: after Kernel::reset() these still depended on the previous visitor.
  - container[cart] ->items[0]: 'bob-item' ≠ 'alice-item'
```

Values under keys that look secret (`password`, `token`, `secret`…) are compared but never printed.

The skeleton and the starter ship such a test in `tests/Feature/WorkerModeTest.php`. Each visitor keeps their own session cookie, like a browser. A request can be a closure when it needs the visitor's CSRF token:

```php
use Luany\Core\Http\Request;
use Luany\Core\Http\Response;
use Luany\Framework\Testing\AssertsNoStateLeaks;
use Luany\Framework\Testing\Visit;
use PHPUnit\Framework\Attributes\PreserveGlobalState;
use PHPUnit\Framework\Attributes\RunInSeparateProcess;

class WorkerModeTest extends TestCase
{
    use AssertsNoStateLeaks;

    #[RunInSeparateProcess]
    #[PreserveGlobalState(false)]
    public function test_no_state_leaks_between_visitors(): void
    {
        $app = require dirname(__DIR__, 2) . '/bootstrap/app.php';

        $this->assertNoStateLeaks($app, function (int $round): array {
            $email = $round === 1 ? 'ana@example.com' : 'bruno@example.com';

            return [
                Visit::as('member', new Request('GET', '/login')),
                Visit::as('member', fn () => new Request('POST', '/login', body: [
                    '_token' => csrf_token(), 'email' => $email, 'password' => 'secret123',
                ])),
                Visit::as('guest', new Request('GET', '/dashboard'),
                    fn (Response $r) => $this->assertSame('/login', $r->getHeaders()['Location'] ?? null)),
            ];
        });
    }
}
```

Run it in a separate process, because it uses PHP's native sessions. State that is meant to live for the whole process, such as a cache you fill on purpose, goes in the `ignore` argument:

```php
$this->assertNoStateLeaks($app, $scenario, ignore: ['App\Support\Prices::$table']);
```
