# Authorization

[Authentication](authentication.md) says who the user is. Authorization says what they may do. Available since framework 1.21.

```php
authorize('update', $post);          // answers 403 when the user may not
if (can('update', $post)) { … }      // true or false
```

```php pt
autorizar('atualizar', $post);        // 403 quando não pode
if (pode('atualizar', $post)) { … }
```

The name of the action is the name of the method, in either language: `autorizar('atualizar', $post)` asks `PostPolicy::atualizar()`. Use the same one in both places.

## Rules about a model

Put them in a policy: a class with one method for each action. `can('update', $post)` with an `App\Models\Post` asks `App\Policies\PostPolicy::update()`; there is nothing to register.

```php
namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    public function create(User $user): bool
    {
        return $user->email_verified_at !== null;
    }

    public function update(User $user, Post $post): bool
    {
        return $post->user_id === $user->id;
    }

    public function view(?User $user, Post $post): bool   // ?User: guests may ask too
    {
        return $post->published || $post->user_id === $user?->id;
    }
}
```

```php pt
namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    public function criar(User $utilizador): bool
    {
        return $utilizador->email_verified_at !== null;
    }

    public function atualizar(User $utilizador, Post $post): bool
    {
        return $post->user_id === $utilizador->id;
    }

    public function ver(?User $utilizador, Post $post): bool
    {
        return $post->published || $post->user_id === $utilizador?->id;
    }
}
```

In the controller:

```php
public function update(Request $request, Post $post): Response
{
    authorize('update', $post);
    // ...
}

public function store(Request $request): Response
{
    authorize('create', Post::class);   // no record yet: the name of the class
    // ...
}
```

In a template:

```lte
@if(can('update', $post))
    <a href="/posts/{{ $post->id }}/edit">Edit</a>
@endif
```

Hiding a link is not protection: the controller must call `authorize()` too.

Generate one with `luany make:policy Post` (CLI 1.22). For a policy with another name, use `gate()->policy(Post::class, ArticleRules::class)` in a provider.

## Other rules

Define them in the `boot()` method of a [service provider](providers.md):

```php
gate()->define('see-reports', fn (User $user) => $user->role === 'manager');
```

```php pt
permissoes()->definir('ver-relatorios', fn (User $u) => $u->role === 'manager');
```

```php
can('see-reports');
```

To let administrators do everything:

```php
gate()->before(fn (User $user) => $user->role === 'admin' ? true : null);
```

```php pt
permissoes()->antes(fn (User $u) => $u->role === 'admin' ? true : null);
```

`true` allows, `false` refuses and `null` leaves it to the rule.

## On routes

```php
use Luany\Framework\Http\Middleware\{Authenticate, Can};

Route::middleware([Authenticate::class, new Can('see-reports')])->group(function () {
    Route::get('/reports', [ReportController::class, 'index']);
});
Route::get('/posts/new', [PostController::class, 'create'])->middleware(new Can('create', Post::class));
```

A rule about one record needs the record: call `authorize()` in the controller.

## Safe by default

- Only a rule that returns exactly `true` allows. Forgetting `return` refuses.
- Guests are refused without asking the rule, unless its first parameter accepts one (`?User $user`).
- A rule that does not exist is an error, so a typing mistake never goes unnoticed.

To ask about someone else, such as in a job or a test: `gate()->forUser($user)->allows('update', $post)`.
