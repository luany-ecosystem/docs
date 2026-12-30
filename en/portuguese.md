# Programming in Portuguese

Luany can be written in Portuguese end to end — views, framework API, validation rules and CLI messages — while running plain PHP underneath. Every layer is opt-in, English keeps working, and both can be mixed.

| Layer | How to turn it on | Since |
|---|---|---|
| Views: `@se`, `@paracada`, `@secao`… | `LUANY_SYNTAX=pt` | luany/lte 1.4, framework 1.7 |
| Framework API: `Modelo`, `Consulta`, `Rota`… | `composer require luany/pt` | luany/pt 1.0 |
| Validation rules: `obrigatorio\|texto` | always on | framework 1.8 |
| CLI messages | `LUANY_DEV_LANGUAGE=pt` | luany/cli 1.11 |
| CLI commands: `luany criar:controlador`… | always on | luany/cli 1.13 |
| Generated code in Portuguese | `LUANY_SYNTAX=pt` (+ `luany/pt` for PHP) | luany/cli 1.13 |
| PHP keywords: `se`, `paracada`, `retornar`… in `.lphp` files | `composer require luany/lphp` — see [PHP in Portuguese](lphp.md) | luany/lphp 1.0 |

## Start a project

```bash
luany novo loja
cd loja
luany dev
```

`luany novo` asks which project to create. The default is the starter in Portuguese: sign-up, sign-in, password recovery and email verification, with the code, the pages, the emails and the error pages in Portuguese. Every layer of the table is on, except `.lphp`. Without questions: `luany novo loja --starter -n` (CLI 1.25).

To add Portuguese to an existing project, turn on the layers you want.

## Views

```dotenv
LUANY_SYNTAX=pt
```

```lte
@estende('layouts.main')

@secao('conteudo')
    @paracada($produtos as $produto)
        @se($produto->ativo)
            <li>{{ $produto->nome }}</li>
        @fimse
    @fimparacada
@fimsecao
```

The full table is in [Portuguese Directives](lte-portuguese.md).

## Models, queries and migrations

```bash
composer require luany/pt
```

```php
use Luany\Pt\Consulta;
use Luany\Pt\Modelo;

class Produto extends Modelo
{
    protected string $tabela       = 'produtos';
    protected array  $preenchiveis = ['nome', 'preco'];

    public function escopoAtivos(Consulta $c): void
    {
        $c->onde('ativo', '=', 1);
    }
}

$lista = Produto::ativos()->onde('preco', '<', 10)->ordenarPor('nome')->paginar(20);
```

```php
use Luany\Pt\Esquema;
use Luany\Pt\Tabela;

Esquema::para($pdo)->criar('produtos', function (Tabela $t) {
    $t->id();
    $t->chaveEstrangeira('categoria_id')->restrita()->apagarEmCascata();
    $t->texto('nome');
    $t->decimal('preco')->padrao(0);
    $t->marcasTempo();
});
```

`Modelo`, `Consulta` and `Tabela` are subclasses of `Model`, `ModelQuery` and `Blueprint`: the English methods are still there, and a query stays a `Consulta` through the whole chain. The complete list of names is in the [luany/pt README](https://github.com/luany-ecosystem/luany-pt).

## Routes and helpers

```php
use Luany\Pt\Rota;

Rota::get('/', [InicioControlador::class, 'index'])->nome('inicio');
Rota::recurso('produtos', ProdutoControlador::class);
```

Helpers: `vista()`, `redirecionar()`, `validar()`, `rota()`, `sessao()`, `valorAnterior()`, `abortar()`, `traduzir()`, `registo()`.

## Jobs, files, permissions and email

Since luany/pt 1.3:

```php
despachar(new EnviarFatura($fatura));                                      // class EnviarFatura extends Tarefa
agenda()->tarefa(new EnviarRelatorio())->diasUteis('08:00');               // bootstrap/schedule.php
$caminho = armazenamento('public')->guardarEnviado('avatares', $dados['avatar']);
autorizar('atualizar', $produto);                                          // ProdutoPolicy::atualizar()
correio($email)->assunto('Bem-vindo')->enviar('emails.boas-vindas', ['nome' => $nome]);
$utilizador = autenticacao()->utilizador();
$total = lembrar('total', 600, fn () => Produto::contar());                // cache
```

See [Queue](queue.md), [Scheduler](scheduler.md), [File Storage](storage.md) and [Authorization](authorization.md), which show the examples in both languages.

## Validation rules

Accepted in every project: `obrigatorio`, `texto`, `inteiro`, `entre`, `data`, `depois`… See [Validation](validation.md#portuguese-rule-names).

## CLI

```dotenv
LUANY_DEV_LANGUAGE=pt
```

```text
✓  Vista criada: views/pages/sobre.lte
✗  Utilização: luany criar:controlador <Nome>
```

Message codes (`LUANY-MAKE-003`) are the same in every language. `--json` and `--dry-run` work the same way — see [CLI](cli.md).

## Commands and generators

Every command has a Portuguese name, always available: `criar:controlador`, `criar:modelo`, `criar:migracao`, `criar:vista`, `criar:requisicao`, `criar:funcionalidade`, `migrar`, `migrar:estado`, `migrar:reverter`, `migrar:recriar`, `bd:semear`, `rota:listar`, `vista:verificar`, `chave:gerar`, `cache:limpar`, `env:cifrar`, `diagnostico`, `sobre`, `atualizar`… `luany listar` shows them all when `LUANY_DEV_LANGUAGE=pt`.

With `LUANY_SYNTAX=pt` the generators write Portuguese views; with `luany/pt` installed they write Portuguese PHP too. Field types can be Portuguese:

```bash
luany criar:funcionalidade Autor nome:texto bio:texto_longo? ativo:booleano papel_id:estrangeira
```

| File | Generated |
|---|---|
| `app/Models/Autor.php` | `class Autor extends Modelo`, `$tabela = 'autores'`, `pertenceA(Papel::class)` |
| `app/Controllers/AutorControlador.php` | `vista()`, `validar()` with `obrigatorio\|texto`, `Autor::criar()` |
| `database/migrations/…_create_autores_table.php` | `Esquema::para($pdo)->criar(…, function (Tabela $t) { $t->texto('nome'); … })` |
| `views/pages/autores/` | `lista`, `ver`, `criar` and `editar`: `@estende`, `@secao`, `@listar`… and Portuguese texts |
| `routes/autores.php` | `Rota::recurso('autores', …)` with `/autores/criar` and `/autores/{id}/editar` |

Table names use the Portuguese plural (`autor` → `autores`, `papel` → `papeis`, `cancao` → `cancoes`).

The other generators write Portuguese too (CLI 1.26): `criar:tarefa` a class with `executar()`, `criar:politica` the methods `ver`, `criar`, `atualizar` and `apagar`, and `criar:requisicao`, `criar:middleware`, `criar:seeder` and `criar:teste`.
