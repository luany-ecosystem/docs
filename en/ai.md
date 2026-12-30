# AI Assistants

Coding assistants — Claude Code, GitHub Copilot, Cursor, Codex — learned PHP mostly from Laravel and Symfony code. Without help they write Eloquent queries, Blade templates and Artisan commands that do not exist in Luany. Every Luany project therefore carries an `AGENTS.md` that tells them how this project works.

## AGENTS.md

`AGENTS.md` is an open format that most assistants read automatically. Projects created with `luany new` already have one, plus a `CLAUDE.md` with a single line, `@AGENTS.md`, so Claude Code reads the same file.

It covers:

| Section | Contents |
|---|---|
| Project | Installed `luany/*` versions, database driver |
| Structure | What goes in `app/Controllers`, `app/Models`, `routes/`, `views/`… |
| Conventions | Routes, controllers, validation, models (`$table` is required, `Model::where('active', 1)->get()`), LTE, `@csrf` |
| Commands | Generate with `luany make:*` and `--dry-run` first; `view:check`, `route:list`, the tests |
| Never | Read `.env` values, run `migrate:fresh` without asking, edit `vendor/` |

It never contains a value from `.env` except the database driver (`DB_CONNECTION`).

## Keeping it up to date

```bash
luany ai:context
luany ai:context --dry-run  # show the diff, write nothing
```

Run it again after upgrading Luany. In an existing project it creates both files.

Only the part between `<!-- luany:begin -->` and `<!-- luany:end -->` is rewritten. Write your own notes — team rules, domain vocabulary, deployment details — above or below it; they are never touched. An existing `CLAUDE.md` is never changed either.

## Machine-readable commands

Assistants that run commands can use `--json` and `--dry-run` on the generators, migrations, `doctor`, `view:check` and `route:list` — see [Commands](cli.md#json-dry-run-and-message-codes). Every message carries a stable code.
