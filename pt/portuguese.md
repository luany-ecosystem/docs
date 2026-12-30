# Programar em português

O Luany pode ser escrito em português de ponta a ponta — vistas, API do framework, regras de validação e mensagens da CLI — com PHP normal por baixo. Cada camada liga-se à parte, o inglês continua a funcionar e os dois podem misturar-se.

| Camada | Como ativar | Desde |
|---|---|---|
| Vistas: `@se`, `@paracada`, `@secao`… | `LUANY_SYNTAX=pt` | luany/lte 1.4, framework 1.7 |
| API do framework: `Modelo`, `Consulta`, `Rota`… | `composer require luany/pt` | luany/pt 1.0 |
| Regras de validação: `obrigatorio\|texto` | sempre ativas | framework 1.8 |
| Mensagens da CLI | `LUANY_DEV_LANGUAGE=pt` | luany/cli 1.11 |
| Comandos da CLI: `luany criar:controlador`… | sempre ativos | luany/cli 1.13 |
| Código gerado em português | `LUANY_SYNTAX=pt` (+ `luany/pt` para o PHP) | luany/cli 1.13 |
| Palavras-chave do PHP: `se`, `paracada`, `retornar`… em ficheiros `.lphp` | `composer require luany/lphp` — ver [PHP em português](lphp.md) | luany/lphp 1.0 |

## Começar um projeto

```bash
luany novo loja
cd loja
luany dev
```

O `luany novo` pergunta que projeto criar. O predefinido é o starter em português: registo, entrada, recuperação da palavra-passe e verificação do email, com o código, as páginas, os emails e as páginas de erro em português. Todas as camadas da tabela ficam ativas, menos o `.lphp`. Sem perguntas: `luany novo loja --starter -n` (CLI 1.25).

Para acrescentar o português a um projeto que já existe, ative as camadas que quiser.

## Vistas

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

A tabela completa está em [Diretivas em português](lte-portuguese.md).

## Modelos, consultas e migrations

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

`Modelo`, `Consulta` e `Tabela` são subclasses de `Model`, `ModelQuery` e `Blueprint`: os métodos ingleses continuam lá, e uma consulta continua a ser uma `Consulta` em toda a cadeia. A lista completa de nomes está no [README do luany/pt](https://github.com/luany-ecosystem/luany-pt).

## Rotas e helpers

```php
use Luany\Pt\Rota;

Rota::get('/', [InicioControlador::class, 'index'])->nome('inicio');
Rota::recurso('produtos', ProdutoControlador::class);
```

Helpers: `vista()`, `redirecionar()`, `validar()`, `rota()`, `sessao()`, `valorAnterior()`, `abortar()`, `traduzir()`, `registo()`.

## Tarefas, ficheiros, permissões e email

Desde o luany/pt 1.3:

```php
despachar(new EnviarFatura($fatura));                                      // class EnviarFatura extends Tarefa
agenda()->tarefa(new EnviarRelatorio())->diasUteis('08:00');               // bootstrap/schedule.php
$caminho = armazenamento('public')->guardarEnviado('avatares', $dados['avatar']);
autorizar('atualizar', $produto);                                          // ProdutoPolicy::atualizar()
correio($email)->assunto('Bem-vindo')->enviar('emails.boas-vindas', ['nome' => $nome]);
$utilizador = autenticacao()->utilizador();
$total = lembrar('total', 600, fn () => Produto::contar());                // cache
```

Veja [Fila de tarefas](queue.md), [Agendador](scheduler.md), [Armazenamento de ficheiros](storage.md) e [Autorização](authorization.md), que mostram os exemplos nas duas línguas.

## Regras de validação

Aceites em qualquer projeto: `obrigatorio`, `texto`, `inteiro`, `entre`, `data`, `depois`… Veja [Validação](validation.md#regras-em-português).

## CLI

```dotenv
LUANY_DEV_LANGUAGE=pt
```

```text
✓  Vista criada: views/pages/sobre.lte
✗  Utilização: luany criar:controlador <Nome>
```

Os códigos das mensagens (`LUANY-MAKE-003`) são iguais em todas as línguas. O `--json` e o `--dry-run` funcionam da mesma forma — veja [CLI](cli.md).

## Comandos e geradores

Todos os comandos têm um nome em português, sempre disponível: `criar:controlador`, `criar:modelo`, `criar:migracao`, `criar:politica`, `criar:vista`, `criar:requisicao`, `criar:funcionalidade`, `migrar`, `migrar:estado`, `migrar:reverter`, `migrar:recriar`, `bd:semear`, `rota:listar`, `vista:verificar`, `chave:gerar`, `cache:limpar`, `env:cifrar`, `diagnostico`, `sobre`, `atualizar`… O `luany listar` mostra-os todos com `LUANY_DEV_LANGUAGE=pt`.

Com `LUANY_SYNTAX=pt` os geradores escrevem as vistas em português; com o `luany/pt` instalado escrevem também o PHP em português. Os tipos dos campos podem ser portugueses:

```bash
luany criar:funcionalidade Autor nome:texto bio:texto_longo? ativo:booleano papel_id:estrangeira
```

| Ficheiro | Gerado |
|---|---|
| `app/Models/Autor.php` | `class Autor extends Modelo`, `$tabela = 'autores'`, `pertenceA(Papel::class)` |
| `app/Controllers/AutorControlador.php` | `vista()`, `validar()` com `obrigatorio\|texto`, `Autor::criar()` |
| `database/migrations/…_create_autores_table.php` | `Esquema::para($pdo)->criar(…, function (Tabela $t) { $t->texto('nome'); … })` |
| `views/pages/autores/` | `lista`, `ver`, `criar` e `editar`: `@estende`, `@secao`, `@listar`… e textos em português |
| `routes/autores.php` | `Rota::recurso('autores', …)` com `/autores/criar` e `/autores/{id}/editar` |

Os nomes das tabelas usam o plural português (`autor` → `autores`, `papel` → `papeis`, `cancao` → `cancoes`).

Os outros geradores também escrevem em português (CLI 1.26): `criar:tarefa` uma classe com `executar()`, `criar:politica` os métodos `ver`, `criar`, `atualizar` e `apagar`, e ainda `criar:requisicao`, `criar:middleware`, `criar:seeder` e `criar:teste`.
