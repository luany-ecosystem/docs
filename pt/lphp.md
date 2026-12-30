# PHP em português (.lphp)

Os ficheiros `.lphp` são PHP escrito com palavras-chave em português — `se`, `paracada`, `retornar`, `classe`. Cada um é compilado para um `.php` normal ao lado, que é o que o PHP, o Composer, o editor e o depurador usam. É a camada L4 de [Programar em português](portuguese.md).

Estável desde o `luany/lphp` 1.0. Na versão 1.x, nenhuma palavra é retirada nem muda de significado. Uma palavra nova só entra numa versão menor, porque passa a ser reservada.

## As três regras

1. **Cada `.lphp` gera um `.php` ao lado**: `app/Controllers/SessaoControlador.lphp` → `app/Controllers/SessaoControlador.php`.
2. **O `.php` gerado vai para o git e não se edita.** Assim, o deploy por `git pull` ou FTP não precisa de nenhum passo de compilação no servidor. A linha 1 de cada ficheiro gerado di-lo (`/* @lphp … — gerado a partir do .lphp, não editar */`); uma edição feita à mão perde-se na compilação seguinte.
3. **Um hook de pre-commit protege quem não tem CI**: recusa o commit quando um `.php` gerado está desatualizado, vazio ou em falta.

## Instalação

```bash
composer require luany/lphp
luany compilar
```

O `luany compilar` (ou `luany compile`) compila todos os `.lphp` de `app/`, `routes/`, `database/` e `config/` e, num projeto git, instala o hook de pre-commit. A partir daí:

- O [`luany dev`](dev-server.md) compila todos os `.lphp` ao arrancar e cada um quando o grava; o `.php` novo recarrega o browser e um erro de compilação aparece no terminal.
- A [extensão do VS Code](vscode.md#ficheiros-lphp) compila enquanto escreve e dá autocomplete, ir para a definição e hover no `.lphp`.

## Exemplo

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

O `.php` gerado tem exatamente as mesmas linhas: um erro do PHP, um aviso do PHPStan ou um breakpoint do Xdebug na linha 14 do `.php` é a linha 14 do `.lphp`.

Uma migration, que é uma classe anónima, escreve-se da mesma forma (luany/lphp 1.0):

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

## Vocabulário

| PHP | Português | PHP | Português |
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
| `throw` | `lancar` | `readonly` | `apenasleitura` (ou `somenteleitura`) |
| `__construct` | `__construtor` | | |

Maiúsculas e acentos não contam: `senão`, `SENAO` e `senao` são a mesma palavra. As palavras-chave inglesas continuam válidas e as duas podem misturar-se.

Ficam em inglês: `true`, `false`, `null`, os tipos (`int`, `string`, `array`…), `fn`, `final`, `interface`, `trait`, `namespace` e os outros métodos mágicos (`__toString`, `__get`…). Um método começado por `__` que o PHP não conhece dá um aviso.

## Quando uma palavra não é traduzida

Só as palavras-chave são substituídas; strings, comentários e heredocs nunca são tocados. Uma palavra do vocabulário também fica como está:

| Posição | Exemplo | Fica |
|---|---|---|
| Depois de `->`, `?->` ou `::` | `$carrinho->novo()`, `Encomenda::novo()` | o método `novo` |
| Antes de `::` | `Classe::criar()` | a classe `Classe` |
| Depois de `como`, exceto `publico`, `protegido` e `privado` | `paracada ($a como $novo)` | — |
| Como nome declarado | `funcao novo()`, `constante SE = 1` | os nomes `novo`, `SE` |
| Como caso de um enum | `caso Novo;` | o caso `Novo` |
| Como argumento nomeado | `criar(novo: true)` | o argumento `novo` |

Duas exceções: **`estatico::`** é sempre `static::`, e `usar T { f como protegido; }` muda a visibilidade do método, como em PHP. Dentro de um `.lphp`, as palavras do vocabulário são reservadas: não as use como nomes das suas classes, funções ou constantes.

Os erros de compilação usam as palavras que escreveu: `syntax error, unexpected token "retornar", expecting variable … on line 3`.

## Em produção

**Caminho oficial — o `.php` gerado no git** (acima). Nada corre no servidor. Ponha a verificação no CI, como segunda barreira depois do hook:

```bash
luany compilar --check
```

Não escreve nada e falha quando um `.php` gerado está desatualizado, vazio ou em falta. Sem a CLI: `vendor/bin/lphp compile --check app routes`.

**Alternativa para equipas com CI/CD — compilar no deploy.** Junte os `.php` gerados ao `.gitignore` e compile no passo de build:

```bash
composer install --no-dev
vendor/bin/lphp compile app routes database config
```

Todos os ambientes passam a precisar desse passo; um `git pull` sozinho já não chega.

## Windows

O hook corre no Git que faz o commit. No Git do Windows — incluindo os commits feitos no VS Code —, se o `php` não estiver no PATH, o hook **avisa e deixa passar** o commit sem verificar.

> **Warning** Para a proteção completa, junte a pasta do PHP ao PATH do Windows, por exemplo `C:\xampp\php` (Definições → Sistema → Acerca de → Definições avançadas do sistema → Variáveis de ambiente → `Path`). Depois abra um terminal novo e confirme com `php -v`.

A extensão do VS Code compila a cada gravação, por isso na prática o `.php` fica atualizado; o CI com `luany compilar --check` continua a ser a barreira final.
