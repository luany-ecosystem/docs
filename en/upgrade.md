# Upgrading to 2.0

How to move a project from Luany 1.x to 2.0. The database, the views, the routes and the configuration keep working. What changes is how a model starts a query, and the project files that the framework now replaces.

> **Warning** A project written in Portuguese stays on 1.x: `luany/pt`, `luany/lphp`, `luany/starter` 1.x, or views with `@se` and `@paracada`. Keep `luany/cli` on 1.x too: `composer global require "luany/cli:^1.26"`. In VS Code, stay on version 1.4.0 of the extension and turn off its **Auto Update**: 2.0 has no snippets nor indentation for `@se`, and does not know `.lphp` files.

## Before you start

Commit your work, so that every step can be undone. Then update to the last 1.x versions and check that the tests pass:

```bash
composer update "luany/*"
vendor/bin/phpunit
```

**Look for template directives in Portuguese.** In 2.0 they are plain text: the page shows `@se(...)` and everything inside it, to everyone, and `luany view:check` does not report it.

```bash
grep -rnE "@(fim|se\b|sen|sevazio|secao|seccao|seção|secção|exceto|definido|vazio|para|listar|enquanto|estende|exibir|incluir|componente|metodo|método|autenticado|visitante|classe)" views
```

If anything appears, use the English names (`@if`, `@foreach`…) before you update.

## 1. Update the packages

In `composer.json`, ask for version 2 of the framework and the database:

```json
"require": {
    "luany/framework": "^2.0",
    "luany/database": "^2.0"
}
```

```bash
composer update "luany/*" --with-all-dependencies
composer global require "luany/cli:^2.0"
```

`luany/lte` goes to 2.0 with the framework. `luany/core` stays on 1.x.

The files of a 1.x project (`bootstrap/app.php`, `public/index.php`, `app/Http/Kernel.php`) still work. You can stop after step 2 and move to the new structure later.

## 2. Change the queries

`where()`, `firstWhere()`, `count()`, `withTrashed()` and `onlyTrashed()` of a model used to take SQL. Now they [start a query](models.md):

| 1.x | 2.0 |
|---|---|
| `User::where('active = ?', [1])` | `User::where('active', 1)->get()` |
| `User::where($sql, $bindings)` | `User::whereRaw($sql, $bindings)->get()` |
| `User::firstWhere('email = ?', [$email])` | `User::firstWhere('email', $email)` |
| `User::count('active = ?', [1])` | `User::where('active', 1)->count()` |
| `Post::withTrashed('title DESC')` | `Post::withTrashed()->orderByDesc('title')->get()` |

Find them with:

```bash
grep -rnE "::(where|firstWhere|count|withTrashed|onlyTrashed)\(" app routes database tests
```

The old forms with SQL throw an exception that says what to write.

> **Warning** `if (Post::onlyTrashed())` and `empty(Post::withTrashed())` do not throw. A query is an object, so the first is now always true and the second always false. Write `Post::onlyTrashed()->exists()`.

## 3. Move to the new structure

This step is optional. The framework now does what four files of the project did:

| File of 1.x | In 2.0 |
|---|---|
| `app/Http/Kernel.php` | the `middleware` list in `bootstrap/app.php` |
| `app/Http/Middleware/CsrfMiddleware.php` | `Luany\Framework\Http\Middleware\CsrfMiddleware` |
| `app/Exceptions/Handler.php` | the views in `views/errors/` |
| `app/Providers/DatabaseServiceProvider.php` | connected by `Application::create()` |

**`bootstrap/app.php`** becomes one call. List your own providers and global middleware, in the order they had:

```php
<?php

require dirname(__DIR__) . '/vendor/autoload.php';

use Luany\Framework\Application;
use Luany\Framework\Http\Middleware\CsrfMiddleware;
use Luany\Framework\Http\Middleware\LiveReloadMiddleware;

return Application::create(
    basePath: dirname(__DIR__),
    providers: [
        App\Providers\AppServiceProvider::class,
    ],
    middleware: [
        LiveReloadMiddleware::class,
        CsrfMiddleware::class,
    ],
);
```

**`public/index.php`** becomes one line:

```php
<?php

(require dirname(__DIR__) . '/bootstrap/app.php')->run();
```

**Check the four files before you delete them.** If you changed one, keep what you added:

- Addresses without CSRF protection: `new CsrfMiddleware(except: ['/webhooks/*'])` in the list.
- Middleware that you added to the Kernel, such as a login check: put them in the `middleware:` list, in the same order. Then you can delete the class.
- A Handler with code of your own: keep the class and pass it, `handler: App\Exceptions\Handler::class`.
- A Kernel that changes something besides the list: keep the class and pass it, `kernel: App\Http\Kernel::class`, **without `middleware:`**. In the class, use the `CsrfMiddleware` of the framework, or keep the file of yours.

> **Warning** `middleware:` replaces the list of the Kernel. If you pass both, the middleware that are only in the Kernel stop running, without any error: a page behind a login check would open to everyone.

**Middleware and form requests** move to `app/Middleware/` and `app/Requests/`, where `luany make:middleware` and `luany make:request` now write. Move the files, then change `App\Http\Middleware` to `App\Middleware` and `App\Http\Requests` to `App\Requests` everywhere. Classes left in `app/Http/` keep working.

**Error pages:** `views/errors/404.lte` and `500.lte` work as before. Add [`views/errors/error.lte`](errors.md) for all the others, such as an expired form.

At the end:

```bash
composer dump-autoload
```

## 4. Check what behaves differently

- **An expired form** that uses the CSRF middleware of the framework answers 419, not 403.
- **A Kernel without a `$middleware` list** now has CSRF protection. A form without `@csrf`, or an API that receives `POST` without a token, gets 419. A Kernel with its own list keeps it.
- **A Kernel of your own** can no longer call `registerDefault()` or `isDebug()`. Bind services in a [provider](providers.md).
- **Validation rules in Portuguese** (`obrigatorio`, `texto`) throw an exception. Use `required`, `string`.
- **Messages in Portuguese** no longer come with the framework. For a site in another language, put the `validation.*` and `http.*` keys in [`lang/{locale}.php`](localization.md).
- **Dates in Portuguese** with `format_date()` need the `intl` extension of PHP. Without it they are in English.
- **`LUANY_SYNTAX` and `LUANY_DEV_LANGUAGE`** in `.env`, and `syntax` and `dev_language` in `config/app.php`, do nothing. Delete them.
- **Scripts that read `luany … --json`:** the format is now `luany.cli/2`.

## 5. Confirm

```bash
luany optimize:clear
luany doctor
luany view:check
vendor/bin/phpunit
```

Then open the application, submit a form and log in. If the project has an `AGENTS.md`, run `luany ai:context` to update it.

In production, run `luany optimize` again after you deploy, and restart the workers if you use [worker mode](worker-mode.md) or the [queue](queue.md).
