# Autorização

A [autenticação](authentication.md) diz quem é o utilizador. A autorização diz o que ele pode fazer. Disponível a partir do framework 1.21.

```php
authorize('update', $post);          // responde 403 quando o utilizador não pode
if (can('update', $post)) { … }      // true ou false
```

```php pt
autorizar('atualizar', $post);        // 403 quando não pode
if (pode('atualizar', $post)) { … }
```

O nome da ação é o nome do método, em qualquer das línguas: `autorizar('atualizar', $post)` pergunta a `PostPolicy::atualizar()`. Use o mesmo nos dois sítios.

## Regras sobre um modelo

Coloque-as numa policy: uma classe com um método para cada ação. `can('update', $post)` com um `App\Models\Post` pergunta a `App\Policies\PostPolicy::update()`; não é preciso registar nada.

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

    public function view(?User $user, Post $post): bool   // ?User: os visitantes também podem perguntar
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

No controller:

```php
public function update(Request $request, Post $post): Response
{
    authorize('update', $post);
    // ...
}

public function store(Request $request): Response
{
    authorize('create', Post::class);   // ainda não há registo: o nome da classe
    // ...
}
```

Num template:

```lte
@if(can('update', $post))
    <a href="/posts/{{ $post->id }}/edit">Editar</a>
@endif
```

Esconder uma ligação não é proteção: o controller também tem de chamar `authorize()`.

Gere uma com `luany make:policy Post` (CLI 1.22). Para uma policy com outro nome, use `gate()->policy(Post::class, ArticleRules::class)` num provider.

## Outras regras

Defina-as no método `boot()` de um [service provider](providers.md):

```php
gate()->define('see-reports', fn (User $user) => $user->role === 'manager');
```

```php pt
permissoes()->definir('ver-relatorios', fn (User $u) => $u->role === 'manager');
```

```php
can('see-reports');
```

Para os administradores poderem fazer tudo:

```php
gate()->before(fn (User $user) => $user->role === 'admin' ? true : null);
```

```php pt
permissoes()->antes(fn (User $u) => $u->role === 'admin' ? true : null);
```

`true` permite, `false` recusa e `null` deixa a decisão à regra.

## Nas rotas

```php
use Luany\Framework\Http\Middleware\{Authenticate, Can};

Route::middleware([Authenticate::class, new Can('see-reports')])->group(function () {
    Route::get('/reports', [ReportController::class, 'index']);
});
Route::get('/posts/new', [PostController::class, 'create'])->middleware(new Can('create', Post::class));
```

Uma regra sobre um registo precisa do registo: chame `authorize()` no controller.

## Seguro por omissão

- Só permite uma regra que devolva exatamente `true`. Esquecer o `return` recusa.
- Os visitantes são recusados sem perguntar à regra, a menos que o primeiro parâmetro os aceite (`?User $user`).
- Uma regra que não existe é um erro, por isso um engano ao escrever nunca passa despercebido.

Para perguntar sobre outra pessoa, como num job ou num teste: `gate()->forUser($user)->allows('update', $post)`.
