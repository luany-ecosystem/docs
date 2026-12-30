# Fila de tarefas

Enviar um email ou reduzir uma imagem demora. Uma fila faz esse trabalho fora do pedido: o visitante recebe logo a resposta, e um worker faz o trabalho, repetindo-o quando falha. Disponível a partir do framework 1.22.

```php
dispatch(new SendInvoice($invoice));
```

```php pt
despachar(new SendInvoice($invoice));
```

## Preparação

```bash
luany fila:tabela     # cria a migração das tabelas
luany migrar
```

No `.env`:

```ini
QUEUE_DRIVER=database
```

| Driver | |
| --- | --- |
| `sync` (por omissão) | Corre a tarefa logo, onde é enviada. Sem worker nem repetições. |
| `database` | Guarda as tarefas na tabela `jobs` até um worker as correr. SQLite, MySQL e PostgreSQL. |

A `APP_KEY` tem de estar definida: o que é guardado é assinado com ela. Se mudar a chave, as tarefas que ainda esperam falham. É assinado, não cifrado: quem puder ler as tabelas `jobs` e `failed_jobs` pode lê-lo, incluindo o texto dos emails em fila. Não ponha segredos numa tarefa.

## Escrever uma tarefa

`luany criar:tarefa SendInvoice` cria a classe:

```php
namespace App\Jobs;

use App\Models\Invoice;
use Luany\Framework\Mail\Mailer;
use Luany\Framework\Queue\Job;

class SendInvoice extends Job
{
    public int $tries = 5;
    public int $timeout = 30;   // segundos

    public function __construct(private Invoice $invoice) {}

    public function handle(Mailer $mailer): void
    {
        $mailer->to($this->invoice->email)->subject('A sua fatura')->send('emails.invoice', ['invoice' => $this->invoice]);
    }

    public function failed(\Throwable $error): void
    {
        // não será repetida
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

- O construtor recebe o que a tarefa precisa de saber. Um modelo é guardado como a classe e o id, e lido de novo quando a tarefa corre. Um modelo dentro de outro objeto (um DTO, por exemplo) é guardado inteiro, com as colunas escondidas, e não é lido de novo: dê à tarefa o próprio modelo ou o id.
- `handle()` recebe serviços. Não é possível guardar uma ligação ou uma closure.
- Num worker não há sessão: `auth()->user()` é `null`. Dê à tarefa o utilizador de que precisa.

> **Warning** Uma tarefa pode correr mais do que uma vez: um worker pode parar depois de fazer o trabalho e antes de o dizer. Escreva `handle()` de modo a que repeti-lo não faça mal; por exemplo, verifique se a fatura já foi enviada.

## Enviar para a fila

```php
dispatch(new SendInvoice($invoice));
dispatch(new SendInvoice($invoice), delay: 600);       // daqui a 10 minutos
dispatch(new SendInvoice($invoice), queue: 'emails');  // outra fila
```

```php pt
despachar(new SendInvoice($invoice));
despachar(new SendInvoice($invoice), espera: 600);
despachar(new SendInvoice($invoice), fila: 'emails');
```

Uma tarefa enviada dentro de uma [transação](database.md#transações) só existe se a transação for confirmada.

Para enviar um email não precisa de uma classe:

```php
app('mailer')->to($user->email)->subject('Bem-vindo')->queue('emails.welcome', ['name' => $user->name]);
```

```php pt
correio($user->email)->assunto('Bem-vindo')->porNaFila('emails.welcome', ['name' => $user->name]);
```

## Correr o worker

```bash
luany fila:trabalhar
luany fila:trabalhar --queue=high,default    # "high" primeiro
```

| Opção | |
| --- | --- |
| `--once` | Uma tarefa, e para |
| `--stop-when-empty` | Para quando não há nada para fazer |
| `--sleep=1` | Segundos de espera quando não há nada para fazer |
| `--max-jobs=500`, `--max-time=3600` | Para ao fim destas tarefas, ou segundos |
| `--memory=128` | Para acima destes MB |

Pode correr vários workers ao mesmo tempo. Instale a extensão PHP `pcntl`: sem ela, `$timeout` não para uma tarefa, e Ctrl+C interrompe a que está a correr.

Em produção, algo tem de voltar a arrancar o worker quando ele para. Com systemd:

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

Um worker mantém o código com que arrancou. Depois de cada deploy corra `luany fila:reiniciar`: cada worker acaba a sua tarefa e para, e o systemd arranca-o com o código novo. Os workers sabem-no através da [cache](cache.md), por isso têm de a partilhar com o comando.

Num alojamento onde nada pode ficar a correr, deixe o cron fazê-lo a cada minuto: `luany queue:work --stop-when-empty --max-time=55`.

## Quando uma tarefa falha

É repetida ao fim de 10 segundos, 1 minuto, 6 minutos, e assim por diante, até 1 hora. Mude isso com `backoff(int $attempt): int` na tarefa. Depois da última tentativa vai para a tabela `failed_jobs`, e `failed()` é chamado. Todos os erros ficam também no log.

```bash
luany fila:falhadas          # listar
luany fila:repetir <id>      # ou: todos
luany fila:esquecer <id>     # ou: todos
```

## Nos testes

```php
public function test_an_order_sends_the_invoice(): void
{
    $queue = $this->fakeQueue();   // guarda as tarefas sem as correr

    $this->post('/orders', ['product' => 1]);

    $this->assertCount(1, $queue->jobs(SendInvoice::class));
}
```
