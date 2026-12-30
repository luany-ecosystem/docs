# Agendador

Corra tarefas a horas certas: limpar todas as noites, enviar um relatório todas as segundas-feiras. Disponível a partir do framework 1.22.

Crie `bootstrap/schedule.php`:

```php
<?php

use App\Jobs\SendWeeklyReport;

schedule()->call('limpar tokens', fn () => apiTokens()->prune())->daily('03:00');
schedule()->job(new SendWeeklyReport())->weekly(1, '08:00');   // segunda-feira
```

```php pt
<?php

use App\Jobs\SendWeeklyReport;

agenda()->chamar('limpar chaves', fn () => chavesApi()->limpar())->diariamente('03:00');
agenda()->tarefa(new SendWeeklyReport())->semanalmente(1, '08:00');   // segunda-feira
```

Cada tarefa tem um nome. Acrescente uma linha ao crontab do servidor (`crontab -e`), para todas:

```bash
* * * * * cd /var/www/myapp && php vendor/bin/luany schedule:run >> /dev/null 2>&1
```

Em desenvolvimento, `luany agenda:trabalhar` faz o mesmo sem cron. `luany agenda:listar` mostra cada tarefa e a próxima vez que corre.

## Quando

| Método | Corre |
| --- | --- |
| `everyMinute()` | A cada minuto (por omissão) |
| `everyMinutes(15)` | Aos minutos 0, 15, 30 e 45 |
| `hourly()`, `hourly(30)` | A cada hora, nesse minuto |
| `daily()`, `daily('03:00')` | Todos os dias |
| `weekdays('08:00')` | De segunda a sexta-feira |
| `weekly(1, '08:00')` | Um dia por semana: 0 é domingo, 1 segunda-feira |
| `monthly(1, '08:00')` | Um dia por mês; um mês sem esse dia é saltado |
| `cron('0 8 1 1,7 *')` | Uma expressão cron: minuto, hora, dia, mês, dia da semana |

Em português (luany/pt 1.3): `aCadaMinuto`, `aCadaMinutos`, `aCadaHora`, `diariamente`, `diasUteis`, `semanalmente`, `mensalmente` e `cron`.

```php
schedule()->call('lembretes', $send)
    ->daily('09:00')
    ->timezone('Africa/Luanda')                          // em vez do da aplicação
    ->when(fn () => config('app.reminders') === true)    // e só se
    ->withoutOverlapping();                              // não enquanto a vez anterior ainda corre
```

```php pt
agenda()->chamar('lembretes', $send)
    ->diariamente('09:00')
    ->fusoHorario('Africa/Luanda')
    ->quando(fn () => configuracao('app.reminders') === true)
    ->semSobreposicao();
```

`withoutOverlapping()` usa um bloqueio da [cache](cache.md). Desiste dele ao fim de uma hora; indique os segundos quando uma tarefa puder demorar mais.

Evite horas em que o relógio muda: nesse fuso, nesse dia, podem ser saltadas ou acontecer duas vezes.

## Tarefas demoradas

As tarefas de um minuto correm uma a seguir à outra. Para trabalho demorado, agende uma tarefa da fila: o agendador só a deixa na [fila](queue.md).

```php
schedule()->job(new RebuildSearchIndex(), queue: 'low')->daily('02:00');
```

```php pt
agenda()->tarefa(new RebuildSearchIndex(), fila: 'low')->diariamente('02:00');
```

Uma tarefa que falhe não para as outras. O erro vai para o log, e `schedule:run` termina com o código 1.

Com vários servidores, ponha a linha do cron em apenas um deles.
