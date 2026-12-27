# Guia de migração (Migration)

O DLogin não exige re-registro ao trocar de banco ou de plugin de autenticação, desde que os hashes sejam compatíveis com `PBKDF2-HMAC-SHA256$<iteracoes>$<saltB64>$<hashB64>`.

## 1. JSON → qualquer banco SQL

O DLogin lê `plugins/DLogin/accounts/<uuid>.json` e, com `database.auto-migrate-json: true` (padrão), copia automaticamente todas as contas válidas para o motor configurado em `database.type` durante a ativação. Arquivos com nome inválido ou JSON corrompido são ignorados com aviso no console — nunca sobrescrevem contas existentes.

Passos:
1. Faça backup de `plugins/DLogin/accounts/`.
2. Edite `database.yml`: escolha o motor e configure o bloco correspondente.
3. Reinicie o servidor; confira a linha `Migradas N conta(s) de JSON para <motor>.`
4. Após validar `/login`, você pode arquivar os `.json` antigos (mantê-los não causa duplicação, mas gera aviso de migração a cada boot se forem many).

## 2. Trocar de motor SQL (SQLite → MySQL, MySQL → PostgreSQL, etc.)

1. Pare o servidor e faça dump do banco atual (`sqlite3 accounts.db .dump`, `mysqldump`, `pg_dump`).
2. Importe o dump na nova tabela mantendo a estrutura de [SQL.md](SQL.md).
3. Ajuste `database.yml`: altere apenas `database.type` e o bloco do novo motor (`mysql:`, `postgresql:`, ...).
4. Inicie e valide `/dlogin info` (campo `Banco`) e um `/login` de teste.

> `database.yml` mantém todos os blocos no mesmo arquivo, separados por motor — não é necessário criar arquivos extras nem misturar senhas na URL de conexão.

## 3. Conversor com autocomplete: `/dlogin migrate <plugin>`

Use TAB para completar o nome do plugin (45 nomes suportados, com os instalados primeiro):

```
/dlogin migrate AuthMe
/dlogin migrate NtAuth
```

O conversor procura `plugins/<Nome>/accounts/*.json`, `accounts.json`/`data.json`/`players.json`/`users.json` ou arquivos SQLite (`*.db`, `*.sqlite`, `*.sqlite3`) e importa `uuid`, nick, IP, timestamps, tentativas, `premium` e `bedrock` para o banco ativo do DLogin (execução assíncrona). Contas já existentes ou com nick duplicado são ignoradas.

**Segurança**: hashes de outros plugins (ex.: `$SHA256$`, `$PBKDF2$` do AuthMe) não são aceitos como senha do DLogin; essas contas recebem `hashUnusable()` e o relatório informa quantos jogadores precisam redefinir a senha (`/changepassword` ou `/premium`). Hashes já no formato `PBKDF2-HMAC-SHA256$...` são preservados. Para bancos MySQL/PostgreSQL de origem, use os scripts de [SQL.md](SQL.md).

## 4. Migrar de outros plugins de autenticação

| Origem | O que fazer |
| --- | --- |
| **AuthMe** | Exporte/leia a tabela `authme` (`username`, `password`, `uuid`). Hashes AuthMe (`$SHA256$...`, `$PBKDF2$...`) não têm o formato do DLogin: use a API `DLoginAPI.update(String, String, boolean)` em um script de importação ao migrar senhas em claro ou faça re-registro forçado. |
| **Outros (33+ plugins)** | Utilize o formato canônico de [SQL.md](SQL.md) como destino; a API `DLoginAPI.update` permite importar sem tocar diretamente no banco. |

## 5. Checklist antes de ir à produção

- [ ] Backup completo de `plugins/DLogin/` e do banco anterior
- [ ] Senha do banco configurada apenas no bloco do motor ativo em `database.yml`
- [ ] Usuário do banco com permissão de `SELECT/INSERT/UPDATE/DELETE` (e `CREATE` se `create-database: true`)
- [ ] `settings.hide-passwords-in-console: true` e `settings.strict-uuid-check: true`
- [ ] `password.pbkdf2-iterations: 310000` (ou superior)
- [ ] Teste de `/register`, `/login`, `/logout` e `/changepassword` em conta de teste
- [ ] Se usar contas originais, seguir [CONTAS-ORIGINAIS.md](CONTAS-ORIGINAIS.md)
