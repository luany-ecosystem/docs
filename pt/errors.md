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

O `Luany\Framework\Exceptions\Handler` transforma as exceções em páginas e em registos no log. As páginas são as suas vistas, por isso a maioria das aplicações não precisa de um handler próprio.

Para cada exceção, o Kernel chama `report()` e depois `render()` — ou [`renderJson()`](#apis-json) quando o pedido espera JSON.

### Apresentação

Uma página de erro é uma vista. É usada a primeira que existir:

1. `views/errors/{status}.lte`, como `403.lte` ou `419.lte` (formulário expirado);
2. `views/errors/500.lte`, para qualquer outro 5xx;
3. `views/errors/error.lte`, para qualquer status.

O skeleton traz `404.lte`, `500.lte` e `error.lte`, que estendem o layout principal. Edite-as à vontade. Recebem duas variáveis:

| Variável | Valor |
| --- | --- |
| `$status` | `403` |
| `$message` | O texto dado ao `abort()`, ou a razão padrão. Num 5xx é sempre "Server Error", para que os detalhes internos nunca cheguem à página |

Sem vista, a página é `<h1>404 — Not Found</h1>`. Com `APP_DEBUG=true`, um 5xx mostra a página de debug: classe da exceção, mensagem, ficheiro, linha, pedido e stack trace. Se a própria vista de erro falhar, é mostrada a página mínima e a falha fica no log.

Os textos seguem o idioma do visitante (framework 1.23): com `APP_LOCALE=pt`, um 404 diz "Página não encontrada". Veja [Textos dos erros](localization.md#textos-dos-erros). As respostas JSON mantêm o texto em inglês.

### Um handler próprio

Para responder a algumas exceções de outra forma, estenda a classe e indique-a em `bootstrap/app.php`: `Application::create(…, handler: App\Exceptions\Handler::class)`.

```php
namespace App\Exceptions;

class Handler extends \Luany\Framework\Exceptions\Handler
{
    public function render(\Throwable $e): Response
    {
        return $e instanceof PaymentDeclinedException
            ? redirect('/checkout')
            : parent::render($e);
    }
}
```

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
