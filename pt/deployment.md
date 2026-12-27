# Deploy

Esta página descreve como colocar uma aplicação Luany em produção: definições de ambiente, dependências, caches, permissões de ficheiros, configuração do servidor web para Apache e Nginx, HTTPS atrás de proxies e migrations.

## Requisitos

- PHP 8.2 ou mais recente com `pdo`, o driver PDO da sua base de dados (`pdo_sqlite`, `pdo_mysql` ou `pdo_pgsql`), `mbstring`, `openssl` e `json`.
- Composer.
- Um servidor web (Apache ou Nginx) com PHP-FPM, ou qualquer servidor capaz de encaminhar todos os pedidos para `public/index.php`.

O Node.js **não** é necessário em produção — serve apenas o `luany dev`.

Execute `luany doctor` no servidor para verificar de uma só vez o PHP, as extensões, o `.env`, a `APP_KEY`, as permissões de armazenamento e a ligação à base de dados (consulte [Comandos](cli.md#doctor)).

## Ambiente

Crie o `.env` no servidor (é ignorado pelo git) a partir do `.env.example` e defina, pelo menos:

```env
APP_NAME="My App"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com
APP_KEY=base64:...
APP_TIMEZONE=UTC

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=myapp
DB_USER=myapp
DB_PASS=secret
```

| Definição | Porquê |
|---|---|
| `APP_ENV=production` | Desativa o live reload e os comportamentos exclusivos de desenvolvimento |
| `APP_DEBUG=false` | Esconde a página de erro de debug (stack traces, caminhos de ficheiros) e desativa `@dump` / `@dd` |
| `APP_KEY` | Gere-a com `luany key:generate` se o ficheiro for novo |
| `DB_CONNECTION` | Defina-a sempre explicitamente |

As variáveis de ambiente reais prevalecem sobre o `.env` — tanto na aplicação como na CLI —, pelo que as plataformas de containers podem injetar as definições em vez de distribuírem um ficheiro. `APP_ENV` e `APP_URL` são obrigatórias: o bootstrap do skeleton lança uma exceção se faltarem. Consulte [Configuração](configuration.md).

Proteja o ficheiro:

```bash
chmod 640 .env
```

Em alternativa, envie para o repositório um [ficheiro de ambiente cifrado](configuration.md#ficheiros-de-ambiente-cifrados) e não guarde nenhum `.env` no servidor: o `.env.production.encrypted` vai com o código e só define `APP_ENV=production` e `LUANY_ENV_KEY_PRODUCTION` no ambiente do servidor (pool do PHP-FPM, unidade systemd, contentor) ou nos secrets do CI.

## Instalar as dependências

Instale sem os pacotes de desenvolvimento e com um autoloader otimizado:

```bash
composer install --no-dev --optimize-autoloader --no-interaction
```

O skeleton já define `optimize-autoloader` no `composer.json`. Se fizer deploy a partir de um artefacto de build, execute o mesmo comando no passo de build e inclua a pasta `vendor/`.

## Migrations da base de dados

Execute as migrations pendentes em cada deploy:

```bash
luany migrate
```

A CLI lê as `DB_*` primeiro do ambiente real e depois do `.env`, pelo que usa a mesma base de dados que a aplicação. O `luany` tem de estar instalado no servidor (`composer global require luany/cli`) ou adicionado como dependência.

> **Aviso** Nunca execute `luany migrate:fresh` em produção — apaga todas as tabelas. Pede confirmação, a menos que seja indicado `--force`, e a resposta predefinida é "Não".

Verifique o que foi executado com `luany migrate:status`; reverta o último lote com `luany migrate:rollback`.

## Caches

### Vistas

O LTE compila os templates para PHP em `storage/cache/views`. Em produção (`APP_DEBUG=false`), um template só é recompilado quando o ficheiro de origem é mais recente do que o ficheiro compilado, pelo que os templates novos são detetados depois de um deploy. Ainda assim, limpe a cache para remover ficheiros compilados obsoletos:

```bash
luany cache:clear
```

Ative o OPcache em produção; os templates compilados são invalidados no OPcache quando são reescritos.

### Rotas

Sem cache, o Kernel HTTP carrega `routes/http.php` e todos os outros ficheiros `routes/*.php` em cada pedido; com o OPcache ativo, isto tem um custo baixo. Quando `storage/cache/routes.php` existe, o Kernel carrega a tabela de rotas a partir dele.

Gere-o no seu script de deploy, depois do `composer install` (consulte [Rotas](routing.md#usar-a-cache-no-kernel)):

```bash
luany route:cache
```

A cache exige ações de controller ou `Route::view()` — o `Route::cache()` lança uma exceção com a lista de todas as rotas com closures. Uma cache desatualizada continua a servir as rotas antigas, por isso volte a gerá-la em **cada** deploy e nunca publique uma cache criada a partir de outros ficheiros de rotas. Mantenha-a fora do controlo de versões — o `.gitignore` do skeleton exclui `/storage/cache/routes.php` desde a 1.4.3 (acrescente a linha em projetos mais antigos).

### Tudo de uma vez: `luany optimize`

Desde a luany/cli 1.17 e a luany/framework 1.15, um só comando escreve todas as caches de produção em `storage/cache/`:

```bash
luany optimize
```

| Ficheiro | Conteúdo |
|---|---|
| `env.php` | o `.env` já interpretado (permissões 0600) |
| `config.php` | todos os `config/*.php` juntos |
| `routes.php` | a tabela de rotas, como o `route:cache` |
| `preload.php` | as classes que um pedido carrega, para o `opcache.preload` (opcional) |

As caches do env e da config tiram de cada pedido a leitura do `.env` e de todos os ficheiros de configuração. No [benchmark público](https://github.com/luany-ecosystem/luany-benchmarks), juntamente com o início preguiçoso da sessão da 1.15, levam uma rota JSON de cerca de 960 para cerca de 3 300 pedidos por segundo.

Regras:

- **Corra-o em cada deploy, depois do `composer install`.** Com `APP_ENV=production` o framework confia nas caches sem comparar datas, por isso uma cache antiga continua a servir valores antigos. Nos outros ambientes, uma cache mais antiga do que o `.env` ou o `config/` é ignorada.
- **Corra-o com o utilizador que serve a aplicação.** Só o dono consegue ler o `env.php`.
- **Os valores da config têm de poder ir para cache**: texto, números, booleanos, `null` e arrays. Uma closure em `config/` faz o comando falhar e indica a chave.
- **Ambientes encriptados**: sem `.env` (consulte [Ambiente](#ambiente)), as caches do env e da config guardariam os segredos desencriptados no disco, por isso não são escritas. `luany optimize --allow-decrypted` escreve-as na mesma. As rotas e o preload vão sempre para cache.
- O comando mantém os ficheiros fora do git através de `storage/cache/.gitignore`.
- **O preload** só é usado quando o PHP é configurado para isso, e o PHP tem de reiniciar depois de cada deploy:

  ```ini
  opcache.preload=/var/www/app/storage/cache/preload.php
  opcache.preload_user=www-data
  ```

`luany optimize:clear` apaga os quatro ficheiros, e a aplicação volta a ler o `.env`, o `config/` e o `routes/`.

### Páginas

A partir do luany/cli 1.19, `luany optimize`, `luany migrate*`, `luany db:seed` e `luany cache:clear` esquecem todas as páginas guardadas pela [cache de páginas](page-cache.md), por isso um deploy ou uma migração nunca deixam páginas antigas para trás. Com vários servidores, ponha `PAGE_CACHE_PATH` num armazenamento partilhado (consulte [Vários servidores](page-cache.md#vários-servidores)).

## Permissões de ficheiros

O utilizador do servidor web (por exemplo, `www-data`) tem de conseguir escrever em:

| Caminho | Utilização |
|---|---|
| `storage/cache/views` | Templates compilados |
| `storage/logs` | Ficheiros de log diários |
| `storage/sessions` | Ficheiros de sessão (criados na primeira utilização) |
| `storage/rate-limits` (ou o seu caminho) | `FileRateLimiter`, se for usado |
| `database/` | Só SQLite: o ficheiro da base de dados **e** a respetiva pasta (o SQLite escreve um journal ao lado) |

Tudo o resto pode ser só de leitura:

```bash
sudo chown -R deploy:www-data /var/www/myapp
sudo find /var/www/myapp -type d -exec chmod 755 {} \;
sudo find /var/www/myapp -type f -exec chmod 644 {} \;
sudo chmod -R ug+rwX /var/www/myapp/storage
sudo chmod 640 /var/www/myapp/.env
```

## Servidor web

Aponte a raiz dos documentos para `public/`. Só `public/` pode estar acessível a partir da web: a raiz do projeto contém o `.env`, `vendor/`, `storage/` e o seu código-fonte.

### Apache

O skeleton inclui `public/.htaccess`. Com o `mod_rewrite` ativo e `AllowOverride All` para a pasta, este ficheiro:

- encaminha para `index.php` todos os pedidos que não correspondam a um ficheiro ou pasta existente;
- passa o cabeçalho `Authorization` ao PHP;
- define `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` e `Permissions-Policy` (com o `mod_headers`);
- bloqueia o acesso a dotfiles e desativa a listagem de pastas.

```apache
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/myapp/public

    <Directory /var/www/myapp/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Descomente o cabeçalho `Strict-Transport-Security` no `.htaccess` assim que o site funcionar apenas em HTTPS, e o exemplo de `Content-Security-Policy` depois de o adaptar aos seus assets.

### Nginx

O Nginx não lê o `.htaccess`; traduza as suas regras para o bloco `server`:

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/myapp/public;
    index index.php;

    charset utf-8;
    client_max_body_size 10m;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    # Nunca servir dotfiles (.env, .git, ...)
    location ~ /\.(?!well-known) {
        deny all;
    }
}
```

Ajuste o socket do PHP-FPM à sua versão do PHP.

## HTTPS e proxies

Sirva o site apenas por HTTPS e redirecione HTTP para HTTPS no servidor web ou no load balancer.

Se o TLS terminar num load balancer ou reverse proxy, o PHP vê HTTP simples vindo do endereço do proxy. Há duas definições que resolvem isso:

1. Confiar no proxy, para que `$request->ip()` e `$request->isSecure()` usem `X-Forwarded-For` / `X-Forwarded-Proto` — por exemplo, em `AppServiceProvider::boot()`:

   ```php
   use Luany\Core\Http\Request;

   Request::setTrustedProxies(['10.0.0.0/8']);
   ```

2. Forçar cookies de sessão seguros — a deteção automática só olha para a flag HTTPS do próprio servidor:

   ```php
   // config/session.php
   return [
       'secure' => true,
   ];
   ```

Defina `APP_URL` com o URL público `https://`, para que `url()` e `route()` gerem links corretos (o `asset()` é relativo à raiz; defina `ASSET_URL` para servir os assets a partir de uma CDN).

## Checklist de deploy

- [ ] `.env` presente com `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL`, `APP_KEY` e definições `DB_*` explícitas; `chmod 640`.
- [ ] `composer install --no-dev --optimize-autoloader`.
- [ ] A raiz dos documentos é `public/`; `.htaccess` do Apache ativo ou regras equivalentes no Nginx.
- [ ] `storage/` (e `database/` no caso do SQLite) com permissão de escrita para o servidor web.
- [ ] `luany migrate` executado.
- [ ] `luany cache:clear` executado; OPcache ativo.
- [ ] `luany optimize` corrido com o utilizador do servidor web (ou a cache de rotas gerada de novo, se for só essa a cache que usa). Também esquece as páginas em cache (luany/cli 1.19).
- [ ] HTTPS obrigatório; proxies de confiança e cookie de sessão `secure` configurados quando atrás de um proxy.
- [ ] `luany doctor` passa sem erros.
- [ ] Logs em `storage/logs` monitorizados e com rotação.

Consulte a checklist de [Segurança](security.md) para os pontos ao nível da aplicação.
