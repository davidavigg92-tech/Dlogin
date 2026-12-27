# Prevenção de Race Condition (Login Simultâneo)

> Use um *distributed lock* (chave temporária no Redis com `SET NX`) no UUID/Nick durante o processo de login para impedir que dois bots entrem no exato mesmo milissegundo com a mesma conta e dupliquem itens.

## Como funciona

Durante `AuthManager.attemptLogin(...)`, antes de iniciar a verificação assíncrona da senha:

1. Adquire **`dlogin:login:uuid:<uuid>`** com `SET <chave> <token> NX PX <lock-ttl-ms>`.
2. Adquire **`dlogin:login:nick:<nick-normalizado>`** com o mesmo mecanismo.
3. Se **qualquer uma** falhar (outra instância já está autenticando a mesma conta/nick), ambas as chaves são liberadas e o jogador recebe `login-account-in-use` — sem verificar senha, sem autenticar, sem duplicar itens.
4. Ao concluir a rotina assíncrona (sucesso, senha errada ou evento cancelado), `releaseLoginLocks(...)` libera as duas chaves **somente se o token ainda corresponder** (compare-and-delete via script Lua), evitando liberar a trava de outro processo.

O TTL padrão é `lock-ttl-ms: 10000` (10 s), acima do tempo médio de Argon2id + verificação, mas curto o suficiente para não travar após uma queda abrupta do processo.

## Configuração

`database.yml`:
```yaml
redis:
  enabled: true
  lock-ttl-ms: 10000
  connect-timeout-ms: 1500
```

Quando `redis.enabled: false`, `RedisLock` opera em modo **local** (sem rede), protegendo apenas a instância atual; em redes multi-proxy, ative o Redis.

## Ordem de segurança

A trava cobre UUID **e** nick normalizado, fechando dois vetores:
- Dois logins simultâneos com o **mesmo UUID** (mesmo jogador reconectando em proxies diferentes).
- Dois bots com **nicks diferentes colidindo** no mesmo nome normalizado (`Account.normalize`: minúsculas, sem espaços/caracteres inválidos).

Ela complementa:
- Verificação de nick/UUID no `AuthListener` (`kick-already-online`),
- Rate-limit por IP e por conta,
- Guarda Netty antes da autenticação,
- Sessão IP-bound de 900 s.

## Uso pela API

```java
import com.dlogin.api.SecurityAPI;

SecurityAPI sec = SecurityAPI.get();
if (sec != null && sec.redisLock() != null && sec.redisLock().enabled()) {
    String key = "meuplugin:operacao:" + uuid;
    String token = sec.acquireLoginLock(key);
    if (token == null) return; // outra instancia esta operando
    try {
        // ... operacao critica ...
    } finally {
        sec.releaseLoginLock(key, token);
    }
}
```

## Teste

`AdvancedSecurityTest` valida que `RedisLock`, `SecurityConfig` e `DLoginAPI` inicializam corretamente com os padrões seguros e que `DLoginAPI.getSecurity().acquireLoginLock(...)` está disponível.
