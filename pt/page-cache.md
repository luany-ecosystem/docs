# Cache de páginas

Marque uma rota com `->cache()`. A página é guardada da primeira vez que é gerada e servida da cache até os dados que mostra mudarem. Não há chaves de cache para gerir: o framework sabe o que cada página leu da base de dados, e cada escrita esquece exatamente as páginas que afeta. Disponível desde o framework 1.17 (com core 1.5 e database 1.12).

> **Aviso** Use o framework 1.18 ou posterior. No 1.17, uma página em cache saltava o middleware da sua rota (chaves de API, limites de pedidos), e o token CSRF de um visitante podia chegar a outro. Se ainda não pode atualizar, defina `PAGE_CACHE=false`.

```php
Route::get('/produtos/{id}', [ProdutoController::class, 'show'])->cache(ttl: 3600);
```

## Porquê

Uma página servida da cache não passa pelo controlador, pelas consultas nem pelo template. O que isso poupa depende de quanto a página custa a gerar:

| Página | Gerada | Da cache | |
|---|---:|---:|---:|
| Uma listagem com 3 consultas com índice | 129–216 µs | 30–46 µs | 4–5× |
| A mesma com um formulário (o token CSRF abre a sessão do visitante) | 278–568 µs | 106–200 µs | cerca de 2,7× |
| 20 linhas de uma consulta, sem layout | 66–130 µs | 30–45 µs | 2–3× |

