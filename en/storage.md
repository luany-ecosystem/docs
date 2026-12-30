# File Storage

`storage()` keeps files: uploads, reports, invoices. The same code works with a directory of the server and with Amazon S3 or a compatible service. Available since framework 1.20.

```php
storage()->put('reports/2026.csv', $csv);
$csv = storage()->get('reports/2026.csv');
```

```php pt
armazenamento()->guardar('reports/2026.csv', $csv);
$csv = armazenamento()->ler('reports/2026.csv');
```

## Private and public files

| Disk | Where | Who can open its files |
| --- | --- | --- |
| `storage()`, the disk `local` | `storage/app/private` | Nobody, unless your code sends them |
| `storage('public')` | `storage/app/public` | Anyone, at `/storage/…` |
| `storage('s3')` | A bucket | Depends on the bucket |

Files are private unless you choose otherwise. The application serves the public ones, so there is no link to create, and an uploaded PHP file can never run.

## Storing an upload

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

`putUpload()` gives the file a random name, with the extension of what it really contains. What the visitor called it is never used: keep `$data['avatar']['name']` in the database if you want to show it. HTML, SVG and scripts get the extension `.bin`. Always [validate](validation.md#file-uploads) first.

## Sending a private file

From a controller, after checking who is asking:

```php
public function show(int $id): Response
{
    $invoice = Invoice::findOrFail($id);
    if ($invoice->user_id !== auth()->id()) {
        abort(403);
    }

    return storage()->download($invoice->path, "Invoice {$invoice->number}.pdf");
}
```

```php pt
return armazenamento()->descarregar($invoice->path, "Fatura {$invoice->number}.pdf");
```

`download()` makes the browser save it. `response()` lets the browser show images, audio, video, PDF and plain text, and save the rest. Both answer 404 when the file does not exist. The file is sent in pieces, so its size does not matter, and a visitor can seek in a video or resume a download.

For a link that works without signing in, such as in an email, use a temporary address:

```php
$url = storage()->temporaryUrl($invoice->path, 3600);                 // for one hour
$url = storage()->temporaryUrl($invoice->path, 3600, 'Invoice.pdf');  // saved with this name
```

```php pt
$url = armazenamento()->urlTemporario($invoice->path, 3600);
$url = armazenamento()->urlTemporario($invoice->path, 3600, 'Fatura.pdf');
```

Anyone with the address can open the file until it expires. It is signed with `APP_KEY`.

## Methods

| Method | Effect |
| --- | --- |
| `put($path, $contents)` | Write text or a stream. A reader never sees half a file. |
| `putUpload($directory, $upload, $name = null)` | Store an upload and return its path. |
| `get($path)` / `stream($path)` | The contents, or a stream for large files. |
| `exists($path)`, `size($path)`, `lastModified($path)` | About one file. |
| `files($directory = '', recursive: false)` | The paths of the files in a directory. |
| `copy($from, $to)`, `move($from, $to)` | Replace the destination if it exists. |
| `delete(...$paths)` | One that does not exist is not an error. |
| `url($path)` | The address of a public file. |
| `temporaryUrl($path, $seconds, $download = null)` | A signed address that expires. |
| `response($path)`, `download($path, $name = null)` | A response with the file. |

In Portuguese (luany/pt 1.3): `guardar`, `guardarEnviado`, `ler`, `abrir` (stream), `existe`, `tamanho`, `ultimaAlteracao`, `ficheiros`, `copiar`, `mover`, `apagar`, `url`, `urlTemporario`, `resposta`, `descarregar`.

Reading a file that does not exist throws `Luany\Framework\Storage\FileNotFound`; any other failure throws `StorageException`. A path with `..` is refused.

## Settings

No configuration is needed for the first two disks. For S3, set in `.env`:

```ini
STORAGE_DISK=s3
S3_BUCKET=my-bucket
S3_REGION=eu-west-1
S3_KEY=...
S3_SECRET=...
```

| Variable | |
| --- | --- |
| `STORAGE_DISK` | The disk of `storage()`. Default `local`. |
| `S3_ENDPOINT` | The address of another service: Cloudflare R2, MinIO, DigitalOcean Spaces… Empty for Amazon. |
| `S3_PATH_STYLE` | `true` when the bucket goes in the path instead of the host name (MinIO). |
| `S3_PREFIX` | Keep everything under this directory of the bucket. |
| `S3_URL` | The address `url()` uses: a public bucket or its CDN. |

The S3 disk needs the PHP extensions `curl` and `simplexml`. It takes files up to 5 GB, and its temporary addresses last up to 7 days.

For more disks, create `config/storage.php`:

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

A key that an `s3` disk does not set comes from its `S3_…` variable. For another kind of disk, extend `Luany\Framework\Storage\Disk` and add it in a provider with `app('storage')->set('name', $disk)`.

## In production

- Keep `storage/app` between deploys, and back it up.
- With several servers, use S3 or a directory they share.
- PHP limits uploads with `upload_max_filesize` and `post_max_size`, and nginx with `client_max_body_size`.
- To let nginx send the public files itself, add this. Do not make a link inside `public/`: a common nginx configuration would run an uploaded `.php` file.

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

## In tests

```php
public function test_a_user_changes_the_avatar(): void
{
    $disk = $this->fakeStorage('public');   // empty, deleted after the test

    $this->request('POST', '/profile/avatar', files: ['avatar' => $this->upload('me.png', $png)])
        ->assertRedirect('/profile');

    $this->assertCount(1, $disk->files('avatars'));
}
```
