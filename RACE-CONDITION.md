# Race condition de login

**Classe:** `RedisLock` · **Opção:** `redis.lock-ttl-ms` em `database.yml` (padrão 10000 ms, limites 1000–60000)

## Problema

Um mesmo jogador pode tentar entrar em dois servidores ou proxies ao mesmo tempo. Sem coordenação, as duas autenticações podem alterar a mesma conta ao mesmo tempo, por exemplo ao registrar ou trocar senha.

## Como funciona

1. Antes de uma operação de conta, o plugin gera um token UUID e executa `SET <chave> <token> NX PX <ttl>` no Redis.
2. Se o `SET` retorna OK, a trava é do processo atual. Se a chave já existe, a operação é recusada.
3. A chave expira sozinha após o TTL, mesmo que o processo caia no meio.
4. Na liberação, um script Lua (`EVAL`) apaga a chave somente se o valor ainda for o token desta tentativa. Assim, uma trava expirada não apaga a trava de outro servidor.

## Sem Redis

Sem Redis ativo, a trava é local, dentro do processo, em um mapa concorrente. Isso evita corrida dentro de um mesmo servidor, mas não entre servidores diferentes.

## Configuração

```yaml
# database.yml
redis:
  enabled: true
  host: 127.0.0.1
  port: 6379
  lock-ttl-ms: 10000
```

O TTL deve ser maior que o tempo típico de uma autenticação, e menor que o tempo que você aceita esperar por uma trava presa.
