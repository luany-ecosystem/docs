# Tratamento de erros

Todas as exceções lançadas durante o tratamento de um pedido são apanhadas pelo Kernel e convertidas numa resposta. Os resultados HTTP esperados (404, 403, 422…) recebem o status correto; os erros inesperados são registados no log e apresentados como uma página 500 — ou como uma página de debug detalhada em desenvolvimento.

## Como as exceções se tornam respostas

| Exceção | Cliente JSON | Browser |
| --- | --- | --- |
| `ValidationException` | 422 `{"message", "errors"}` | Redirecionamento para trás, erros em flash — consulte [Validação](validation.md) |
| `HttpException` (`abort()`) | `{"message": "…"}` com o respetivo status e cabeçalhos | Apresentada pelo Handler |
| Nenhuma rota correspondente | 404 `{"message": "Not Found"}` | Apresentada pelo Handler |
| Método errado | 405 com cabeçalho `Allow` | Apresentada pelo Handler |
| `ModelNotFoundException` (`findOrFail()`, `firstOrFail()`) | 404 `{"message": "Not Found"}` | 404, apresentada pelo Handler |
| Qualquer outra | Reportada e depois `Handler::renderJson()` | Reportada e depois `Handler::render()` |

Um "cliente JSON" é um pedido cujo cabeçalho `Accept` contém `application/json`, ou um pedido AJAX (`X-Requested-With: XMLHttpRequest`).

## Interromper um pedido

O `abort()` interrompe o pedido com um erro HTTP a partir de qualquer ponto do seu código:

```php
abort(404);
abort(403, 'You cannot edit this post.');
abort(429, 'Slow down.', ['Retry-After' => '60']);
```

Lança uma `Luany\Framework\Exceptions\HttpException`; também a pode lançar diretamente:

```php
use Luany\Framework\Exceptions\HttpException;

throw new HttpException(409, 'This slug is already taken.');
```

Sem mensagem, é usada uma razão padrão: `Bad Request`, `Unauthorized`, `Forbidden`, `Not Found`, `Method Not Allowed`, `Unprocessable Content`, `Too Many Requests`, `Internal Server Error`, ou `HTTP Error` para outros códigos. As mensagens são escapadas em HTML quando apresentadas, por isso podem conter dados do utilizador com segurança.

## O handler de exceções

O `app/Exceptions/Handler.php` estende `Luany\Framework\Exceptions\Handler` e é associado no `bootstrap/app.php`, com o modo de debug obtido de `APP_DEBUG`:

```php
$app->singleton(
    \Luany\Framework\Exceptions\Handler::class,
    fn() => new App\Exceptions\Handler((bool) Env::get('APP_DEBUG', false))
);
```

