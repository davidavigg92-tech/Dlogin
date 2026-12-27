# Schemas e consultas SQL

Todos os bancos SQL usam a mesma tabela (`database.table`, padrão `dlogin_accounts`) e o mesmo formato de hash `PBKDF2-HMAC-SHA256$310000$<saltBase64>$<hashBase64>`. Os identificadores de tabela são validados contra `[A-Za-z0-9_]`; o plugin nunca concatena valores não validados.

## DDL criado automaticamente

```sql
CREATE TABLE IF NOT EXISTS dlogin_accounts (
  uuid CHAR(36) NOT NULL PRIMARY KEY,
  username VARCHAR(64) NOT NULL,
  normalized_name VARCHAR(64) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  register_ip VARCHAR(64) NOT NULL,
  last_ip VARCHAR(64) NOT NULL,
  created_at BIGINT NOT NULL,
  last_login BIGINT NOT NULL,
  failed_attempts INT NOT NULL,
  locked_until BIGINT NOT NULL,
  premium INTEGER DEFAULT 0 NOT NULL,
  bedrock INTEGER DEFAULT 0 NOT NULL
);
```

`created_at`, `last_login` e `locked_until` são epoch em **segundos**. `premium=1` marca conta original verificada; `bedrock=1` marca conta Bedrock/Floodgate (nick com `.`).

## Consultas de operação

```sql
-- Buscar conta por nome normalizado (case-insensitive)
SELECT * FROM dlogin_accounts WHERE normalized_name = 'notch';

-- Buscar por UUID
SELECT * FROM dlogin_accounts WHERE uuid = '069a79f4-44e9-4726-a5be-fca90e38aaf5';

-- Total de contas / contas originais
SELECT COUNT(*) AS total, SUM(premium) AS premium_count FROM dlogin_accounts;

-- Contas por IP (limite padrão: 3)
SELECT register_ip, COUNT(*) AS total
FROM dlogin_accounts GROUP BY register_ip HAVING COUNT(*) > 3;

-- Contas bloqueadas no momento (substitua ? pelo epoch atual em segundos)
SELECT username, locked_until FROM dlogin_accounts
WHERE locked_until > ? ORDER BY locked_until;

-- Desbloquear uma conta
UPDATE dlogin_accounts SET failed_attempts = 0, locked_until = 0
WHERE normalized_name = 'notch';

-- Registrar login bem-sucedido
UPDATE dlogin_accounts
SET last_login = ?, last_ip = ?, failed_attempts = 0, locked_until = 0
WHERE uuid = ?;

-- Registrar falha de senha (incremento atômico)
UPDATE dlogin_accounts SET failed_attempts = failed_attempts + 1 WHERE uuid = ?;

-- Alterar senha (hash gerado pelo DLogin)
UPDATE dlogin_accounts SET password_hash = ? WHERE uuid = ?;

-- Marcar conta original / remover marca
UPDATE dlogin_accounts SET premium = 1 WHERE uuid = ?;
UPDATE dlogin_accounts SET premium = 0 WHERE uuid = ?;

-- Remover conta
DELETE FROM dlogin_accounts WHERE uuid = ?;
```

## Notas por motor

| Motor | Driver | Observações |
| --- | --- | --- |
| **SQLite** | `org.xerial:sqlite-jdbc:3.49.1.0` | Arquivo em `plugins/DLogin/<sqlite.file>`; `busy_timeout` aplicado; ideal para servidores únicos |
| **MySQL** | `com.mysql:mysql-connector-j:9.3.0` | `create-database: true` cria o schema se o usuário tiver privilégio; `use-ssl` habilita TLS |
| **MariaDB** | `org.mariadb.jdbc:mariadb-java-client:3.5.3` | Mesmo esquema do MySQL; `ALTER TABLE ADD COLUMN` ignora coluna existente |
| **PostgreSQL** | `org.postgresql:postgresql:42.7.5` | Usa `port: 5432`; `INTEGER`/`BIGINT`/`CHAR(36)` nativos; `ON CONFLICT` disponível para upserts manuais |
| **H2** | `com.h2database:h2:2.3.232` | Embutido, arquivo local; `AUTO_SERVER=TRUE` não é usado (acesso exclusivo do plugin) |
| **HSQLDB** | `org.hsqldb:hsqldb:2.7.4` | Requer `INTEGER DEFAULT 0 NOT NULL` (ordem específica); suportado pelo DDL acima |
| **DuckDB** | `org.duckdb:duckdb_jdbc:1.2.2.0` | Analítico/embutido; binário nativo `linux_amd64` embutido, demais plataformas via `plugins/DLogin/libs/` |
| **JSON** | Gson (embutido no Paper) | Sem SQL: `plugins/DLogin/accounts/<uuid>.json`, migração automática para o motor ativo com `auto-migrate-json: true` |

## Exemplo de migração manual entre bancos

```sql
-- Em MySQL/MariaDB/PostgreSQL, após criar a tabela no destino:
INSERT INTO dlogin_accounts
  (uuid, username, normalized_name, password_hash, register_ip, last_ip,
   created_at, last_login, failed_attempts, locked_until, premium, bedrock)
SELECT uuid, username, normalized_name, password_hash, register_ip, last_ip,
       created_at, last_login, failed_attempts, locked_until, premium, bedrock
FROM dlogin_accounts_antigo
ON CONFLICT (uuid) DO NOTHING; -- PostgreSQL
-- MySQL/MariaDB: INSERT IGNORE INTO ... SELECT ...
```

> Para migração assistida de JSON → SQL basta trocar `database.type` e manter `auto-migrate-json: true`, ou usar `/dlogin reload` conforme [Guia de Migração](GUIA-MIGRACAO.md).
