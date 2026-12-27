# Modo worker

No modo worker, a aplicação arranca uma vez por processo e serve pedido atrás de pedido a partir da memória, em vez de arrancar em cada pedido. O Luany suporta-o no [FrankenPHP](https://frankenphp.dev) desde a framework 1.16, com um teste que prova que nada de um visitante chega ao seguinte.

## Porquê

Um pedido PHP clássico carrega o Composer, lê a configuração, regista as rotas e constrói os serviços, e depois deita tudo fora. No modo worker, esse trabalho acontece uma só vez.

No [benchmark público](https://github.com/luany-ecosystem/luany-benchmarks) (pedidos por segundo, na mesma máquina):

| Luany | `/json` | `/db` | `/view` |
|---|---:|---:|---:|
| 1.14, clássico | 961 | 729 | 596 |
| 1.15, clássico com `luany optimize` | 2 806 | 1 271 | 1 303 |
| 1.16, modo worker | 5 249 | 3 868 | 2 758 |

## Ativar

O front controller do skeleton e do starter (`public/index.php`, 1.16 ou posterior) já tem o ramo do worker:

```php
use Luany\Framework\Http\Worker;

$app = require dirname(__DIR__) . '/bootstrap/app.php';

if (class_exists(Worker::class) && Worker::active()) {
    Worker::run($app);
    return;
}

// … o caminho clássico, sem alterações
```

O `Worker::active()` só é verdadeiro quando o FrankenPHP corre o script como worker, por isso o mesmo ficheiro continua a funcionar com php-fpm, Apache e `luany serve`. Os projetos criados antes da 1.16 podem copiar este bloco.

### Em desenvolvimento

```bash
luany serve --worker
```

Corre o FrankenPHP em modo worker e reinicia os workers quando muda um ficheiro em `app/`, `bootstrap/`, `config/`, `routes/` ou `lang/`, o `.env` ou o `composer.lock`, por isso basta gravar. Os templates não precisam de reinício: o LTE recompila uma view quando o código-fonte muda. Use a luany/cli 1.18.1 ou posterior: a 1.18.0 vigiava também os templates compilados em `storage/`, e cada página nova reiniciava os workers. Precisa do binário `frankenphp` no `PATH` (`curl https://frankenphp.dev/install.sh | sh`), ou do seu caminho em `FRANKENPHP_BINARY`.

### Em produção

Aponte o worker do FrankenPHP para o `public/index.php`. Com a imagem oficial:

```caddyfile
{
    frankenphp {
        worker /app/public/index.php
    }
}

:80 {
    root * /app/public
    php_server
}
```

O worker tem de ser o próprio `public/index.php`: o `php_server` envia todos os pedidos para esse ficheiro.

Corra o `luany optimize` no deploy, como sempre, e depois reinicie o FrankenPHP para os workers carregarem o código novo: mantêm o código antigo em memória até reiniciarem.

### Limites

| Variável | Por omissão | Efeito |
|---|---|---|
| `LUANY_WORKER_MAX_REQUESTS` | `1000` | O worker termina depois deste número de pedidos e o FrankenPHP arranca outro. |
| `LUANY_WORKER_MAX_MEMORY` | `128` | O mesmo, quando a memória passa este número de megabytes. |

Estes limites impedem que uma fuga lenta no código da aplicação cresça para sempre.

## O que é limpo depois de cada pedido

Depois de a resposta ser enviada, o `Kernel::terminate()` fecha a sessão e corre as [tarefas pós-resposta](request-lifecycle.md#6-envio-e-terminação). Depois, o `Kernel::reset()` limpa:

- **Os serviços `scoped()` são esquecidos**: o `auth` é scoped, por isso o utilizador autenticado é procurado de novo em cada pedido.
- **Os serviços que implementam `ResetsAfterRequest` são limpos.** A sessão é fechada e o seu id apagado; o tradutor volta ao locale configurado.
- **As pilhas dos templates são esvaziadas**: secções, `@push` e componentes.
- **As tarefas pós-resposta que não correram são descartadas.**
- **Uma transação de base de dados aberta é revertida e registada no log.** Com a luany/database 1.11, uma ligação que o servidor fechou por inatividade é reaberta na consulta seguinte.

O que fica em memória, de propósito: a configuração, as rotas, os templates compilados, a ligação à base de dados e os serviços que não dependem do visitante.

## O seu código

A maior parte do código não precisa de nada. Tenha cuidado com estado que pertence a um visitante mas vive mais do que o pedido.

**Serviços do container que se lembram do visitante**: registe-os com `scoped()` em vez de `singleton()`:

```php
$app->scoped(Cart::class, fn ($app) => new Cart($app->make('session')));
```

**Serviços que quer manter mas limpar**: implemente `ResetsAfterRequest`:

```php
use Luany\Framework\Contracts\ResetsAfterRequest;

class CurrentTenant implements ResetsAfterRequest
{
    private ?int $id = null;

    public function resetAfterRequest(): void
    {
        $this->id = null;
    }
}
```

**Propriedades estáticas e outro estado**: limpe-os com uma callback:

```php
$app->resetting(fn () => ReportFilters::clear());
```

## Provar: StateLeakDetector

Ninguém se lembra de todas as propriedades estáticas. O `StateLeakDetector` verifica por si. Arranca a aplicação uma vez e corre o seu cenário três vezes: um aquecimento, depois dados diferentes, depois os primeiros dados outra vez. Depois de cada ronda tira uma impressão digital de:

- todas as propriedades estáticas e variáveis estáticas das classes `Luany\` e `App\`;
- todos os serviços que o container construiu, percorridos propriedade a propriedade;
- o estado da sessão do PHP.

A configuração, as rotas e as caches ficam iguais depois da segunda e da terceira ronda. Tudo o que ainda depende do visitante anterior não fica, e o teste falha com o caminho exato:

```
State leaked between requests: after Kernel::reset() these still depended on the previous visitor.
  - container[cart] ->items[0]: 'bob-item' ≠ 'alice-item'
```

Os valores em chaves que parecem secretas (`password`, `token`, `secret`…) são comparados, mas nunca mostrados.

O skeleton e o starter trazem um teste destes em `tests/Feature/WorkerModeTest.php`. Cada visitante guarda o seu próprio cookie de sessão, como um browser. Um pedido pode ser uma closure quando precisa do token CSRF do visitante:

```php
use Luany\Core\Http\Request;
use Luany\Core\Http\Response;
use Luany\Framework\Testing\AssertsNoStateLeaks;
use Luany\Framework\Testing\Visit;
use PHPUnit\Framework\Attributes\PreserveGlobalState;
use PHPUnit\Framework\Attributes\RunInSeparateProcess;

class WorkerModeTest extends TestCase
{
    use AssertsNoStateLeaks;

    #[RunInSeparateProcess]
    #[PreserveGlobalState(false)]
    public function test_no_state_leaks_between_visitors(): void
    {
        $app = require dirname(__DIR__, 2) . '/bootstrap/app.php';

        $this->assertNoStateLeaks($app, function (int $round): array {
            $email = $round === 1 ? 'ana@example.com' : 'bruno@example.com';

            return [
                Visit::as('member', new Request('GET', '/login')),
                Visit::as('member', fn () => new Request('POST', '/login', body: [
                    '_token' => csrf_token(), 'email' => $email, 'password' => 'secret123',
                ])),
                Visit::as('guest', new Request('GET', '/dashboard'),
                    fn (Response $r) => $this->assertSame('/login', $r->getHeaders()['Location'] ?? null)),
            ];
        });
    }
}
```

Corra-o num processo separado, porque usa as sessões nativas do PHP. O estado que deve viver durante todo o processo, como uma cache que preenche de propósito, vai no argumento `ignore`:

```php
$this->assertNoStateLeaks($app, $scenario, ignore: ['App\Support\Prices::$table']);
```
