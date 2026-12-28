# Invalidação de sessão entre proxies — Redis Pub/Sub

**Classe:** `RedisPubSub` · **Canal padrão:** `dlogin:session-invalidate` · **Opções:** `redis.enabled`, `redis.pubsub-enabled` (padrão `true`) em `database.yml`; `settings.redis-session-invalidation` em `Settings.yml`

## Problema

Em uma rede com vários proxies, um jogador pode estar logado em um servidor enquanto a senha foi trocada, a conta foi banida ou o 2FA mudou em outro. Sem aviso, a sessão antiga continua válida.

## Como funciona

1. Quando uma sessão é invalidada em um servidor (troca de senha, 2FA, banimento), o plugin publica no canal a mensagem `<uuid>|<motivo>`.
2. Cada servidor inscrito recebe a mensagem e chama a invalidação local da sessão.
3. O jogador afetado é deslogado e recebe a mensagem `session-invalidated-remote`.
4. Se o motivo não for informado, usa `remote`.

O protocolo RESP2 é implementado direto no socket, sem biblioteca externa.

## Quando a publicação acontece

A publicação só ocorre se as três condições forem verdadeiras:

- `redis.enabled: true`
- `redis.pubsub-enabled: true`
- `settings.redis-session-invalidation: true`

Se qualquer uma for falsa, a invalidação continua local, sem aviso aos outros servidores.

## Configuração

```yaml
# database.yml
redis:
  enabled: true
  host: 10.0.0.5
  port: 6379
  password: "senha-forte"
  pubsub-enabled: true
```

Use Redis com senha e acesso restrito à rede interna. Qualquer um que consiga publicar no canal pode derrubar sessões.
