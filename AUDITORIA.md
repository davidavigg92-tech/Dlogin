# Auditoria e Logs Forenses

> Registre em uma tabela separada (`auth_logs`) o IP, hash de hardware/client brand (`minecraft:brand`), timestamp e motivo de falha, mantendo os dados forenses fora da tabela de contas e sem expor senhas.

## Tabela `auth_logs`

Criada automaticamente por `AuthAuditLogger` quando `auth-audit-log: true`, usando o mesmo banco configurado em `database.yml` (SQLite, MySQL, MariaDB, PostgreSQL, H2, HSQLDB, DuckDB):

| Coluna | Conteúdo |
| --- | --- |
| `uuid` | UUID do jogador (texto) |
| `username` | Nick no momento do evento |
| `ip` | IP de origem resolvido (`AuthManager.resolveIp`) |
| `brand_hash` | SHA-256 hex (64 chars) do valor recebido em `minecraft:brand` / `MC|Brand`; `""` se ainda não recebido |
| `event` | `LOGIN_SUCCESS`, `LOGIN_FAIL`, `REGISTER_FAIL`, `PASSWORD_CHANGE`, `UNREGISTER` |
| `reason` | `wrong-password`, `already-registered`, `wrong-current`, `success`, nome do `AuthState.Reason` etc. |
| `ts` | Timestamp Unix em **segundos** |

> O brand **bruto não é armazenado**: `ClientBrandTracker` aplica `sha256Hex(...)` e descarta o texto, preservando a utilidade forense (comparar clientes suspeitos) sem guardar dados identificáveis extras.

## Fluxo

1. `AuthListener` solicita o canal `minecraft:brand` / `MC|Brand` no join (`ClientBrandTracker.request`).
2. `ClientBrandTracker` captura a resposta por plugin message ou pelo pacote Netty (`handleIncomingPacket`) e guarda apenas o hash em memória por UUID; `forget(uuid)` remove no logout.
3. `AuthManager.audit(player, event, reason)` chama `AuthAuditLogger.logAsync(...)`, gravando IP + `brandHash(uuid)` + `event` + `reason` + `ts` em `auth_logs` sem bloquear a thread principal.
4. `AuthAuditLogger.close()` encerra a conexão dedicada no shutdown.

## Configuração

`Settings.yml`:
```yaml
  auth-audit-log: true
```
`database.yml`:
```yaml
redis:
  auth-log-table: auth_logs   # sanitizada [A-Za-z0-9_]
```

## Consultas úteis (SQLite)

```sql
-- Falhas por IP nas últimas horas
SELECT ip, COUNT(*) AS falhas, MAX(ts) AS ultimo
FROM auth_logs
WHERE event = 'LOGIN_FAIL' AND ts > strftime('%s','now') - 3600
GROUP BY ip ORDER BY falhas DESC;

-- Mesmo client brand em múltiplas contas (farm/alt detection)
SELECT brand_hash, COUNT(DISTINCT uuid) AS contas
FROM auth_logs
WHERE brand_hash <> '' AND ts > strftime('%s','now') - 86400
GROUP BY brand_hash ORDER BY contas DESC;

-- Histórico de uma conta
SELECT ts, event, reason, ip, brand_hash
FROM auth_logs WHERE uuid = '...' ORDER BY ts DESC LIMIT 50;
```

## Boas práticas

- Restrinja o acesso ao banco: `auth_logs` contém IPs e hashes de cliente.
- Defina política de retenção/rotação conforme a legislação local (LGPD/GDPR).
- Nunca grave senhas ou códigos 2FA nesta tabela; `hide-passwords-in-console: false` evita vazar senhas no console, e o filtro Log4j protege comandos registrados.
- Teste automatizado: `AdvancedSecurityTest.auditoriaGravaTabelaAuthLogs` verifica insert e leitura em `auth_logs`.
