# IA e assistentes

Os assistentes de código — Claude Code, GitHub Copilot, Cursor, Codex — aprenderam PHP sobretudo com código Laravel e Symfony. Sem ajuda, escrevem consultas Eloquent, templates Blade e comandos Artisan que não existem no Luany. Por isso, cada projeto Luany traz um `AGENTS.md` que lhes explica como o projeto funciona.

## AGENTS.md

O `AGENTS.md` é um formato aberto que a maioria dos assistentes lê sozinha. Os projetos criados com `luany new` (e o starter kit) já o têm, com um `CLAUDE.md` de uma só linha, `@AGENTS.md`, para o Claude Code ler o mesmo ficheiro.

Tem estas secções:

| Secção | Conteúdo |
|---|---|
| Projeto | Versões `luany/*` instaladas, driver da base de dados, língua do código e das vistas |
| Estrutura | O que vai em `app/Controllers`, `app/Models`, `routes/`, `views/`… |
| Convenções | Rotas, controladores, validação, modelos (`$table` obrigatório, `Model::where()` recebe SQL), LTE, `@csrf` — com os nomes em português quando o projeto usa o `luany/pt` |
| Ficheiros `.lphp` | Só com o `luany/lphp` instalado: editar o `.lphp`, nunca o `.php` gerado |
| Comandos | Gerar com `luany criar:*` e `--dry-run` primeiro; `vista:verificar`, `rota:listar`, os testes |
| Nunca | Ler valores do `.env`, correr `migrar:recriar` sem perguntar, editar `vendor/` |

Nunca contém um valor do `.env`: só são lidos os nomes `DB_CONNECTION`, `LUANY_SYNTAX` e `LUANY_DEV_LANGUAGE`.

## Mantê-lo atualizado

```bash
luany ia:contexto            # ou: luany ai:context
luany ia:contexto --dry-run  # mostra o diff, não escreve nada
```

Corra-o outra vez depois de instalar o `luany/pt` ou o `luany/lphp`, de mudar o `LUANY_SYNTAX` ou de atualizar o Luany. Num projeto existente, cria os dois ficheiros.

Só a parte entre `<!-- luany:begin -->` e `<!-- luany:end -->` é reescrita. Escreva as suas notas — regras da equipa, vocabulário do domínio, detalhes do deploy — acima ou abaixo dela; nunca são tocadas. Um `CLAUDE.md` que já exista também nunca é alterado.

O ficheiro é escrito na língua do `LUANY_DEV_LANGUAGE` (`en` ou `pt`).

## Comandos para máquinas

Os assistentes que correm comandos podem usar `--json` e `--dry-run` nos geradores, nas migrações, no `doctor`, no `view:check` e no `route:list` — ver [Comandos](cli.md#json-dry-run-e-códigos-das-mensagens). Cada mensagem tem um código estável, igual em inglês e em português.
