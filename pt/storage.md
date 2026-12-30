# Armazenamento de ficheiros

`storage()` guarda ficheiros: uploads, relatórios, faturas. O mesmo código funciona com uma pasta do servidor e com o Amazon S3 ou um serviço compatível. Disponível a partir do framework 1.20.

```php
storage()->put('reports/2026.csv', $csv);
$csv = storage()->get('reports/2026.csv');
```

```php pt
armazenamento()->guardar('reports/2026.csv', $csv);
$csv = armazenamento()->ler('reports/2026.csv');
```

## Ficheiros privados e públicos

| Disco | Onde | Quem pode abrir os ficheiros |
| --- | --- | --- |
| `storage()`, o disco `local` | `storage/app/private` | Ninguém, a menos que o seu código os envie |
| `storage('public')` | `storage/app/public` | Qualquer pessoa, em `/storage/…` |
| `storage('s3')` | Um bucket | Depende do bucket |

Os ficheiros são privados, a menos que escolha o contrário. É a aplicação que serve os públicos, por isso não há nenhum atalho para criar, e um ficheiro PHP enviado por um visitante nunca pode ser executado.

## Guardar um upload

```php
public function update(Request $request): Response
{
    $data = validate($request->files(), ['avatar' => 'required|image|max:2048']);

    $path = storage('public')->putUpload('avatars', $data['avatar']);
    User::find(auth()->id())->update(['avatar' => $path]);

    return redirect('/profile');
}
```

```php pt
public function update(Request $requisicao): Response
{
    $dados = validar($requisicao->files(), ['avatar' => 'obrigatorio|imagem|max:2048']);

    $caminho = armazenamento('public')->guardarEnviado('avatars', $dados['avatar']);
    User::find(autenticacao()->id())->update(['avatar' => $caminho]);

    return redirecionar('/profile');
}
```

```html
<img src="{{ storage('public')->url($user->avatar) }}" alt="">
```

