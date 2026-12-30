# Error Handling

Every exception thrown while handling a request is caught by the Kernel and turned into a response. Expected HTTP outcomes (404, 403, 422…) get the right status; unexpected errors are logged and shown as a 500 page — or as a detailed debug page in development.

## How exceptions become responses

| Exception | JSON client | Browser |
| --- | --- | --- |
| `ValidationException` | 422 `{"message", "errors"}` | Redirect back, errors flashed — see [Validation](validation.md) |
| `HttpException` (`abort()`) | `{"message": "…"}` with its status and headers | Rendered by the Handler |
| No route matched | 404 `{"message": "Not Found"}` | Rendered by the Handler |
| Wrong method | 405 with `Allow` header | Rendered by the Handler |
| `ModelNotFoundException` (`findOrFail()`, `firstOrFail()`) | 404 `{"message": "Not Found"}` | 404, rendered by the Handler |
| Anything else | Reported, then `Handler::renderJson()` | Reported, then `Handler::render()` |

A "JSON client" is a request whose `Accept` header contains `application/json`, or an AJAX request (`X-Requested-With: XMLHttpRequest`).

## Aborting a request

`abort()` stops the request with an HTTP error from anywhere in your code:

```php
abort(404);
abort(403, 'You cannot edit this post.');
abort(429, 'Slow down.', ['Retry-After' => '60']);
```

It throws `Luany\Framework\Exceptions\HttpException`; you can also throw it directly:

```php
use Luany\Framework\Exceptions\HttpException;

throw new HttpException(409, 'This slug is already taken.');
```

Without a message, a standard reason is used: `Bad Request`, `Unauthorized`, `Forbidden`, `Not Found`, `Method Not Allowed`, `Unprocessable Content`, `Too Many Requests`, `Internal Server Error`, or `HTTP Error` for other codes. Messages are HTML-escaped when rendered, so they may safely contain user input.

## The exception handler

`Luany\Framework\Exceptions\Handler` turns exceptions into pages and log entries. Your views are its pages, so most applications need no handler of their own.

For each exception the Kernel calls `report()`, then `render()` — or [`renderJson()`](#json-apis) when the request expects JSON.

### Rendering

An error page is a view. The first one that exists is used:

1. `views/errors/{status}.lte`, such as `403.lte` or `419.lte` (expired form);
2. `views/errors/500.lte`, for any other 5xx;
3. `views/errors/error.lte`, for any status.

The skeleton has `404.lte`, `500.lte` and `error.lte`, which extend the main layout. Edit them freely. They get two variables:

| Variable | Value |
| --- | --- |
| `$status` | `403` |
| `$message` | The text given to `abort()`, or the standard reason. For a 5xx it is always "Server Error", so internal details never reach the page |

Without a view, the page is `<h1>404 — Not Found</h1>`. With `APP_DEBUG=true` a 5xx shows the debug page: exception class, message, file, line, request and stack trace. If an error view itself fails, the minimal page is shown and the failure is logged.

The texts follow the language of the visitor (framework 1.23): with `APP_LOCALE=pt`, a 404 says "Página não encontrada". See [Error texts](localization.md#error-texts). JSON responses keep the English text.

### A handler of your own

To answer some exceptions in another way, extend the class and pass it in `bootstrap/app.php`: `Application::create(…, handler: App\Exceptions\Handler::class)`.

```php
namespace App\Exceptions;

class Handler extends \Luany\Framework\Exceptions\Handler
{
    public function render(\Throwable $e): Response
    {
        return $e instanceof PaymentDeclinedException
            ? redirect('/checkout')
            : parent::render($e);
    }
}
```

| Helper method | Returns |
| --- | --- |
| `statusCodeFor($e)` | `HttpException` status, 422 for validation, 404 / 405 for routing, 404 for `ModelNotFoundException`, otherwise 500 |
| `headersFor($e)` | `Allow` for 405, the `HttpException` headers, otherwise `[]` |

> **Warning** Never enable `APP_DEBUG` in production. The debug page reveals file paths, the exception message and the stack trace.

### Reporting

`report()` logs the exception through the [logger](logging.md) at `error` level, with the exception (and its trace) in the context. Exceptions whose class is listed in `$dontReport` are skipped. The framework's default list is:

```php
protected array $dontReport = [
    \Luany\Framework\Exceptions\HttpException::class,
    \Luany\Framework\Exceptions\ValidationException::class,
    \Luany\Core\Exceptions\RouteNotFoundException::class,
    \Luany\Core\Exceptions\MethodNotAllowedException::class,
];
```

luany/database's `ModelNotFoundException` is never reported either: a missing record is a 404, not an error.

To skip more exceptions, redeclare the list in your Handler and keep the defaults:

```php
protected array $dontReport = [
    \Luany\Framework\Exceptions\HttpException::class,
    \Luany\Framework\Exceptions\ValidationException::class,
    \Luany\Core\Exceptions\RouteNotFoundException::class,
    \Luany\Core\Exceptions\MethodNotAllowedException::class,
    \App\Exceptions\PaymentDeclinedException::class,
];
```

Override `report()` to send exceptions elsewhere:

```php
public function report(\Throwable $e): void
{
    if (!$this->shouldReport($e)) {
        return;
    }

    parent::report($e);               // still write the log
    \Sentry\captureException($e);
}
```

Exceptions thrown inside `report()` are ignored, so a broken reporter never hides the original error page.

## JSON APIs

Requests that expect JSON never receive an HTML error page. HTTP and validation errors use the Kernel's JSON shape shown [above](#how-exceptions-become-responses); every other exception is reported and then rendered by `Handler::renderJson()`:

| Status | Debug off | Debug on |
| --- | --- | --- |
| 4xx | `{"message": "Not Found"}` (the `abort()` message or the reason phrase) | Adds `exception`, `file`, `line`, `trace` |
| 5xx | `{"message": "Server Error"}` | Real message, plus `exception`, `file`, `line`, `trace` |

```json
{
    "message": "Server Error"
}
```

The status and headers come from `statusCodeFor()` and `headersFor()`. Override `renderJson()` to change the shape for your API:

```php
public function renderJson(\Throwable $e): Response
{
    return Response::json([
        'error' => [
            'status'  => $this->statusCodeFor($e),
            'message' => $this->debug ? $e->getMessage() : 'Something went wrong.',
        ],
    ], $this->statusCodeFor($e), $this->headersFor($e));
}
```

## When the handler itself fails

If no Handler is bound, or `render()` / `renderJson()` throws, the Kernel falls back to plain responses: the HTTP exception's status and escaped message, `405` with `Allow`, `404`, or a generic 500 (`{"message": "Server Error"}` for JSON clients), and logs the unexpected exception.
