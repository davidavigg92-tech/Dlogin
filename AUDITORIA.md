# Auditoria — `auth_logs`

**Classe:** `AuthAuditLogger` · **Client brand:** `ClientBrandTracker` · **Opção:** `settings.auth-audit-log` (padrão `true`)

## O que é gravado

Cada tentativa relevante de autenticação gera uma linha na tabela `auth_logs` (nome configurável em `redis.auth-log-table`):

| Coluna | Conteúdo |
|---|---|
| `uuid` | UUID do jogador (CHAR 36) |
| `username` | Nick (até 32 caracteres) |
| `ip` | IP de origem (até 64 caracteres) |
| `brand_hash` | SHA-256 do client brand (`minecraft:brand`), nunca o texto original |
| `event` | Tipo do evento (até 32 caracteres) |
| `reason` | Motivo da falha ou do sucesso (até 128 caracteres) |
| `ts` | Timestamp em milissegundos |

A tabela é criada com `CREATE TABLE IF NOT EXISTS` na primeira execução.

## O que não é gravado

- Senhas, nem em texto nem em hash.
- O client brand em texto puro. Só o hash.

## Client brand

`ClientBrandTracker` pede o canal `minecraft:brand` (ou `MC|Brand` em versões antigas) e guarda apenas o SHA-256 do valor. Serve para comparar clientes em investigações sem armazenar dados do cliente.

## Como usar

- Procure picos de falhas por IP ou por `reason` para identificar ataques coordenados.
- Cruze `uuid` e `ip` para ver se uma conta foi acessada de vários lugares.
- A tabela cresce com o tempo: defina uma rotina de limpeza no banco.

## Falhas de gravação

A gravação é feita com a conexão JDBC do próprio plugin. Se o banco estiver indisponível, a exceção é capturada e a autenticação continua. Verifique o log do servidor se notar eventos faltando.
