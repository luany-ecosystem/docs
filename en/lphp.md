# PHP in Portuguese (.lphp)

`.lphp` files are PHP written with Portuguese keywords — `se`, `paracada`, `retornar`, `classe`. Each one is compiled into a plain `.php` file next to it, which is what PHP, Composer, your editor and the debugger use. This is layer L4 of [Programming in Portuguese](portuguese.md).

Stable since `luany/lphp` 1.0. Within 1.x no word is removed or changes its meaning. A new word comes only in a minor version, because it becomes reserved.

## The three rules

1. **Each `.lphp` generates a `.php` next to it**: `app/Controllers/SessaoControlador.lphp` → `app/Controllers/SessaoControlador.php`.
2. **The generated `.php` is committed to git and never edited.** Deploying with `git pull` or FTP then needs no build step on the server. Line 1 of every generated file says so (`/* @lphp … — gerado a partir do .lphp, não editar */`); a hand edit is lost on the next compilation.
3. **A pre-commit hook protects teams without CI**: it refuses a commit when a generated `.php` is out of date, empty or missing.

## Installation

```bash
composer require luany/lphp
luany compilar
```

`luany compilar` (or `luany compile`) compiles every `.lphp` in `app/`, `routes/`, `database/` and `config/`, and — in a git project — installs the pre-commit hook. From then on:

- [`luany dev`](dev-server.md) compiles every `.lphp` when it starts and each one when you save it; the new `.php` reloads the browser, and a compile error is printed in the terminal.
- The [VS Code extension](vscode.md#lphp-files) compiles as you type and gives completion, go to definition and hover in the `.lphp`.

## Example

```php
<?php

namespace App\Controllers;

use App\Models\Encomenda;

classe EncomendaControlador estende Controller
{
    publico funcao __construtor(privado Carrinho $carrinho) {}

    publico funcao total(array $itens): float
    {
        $total = 0.0;
        paracada ($itens como $item) {
            se ($item['qtd'] <= 0) {
                continuar;
            }
            $total += $item['preco'] * $item['qtd'];
        }

        retornar $total;
    }

    publico estatico funcao criar(array $dados): estatico
    {
        retornar novo estatico(Encomenda::criar($dados));
    }
}
```

The generated `.php` has exactly the same lines, so a PHP error, a PHPStan report or an Xdebug breakpoint at line 14 of the `.php` is line 14 of the `.lphp`.

A migration, which is an anonymous class, is written the same way (luany/lphp 1.0):

```php
<?php

usar Luany\Database\Migration\Migration;
usar Luany\Pt\Esquema;
usar Luany\Pt\Tabela;

retornar novo classe estende Migration
{
    publico funcao up(\PDO $pdo): void
    {
        Esquema::para($pdo)->criar('livros', funcao (Tabela $t) {
            $t->id();
            $t->texto('titulo');
            $t->marcasTempo();
        });
    }

    publico funcao down(\PDO $pdo): void
    {
        Esquema::para($pdo)->apagarSeExistir('livros');
    }
};
```

## Vocabulary

| PHP | Portuguese | PHP | Portuguese |
|---|---|---|---|
| `if` / `elseif` / `else` | `se` / `senaose` / `senao` | `class` | `classe` |
| `foreach` … `as` | `paracada` … `como` | `extends` / `implements` | `estende` / `implementa` |
| `for` / `while` / `do` | `para` / `enquanto` / `fazer` | `new` | `novo` |
| `switch` / `case` / `default` | `escolher` / `caso` / `padrao` | `public` / `protected` / `private` | `publico` / `protegido` / `privado` |
| `break` / `continue` | `interromper` / `continuar` | `static` / `abstract` | `estatico` / `abstrato` |
| `return` | `retornar` | `const` | `constante` |
| `function` | `funcao` | `use` | `usar` |
| `match` | `corresponder` | `echo` | `escrever` |
| `try` / `catch` / `finally` | `tentar` / `capturar` / `finalmente` | `instanceof` | `instanciade` |
| `throw` | `lancar` | `readonly` | `apenasleitura` (or `somenteleitura`) |
| `__construct` | `__construtor` | | |

Case and accents do not matter: `senão`, `SENAO` and `senao` are the same word. English keywords stay valid, and both can be mixed.

Not translated: `true`, `false`, `null`, types (`int`, `string`, `array`…), `fn`, `final`, `interface`, `trait`, `namespace` and the other magic methods (`__toString`, `__get`…). A method starting with `__` that PHP does not know gives a warning.

## When a word is not translated

Only keywords are replaced; strings, comments and heredocs are never touched. A vocabulary word is also left as it is:

| Position | Example | Stays |
|---|---|---|
| After `->`, `?->` or `::` | `$carrinho->novo()`, `Encomenda::novo()` | method `novo` |
| Before `::` | `Classe::criar()` | class `Classe` |
| After `como`, except `publico`, `protegido` and `privado` | `paracada ($a como $novo)` | — |
| As a declared name | `funcao novo()`, `constante SE = 1` | names `novo`, `SE` |
| As the case of an enum | `caso Novo;` | the case `Novo` |
| As a named argument | `criar(novo: true)` | argument `novo` |

Two exceptions: **`estatico::`** is always `static::`, and `usar T { f como protegido; }` changes the visibility of the method, as in PHP. Inside a `.lphp`, the vocabulary words are reserved: do not use them as names of classes, functions or constants of your own.

Compile errors use the words you wrote: `syntax error, unexpected token "retornar", expecting variable … on line 3`.

## In production

**Official way — the generated `.php` in git** (above). Nothing runs on the server. Put the check in CI as a second barrier after the hook:

```bash
luany compilar --check
```

It writes nothing and fails when a generated `.php` is out of date, empty or missing. Without the CLI: `vendor/bin/lphp compile --check app routes`.

**Alternative for teams with CI/CD — compile on deploy.** Add the generated `.php` files to `.gitignore` and compile in the build step:

```bash
composer install --no-dev
vendor/bin/lphp compile app routes database config
```

Every environment then needs that build step; a `git pull` alone is not enough.

## Windows

The hook runs in the Git that makes the commit. In Git for Windows — including commits made from VS Code — if `php` is not on the PATH the hook **warns and lets the commit through** without checking.

> **Warning** For full protection, add the PHP folder to the Windows PATH, for example `C:\xampp\php` (Settings → System → About → Advanced system settings → Environment Variables → `Path`). Then open a new terminal and check with `php -v`.

The VS Code extension compiles on every save, so in practice the `.php` stays up to date; CI with `luany compilar --check` remains the final barrier.
