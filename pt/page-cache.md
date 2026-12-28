# Cache de páginas

Marque uma rota com `->cache()`. A página é guardada da primeira vez que é gerada e servida da cache até os dados que mostra mudarem. Não há chaves de cache para gerir: o framework sabe o que cada página leu da base de dados, e cada escrita esquece exatamente as páginas que afeta. Disponível desde o framework 1.17 (com core 1.5 e database 1.12).

```php
Route::get('/produtos/{id}', [ProdutoController::class, 'show'])->cache(ttl: 3600);
```

## Porquê

Uma página servida da cache não passa pelo controlador, pelas consultas nem pelo template. Na aplicação custa cerca de 20 µs, ou cerca de 100 µs quando a página tem um token CSRF, porque é preciso abrir a sessão do visitante:

| Página (no processo, p50) | Gerada | Da cache | |
|---|---:|---:|---:|
| Uma listagem com 3 consultas, com um token CSRF no layout | 3,0 ms | 100 µs | cerca de 30× |
| A mesma listagem sem o token | 2,8 ms | 20 µs | cerca de 140× |
| 20 linhas de uma consulta, sem layout | 130 µs | 18 µs | cerca de 6–7× |

Medido com [`bin/page-cache.sh`](https://github.com/luany-ecosystem/luany-benchmarks) num portátil: compare as proporções, não os tempos absolutos. Os projetos criados com o esqueleto 1.9 ou o starter 1.2 e anteriores têm um token no layout (`<meta name="csrf-token">`); se o seu JavaScript não o lê, retire essa linha e as páginas são servidas sem sessão (ver [CSRF](csrf.md#pedidos-em-javascript)).

Quanto mais barata for a página de gerar, menor é o ganho. Páginas com várias consultas, relações ou templates pesados são as que mais ganham.

## Ativar

A cache está ligada por omissão, mas só a usam as rotas marcadas com `->cache()`. As outras rotas não pagam nada.

```php
Route::get('/', [HomeController::class, 'index'])->cache(ttl: 600);
Route::get('/produtos', [ProdutoController::class, 'index'])->cache(ttl: 600);
Route::get('/menu', [MenuController::class, 'show'])->cache(ttl: 600, tags: ['menu']);
```

- **`ttl`** (segundos, obrigatório, pelo menos 1) é uma rede de segurança. Normalmente as páginas são esquecidas muito antes, quando os seus dados mudam.
- **`tags`** são etiquetas próprias, para dados que a base de dados não vê (ver [Dados que a cache não vê](#dados-que-a-cache-não-vê)).

As definições sobrevivem a `luany route:cache` e `luany optimize`. Em português ([luany/pt](portuguese.md)): `Rota::get(...)->cache(3600)` ou `->cache(ttl: 600, etiquetas: ['menu'])`.

A `connection` da aplicação (luany/database 1.12 ou posterior) é observada automaticamente. Sem luany/database, as páginas só são esquecidas pelo TTL, pelas etiquetas próprias e pelos comandos abaixo.

## O que é guardado

Uma página só é guardada quando nada a torna pessoal:

| Condição | Porquê |
|---|---|
| `GET` ou `HEAD` | os outros métodos alteram coisas |
| Estado 200 | erros e redirecionamentos não são páginas para partilhar |
| A resposta não define nenhum cookie | um cookie destina-se a um visitante |
| Nada foi escrito na base de dados durante o pedido | a página é o resultado de uma ação |
| Sem cabeçalho `Authorization` | os clientes de API veem os seus próprios dados |
| A sessão do visitante só tem o token CSRF | ver abaixo |

As páginas variam por esquema, host, caminho, query string, locale (as regras da [Localização](localization.md): o cookie `app_locale`, depois `Accept-Language`) e HTML ou JSON (`Accept: application/json`). O `HEAD` é servido a partir da página do `GET`, sem o corpo.

### Visitantes com sessão

Visitantes com sessão iniciada, ou com mensagens flash, dados antigos de formulários, um carrinho ou qualquer outra coisa na sessão, recebem sempre uma página gerada de novo. Um visitante cuja sessão só tem o token CSRF recebe a página partilhada: quem já viu um formulário continua a beneficiar da cache.

### Tokens CSRF

As páginas podem ter formulários. Enquanto uma página está a ser guardada, `csrf_token()` e `csrf_field()` devolvem um marcador e não tocam em nenhuma sessão. Cada resposta, tanto a que guarda a página como cada uma servida a partir dela, leva no lugar do marcador o token do próprio visitante. Um visitante sem sessão recebe uma, exatamente como se a página tivesse sido gerada.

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
| `X-Luany-Cache: bypass` com `X-Luany-Cache-Reason` | não foi guardada, e porquê: `status 404`, `sets a cookie`, `session holds data`, `wrote to the database`, `authorization header`… |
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

## Vários servidores

Todos os servidores têm de ver a mesma pasta da cache. Caso contrário, uma escrita tratada por um servidor não esquece as páginas guardadas por outro. Ponha `PAGE_CACHE_PATH` num armazenamento partilhado pelos servidores, ou desligue a cache (`PAGE_CACHE=false`) e use a cache da sua CDN ou proxy.

## Limites

- **As páginas pessoais não vão para a cache.** Ainda não há variantes por utilizador.
- **A análise é feita sobre o SQL.** É conservadora: na dúvida, esquece mais do que o necessário. Os dados escritos fora da ligação da aplicação precisam de etiquetas próprias, de um `flush()` ou do TTL.
- **Uma primeira visita continua a criar uma sessão** quando a página tem um token CSRF, tal como sem a cache.
