# Scheduler

Run tasks at set times: clean up every night, send a report every Monday. Available since framework 1.22.

Create `bootstrap/schedule.php`:

```php
<?php

use App\Jobs\SendWeeklyReport;

schedule()->call('prune tokens', fn () => apiTokens()->prune())->daily('03:00');
schedule()->job(new SendWeeklyReport())->weekly(1, '08:00');   // Monday
```

```php pt
<?php

use App\Jobs\SendWeeklyReport;

agenda()->chamar('limpar chaves', fn () => chavesApi()->limpar())->diariamente('03:00');
agenda()->tarefa(new SendWeeklyReport())->semanalmente(1, '08:00');   // segunda-feira
```

Each task has a name. Add one line to the server's crontab (`crontab -e`), for all of them:

```bash
* * * * * cd /var/www/myapp && php vendor/bin/luany schedule:run >> /dev/null 2>&1
```

In development, `luany schedule:work` does it without cron. `luany schedule:list` shows every task and when it runs next.

## When

| Method | Runs |
| --- | --- |
| `everyMinute()` | Every minute (the default) |
| `everyMinutes(15)` | At minutes 0, 15, 30 and 45 |
| `hourly()`, `hourly(30)` | Every hour, at that minute |
| `daily()`, `daily('03:00')` | Every day |
| `weekdays('08:00')` | Monday to Friday |
| `weekly(1, '08:00')` | One day a week: 0 is Sunday, 1 Monday |
| `monthly(1, '08:00')` | One day a month; a month without it is skipped |
| `cron('0 8 1 1,7 *')` | A cron expression: minute, hour, day, month, weekday |

In Portuguese (luany/pt 1.3): `aCadaMinuto`, `aCadaMinutos`, `aCadaHora`, `diariamente`, `diasUteis`, `semanalmente`, `mensalmente` and `cron`.

```php
schedule()->call('reminders', $send)
    ->daily('09:00')
    ->timezone('Africa/Luanda')                          // instead of the application's
    ->when(fn () => config('app.reminders') === true)    // and only if
    ->withoutOverlapping();                              // not while the time before still runs
```

```php pt
agenda()->chamar('lembretes', $send)
    ->diariamente('09:00')
    ->fusoHorario('Africa/Luanda')
    ->quando(fn () => configuracao('app.reminders') === true)
    ->semSobreposicao();
```

`withoutOverlapping()` uses a lock of the [cache](cache.md). It gives up on it after one hour; pass the seconds when a task may take longer.

Avoid times in the hour when clocks change: in that zone, on that day, they may be skipped or happen twice.

## Long tasks

The tasks of a minute run one after the other. For work that takes long, schedule a job: the scheduler only leaves it in the [queue](queue.md).

```php
schedule()->job(new RebuildSearchIndex(), queue: 'low')->daily('02:00');
```

```php pt
agenda()->tarefa(new RebuildSearchIndex(), fila: 'low')->diariamente('02:00');
```

A task that fails does not stop the others. Its error goes to the log, and `schedule:run` ends with code 1.

With several servers, put the line of cron in only one of them.
