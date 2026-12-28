# Testing

Tests can send requests to your whole application (middleware, session, CSRF, database, views) without a web server, and check what comes back. Available since framework 1.18.

## Setting up

The skeleton is ready: run the tests with `composer test`. `phpunit.xml` selects the testing environment and a database in memory:

```xml
<php>
    <env name="APP_ENV" value="testing"/>
    <env name="APP_DEBUG" value="false"/>
    <env name="DB_CONNECTION" value="sqlite"/>
    <env name="DB_NAME" value=":memory:"/>
    <env name="MAIL_MAILER" value="array"/>
</php>
```

## A first test

`luany make:test Feature/Post` creates a class that extends `Luany\Framework\Testing\TestCase`:

```php
namespace Tests\Feature;

use Luany\Framework\Testing\TestCase;

class PostTest extends TestCase
{
    public function test_a_post_is_created(): void
    {
        $this->migrate();

        $this->post('/posts', ['title' => 'Hello', 'body' => 'World'])->assertRedirect('/posts');

        $this->get('/posts')->assertOk()->assertSee('Hello');
        $this->assertDatabaseHas('posts', ['title' => 'Hello']);
    }
}
```

Each test boots the application once and is one visitor: the session and cookies last from one request to the next. The CSRF token is sent for you.

> **Note** `migrate()` runs your migrations. With `DB_NAME=:memory:` every test starts with an empty database. It refuses to run unless `APP_ENV` is `testing`, so it cannot touch a real database by accident.

## Sending requests

| Method | |
|---|---|
| `get($uri, $headers = [])` | |
| `post()`, `put()`, `patch()`, `delete()` `($uri, $data = [], $headers = [])` | Form fields |
| `json($method, $uri, $data = [], $headers = [])` | A JSON body that asks for JSON |
| `request($method, $uri, $data, $headers, $files)` | Anything else; `$files` has the shape of `$_FILES` |
| `follow($response)` | Opens the page a redirect leads to |
| `actingAs($user)` | Signs in as a user, without the login form |
| `asNewVisitor()` | A new session, no cookies and another address from now on |
| `withHeaders([...])`, `withCookie($name, $value)` | For every request that follows |
| `withoutCsrfToken()` | To test that a request without the token is refused |
| `withoutExceptionHandling()` | What the application throws reaches the test, instead of an error page |

```php
$this->get('/dashboard')->assertRedirect('/login');
$this->actingAs($user)->get('/dashboard')->assertOk();
```

## Checking the response

| Method | Passes when |
|---|---|
| `assertStatus(201)`, `assertOk()`, `assertNotFound()`, `assertForbidden()` | the status is that one |
| `assertRedirect('/posts')` | it redirects there (or anywhere, without an argument) |
| `assertSee('Tom & Jerry')`, `assertDontSee()` | the page shows the text, escaped as `{{ }}` escapes it |
| `assertSeeHtml('<h1>')` | the page contains this HTML |
| `assertJson(['ok' => true])`, `assertJsonPath('user.name', 'Ana')` | the JSON contains these values |
| `assertHeader('Content-Type', …)` | the header is present, with this value |
| `assertInvalid('email')`, `assertValid()` | validation failed for these fields, or for none |
| `assertSessionHas('cart')` | the session holds the key |

`status()`, `body()`, `json()` and `header()` return the values themselves.

```php
$this->post('/posts', ['title' => ''])->assertInvalid('title');
$this->json('GET', '/api/posts')->assertOk()->assertJsonPath('data.0.title', 'Hello');
```

## Database and email

`assertDatabaseHas($table, $values)`, `assertDatabaseMissing()` and `assertDatabaseCount($table, $rows)` look at the tables. `emails()` returns what was sent, with `MAIL_MAILER=array`:

```php
$this->post('/forgot-password', ['email' => 'ana@example.com']);
$this->assertCount(1, $this->emails());
```

## Worker mode

`AssertsNoStateLeaks` proves that a request leaves nothing behind for the next one. See [Worker Mode](worker-mode.md#proving-it-stateleakdetector).
