# Checklist de deploy seguro — DLogin v1.2.2

## Servidor único (sem proxy)

- [ ] `online-mode: false` em `server.properties`
- [ ] `Settings-version: '2' # Nunca mexa nessa parte` intacto no topo de `Settings.yml`
- [ ] `password.algorithm: "argon2id"`, `hide-passwords-in-console: false`
- [ ] `login-timeout: 45`, `network-level-guard: true`, `hide-inventory-packets: true`, `auth-audit-log: true`
- [ ] `redis.enabled: false` (modo local: trava `SET NX` desativada; rate-limit local ativo)
- [ ] `customization.yml`: UI/títulos/BossBar desligados (`false`) e `spawns.yml`: Limbo `false`
- [ ] `Email.yml`: `enabled: false` até configurar SMTP próprio
- [ ] `database.yml`: senha do banco protegida e acesso restrito ao arquivo `accounts.db`
- [ ] Conferir `/dlogin status`, `/dlogin monitor` e `/dlogin version` (1.2.2)

## Rede com proxy (Velocity / BungeeCord)

- [ ] `online-mode: false` em **todos** os backends
- [ ] Velocity Modern Forwarding (`mode = "modern"` + `forwarding.secret`) e `redis.forwarding-secret` idêntico em todos os backends
- [ ] Firewall (UFW/iptables) permitindo **somente** o IP do proxy nas portas dos backends
- [ ] `redis.enabled: true`, `pubsub-enabled: true`, `redis-session-invalidation: true`, `auth-log-table: auth_logs`
- [ ] Redis protegido por `AUTH` + senha forte e sem exposição pública
- [ ] Testar troca de senha em proxy A e confirmar kick da sessão antiga no proxy B (`dlogin:session-invalidate`)
- [ ] Testar dois logins simultâneos com o mesmo nick/UUID (deve receber `login-account-in-use`)

## Auditoria e operação

- [ ] Consultar `auth_logs` periodicamente: `ip`, `brand_hash`, `event`, `reason`, `ts`
- [ ] Monitorar `/dlogin monitor` (`engine: Rust+JNI+Tokio` quando o `.so` estiver carregado)
- [ ] Manter `plugins/update/` apenas para o JAR validado pelo `/dlogin update` (aplicado no reinício, nunca em quente)
- [ ] Política de retenção/backup de `auth_logs` e do banco de contas

## API e integrações

- [ ] Plugins de terceiros usam `DLoginAPI.get()` e `SecurityAPI.get()` (pacotes `com.dlogin.security`, `com.dlogin.jni`, `com.dlogin.doriginais` são internos)
- [ ] Eventos assíncronos não tocam mundo/entidades na thread assíncrona
- [ ] PlaceholderAPI opcional: `%dlogin_*` (lista em `PLACEHOLDERAPI.md`)
