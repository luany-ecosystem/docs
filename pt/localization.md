# Localização

O tradutor do Luany carrega textos a partir de ficheiros PHP em `lang/` e escolhe o idioma ativo em cada pedido. Não tem dependências externas.

## Ficheiros de tradução

Crie um ficheiro por idioma em `lang/`, na raiz do projeto. Cada um devolve um array **plano** — os pontos nas chaves fazem parte do nome da chave, não indicam aninhamento:

```php
// lang/en.php
return [
    'nav.home'         => 'Home',
    'nav.posts'        => 'Posts',
    'welcome.title'    => 'Welcome, :name!',
    'footer.copyright' => '© :year :name',
];
```

```php
// lang/pt.php
return [
    'nav.home'      => 'Início',
    'nav.posts'     => 'Artigos',
    'welcome.title' => 'Bem-vindo, :name!',
];
```

## Traduzir textos

```php
__('nav.home');                                     // 'Home'
__('welcome.title', ['name' => 'Ana']);             // 'Welcome, Ana!'
__('footer.copyright', ['year' => date('Y'), 'name' => 'Luany']);
```

Nas vistas LTE:

```lte
<html lang="{{ locale() }}">
...
<a href="{{ route('home') }}">{{ __('nav.home') }}</a>
```

Ordem de pesquisa: o idioma ativo, depois o idioma de recurso (fallback) e, por fim, a **própria chave** — uma tradução em falta mostra `nav.home` em vez de um texto vazio. Os placeholders escrevem-se `:name` no texto e são passados sem os dois pontos.

O `locale()` devolve o código do idioma ativo.

## Configuração

O tradutor lê o `config/app.php` e recorre às variáveis de ambiente em alternativa:

| Definição | Chave de configuração | Ambiente | Predefinição |
| --- | --- | --- | --- |
| Idioma predefinido | `app.locale` | `APP_LOCALE` | `'en'` |
| Idioma de recurso | `app.fallback_locale` | `APP_FALLBACK_LOCALE` | `'en'` |
| Idiomas suportados | `app.supported_locales` | `APP_SUPPORTED_LOCALES` (separados por vírgulas) | `[locale, fallback]` |

O `config/app.php` do skeleton lista apenas o inglês. Adicione todos os idiomas que disponibilizar:

```php
'locale'            => env('APP_LOCALE', 'en'),
'fallback_locale'   => 'en',
'supported_locales' => ['en', 'pt'],
```

Os idiomas fora de `supported_locales` são rejeitados: o `setLocale()` ignora-os. Inclua também aí o idioma predefinido — se faltar, o tradutor arranca com o idioma de recurso quando este é suportado; caso contrário, com o primeiro idioma suportado.

## Detetar o idioma em cada pedido

Adicione o `LocaleMiddleware` ao middleware global em `app/Http/Kernel.php`:

```php
use Luany\Framework\Http\Middleware\LocaleMiddleware;

protected array $middleware = [
    LiveReloadMiddleware::class,
    CsrfMiddleware::class,
    LocaleMiddleware::class,
];
```

Em cada pedido, escolhe o primeiro idioma suportado de entre:

1. o cookie `app_locale` — a escolha explícita do utilizador;
2. o cabeçalho `Accept-Language` — a preferência do browser, por qualidade (`pt-PT,pt;q=0.9,en;q=0.8` → `pt`; as entradas com `q=0` são ignoradas);
3. o idioma predefinido — `config('app.locale')` e depois a variável de ambiente `APP_LOCALE`, a mesma definição que o tradutor usa;
4. `'en'`, quando é suportado — caso contrário, o tradutor mantém o idioma com que arrancou.

Só é usada a subetiqueta de idioma principal: tanto `pt-BR` como `pt-PT` selecionam `pt`.

## Permitir que os utilizadores mudem de idioma

Defina o cookie `app_locale` e reencaminhe o utilizador para a página anterior. Redirecione apenas para um `Referer` do mesmo host, para evitar um open redirect:

