# Tokens de API

Uma aplicação móvel ou um script não tem sessão: envia um token em cada pedido. Disponível a partir do framework 1.20.

## Preparação

Crie a tabela com uma [migração](migrations.md):

```php
use Luany\Framework\Auth\ApiTokens;

public function up(\PDO $pdo): void
{
    foreach (ApiTokens::createTableSql() as $sql) {
        $pdo->exec($sql);
    }
}

public function down(\PDO $pdo): void
{
    $pdo->exec('DROP TABLE IF EXISTS api_tokens');
}
```

## Criar um token

```php
$token = apiTokens()->create($user, 'Aplicação móvel', ['orders.read'], expiresIn: 90 * 86400);
```

Mostre-o ao utilizador nesse momento: só é guardado o SHA-256, por isso ninguém o pode voltar a ler. As capacidades são nomes à sua escolha. Sem elas, o token pode fazer tudo o que o utilizador pode; sem `expiresIn`, dura até ser revogado.

## Aceitar tokens

```php
use Luany\Framework\Http\Middleware\AuthenticateToken;

Route::middleware(AuthenticateToken::class)->prefix('/api')->group(function () {
    Route::get('/orders', [OrderController::class, 'index']);
    Route::post('/orders', [OrderController::class, 'store'])->middleware(new AuthenticateToken('orders.write'));
});
```

```bash
curl https://example.com/api/orders -H "Authorization: Bearer luany_…"
```

Lá dentro, `auth()->user()` é o utilizador do token e `auth()->token()` o token: `auth()->token()->can('orders.write')`. As regras de [autorização](authorization.md) funcionam como sempre, por isso um token nunca faz mais do que o seu utilizador pode.

| Resposta | Quando |
| --- | --- |
| `401` | Não há token, ou está errado, expirado ou revogado |
| `403` | Falta uma capacidade ao token |

Estas rotas nunca usam a sessão, e um pedido com token não precisa de token CSRF.

## Gerir os tokens

```php
foreach (apiTokens()->of($user) as $token) {
    echo $token->name, $token->lastUsedAt, $token->expiresAt;   // tempos Unix
}
apiTokens()->revoke($user, $id);   // só se pertencer a $user
apiTokens()->revokeAll($user);
apiTokens()->prune();              // apaga os expirados
```

Mudar a palavra-passe não revoga os tokens. Se a conta pode ter estado noutras mãos, chame `revokeAll()`.

Acrescente [limites de pedidos](middleware.md#rate-limiting) à sua API e sirva-a sempre por HTTPS.
