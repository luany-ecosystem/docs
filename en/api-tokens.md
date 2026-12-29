# API Tokens

A mobile app or a script has no session: it sends a token with every request. Available since framework 1.20.

## Setup

Create the table with a [migration](migrations.md):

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

## Creating a token

```php
$token = apiTokens()->create($user, 'Mobile app', ['orders.read'], expiresIn: 90 * 86400);
```

Show it to the user now: only its SHA-256 is stored, so nobody can read it again. The abilities are names of your choice. Without them the token can do everything its user can; without `expiresIn` it lasts until it is revoked.

## Accepting tokens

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

Inside, `auth()->user()` is the user of the token and `auth()->token()` the token: `auth()->token()->can('orders.write')`. [Authorization](authorization.md) rules work as usual, so a token never does more than its user may.

| Answer | When |
| --- | --- |
| `401` | No token, or one that is wrong, expired or revoked |
| `403` | The token lacks an ability |

These routes never use the session, and a request with a token needs no CSRF token.

## Managing tokens

```php
foreach (apiTokens()->of($user) as $token) {
    echo $token->name, $token->lastUsedAt, $token->expiresAt;   // Unix times
}
apiTokens()->revoke($user, $id);   // only if it belongs to $user
apiTokens()->revokeAll($user);
apiTokens()->prune();              // delete the expired ones
```

Changing the password does not revoke tokens. If the account may have been in other hands, call `revokeAll()`.

Add [rate limiting](middleware.md#rate-limiting) to your API, and always serve it over HTTPS.
