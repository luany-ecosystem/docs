# Testes

Os testes podem enviar pedidos à aplicação inteira (middleware, sessão, CSRF, base de dados, vistas) sem servidor web, e verificar o que ela responde. Disponível desde a framework 1.18.

## Preparação

O skeleton já vem pronto: corra os testes com `composer test`. O `phpunit.xml` escolhe o ambiente de testes e uma base de dados em memória:

```xml
<php>
    <env name="APP_ENV" value="testing"/>
    <env name="APP_DEBUG" value="false"/>
    <env name="DB_CONNECTION" value="sqlite"/>
    <env name="DB_NAME" value=":memory:"/>
    <env name="MAIL_MAILER" value="array"/>
</php>
```

## Um primeiro teste

`luany make:test Feature/Post` cria uma classe que estende `Luany\Framework\Testing\TestCase`:

```php
namespace Tests\Feature;

use Luany\Framework\Testing\TestCase;

class PostTest extends TestCase
{
    public function test_um_artigo_e_criado(): void
    {
        $this->migrate();

        $this->post('/posts', ['title' => 'Olá', 'body' => 'Mundo'])->assertRedirect('/posts');

        $this->get('/posts')->assertOk()->assertSee('Olá');
        $this->assertDatabaseHas('posts', ['title' => 'Olá']);
    }
}
```

Cada teste arranca a aplicação uma vez e representa um visitante: a sessão e os cookies mantêm-se de um pedido para o seguinte. O token CSRF é enviado automaticamente.

> **Nota** `migrate()` corre as suas migrations. Com `DB_NAME=:memory:`, cada teste começa com uma base de dados vazia. Recusa correr se `APP_ENV` não for `testing`, para nunca tocar por engano numa base de dados real.

## Enviar pedidos

| Método | |
|---|---|
| `get($uri, $headers = [])` | |
| `post()`, `put()`, `patch()`, `delete()` `($uri, $data = [], $headers = [])` | Campos de formulário |
| `json($method, $uri, $data = [], $headers = [])` | Um corpo JSON que pede JSON como resposta |
| `request($method, $uri, $data, $headers, $files)` | Qualquer outro; `$files` tem a forma de `$_FILES` |
| `follow($response)` | Abre a página para onde um redirecionamento leva |
| `actingAs($user)` | Inicia sessão com um utilizador, sem o formulário de login |
| `asNewVisitor()` | A partir daqui: sessão nova, sem cookies e com outro endereço |
| `withHeaders([...])`, `withCookie($name, $value)` | Para todos os pedidos seguintes |
| `withoutCsrfToken()` | Para testar que um pedido sem o token é recusado |
| `withoutExceptionHandling()` | O que a aplicação lança chega ao teste, em vez de uma página de erro |

```php
$this->get('/dashboard')->assertRedirect('/login');
$this->actingAs($user)->get('/dashboard')->assertOk();
```

## Verificar a resposta

| Método | Passa quando |
|---|---|
| `assertStatus(201)`, `assertOk()`, `assertNotFound()`, `assertForbidden()` | o status é esse |
| `assertRedirect('/posts')` | redireciona para lá (ou para qualquer lado, sem argumento) |
| `assertSee('Tom & Jerry')`, `assertDontSee()` | a página mostra o texto, com o escape de `{{ }}` |
| `assertSeeHtml('<h1>')` | a página contém este HTML |
| `assertJson(['ok' => true])`, `assertJsonPath('user.name', 'Ana')` | o JSON contém estes valores |
| `assertHeader('Content-Type', …)` | o cabeçalho existe, com este valor |
| `assertInvalid('email')`, `assertValid()` | a validação falhou nestes campos, ou em nenhum |
| `assertSessionHas('cart')` | a sessão tem a chave |

`status()`, `body()`, `json()` e `header()` devolvem os próprios valores.

```php
$this->post('/posts', ['title' => ''])->assertInvalid('title');
$this->json('GET', '/api/posts')->assertOk()->assertJsonPath('data.0.title', 'Olá');
```

## Base de dados e email

`assertDatabaseHas($table, $values)`, `assertDatabaseMissing()` e `assertDatabaseCount($table, $rows)` consultam as tabelas. `emails()` devolve o que foi enviado, com `MAIL_MAILER=array`:

```php
$this->post('/forgot-password', ['email' => 'ana@example.com']);
$this->assertCount(1, $this->emails());
```

## Modo worker

`AssertsNoStateLeaks` prova que um pedido não deixa nada para o seguinte. Ver [Modo worker](worker-mode.md#provar-stateleakdetector).
