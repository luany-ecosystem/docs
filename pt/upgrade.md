# Atualizar para a 2.0

Como passar um projeto do Luany 1.x para a 2.0. A base de dados, as vistas, as rotas e a configuração continuam a funcionar. O que muda é a forma de um modelo iniciar uma query, e os ficheiros do projeto que o framework agora substitui.

> **Aviso** Um projeto escrito em português fica na 1.x: `luany/pt`, `luany/lphp`, `luany/starter` 1.x, ou vistas com `@se` e `@paracada`. Mantenha também o `luany/cli` na 1.x: `composer global require "luany/cli:^1.26"`. No VS Code, fique na versão 1.4.0 da extensão e desligue a atualização automática (**Auto Update**): a 2.0 não tem snippets nem indentação para `@se`, e não reconhece os ficheiros `.lphp`.

## Antes de começar

Faça commit do seu trabalho, para poder desfazer cada passo. Depois atualize para as últimas versões 1.x e confirme que os testes passam:

```bash
composer update "luany/*"
vendor/bin/phpunit
```

**Procure diretivas de template em português.** Na 2.0 são texto simples: a página mostra `@se(...)` e tudo o que está lá dentro, a toda a gente, e o `luany view:check` não avisa.

```bash
grep -rnE "@(fim|se\b|sen|sevazio|secao|seccao|seção|secção|exceto|definido|vazio|para|listar|enquanto|estende|exibir|incluir|componente|metodo|método|autenticado|visitante|classe)" views
```

Se aparecer alguma, passe para os nomes em inglês (`@if`, `@foreach`…) antes de atualizar.

## 1. Atualizar os pacotes

No `composer.json`, peça a versão 2 do framework e da base de dados:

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

O `luany/lte` passa para a 2.0 com o framework. O `luany/core` continua na 1.x.

Os ficheiros de um projeto 1.x (`bootstrap/app.php`, `public/index.php`, `app/Http/Kernel.php`) continuam a funcionar. Pode parar depois do passo 2 e mudar para a nova estrutura mais tarde.

## 2. Alterar as queries

`where()`, `firstWhere()`, `count()`, `withTrashed()` e `onlyTrashed()` de um modelo recebiam SQL. Agora [iniciam uma query](models.md):

| 1.x | 2.0 |
|---|---|
| `User::where('active = ?', [1])` | `User::where('active', 1)->get()` |
| `User::where($sql, $bindings)` | `User::whereRaw($sql, $bindings)->get()` |
| `User::firstWhere('email = ?', [$email])` | `User::firstWhere('email', $email)` |
| `User::count('active = ?', [1])` | `User::where('active', 1)->count()` |
| `Post::withTrashed('title DESC')` | `Post::withTrashed()->orderByDesc('title')->get()` |

Encontre-as com:

```bash
grep -rnE "::(where|firstWhere|count|withTrashed|onlyTrashed)\(" app routes database tests
```

As formas antigas com SQL lançam uma exceção que diz o que escrever.

> **Aviso** `if (Post::onlyTrashed())` e `empty(Post::withTrashed())` não lançam exceção. Uma query é um objeto, por isso a primeira passa a ser sempre verdadeira e a segunda sempre falsa. Escreva `Post::onlyTrashed()->exists()`.

## 3. Mudar para a nova estrutura

Este passo é opcional. O framework faz agora o que quatro ficheiros do projeto faziam:

| Ficheiro da 1.x | Na 2.0 |
|---|---|
| `app/Http/Kernel.php` | a lista `middleware` em `bootstrap/app.php` |
| `app/Http/Middleware/CsrfMiddleware.php` | `Luany\Framework\Http\Middleware\CsrfMiddleware` |
| `app/Exceptions/Handler.php` | as vistas em `views/errors/` |
| `app/Providers/DatabaseServiceProvider.php` | ligada por `Application::create()` |

**`bootstrap/app.php`** passa a ser uma só chamada. Indique os seus providers e middleware globais, pela ordem que tinham:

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

**`public/index.php`** passa a ter uma linha:

```php
<?php

(require dirname(__DIR__) . '/bootstrap/app.php')->run();
```

**Veja os quatro ficheiros antes de os apagar.** Se alterou algum, guarde o que acrescentou:

- Endereços sem proteção CSRF: `new CsrfMiddleware(except: ['/webhooks/*'])` na lista.
- Middleware que acrescentou ao Kernel, como uma verificação de login: ponha-os na lista `middleware:`, pela mesma ordem. Depois pode apagar a classe.
- Um Handler com código seu: mantenha a classe e indique-a, `handler: App\Exceptions\Handler::class`.
- Um Kernel que altera mais do que a lista: mantenha a classe e indique-a, `kernel: App\Http\Kernel::class`, **sem `middleware:`**. Na classe, use o `CsrfMiddleware` do framework, ou mantenha o seu ficheiro.

> **Aviso** `middleware:` substitui a lista do Kernel. Se passar os dois, os middleware que só estão no Kernel deixam de correr, sem nenhum erro: uma página protegida por login ficaria aberta a toda a gente.

**Os middleware e os form requests** passam para `app/Middleware/` e `app/Requests/`, onde o `luany make:middleware` e o `luany make:request` agora escrevem. Mova os ficheiros e depois troque `App\Http\Middleware` por `App\Middleware` e `App\Http\Requests` por `App\Requests` em todo o lado. As classes que ficarem em `app/Http/` continuam a funcionar.

**Páginas de erro:** `views/errors/404.lte` e `500.lte` funcionam como antes. Acrescente [`views/errors/error.lte`](errors.md) para todos os outros erros, como um formulário expirado.

No fim:

```bash
composer dump-autoload
```

## 4. Confirmar o que se comporta de outra forma

- **Um formulário expirado** que usa o middleware CSRF do framework responde 419, não 403.
- **Um Kernel sem lista `$middleware`** passa a ter proteção CSRF. Um formulário sem `@csrf`, ou uma API que recebe `POST` sem token, recebe 419. Um Kernel com a sua própria lista mantém-na.
- **Um Kernel seu** já não pode chamar `registerDefault()` nem `isDebug()`. Registe os serviços num [provider](providers.md).
- **As regras de validação em português** (`obrigatorio`, `texto`) lançam uma exceção. Use `required`, `string`.
- **As mensagens em português** já não vêm com o framework. Para um site noutra língua, ponha as chaves `validation.*` e `http.*` em [`lang/{locale}.php`](localization.md).
- **As datas em português** com `format_date()` precisam da extensão `intl` do PHP. Sem ela, ficam em inglês.
- **`LUANY_SYNTAX` e `LUANY_DEV_LANGUAGE`** no `.env`, e `syntax` e `dev_language` em `config/app.php`, não fazem nada. Apague-os.
- **Scripts que leem `luany … --json`:** o formato é agora `luany.cli/2`.

## 5. Verificar

```bash
luany optimize:clear
luany doctor
luany view:check
vendor/bin/phpunit
```

Depois abra a aplicação, envie um formulário e inicie sessão. Se o projeto tem um `AGENTS.md`, corra `luany ai:context` para o atualizar.

Em produção, corra `luany optimize` outra vez depois do deploy, e reinicie os workers se usa o [modo worker](worker-mode.md) ou a [fila de tarefas](queue.md).