Para cada exceção, o Kernel chama `report()` e depois `render()` — ou [`renderJson()`](#apis-json) quando o pedido espera JSON.

### Apresentação

O método `render()` base produz:

| Status | Debug desligado | Debug ligado |
| --- | --- | --- |
| 4xx | `<h1>404 — Not Found</h1>` | Igual |
| 5xx | `<h1>500 — Server Error</h1>` | Página de debug: classe da exceção, mensagem, ficheiro, linha, pedido e stack trace |

Os textos seguem o idioma do visitante (framework 1.23): com `APP_LOCALE=pt`, um 404 diz "Página não encontrada". Veja [Textos dos erros](localization.md#textos-dos-erros). As respostas JSON mantêm o texto em inglês.

O Handler do skeleton apresenta as suas próprias vistas:

| Status | Vista |
| --- | --- |
| 404 | `views/errors/404.lte` |
| 5xx | `views/errors/500.lte` (a página de debug quando `APP_DEBUG=true`) |
| Outros 4xx | Recorre ao handler base |

O [starter em português](portuguese.md#começar-um-projeto) tem uma só vista para todos os erros, `views/errors/erro.lte`, com os textos em `lang/`. O seu middleware `PaginasDeErro` mostra também nessa vista um formulário expirado (419) e demasiados pedidos (429).

Edite essas vistas à vontade — estendem o layout principal. Para adicionar páginas para outros status, procure a vista pelo código de status:

```php
public function render(\Throwable $e): Response
{
    $status = $this->statusCodeFor($e);

    if ($status >= 500 && $this->debug) {
        return parent::render($e);
    }

    $view = is_file(app()->viewsPath("errors/{$status}.lte"))
        ? "errors.{$status}"
        : ($status >= 500 && is_file(app()->viewsPath('errors/500.lte')) ? 'errors.500' : null);

    if ($view === null) {
        return parent::render($e);
    }

    return Response::make(view($view, ['exception' => $e]), $status)
        ->withHeaders($this->headersFor($e));
}
```

Depois crie `views/errors/403.lte`, `views/errors/419.lte` e assim por diante.

| Método auxiliar | Devolve |
| --- | --- |
| `statusCodeFor($e)` | O status da `HttpException`, 422 para validação, 404 / 405 para routing, 404 para `ModelNotFoundException`, caso contrário 500 |
| `headersFor($e)` | `Allow` para 405, os cabeçalhos da `HttpException`, caso contrário `[]` |

> **Aviso** Nunca ative o `APP_DEBUG` em produção. A página de debug revela caminhos de ficheiros, a mensagem da exceção e o stack trace.

### Reporte de exceções

O `report()` regista a exceção através do [logger](logging.md) ao nível `error`, com a exceção (e o respetivo trace) no contexto. As exceções cuja classe consta de `$dontReport` são ignoradas. A lista predefinida do framework é:

```php
protected array $dontReport = [
    \Luany\Framework\Exceptions\HttpException::class,
    \Luany\Framework\Exceptions\ValidationException::class,
    \Luany\Core\Exceptions\RouteNotFoundException::class,
    \Luany\Core\Exceptions\MethodNotAllowedException::class,
];
```

A `ModelNotFoundException` do luany/database também nunca é reportada: um registo em falta é um 404, não um erro.

Para ignorar mais exceções, volte a declarar a lista no seu Handler e mantenha as predefinidas:

```php
protected array $dontReport = [
    \Luany\Framework\Exceptions\HttpException::class,
    \Luany\Framework\Exceptions\ValidationException::class,
    \Luany\Core\Exceptions\RouteNotFoundException::class,
    \Luany\Core\Exceptions\MethodNotAllowedException::class,
    \App\Exceptions\PaymentDeclinedException::class,
];
```

> **Nota** Os projetos criados a partir de um skeleton anterior ao 1.4.2 declaram `protected array $dontReport = [];` em `app/Exceptions/Handler.php`, o que substitui a lista predefinida e regista no log cada 404 e cada `abort()` como erro. Apague essa linha.

Sobreponha o `report()` para enviar as exceções para outro destino:

```php
public function report(\Throwable $e): void
{
    if (!$this->shouldReport($e)) {
        return;
    }

    parent::report($e);               // continua a escrever no log
    \Sentry\captureException($e);
}
```

As exceções lançadas dentro do `report()` são ignoradas, para que um reporter avariado nunca esconda a página de erro original.

## APIs JSON

Os pedidos que esperam JSON nunca recebem uma página de erro em HTML. Os erros HTTP e de validação usam o formato JSON do Kernel apresentado [acima](#como-as-exceções-se-tornam-respostas); todas as outras exceções são reportadas e depois apresentadas pelo `Handler::renderJson()`:

| Status | Debug desligado | Debug ligado |
| --- | --- | --- |
| 4xx | `{"message": "Not Found"}` (a mensagem do `abort()` ou a frase de estado) | Acrescenta `exception`, `file`, `line`, `trace` |
| 5xx | `{"message": "Server Error"}` | A mensagem real, mais `exception`, `file`, `line`, `trace` |

```json
{
    "message": "Server Error"
}
```

O status e os cabeçalhos vêm de `statusCodeFor()` e `headersFor()`. Sobreponha o `renderJson()` para mudar o formato da sua API:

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

## Quando o próprio handler falha

Se nenhum Handler estiver associado, ou se o `render()` / `renderJson()` lançar uma exceção, o Kernel recorre a respostas simples: o status e a mensagem escapada da exceção HTTP, `405` com `Allow`, `404`, ou um 500 genérico (`{"message": "Server Error"}` para clientes JSON), e regista no log a exceção inesperada.
