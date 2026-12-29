# Cache de dados

`cache()` guarda valores entre pedidos: o resultado de um cálculo demorado, a resposta de uma API externa. Disponível a partir do framework 1.19. Para guardar páginas inteiras, use a [cache de páginas](page-cache.md).

```php
$rates = cache()->remember('rates', 3600, fn () => $api->rates());
```

A primeira chamada executa a função e guarda o resultado. Durante a hora seguinte, todos os pedidos recebem o valor guardado.

## Valores que acompanham a base de dados

Com `watch: true`, o valor também é esquecido quando mudam os dados de que foi calculado:

```php
$total = cache()->remember('orders.total', 3600, fn () => Order::query()->where('paid', 1)->count(), watch: true);
```

Não há nada para esquecer à mão. O framework vê que linhas e tabelas a função leu, e uma escrita numa delas através da aplicação esquece o valor, em todos os processos. As regras são as da [cache de páginas](page-cache.md#como-as-páginas-são-esquecidas).

Nada é guardado, e a função é executada de cada vez, onde as leituras não podem ser observadas: dentro de uma transação, com `PAGE_CACHE=false` ou com uma ligação PDO própria.

## Métodos

| Método | Efeito |
| --- | --- |
| `remember($key, $ttl, $callback, watch: false)` | O valor guardado, ou o resultado da função, que fica guardado. |
| `get($key, $default = null)` | O valor, ou o valor por omissão. |
| `has($key)` | Se existe um valor. Um `null` guardado conta. |
| `put($key, $value, $ttl = null)` | Guarda. |
| `add($key, $value, $ttl = null)` | Guarda só se não houver valor. Devolve se guardou. |
| `pull($key, $default = null)` | O valor, que é depois esquecido. |
| `forget($key)` | Esquece um valor. |
| `increment($key, $by = 1, $ttl = null)` / `decrement(…)` | Soma a um inteiro e devolve-o. Pedidos em simultâneo contam todos. O `$ttl` é para um número que começa agora. |
| `flush()` | Esquece todos os valores, bloqueios e páginas guardadas. |

`$ttl` é um número de segundos ou um `DateInterval`. `null` mantém o valor até ser esquecido.

Os valores podem ser tudo o que `serialize()` aceita: números, texto, arrays, enums e a maioria dos objetos. Closures e ligações são recusadas.

> **Aviso** Os valores são partilhados por todos os visitantes. Quando um valor pertence a um utilizador, ponha o utilizador na chave: `"cart.{$userId}"`. Não guarde HTML com um formulário: o token CSRF é de um só visitante.

## Bloqueios

Um bloqueio deixa um processo de cada vez fazer algo, como uma importação iniciada duas vezes:

```php
$lock = cache()->lock('import', seconds: 300);

if ($lock->acquire()) {
    try {
        $importer->run();
    } finally {
        $lock->release();
    }
}
```

- `acquire(wait: 5)` continua a tentar durante até 5 segundos.
- O bloqueio liberta-se sozinho passados `seconds`, para o caso de o processo parar. Dê mais tempo do que o trabalho pode demorar.
- `release()` nunca liberta um bloqueio que já passou para outro processo.

## Com a cache de páginas

Uma página guardada com `->cache()` que usou um valor é esquecida quando o valor muda, e não dura mais do que ele. A exceção é o resultado de `increment()` e `decrement()`: uma página que o mostre fica com o número antigo. Leia-o com `get()` se a página o tiver de acompanhar.

## Definições

| `.env` | `config/cache.php` | Por omissão | |
| --- | --- | --- | --- |
| `CACHE_STORE` | `default` | `file` | `file`, ou `array` (em memória, para testes) |
| `CACHE_PATH` | `data.path` | `storage/cache/data` | relativo ao projeto, ou absoluto |

`luany cache:clear` esquece os valores em `CACHE_PATH`, ou em `storage/cache/data` (cli 1.21). Não lê `data.path` de `config/cache.php` nem conhece um armazenamento próprio: use `cache()->flush()` para esses.

Os testes que estendem [`Testing\TestCase`](testing.md) começam com a cache vazia.

Se não for possível escrever na pasta, o erro é registado uma vez e a cache comporta-se como vazia. `increment()` e os bloqueios lançam uma exceção, porque não têm resposta para dar.

### Outro armazenamento

Os ficheiros são partilhados por todos os processos de um servidor. Com vários servidores, ou para usar Redis, implemente `Luany\Framework\Cache\Store` (cinco métodos) e registe-o num provider:

```php
$app->singleton('cache.store', fn () => new RedisStore($redis));
```

## PSR-16

`cache()` implementa `Psr\SimpleCache\CacheInterface`, e o container entrega-a a qualquer classe que peça a interface. Ao contrário da norma, aceita qualquer caractere numa chave.