`putUpload()` dá ao ficheiro um nome aleatório, com a extensão do que ele realmente contém. O nome que o visitante lhe deu nunca é usado: guarde `$data['avatar']['name']` na base de dados se o quiser mostrar. HTML, SVG e scripts ficam com a extensão `.bin`. [Valide](validation.md#upload-de-ficheiros) sempre primeiro.

## Enviar um ficheiro privado

A partir de um controller, depois de verificar quem está a pedir:

```php
public function show(int $id): Response
{
    $invoice = Invoice::findOrFail($id);
    if ($invoice->user_id !== auth()->id()) {
        abort(403);
    }

    return storage()->download($invoice->path, "Fatura {$invoice->number}.pdf");
}
```

```php pt
return armazenamento()->descarregar($invoice->path, "Fatura {$invoice->number}.pdf");
```

`download()` faz o browser guardá-lo. `response()` deixa o browser mostrar imagens, áudio, vídeo, PDF e texto simples, e guardar o resto. Ambos respondem 404 quando o ficheiro não existe. O ficheiro é enviado aos pedaços, por isso o tamanho não importa, e o visitante pode saltar num vídeo ou retomar uma descarga.

Para uma ligação que funcione sem iniciar sessão, como num email, use um endereço temporário:

```php
$url = storage()->temporaryUrl($invoice->path, 3600);                // durante uma hora
$url = storage()->temporaryUrl($invoice->path, 3600, 'Fatura.pdf');  // guardado com este nome
```

```php pt
$url = armazenamento()->urlTemporario($invoice->path, 3600);
$url = armazenamento()->urlTemporario($invoice->path, 3600, 'Fatura.pdf');
```

Quem tiver o endereço pode abrir o ficheiro até expirar. É assinado com a `APP_KEY`.

## Métodos

| Método | Efeito |
| --- | --- |
| `put($path, $contents)` | Escreve texto ou um stream. Quem lê nunca vê meio ficheiro. |
| `putUpload($directory, $upload, $name = null)` | Guarda um upload e devolve o caminho. |
| `get($path)` / `stream($path)` | O conteúdo, ou um stream para ficheiros grandes. |
| `exists($path)`, `size($path)`, `lastModified($path)` | Sobre um ficheiro. |
| `files($directory = '', recursive: false)` | Os caminhos dos ficheiros de uma pasta. |
| `copy($from, $to)`, `move($from, $to)` | Substituem o destino se existir. |
| `delete(...$paths)` | Um que não exista não é um erro. |
| `url($path)` | O endereço de um ficheiro público. |
| `temporaryUrl($path, $seconds, $download = null)` | Um endereço assinado que expira. |
| `response($path)`, `download($path, $name = null)` | Uma resposta com o ficheiro. |

Em português (luany/pt 1.3): `guardar`, `guardarEnviado`, `ler`, `abrir` (stream), `existe`, `tamanho`, `ultimaAlteracao`, `ficheiros`, `copiar`, `mover`, `apagar`, `url`, `urlTemporario`, `resposta`, `descarregar`.

Ler um ficheiro que não existe lança `Luany\Framework\Storage\FileNotFound`; qualquer outra falha lança `StorageException`. Um caminho com `..` é recusado.

## Definições

Os dois primeiros discos não precisam de configuração. Para o S3, defina no `.env`:

```ini
STORAGE_DISK=s3
S3_BUCKET=my-bucket
S3_REGION=eu-west-1
S3_KEY=...
S3_SECRET=...
```

| Variável | |
| --- | --- |
| `STORAGE_DISK` | O disco de `storage()`. Por omissão, `local`. |
| `S3_ENDPOINT` | O endereço de outro serviço: Cloudflare R2, MinIO, DigitalOcean Spaces… Vazio para a Amazon. |
| `S3_PATH_STYLE` | `true` quando o bucket vai no caminho em vez de no nome do servidor (MinIO). |
| `S3_PREFIX` | Guarda tudo dentro desta pasta do bucket. |
| `S3_URL` | O endereço que `url()` usa: um bucket público ou a sua CDN. |

O disco S3 precisa das extensões PHP `curl` e `simplexml`. Aceita ficheiros até 5 GB, e os seus endereços temporários duram até 7 dias.

Para mais discos, crie `config/storage.php`:

```php
return [
    'default' => env('STORAGE_DISK', 'local'),
    'disks' => [
        'invoices' => ['driver' => 'local', 'root' => '/mnt/invoices'],
        'gallery'  => ['driver' => 'local', 'root' => 'storage/app/gallery', 'public' => true],
        'backups'  => ['driver' => 's3', 'bucket' => 'my-backups', 'region' => 'eu-west-1'],
    ],
];
```

Uma chave que um disco `s3` não defina vem da variável `S3_…` correspondente. Para outro tipo de disco, estenda `Luany\Framework\Storage\Disk` e acrescente-o num provider com `app('storage')->set('name', $disk)`.

## Em produção

- Mantenha `storage/app` entre deploys, e faça cópias de segurança.
- Com vários servidores, use o S3 ou uma pasta que partilhem.
- O PHP limita os uploads com `upload_max_filesize` e `post_max_size`, e o nginx com `client_max_body_size`.
- Para o nginx enviar ele próprio os ficheiros públicos, acrescente isto. Não crie um atalho dentro de `public/`: uma configuração comum do nginx executaria um ficheiro `.php` enviado por um visitante.

```nginx
location ^~ /storage/ {
    alias /var/www/myapp/storage/app/public/;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Content-Security-Policy "default-src 'none'; img-src 'self'; media-src 'self'; style-src 'unsafe-inline'" always;
    error_page 403 404 = @app;
}
location ^~ /storage/_signed/ { try_files /nonexistent /index.php?$query_string; }
location @app { rewrite ^ /index.php last; }
```

## Nos testes

```php
public function test_a_user_changes_the_avatar(): void
{
    $disk = $this->fakeStorage('public');   // vazio, apagado depois do teste

    $this->request('POST', '/profile/avatar', files: ['avatar' => $this->upload('me.png', $png)])
        ->assertRedirect('/profile');

    $this->assertCount(1, $disk->files('avatars'));
}
```
