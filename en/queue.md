# Queue

Sending an email or resizing an image takes time. A queue does it outside the request: the visitor gets the answer at once, and a worker does the work, trying again when it fails. Available since framework 1.22.

```php
dispatch(new SendInvoice($invoice));
```

```php pt
despachar(new SendInvoice($invoice));
```

## Setup

```bash
luany queue:table     # creates the migration of the tables
luany migrate
```

In `.env`:

```ini
QUEUE_DRIVER=database
```

| Driver | |
| --- | --- |
| `sync` (default) | Runs the job at once, where it is dispatched. No worker, no retries. |
| `database` | Keeps the jobs in the `jobs` table until a worker runs them. SQLite, MySQL and PostgreSQL. |

`APP_KEY` must be set: what is stored is signed with it. If you change the key, the jobs still waiting fail. It is signed, not encrypted: anyone who can read the `jobs` and `failed_jobs` tables can read it, the text of queued emails included. Do not put secrets in a job.

## Writing a job

`luany make:job SendInvoice` creates the class:

```php
namespace App\Jobs;

use App\Models\Invoice;
use Luany\Framework\Mail\Mailer;
use Luany\Framework\Queue\Job;

class SendInvoice extends Job
{
    public int $tries = 5;
    public int $timeout = 30;   // seconds

    public function __construct(private Invoice $invoice) {}

    public function handle(Mailer $mailer): void
    {
        $mailer->to($this->invoice->email)->subject('Your invoice')->send('emails.invoice', ['invoice' => $this->invoice]);
    }

    public function failed(\Throwable $error): void
    {
        // it will not be tried again
    }
}
```

```php pt
namespace App\Jobs;

use App\Models\Invoice;
use Luany\Pt\Tarefa;

class SendInvoice extends Tarefa
{
    public int $tries = 5;      // tentativas
    public int $timeout = 30;   // segundos

    public function __construct(private Invoice $invoice) {}

    public function executar(): void
    {
        correio($this->invoice->email)->assunto('A sua fatura')->enviar('emails.invoice', ['invoice' => $this->invoice]);
    }

    public function falhou(\Throwable $erro): void
    {
        // já não será repetida
    }
}
```

- The constructor receives what the job needs to know. A model is stored as its class and id, and read again when the job runs. A model inside another object (a DTO, for example) is stored whole, hidden columns included, and is not read again: give the job the model itself or its id.
- `handle()` receives services. A connection or a closure cannot be stored.
- There is no session in a worker: `auth()->user()` is `null`. Give the job the user it needs.

> **Warning** A job can run more than once: a worker may stop after doing the work and before saying so. Write `handle()` so that repeating it does no harm; for example, check whether the invoice was already sent.

## Dispatching

```php
dispatch(new SendInvoice($invoice));
dispatch(new SendInvoice($invoice), delay: 600);       // in 10 minutes
dispatch(new SendInvoice($invoice), queue: 'emails');  // another queue
```

```php pt
despachar(new SendInvoice($invoice));
despachar(new SendInvoice($invoice), espera: 600);
despachar(new SendInvoice($invoice), fila: 'emails');
```

A job dispatched inside a [transaction](database.md#transactions) exists only if the transaction is committed.

To send one email you do not need a class:

```php
app('mailer')->to($user->email)->subject('Welcome')->queue('emails.welcome', ['name' => $user->name]);
```

```php pt
correio($user->email)->assunto('Bem-vindo')->porNaFila('emails.welcome', ['name' => $user->name]);
```

## Running the worker

```bash
luany queue:work
luany queue:work --queue=high,default    # "high" first
```

| Option | |
| --- | --- |
| `--once` | One job, then stop |
| `--stop-when-empty` | Stop when there is nothing to do |
| `--sleep=1` | Seconds to wait when there is nothing to do |
| `--max-jobs=500`, `--max-time=3600` | Stop after this many jobs, or seconds |
| `--memory=128` | Stop above this many MB |

You can run several workers at the same time. Install the PHP extension `pcntl`: without it, `$timeout` does not stop a job, and Ctrl+C interrupts the one that is running.

In production something must start the worker again when it stops. With systemd:

```ini
[Unit]
Description=Luany queue
After=network.target

[Service]
User=www-data
WorkingDirectory=/var/www/myapp
ExecStart=/usr/bin/php vendor/bin/luany queue:work --max-time=3600
Restart=always
RestartSec=5
TimeoutStopSec=90

[Install]
WantedBy=multi-user.target
```

A worker keeps the code it started with. After each deploy run `luany queue:restart`: every worker finishes its job and stops, and systemd starts it with the new code. The workers learn it through the [cache](cache.md), so they must share it with the command.

On hosting where nothing can keep running, let cron do it each minute: `luany queue:work --stop-when-empty --max-time=55`.

## When a job fails

It is tried again after 10 seconds, 1 minute, 6 minutes, and so on, up to 1 hour. Change it with `backoff(int $attempt): int` in the job. After the last try it goes to the `failed_jobs` table, and `failed()` is called. Every error is also in the log.

```bash
luany queue:failed          # list them
luany queue:retry <id>      # or: all
luany queue:forget <id>     # or: all
```

## In tests

```php
public function test_an_order_sends_the_invoice(): void
{
    $queue = $this->fakeQueue();   // keeps the jobs without running them

    $this->post('/orders', ['product' => 1]);

    $this->assertCount(1, $queue->jobs(SendInvoice::class));
}
```