São tempos dentro da aplicação. Por HTTP, a listagem serviu 2,4–3,2× mais pedidos por segundo em modo clássico, e 1,1–1,3× mais em [modo worker](worker-mode.md), onde gerá-la já é rápido. Medido com [`bin/page-cache.sh`](https://github.com/luany-ecosystem/luany-benchmarks#page-cache) num portátil: compare as proporções, não os tempos absolutos.

As páginas com muitas consultas, ou consultas lentas, relações ou templates pesados são as que mais ganham. Se o problema é uma única consulta lenta, crie primeiro o índice.

Os projetos criados com o esqueleto 1.9 ou o starter 1.2 e anteriores têm um token CSRF no layout (`<meta name="csrf-token">`). Se o seu JavaScript não o lê, retire essa linha e as páginas são servidas sem sessão (ver [CSRF](csrf.md#pedidos-em-javascript)).

## Ativar

A cache está ligada por omissão, mas só a usam as rotas marcadas com `->cache()`. As outras rotas não pagam nada.

```php
Route::get('/', [HomeController::class, 'index'])->cache(ttl: 600);
Route::get('/produtos', [ProdutoController::class, 'index'])->cache(ttl: 600);
Route::get('/menu', [MenuController::class, 'show'])->cache(ttl: 600, tags: ['menu']);
```

- **`ttl`** (segundos, obrigatório, pelo menos 1) é uma rede de segurança. Normalmente as páginas são esquecidas muito antes, quando os seus dados mudam.
- **`vary`** guarda uma página para cada valor de um cookie ou cabeçalho que a página use (ver [Páginas que dependem do visitante](#páginas-que-dependem-do-visitante)).
- **`tags`** são etiquetas próprias, para dados que a base de dados não vê (ver [Dados que a cache não vê](#dados-que-a-cache-não-vê)).

As definições sobrevivem a `luany route:cache` e `luany optimize`. Em português ([luany/pt](portuguese.md)): `Rota::get(...)->cache(3600)` ou `->cache(ttl: 600, etiquetas: ['menu'], variar: ['cookie:moeda'])`.

O middleware corre em todos os pedidos, com ou sem cache. A cache só substitui a ação da rota (o controlador, as suas consultas e o template).

A `connection` da aplicação (luany/database 1.12 ou posterior) é observada automaticamente. Sem luany/database, as páginas só são esquecidas pelo TTL, pelas etiquetas próprias e pelos comandos abaixo.

## O que é guardado

Uma página só é guardada quando nada a torna pessoal:

| Condição | Porquê |
|---|---|
| `GET` | os outros métodos alteram coisas; o `HEAD` é respondido a partir da página guardada |
| Estado 200 | erros e redirecionamentos não são páginas para partilhar |
| A resposta não define nenhum cookie | um cookie destina-se a um visitante |
| Nada foi escrito na base de dados durante o pedido | a página é o resultado de uma ação |
| Sem cabeçalho `Authorization` | os clientes de API veem os seus próprios dados |
| A sessão do visitante só tem o token CSRF | ver abaixo |
| A ação não lê nenhum cookie, cabeçalho ou endereço do visitante, nem um atributo definido por middleware que leu um deles, exceto os indicados em `vary` | a página podia depender dele |

As páginas variam por esquema, host, caminho, query string, locale (as regras da [Localização](localization.md): o cookie `app_locale`, depois `Accept-Language`) e HTML ou JSON (`Accept: application/json`).

### Páginas que dependem do visitante

Uma página cuja ação lê `$request->cookie()`, `$request->header()` ou `$request->ip()` não é guardada, porque o visitante seguinte pode ter outro valor. Indique aqueles de que depende, e fica guardada uma página para cada valor:

```php
Route::get('/precos', [PrecoController::class, 'index'])
    ->cache(ttl: 600, vary: ['cookie:moeda', 'header:X-Pais']);
```

O mesmo vale para o middleware. Quando este lê um cookie, um cabeçalho ou o endereço, e a ação usa um atributo do pedido, a página não é guardada: o atributo pode vir do que foi lido. Indique o atributo, ou o cookie de onde vem:

```php
// O middleware faz $request->setAttribute('moeda', $request->cookie('moeda', 'EUR'));
Route::get('/precos', [PrecoController::class, 'index'])
    ->middleware(MoedaMiddleware::class)
    ->cache(ttl: 600, vary: ['attribute:moeda']);
```

> **Aviso** Há duas coisas que não são detetadas, e a página é guardada como se fosse igual para todos:
> - ler `$_COOKIE` ou `$_SERVER` diretamente;
> - middleware que passa o que leu de outra forma: `config()`, um serviço do contentor, um valor partilhado com as views.
>
> Indique o cookie ou cabeçalho em `vary`, ou não ponha a página em cache.

### Visitantes com sessão

Visitantes com sessão iniciada, ou com mensagens flash, dados antigos de formulários, um carrinho ou qualquer outra coisa na sessão, recebem sempre uma página gerada de novo. Um visitante cuja sessão só tem o token CSRF recebe a página partilhada: quem já viu um formulário continua a beneficiar da cache.

### Tokens CSRF

As páginas podem ter formulários. Enquanto uma página está a ser guardada, `csrf_token()` e `csrf_field()` devolvem um marcador, aleatório em cada página, e não tocam em nenhuma sessão. Cada resposta, tanto a que guarda a página como cada uma servida a partir dela, leva no lugar do marcador o token do próprio visitante. Um visitante sem sessão recebe uma, exatamente como se a página tivesse sido gerada.

## Como as páginas são esquecidas

Cada instrução que a ligação da aplicação executa é analisada: o ORM, o query builder e as chamadas `query()` / `statement()` em SQL escrito à mão.

- Uma página lembra-se do que leu:
  - tabelas inteiras (listagens);
  - linhas lidas pela chave (`find()`, `where('id', …)`, `id IN (…)`, relações `belongsTo`);
  - para qualquer outra condição, a tabela inteira.
- Uma escrita esquece o que alterou:
  - **criar** um produto esquece as listagens que mostram produtos, não a página de cada produto;
  - **atualizar ou apagar** o produto 1 esquece `/produtos/1` e as listagens, não `/produtos/2`;
  - uma **atualização ou eliminação que não é pela chave** (`where('categoria_id', 3)->update(...)`) esquece todas as páginas que leram produtos.
- **Transações**: as escritas contam quando a transação mais externa faz commit; um rollback não muda nada.
- **Outros processos**: um worker de filas, um cron ou outro worker do PHP-FPM esquecem as mesmas páginas, porque a cache vive em ficheiros que todos partilham.
- **Escritas durante a geração**: se os dados mudarem enquanto uma página está a ser gerada, essa página nunca é servida. Ela guarda as versões que os seus dados tinham *antes* de os ler.

As instruções que a análise não consegue seguir (DDL, `CALL`, `MERGE`, CTEs que escrevem) esquecem todas as páginas.

Um teste corre 10 000 operações aleatórias e compara cada página servida com a base de dados. Inclui visitas, escritas pelo ORM e pelo query builder, SQL escrito à mão, transações confirmadas e revertidas, e escritas de outra ligação.

## Dados que a cache não vê

As escritas que não passam pela ligação da aplicação são invisíveis: um PDO criado por si, outra aplicação a escrever na mesma base de dados, ficheiros, APIs externas. Para esses casos:

- dê à rota etiquetas próprias e esqueça-as quando os dados mudarem:

  ```php
  Route::get('/tempo', [TempoController::class, 'show'])->cache(ttl: 300, tags: ['tempo']);

  // depois de obter uma nova previsão
  page_cache()?->forget('tempo');
  ```

- ou esqueça tudo: `page_cache()?->flush()`;
- e escolha um TTL aceitável para o caso de ambos ficarem esquecidos.

`page_cache()` devolve `null` quando a cache está desligada.

## Comandos que esquecem tudo

A partir do luany/cli 1.19, estes comandos esquecem todas as páginas em cache, porque alteram dados ou código fora da aplicação:

| Comando | Porquê |
|---|---|
| `luany migrate`, `migrate:rollback`, `migrate:fresh` | o esquema e os dados mudaram |
| `luany db:seed` | os seeders escrevem pela ligação da própria CLI |
| `luany optimize` | corre em cada deploy: o código e os templates mudaram |
| `luany cache:clear` | limpa as vistas compiladas e as páginas em cache |

Escrevem um token novo no ficheiro `epoch` da cache, e todos os processos em execução (clássicos ou em [modo worker](worker-mode.md)) deixam logo de servir as páginas antigas. Escrever qualquer conteúdo novo nesse ficheiro a partir dos seus scripts tem o mesmo efeito.

## Depuração

Com `APP_DEBUG=true`, as páginas são verificadas mas sempre geradas, porque os templates mudam sem os dados mudarem. A resposta diz o que a produção faria:

| Cabeçalho | Significado |
|---|---|
| `X-Luany-Cache: miss` | a página foi gerada e guardada |
| `X-Luany-Cache: hit (rendered anyway: debug mode)` | existe uma página guardada válida |
| `X-Luany-Cache: bypass` com `X-Luany-Cache-Reason` | não foi guardada, e porquê: `status 404`, `sets a cookie`, `session holds data`, `wrote to the database`, `authorization header`, `reads cookie:moeda`… |
| `X-Luany-Cache-Tags` | aquilo de que a página depende, por exemplo `row:produtos:1, table:categorias` |

```bash
curl -sI http://localhost:8000/produtos/1 | grep -i x-luany
```

## Definições

| `.env` | `config/cache.php` | Omissão | |
|---|---|---|---|
| `PAGE_CACHE` | `pages.enabled` | `true` | `false` desliga a cache |
| `PAGE_CACHE_PATH` | `pages.path` | `storage/cache/pages` | relativo ao projeto, ou absoluto |
| `PAGE_CACHE_MAX_MB` | `pages.max_mb` | `256` | acima disto são removidas as páginas expiradas e depois as mais antigas |

Em [modo worker](worker-mode.md), os corpos das páginas ficam também em memória (256 por processo); a validade é sempre confirmada nos ficheiros.

Se não for possível escrever na pasta, a aplicação continua sem a cache e o erro fica registado uma vez no log. A CLI e o servidor web correm muitas vezes com utilizadores diferentes: ambos têm de poder escrever nela.

## Vários servidores

Todos os servidores têm de ver a mesma pasta da cache. Caso contrário, uma escrita tratada por um servidor não esquece as páginas guardadas por outro. Ponha `PAGE_CACHE_PATH` num armazenamento partilhado pelos servidores, ou desligue a cache (`PAGE_CACHE=false`) e use a cache da sua CDN ou proxy.

## Limites

- **As páginas pessoais não vão para a cache.** Ainda não há variantes por utilizador.
- **A análise é feita sobre o SQL.** É conservadora: na dúvida, esquece mais do que o necessário. Os dados escritos fora da ligação da aplicação precisam de etiquetas próprias, de um `flush()` ou do TTL.
- **Uma primeira visita continua a criar uma sessão** quando a página tem um token CSRF, tal como sem a cache.