```php
use Luany\Core\Http\Request;
use Luany\Core\Routing\Route;
use Luany\Framework\Support\Url;

Route::get('/locale/{locale}', function (Request $request, string $locale) {
    if (!app('translator')->isSupported($locale)) {
        abort(404);
    }

    $back = Url::sameHostOrFallback($request->header('Referer'), $request->header('Host'));

    return redirect($back)->cookie('app_locale', $locale, time() + 60 * 60 * 24 * 365, secure: $request->isSecure());
})->name('locale');
```

```lte
<a href="{{ route('locale', ['locale' => 'pt']) }}">Português</a>
```

## Locales regionais

Um locale regional recorre à sua língua e depois ao locale de recurso: com `APP_LOCALE=pt_AO`, uma chave é procurada em `lang/pt_AO.php`, depois em `lang/pt.php` e depois em `lang/en.php`. Ponha no ficheiro regional só o que muda.

As mensagens de validação seguem a mesma cadeia. Ficam em inglês até o `lang/{locale}.php` ter uma linha para elas. A tabela completa em português está [no fim desta página](#mensagens-em-português), pronta a copiar.

## Textos dos erros

Os textos das páginas de erro do próprio framework também podem ser traduzidos. Acrescente qualquer um em `lang/{locale}.php`:

```php
// lang/fr.php
return [
    'http.404'  => 'Page introuvable',
    'http.csrf' => 'Cette page a expiré. Actualisez-la et réessayez.',
];
```

Chaves: `http.400`, `http.401`, `http.403`, `http.404`, `http.405`, `http.422`, `http.429`, `http.500`, `http.error` (qualquer outro código), `http.csrf` (formulário expirado), `http.link` (link inválido) e `http.action` (recusado por uma política). Um texto dado a `abort()` aparece como o escreveu, e as respostas JSON ficam em inglês.

## Datas

O `format_date()` escreve uma data no locale atual:

```lte
{{ format_date($post->created_at) }}            {{-- 2026-11-23 --}}
{{ format_date($post->created_at, 'long') }}    {{-- November 23, 2026 --}}
```

| Estilo | Inglês |
|---|---|
| `short` (omissão) | `2026-11-23` |
| `medium` | `Nov 23, 2026` |
| `long` | `November 23, 2026` |
| `full` | `Monday, November 23, 2026` |
| `time` | `14:05` |
| `datetime` | `2026-11-23 14:05` |

O inglês vem com o framework. Os outros locales usam a extensão `intl`, que escreve cada estilo como nessa língua; sem ela, as datas ficam em inglês. As datas são mostradas no fuso da aplicação (`APP_TIMEZONE`).

## Servidores de longa duração

Com PHP-FPM cada pedido começa do zero. Em servidores de longa duração (Swoole, RoadRunner, workers do FrankenPHP) o tradutor é partilhado entre pedidos: registe o `LocaleMiddleware` para cada pedido definir o seu locale — caso contrário todos os pedidos usam o locale por omissão.

## O tradutor

O tradutor é o `Luany\Framework\Support\Translator`, registado como `translator`:

| Método | Descrição |
| --- | --- |
| `get($key, $replace = [])` | Traduz (é o que o `__()` chama) |
| `setLocale($locale)` | Muda o idioma ativo; os idiomas não suportados são ignorados |
| `getLocale()` | Idioma ativo |
| `getFallback()` | Idioma de recurso |
| `getSupported()` | Idiomas suportados |
| `isSupported($locale)` | Indica se um idioma é permitido |

```php
app('translator')->setLocale('pt');
```

Cada ficheiro de idioma é carregado uma única vez, na primeira utilização. O tradutor não trata a pluralização — use chaves separadas, como `cart.item` e `cart.items`.

## Mensagens em português

Copie para `lang/pt.php`, ponha `APP_LOCALE=pt` no `.env` e mude o que quiser:

```php
<?php

return [
    'validation.invalid'         => 'O campo :field é inválido.',
    'validation.required'        => 'O campo :field é obrigatório.',
    'validation.string'          => 'O campo :field tem de ser texto.',
    'validation.email'           => 'O campo :field tem de ser um email válido.',
    'validation.numeric'         => 'O campo :field tem de ser um número.',
    'validation.integer'         => 'O campo :field tem de ser um número inteiro.',
    'validation.boolean'         => 'O campo :field tem de ser verdadeiro ou falso.',
    'validation.array'           => 'O campo :field tem de ser uma lista.',
    'validation.date'            => 'O campo :field tem de ser uma data válida.',
    'validation.after'           => 'O campo :field tem de ser uma data depois de :date.',
    'validation.before'          => 'O campo :field tem de ser uma data antes de :date.',
    'validation.date_format'     => 'O campo :field tem de ser uma data no formato :format.',
    'validation.after_or_equal'  => 'O campo :field tem de ser uma data igual ou posterior a :date.',
    'validation.before_or_equal' => 'O campo :field tem de ser uma data igual ou anterior a :date.',
    'validation.min.numeric'     => 'O campo :field tem de ser pelo menos :min.',
    'validation.min.string'      => 'O campo :field tem de ter pelo menos :min caracteres.',
    'validation.min.array'       => 'O campo :field tem de ter pelo menos :min itens.',
    'validation.min.file'        => 'O campo :field tem de ter pelo menos :min kilobytes.',
    'validation.max.numeric'     => 'O campo :field não pode ser maior do que :max.',
    'validation.max.string'      => 'O campo :field não pode ter mais de :max caracteres.',
    'validation.max.array'       => 'O campo :field não pode ter mais de :max itens.',
    'validation.max.file'        => 'O campo :field não pode ter mais de :max kilobytes.',
    'validation.between.numeric' => 'O campo :field tem de estar entre :min e :max.',
    'validation.between.string'  => 'O campo :field tem de ter entre :min e :max caracteres.',
    'validation.between.array'   => 'O campo :field tem de ter entre :min e :max itens.',
    'validation.between.file'    => 'O campo :field tem de ter entre :min e :max kilobytes.',
    'validation.digits'          => 'O campo :field tem de ter :digits dígitos.',
    'validation.in'              => 'O campo :field tem de ser um de: :values.',
    'validation.selected'        => 'O valor escolhido em :field é inválido.',
    'validation.regex'           => 'O formato do campo :field é inválido.',
    'validation.url'             => 'O campo :field tem de ser um URL válido.',
    'validation.same'            => 'O campo :field tem de ser igual a :other.',
    'validation.different'       => 'Os campos :field e :other têm de ser diferentes.',
    'validation.confirmed'       => 'A confirmação do campo :field não corresponde.',
    'validation.unique'          => 'O valor de :field já está registado.',
    'validation.uploaded'        => 'O envio de :field falhou.',
    'validation.file'            => 'O campo :field tem de ser um ficheiro.',
    'validation.image'           => 'O campo :field tem de ser uma imagem.',
    'validation.mimes'           => 'O campo :field tem de ser um ficheiro do tipo: :values.',

    'http.400'    => 'O pedido não é válido',
    'http.401'    => 'É preciso iniciar sessão',
    'http.403'    => 'Não tem acesso a esta página',
    'http.404'    => 'Página não encontrada',
    'http.405'    => 'Este endereço não aceita este tipo de pedido',
    'http.422'    => 'Os dados enviados não são válidos',
    'http.429'    => 'Demasiados pedidos. Tente novamente daqui a pouco',
    'http.500'    => 'Erro no servidor',
    'http.error'  => 'Não foi possível concluir o pedido',
    'http.csrf'   => 'Esta página expirou. Volte atrás, atualize-a e tente novamente.',
    'http.link'   => 'Este link não é válido ou já expirou.',
    'http.action' => 'Não tem permissão para fazer isto.',
];
```
