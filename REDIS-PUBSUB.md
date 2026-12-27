# Comunicação via Redis Pub/Sub

> Em redes com múltiplos proxies, use Redis para invalidar sessões instantaneamente (ex.: se o jogador trocar de senha ou ativar 2FA em um proxy, os outros derrubam a sessão antiga).

## Como funciona

- Canal: **`dlogin:session-invalidate`** (`RedisPubSub.channel()`).
- Payload: `<uuid>|<motivo>`, por exemplo `696fad61-091b-4410-af18-9272ac9b7378|password-change`.
- Implementação RESP2 direta sobre socket (`SUBSCRIBE`, `PUBLISH`, `AUTH`, `SELECT`), **sem dependência externa** e com reconexão automática em thread daemon (`DLogin-Redis-PubSub`).
- Cada instância do DLogin assina o canal no boot quando `pubSubActive()` é `true` (`redis.enabled && redis.pubsub-enabled && settings.redis-session-invalidation`).
- Ao receber a mensagem, `AuthManager.handleRemoteInvalidation(uuid, reason)` é agendado com `FoliaCompat.runGlobal(...)`: encerra a sessão local (`sessions.invalidate(uuid)`) e desconecta o jogador com `session-invalidated-remote` se estiver autenticado.

## Gatilhos implementados

| Ação | Motivo publicado |
| --- | --- |
| `/changepassword` bem-sucedido | `password-change` |
| `/unregister` bem-sucedido | `unregister` |
| `DLoginAPI.update(...)` | `password-update` |
| `SecurityAPI.invalidateSession(uuid, reason)` | motivo informado |

Ao trocar de senha ou ativar 2FA em **um** proxy, os demais derrubam a sessão antiga na hora, sem esperar o TTL de 900 s.

## Configuração

`database.yml`:
```yaml
redis:
  enabled: true
  host: 127.0.0.1          # ou o IP do seu Redis
  port: 6379
  password: "senha-forte"  # use AUTH quando o Redis exigir
  database: 0
  connect-timeout-ms: 1500
  pubsub-enabled: true
```

`Settings.yml`:
```yaml
  redis-session-invalidation: true
```

> Após alterar `redis.enabled` ou a porta, **reinicie o servidor** (o pool do Redis é criado no boot).

## Uso pela API

```java
import com.dlogin.api.SecurityAPI;
import java.util.UUID;

SecurityAPI sec = SecurityAPI.get();
if (sec != null && sec.isPubSubActive()) {
    boolean publicado = sec.publishInvalidation(uuid, "2fa-enabled");
    // ou invalida localmente + propaga para toda a rede:
    sec.invalidateSession(uuid, "2fa-enabled");
}
```

## Diagnóstico e boas práticas

- `SecurityAPI.isPubSubActive()` informa se o canal está ativo; `SecurityAPI.pubSub().channel()` devolve o nome do canal.
- Use `AUTH` e restrinja o Redis à rede interna (`bind 127.0.0.1` ou firewall/VPC): o Redis não deve ser exposto à internet.
- Mensagens de falha de publicação são logadas com `logger.warning("Redis Pub/Sub publish falhou: ...")`; a conexão de assinatura reconecta a cada 1 s e força reconexão após 30 s sem tráfego.
- Teste automatizado: `AdvancedSecurityTest.redisPubSubPublicaEAssinaInvalidacao` usa um servidor RESP2 falso e valida `SUBSCRIBE` + recebimento + `PUBLISH`.
