# API para desenvolvedores — DLogin v1.2.2

API pública para integração de outros plugins com o DLogin. Compatível com **Java 8+**, **Spigot/Paper/Purpur 1.8.x–26.x+** e **Folia**. A API é estável entre versões 1.x; os pacotes `com.dlogin.jni`, `com.dlogin.doriginais` e `com.dlogin.security` são considerados **internos** (podem mudar sem aviso) e devem ser acessados preferencialmente pela fachada `com.dlogin.api.SecurityAPI`.

---

## Sumário

1. [Adicionando o DLogin ao projeto](#1-adicionando-o-dlogin-ao-projeto)
2. [Ponto de entrada: `DLoginAPI`](#2-ponto-de-entrada-comdloginapidloginapi)
3. [Modelo `Account`](#3-modelo-comdloginstorageaccount)
4. [Eventos (`com.dlogin.api`)](#4-eventos-comdloginapi)
5. [Segurança: `SecurityAPI` e `com.dlogin.security`](#5-segurança-securityapi-e-comdloginsecurity)
6. [Motor nativo Rust/JNI (`NativeEngine`)](#6-motor-nativo-rustjni-nativeengine)
7. [E-mail, Discord, DOriginais e configuração](#7-e-mail-discord-doriginais-e-configuração)
8. [Pontos internos em `com.dlogin.DLogin`](#8-pontos-internos-em-comdlogindlogin)
9. [Exemplos completos](#9-exemplos-completos)
10. [Comandos e permissões](#10-comandos-e-permissões)
11. [Integração com PlaceholderAPI](#11-integração-com-placeholderapi)
12. [Tabela de placeholders `%dlogin_*`](#12-tabela-de-placeholders-dlogin_)
13. [Boas práticas](#13-boas-práticas)

---

## 1. Adicionando o DLogin ao projeto

O JAR do DLogin não exige dependências externas (bancos, motor nativo e bibliotecas de hash vão embutidos). Use `compileOnly`/`provided` para não reembarcá-lo:

**Maven**
```xml
<dependency>
    <groupId>com.dlogin</groupId>
    <artifactId>DLogin</artifactId>
    <version>1.2.2</version>
    <type>system</type>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/Dlogin.jar</systemPath>
</dependency>
```
Alternativamente, instale no repositório local:
```bash
mvn install:install-file -Dfile=Dlogin.jar -DgroupId=com.dlogin \
    -DartifactId=DLogin -Dversion=1.2.2 -Dpackaging=jar
```
e declare `<scope>provided</scope>` sem `systemPath`.

**Gradle**
```groovy
dependencies {
    compileOnly files('libs/Dlogin.jar')
}
```

**plugin.yml do seu plugin (opcional, recomendado)**
```yaml
softdepend: [DLogin]
```
Use `depend` apenas se o seu plugin não funcionar sem o DLogin. Verifique disponibilidade com `Bukkit.getPluginManager().getPlugin("DLogin") != null` antes de usar a API.

---

## 2. Ponto de entrada: `com.dlogin.api.DLoginAPI`

```java
import com.dlogin.api.DLoginAPI;

DLoginAPI api = DLoginAPI.get();     // ou DLoginAPI.getApi()
if (api == null) return;             // DLogin não carregado
```

`DLoginAPI.get()` e `DLoginAPI.getApi()` devolvem a mesma instância `static volatile`, inicializada em `DLogin.onEnable()` e limpa em `onDisable()`. **Não chame** `register(DLogin)` nem `unregister()`: são métodos de ciclo de vida internos.

### 2.1 Identidade, sessões e contas

| Assinatura | Retorno | Comportamento |
| --- | --- | --- |
| `isAuthenticated(Player player)` | `boolean` | `true` se `player != null` e a sessão estiver ativa |
| `isAuthenticated(String name)` | `boolean` | Resolve `Bukkit.getPlayerExact(name)` e verifica a sessão |
| `isAuthenticated(UUID uuid)` | `boolean` | Verifica sessão por UUID |
| `isRegistered(String name)` | `boolean` | Conta existe pelo **nome normalizado** (`Account.normalize`) |
| `isRegistered(UUID uuid)` | `boolean` | Conta existe pelo UUID |
| `getAccount(String nameOrUuid)` | `Optional<Account>` | Busca por nome normalizado e, se não achar, por UUID |
| `getAccount(UUID uuid)` | `Optional<Account>` | Busca direta por UUID |
| `getRegisteredCount()` | `int` | Total de contas carregadas no storage |
| `getAuthenticatedCount()` | `int` | Jogadores autenticados agora |
| `getAuthenticatedPlayers()` | `List<Player>` | Lista de jogadores com sessão ativa |
| `comparePassword(String name, String password)` | `boolean` | Verifica senha contra o hash com comparação em tempo constante; `false` se conta/senha ausentes |
| `update(String name, String password, boolean replace)` | `boolean` | Valida política, gera hash Argon2id/BCrypt/PBKDF2, cria ou substitui conta e publica invalidação de sessão via Redis Pub/Sub |
| `delete(String name)` | `boolean` | Remove a conta, invalida sessão local + Pub/Sub e desconecta o jogador se online |

**Detalhes de `update`:**
- A senha passa por `hasher.validate(...)` (comprimento 8–128, letra + número, bloqueio de senhas comuns e igualdade ao nick).
- Conta nova usa o UUID do jogador online ou `UUID.nameUUIDFromBytes(nick minúsculo em UTF-8)` (UUID offline padrão).
- Se `replace == false` e a conta já existe, retorna `false` sem alterar nada.
- Após gravar, chama `publishSessionInvalidation(account.uuid(), "password-update")` para derrubar sessões antigas em outros proxies.
- **A gravação toca disco/BD**: execute fora da main thread quando possível; se o jogador puder ser kickado (`delete`), agende na main thread / `GlobalRegionScheduler` em Folia.

### 2.2 Status de segurança e bloqueio

| Assinatura | Retorno | Descrição |
| --- | --- | --- |
| `isLocked(String name)` | `boolean` | Conta em bloqueio temporário por falhas |
| `getFailedAttempts(String name)` | `int` | Tentativas inválidas acumuladas |
| `getLockRemaining(String name)` | `long` | Segundos restantes de bloqueio (`0` se livre) |
| `isPremium(String name)` | `boolean` | Conta marcada como original Mojang ou Bedrock |
| `isOriginal(Player player)` | `boolean` | Conta premium ou cadastrada no DOriginais interno |
| `getMojangUuid(String name)` | `Optional<UUID>` | Consulta o UUID público Mojang (pode fazer rede; use assíncrono) |
| `getClientBrandHash(UUID uuid)` | `String` | Hash SHA-256 do `minecraft:brand` (ou `""` se ainda não recebido) |
| `isEmailVerified(UUID uuid)` | `boolean` | E-mail vinculado e confirmado |
| `bindEmail(UUID, String playerName, String email)` | `String` | Inicia vinculação de e-mail (código de 6 dígitos); retorna chave de status |
| `verifyEmailCode(UUID uuid, String code)` | `String` | Confirma código de verificação |
| `requestPasswordReset(String playerName, String email)` | `String` | Solicita redefinição por e-mail |

### 2.3 Hash, política e sessões

| Assinatura | Retorno | Descrição |
| --- | --- | --- |
| `hashPassword(char[] password)` | `String` | Gera hash no algoritmo configurado (`Argon2id` padrão; `BCrypt`, `PBKDF2-HMAC-SHA256`) |
| `verifyPassword(char[] password, String storedHash)` | `boolean` | Verificação em tempo constante, aceita formatos legados e migra automaticamente |
| `validatePassword(String password, String username)` | `String` | `null` = válida; caso contrário, chave de mensagem de erro |
| `needsRehash(String storedHash)` | `boolean` | `true` se o hash deve ser atualizado para o algoritmo/parâmetros atuais |
| `getPasswordAlgorithm()` | `String` | `"argon2id"`, `"bcrypt"` ou `"pbkdf2"` |
| `invalidateSession(UUID uuid)` | `void` | Encerra a sessão local |
| `publishSessionInvalidation(UUID uuid, String reason)` | `void` | Publica `uuid\|reason` no canal `dlogin:session-invalidate` |
| `invalidateSessionRemote(UUID uuid, String reason)` | `void` | Aplica invalidacao recebida de outro proxy (encerra sessão e kicka se online) |

### 2.4 Configuração, motor e metadados

| Assinatura | Retorno | Descrição |
| --- | --- | --- |
| `getPlugin()` | `DLogin` | Instância do plugin |
| `getVersion()` | `String` | `"1.2.2"` |
| `getSettings()` | `Settings` | Configuração principal |
| `getCustomization()` | `CustomizationSettings` | Menus/UI/títulos/BossBar |
| `getSecurity()` | `SecurityAPI` | Fachada das proteções avançadas |
| `getSecurityConfig()` | `SecurityConfig` | Configuração lida de `Settings.yml` + `database.yml` |
| `getAuthAuditLogger()` | `AuthAuditLogger` | Gravador de `auth_logs` |
| `getRedisLock()` | `RedisLock` | Trava distribuída `SET NX` |
| `getClientBrandTracker()` | `ClientBrandTracker` | Coletor do hash do client brand |
| `getEmailManager()` | `EmailManager` | Gerenciador de e-mail nativo |
| `getEngineName()` | `String` | `"Rust+JNI+Tokio"` ou `"Java (fallback)"` |
| `isNativeEngineAvailable()` | `boolean` | Binário nativo carregado |
| `getMonitorJson()` | `String` | JSON de métricas do motor nativo |
| `getLoginTimeout()` | `int` | Segundos para autenticar (padrão `45`) |
| `getSessionDurationSeconds()` | `int` | Duração da sessão IP-bound (padrão `900`) |
| `getAllowedCommands()` | `Set<String>` | Comandos liberados antes do login |
| `getSettingsVersion()` | `String` | `"2"` (`Settings-version` de `Settings.yml`) |

---

## 3. Modelo `com.dlogin.storage.Account`

Obtido via `DLoginAPI.getAccount(...)`. Imutável na identidade; campos de estado têm setters para uso interno do DLogin.

| Método | Retorno | Descrição |
| --- | --- | --- |
| `Account.create(uuid, username, passwordHash, ip, now)` | `Account` | Fábrica estática (contadores zerados) |
| `Account.normalize(String name)` | `String` | Normalização canônica do nick |
| `uuid()` | `UUID` | UUID da conta |
| `username()` | `String` | Nome original cadastrado |
| `normalizedName()` | `String` | Nome normalizado usado como chave |
| `passwordHash()` / `passwordHash(String)` | `String` / `void` | Hash PHC (`$DLOGIN$ARGON2ID$...`, `$DLOGIN$BCrypt$...` ou `$DLOGIN$PBKDF2-HMAC-SHA256$...`) |
| `registerIp()` | `String` | IP do cadastro |
| `lastIp()` / `lastIp(String)` | `String` / `void` | Último IP autenticado |
| `createdAt()` / `createdAt(long)` | `long` / `void` | Timestamp de criação em **segundos** Unix |
| `lastLogin()` / `lastLogin(long)` | `long` / `void` | Timestamp do último login em segundos |
| `failedAttempts()` / `failedAttempts(int)` | `int` / `void` | Tentativas inválidas acumuladas |
| `lockedUntil()` / `lockedUntil(long)` | `long` / `void` | Fim do bloqueio em segundos Unix |
| `premium()` / `premium(boolean)` | `boolean` / `void` | Conta original (Mojang) |
| `bedrock()` / `bedrock(boolean)` | `boolean` / `void` | Conta Bedrock/Floodgate |
| `isLocked(long nowSeconds)` | `boolean` | `lockedUntil() > nowSeconds` |
| `lockRemaining(long nowSeconds)` | `long` | Segundos restantes de bloqueio |
| `resetSecurityCounters()` | `void` | Zera tentativas e bloqueio |
| `isValid(UUID expectedUuid)` | `boolean` | Confere o UUID esperado |

---

## 4. Eventos (`com.dlogin.api`)

Todos estendem `DLoginEvent` (que estende `org.bukkit.event.Event`) e compartilham `DLoginEvent.getHandlerList()`. `call()` dispara via `Bukkit.getPluginManager().callEvent(this)` e devolve `true` se não foi cancelado.

| Classe | Construtor | Getters | Assíncrono | Cancelável | Quando dispara |
| --- | --- | --- | --- | --- | --- |
| `AsyncDLoginRegisterEvent` | `(Player player)` | `getPlayer()` | **sim** | **sim** | Antes de gerar o hash e concluir `/register` |
| `AsyncDLoginLoginEvent` | `(Player player)` | `getPlayer()` | **sim** | **sim** | Antes de verificar a senha no `/login` |
| `AsyncDLoginAuthenticateEvent` | `(Player player)` | `getPlayer()` | **sim** | **não** | Após autenticação bem-sucedida |
| `AsyncDLoginUnregisterEvent` | `(Player player, String accountName)` | `getPlayer()` (pode ser `null` no console), `getAccountName()` | `player != null` | **sim** | Antes de remover a conta |

> **`AsyncDLoginAuthenticateEvent` não é cancelável**: serve para auditoria/ações pós-autenticação. Para bloquear login/registro, cancele `AsyncDLoginLoginEvent` ou `AsyncDLoginRegisterEvent`.
>
> **Thread-safety**: os eventos assíncronos rodam fora da main thread. Não toque em estado de mundo/entidades; repasse para a main thread ou, em Folia, use `com.dlogin.compat.FoliaCompat`.

---

## 5. Segurança: `SecurityAPI` e `com.dlogin.security`

A fachada `com.dlogin.api.SecurityAPI.get()` reúne todas as proteções da v1.2.2. A pasta [`security/`](security/README.md) documenta a configuração e o checklist operacional.

### 5.1 `SecurityAPI`

| Assinatura | Retorno | Descrição |
| --- | --- | --- |
| `config()` | `SecurityConfig` | Configuração ativa |
| `settingsVersion()` | `String` | Valor de `Settings-version` (`"2"`) |
| `isNetworkGuardActive()` | `boolean` | Guarda Netty (`network-level-guard`) |
| `isInventoryHideActive(UUID)` | `boolean` | Inventário falso vazio ativo para o jogador |
| `isEncryptedConnection(Player)` | `boolean` | Handshake criptografado DOriginais detectado |
| `isLimbo(UUID)` | `boolean` | Jogador no Limbo Virtual (desligado por padrão) |
| `isRedisEnabled()` | `boolean` | `redis.enabled` em `database.yml` |
| `isPubSubActive()` | `boolean` | `redis.enabled && pubsub-enabled && redis-session-invalidation` |
| `isAuditActive()` | `boolean` | `auth-audit-log` em `Settings.yml` |
| `isVelocityForwardingActive()` | `boolean` | `forwarding-secret` não vazio |
| `authLogTable()` | `String` | Nome sanitizado da tabela (`auth_logs`) |
| `publishInvalidation(UUID, String reason)` | `boolean` | Publica no canal `dlogin:session-invalidate` |
| `invalidateSession(UUID, String reason)` | `void` | Invalida localmente e propaga por Pub/Sub |
| `getClientBrandHash(UUID)` | `String` | SHA-256 do `minecraft:brand` |
| `auditLogger()` | `AuthAuditLogger` | Acesso direto ao gravador forense |
| `pubSub()` | `RedisPubSub` | Cliente Pub/Sub (ou `null` se desativo) |
| `redisLock()` | `RedisLock` | Trava distribuída |
| `acquireLoginLock(String key)` | `String` | Adquire `SET NX PX`; devolve token ou `null` |
| `releaseLoginLock(String key, String token)` | `void` | Libera somente com o token correto (compare-and-delete) |
| `hmacSha256(byte[] data)` | `byte[]` | HMAC-SHA256 com `forwarding-secret` |
| `verifyForwardingSignature(byte[] sig, byte[] data)` | `boolean` | Comparação em tempo constante |

### 5.2 `SecurityConfig` (lido de `Settings.yml` + `database.yml`)

| Método | Chave | Padrão |
| --- | --- | --- |
| `hideInventoryPackets()` | `settings.hide-inventory-packets` | `true` |
| `authAuditLog()` | `settings.auth-audit-log` | `true` |
| `redisSessionInvalidation()` | `settings.redis-session-invalidation` | `true` |
| `redisEnabled()` | `redis.enabled` | `false` |
| `pubSubEnabled()` | `redis.pubsub-enabled` | `true` |
| `pubSubActive()` | combinação das três acima | `false` até ativar Redis |
| `redisHost()` / `redisPort()` | `redis.host` / `redis.port` | `127.0.0.1` / `6379` |
| `redisPassword()` / `redisDatabase()` | `redis.password` / `redis.database` | `""` / `0` |
| `connectTimeoutMs()` | `redis.connect-timeout-ms` | `1500` |
| `authLogTable()` | `redis.auth-log-table` | `auth_logs` |
| `forwardingSecret()` | `redis.forwarding-secret` | `""` |
| `velocityForwardingEnabled()` | `forwardingSecret()` não vazio | `false` |

### 5.3 Proteções implementadas em `com.dlogin.security`

| Classe | Função |
| --- | --- |
| `SecurityConfig` | Le e saneia todas as opções de segurança (recarregada em `/dlogin reload`). |
| `RedisPubSub` | Protocolo RESP2 direto sobre socket: `SUBSCRIBE`/`PUBLISH` em `dlogin:session-invalidate`; mensagens `uuid\|motivo`, reconexão e timeout bounds. |
| `RedisLock` | *Distributed lock* `SET NX PX <ttl>` por UUID e nick durante `/login`, com liberação por token; evita dois bots duplicarem itens no mesmo milissegundo. |
| `AuthAuditLogger` | Grava em `auth_logs`: `uuid`, `username`, `ip`, `brand_hash` (SHA-256 de `minecraft:brand`), `event`, `reason`, `ts`; suporte a SQLite/MySQL/MariaDB/PostgreSQL/H2/HSQLDB/DuckDB e escrita assíncrona. |
| `VelocityForwardingValidator` | Valida `velocity:player_info:v1` com HMAC-SHA256 em tempo constante; quando `forwarding-secret` está definido, conexões diretas ao backend são rejeitadas (*fail-closed*). |
| `ClientBrandTracker` | Coleta `minecraft:brand` / `MC|Brand` via plugin message e pacote Netty, guardando somente o hash SHA-256 (não expõe o brand bruto). |
| `InventoryHideGuard` | Na camada Netty, substitui pacotes de conteúdo de inventário por lista vazia enquanto a conta pirata não autenticou; restaura o inventário real apenas no pós-login. |

**Exemplo: invalidar sessões de um jogador em toda a rede**
```java
import com.dlogin.api.SecurityAPI;
import java.util.UUID;

public final class RedeSegura {
    public void revogarTudo(UUID uuid, String motivo) {
        SecurityAPI sec = SecurityAPI.get();
        if (sec == null) return;
        sec.invalidateSession(uuid, motivo); // local + PUBLISH para os demais proxies
    }

    public boolean travarLogin(String uuidOuNick) {
        SecurityAPI sec = SecurityAPI.get();
        return sec != null && sec.acquireLoginLock("meuapp:lock:" + uuidOuNick) != null;
    }
}
```

---

## 6. Motor nativo Rust/JNI (`NativeEngine`)

`com.dlogin.jni.NativeEngine` expõe as assinaturas JNI de `natives/linux-x86_64/libdlogin_native.so`, compiled com **Rust + Tokio + Argon2 0.5.3 + BCrypt 0.15.1** (ver `rust.md`). Toda chamada tem implementação Java equivalente quando o binário não está disponível, preservando **paridade funcional**.

### 6.1 Algoritmos e formatos

| Algoritmo | Padrão | Formato do hash |
| --- | --- | --- |
| **Argon2id** (padrão em `Settings.yml → password.algorithm`) | memória/custo configuráveis, salt CSPRNG em Base64 padrão sem padding | `$DLOGIN$ARGON2ID$<parâmetros>$<salt>$<hash>` (PHC válido) |
| **BCrypt** | custo configurável | `$2a$<custo>$<salt+hash>` |
| **PBKDF2-HMAC-SHA256** (fallback/legado) | 310000 iterações (mínimo 100000) | `$DLOGIN$PBKDF2-HMAC-SHA256$<iterações>$<saltB64>$<hashB64>` |

- Comparação sempre em **tempo constante**.
- `needsRehash(String)` detecta hashes antigos ou de outro algoritmo e atualiza automaticamente no próximo login.
- O salt usa Base64 **padrão sem padding** (`STANDARD_NO_PAD`), obrigatório para o parser PHC do Argon2 (correção da v1.2.2).

### 6.2 Métodos públicos

| Método | Retorno | Descrição |
| --- | --- | --- |
| `available()` / `engineName()` | `boolean` / `String` | `"Rust+JNI+Tokio"` ou `"Java (fallback)"` |
| `init(File dataFolder, Logger logger)` | `void` | Extrai e carrega o `.so` (idempotente) |
| `renderPrefix(String raw)` | `String` | Renderiza `&B&LDLOGIN` → `§b§lDLOGIN` |
| `hashPassword(char[] password, String algorithm, ...)` | `String` | Argon2id/BCrypt/PBKDF2 no motor nativo |
| `verifyPassword(char[] password, String stored, ...)` | `boolean` | Verificação em tempo constante |
| `formatMessage(String template, String prefix, Map<String, String> ph, boolean color)` | `String` | Placeholders + `&` → `§` |
| `validatePassword(char[] password, String username, int min, int max)` | `String` | Política direto em `char[]`; `null` = válida |
| `randomBytes(int length)` | `byte[]` | CSPRNG do sistema (`getrandom`) |
| `normalizeName(String name)` | `String` | Normalização canônica de nick |
| `validMinecraftName` / `validBedrockName` | `Boolean` | Validação de nick Java/Bedrock |
| `protectCommand(String)` / `clearProtectedCommands()` | `boolean` | Comandos com senha para o filtro de console |
| `shouldFilterLog(String message, String issuedMarker)` | `Boolean` | Decide supressão de linha de log |
| `rateAllowAction`, `rateIsLocked`, `rateLockRemaining`, `rateRecordFailure`, `rateFailures`, `rateReset`, `rateClear` | vários | Limitador por chave (IP/conta/comando) |
| `monitor()` | `String` | JSON com métricas |

**Saída de `DLoginAPI.getMonitorJson()` / `/dlogin monitor`:**
```json
{"engine":"Rust+JNI+Tokio","hashes":2,"verifications":3,"prefixes":10,
 "validations":1,"messages":10,"random_calls":2,"rate_entries":0,
 "avg_hash_ms":12.40,"avg_verify_ms":11.85,"uptime_seconds":42}
```

---

## 7. E-mail, Discord, DOriginais e configuração

### 7.1 `EmailManager` (`Email.yml`, desligado por padrão)
- `enabled: false`; `/email set`, `/email code`, `/email reset`, `/email confirm`, `/email status`.
- Código numérico de 6 dígitos (gerado com CSPRNG), expiração e limite por hora; SMTP com STARTTLS/SSL.
- Na API: `isEmailVerified(UUID)`, `bindEmail(...)`, `verifyEmailCode(...)`, `requestPasswordReset(...)`.

### 7.2 `DiscordManager` (`Premium/discord.yml`)
- `/discord link|verify <codigo>|status` e comandos curtos `/discordlink`, `/discordverify`, `/discordstatus`, `/dl`.
- Convite oficial: `https://discord.gg/AtvrAFT2H`; código de 8 letras com TTL, `link-required`, limite de contas por ID, webhooks e validação externa opcional.

### 7.3 DOriginais (interno, sem plugin externo)
`com.dlogin.doriginais.DOriginais` é o sistema próprio do DLogin para contas originais Mojang/Bedrock:

| Método | Retorno | Descrição |
| --- | --- | --- |
| `enabled()` | `boolean` | Sistema ativo |
| `isConfiguredOriginal(String name)` | `boolean` | Nick cadastrado em `original-accounts` |
| `isRegistered(String name)` | `boolean` | Conta existe e sem colisão de nick |
| `forceLogin(Player)` | `boolean` | Autentica original sem senha; nega em colisão de nick/UUID |
| `forceRegister(Player, String randomPassword)` | `boolean` | Registra conta original com senha aleatória forte |
| `handleJoin(Player, Runnable onCrackedFallback)` | `boolean` | `true` se autenticou como original |
| `classify(String host)` / `classifyStatic(...)` | `Classification` | `ORIGINAL`, `BEDROCK`, `OFFLINE` etc. |
| `markPremium(Player, AccountStorage)` | `boolean` | Marca conta como original após confirmar UUID Mojang |
| `markOffline(Player, char[], AccountStorage, ...)` | `String` | Converte para conta com senha, fail-closed |
| `info(String name, AccountStorage)` | `Map<String, String>` | Dados de `/premiuminfo` |

> `original-accounts` em `Premium/settings.yml` mapeia nicks Mojang ao UUID público (ex.: `kalebbr: 696fad61-091b-4410-af18-9272ac9b7378`) e aceita `ips` opcional.

### 7.4 Formatação de mensagens
`Settings.msg(String key, Map<String, String> placeholders)` e `Settings.raw(String key, Map<String, String>)` aplicam `{prefix}`, cores `&` → `§` e placeholders, delegando ao motor Rust com fallback Java idêntico. `messages.yml` e `lang/messages_en.yml` têm **139 chaves** sincronizadas (pt/en).

---

## 8. Pontos internos em `com.dlogin.DLogin`

Obtidos por `(DLogin) Bukkit.getPluginManager().getPlugin("DLogin")`. **Internos**: podem mudar entre versões.

| Getter | Tipo |
| --- | --- |
| `getAuthManager()` | `com.dlogin.auth.AuthManager` |
| `getAccountStorage()` | `com.dlogin.storage.AccountStorage` |
| `getSettings()` | `com.dlogin.config.Settings` |
| `getDatabaseSettings()` | `com.dlogin.config.DatabaseSettings` |
| `getPremiumSettings()` | `com.dlogin.premium.PremiumSettings` |
| `getPremiumManager()` | `com.dlogin.premium.PremiumManager` |
| `getDOriginais()` | `com.dlogin.doriginais.DOriginais` |
| `getDiscordManager()` | `com.dlogin.discord.DiscordManager` |
| `getSecurityConfig()` | `com.dlogin.security.SecurityConfig` |
| `getAuthAuditLogger()` | `com.dlogin.security.AuthAuditLogger` |
| `getClientBrandTracker()` | `com.dlogin.security.ClientBrandTracker` |
| `getRedisPubSub()` | `com.dlogin.security.RedisPubSub` |
| `getRedisLock()` | `com.dlogin.security.RedisLock` |
| `getEmailManager()` | `com.dlogin.email.EmailManager` |
| `isAuthenticated(Player)` | `boolean` |
| `getUptimeSeconds()` | `long` |

---

## 9. Exemplos completos

### 9.1 Bloquear login de conta inexistente e auditar autenticação
```java
import com.dlogin.api.AsyncDLoginAuthenticateEvent;
import com.dlogin.api.AsyncDLoginLoginEvent;
import com.dlogin.api.DLoginAPI;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public final class DLoginAudit implements Listener {
    public DLoginAudit(JavaPlugin plugin) {
        plugin.getServer().getPluginManager().registerEvents(this, plugin);
    }

    @EventHandler(priority = EventPriority.HIGH)
    public void onLogin(AsyncDLoginLoginEvent event) {
        DLoginAPI api = DLoginAPI.get();
        if (api == null || !api.isRegistered(event.getPlayer().getName())) {
            event.setCancelled(true);
        }
    }

    @EventHandler
    public void onAuthenticate(AsyncDLoginAuthenticateEvent event) {
        DLoginAPI api = DLoginAPI.get();
        String name = event.getPlayer().getName();
        String brandHash = api == null ? "" : api.getClientBrandHash(event.getPlayer().getUniqueId());
        System.out.println("[Auditoria] " + name + " autenticado | brand=" + brandHash);
    }
}
```

### 9.2 Integração com painel web (criar/trocar/consultar/remover contas)
```java
import com.dlogin.api.DLoginAPI;
import com.dlogin.storage.Account;
import java.util.Optional;

public final class PainelSync {
    public boolean importarConta(String nick, String senha) {
        DLoginAPI api = DLoginAPI.get();
        return api != null && api.update(nick, senha, false); // não sobrescreve
    }

    public boolean trocarSenha(String nick, String novaSenha) {
        DLoginAPI api = DLoginAPI.get();
        // update() publica a invalidacao de sessao em todos os proxies via Redis Pub/Sub
        return api != null && api.update(nick, novaSenha, true);
    }

    public Optional<Account> consultar(String nickOuUuid) {
        DLoginAPI api = DLoginAPI.get();
        return api == null ? Optional.empty() : api.getAccount(nickOuUuid);
    }

    public boolean conferirSenha(String nick, String senha) {
        DLoginAPI api = DLoginAPI.get();
        return api != null && api.comparePassword(nick, senha);
    }

    public boolean remover(String nick) {
        DLoginAPI api = DLoginAPI.get();
        return api != null && api.delete(nick); // agende na main thread se houver kick
    }
}
```

### 9.3 Uso direto do motor Rust/Argon2id e verificação de integridade
```java
import com.dlogin.api.DLoginAPI;

public final class CryptoHelper {
    public String criarHash(String senha, String nick) {
        DLoginAPI api = DLoginAPI.get();
        if (api == null || api.validatePassword(senha, nick) != null) return null;
        return api.hashPassword(senha.toCharArray()); // Argon2id por padrão
    }

    public boolean conferir(char[] senha, String hash) {
        DLoginAPI api = DLoginAPI.get();
        return api != null && api.verifyPassword(senha, hash);
    }

    public String diagnostico() {
        DLoginAPI api = DLoginAPI.get();
        return api == null ? "offline"
                : api.getEngineName() + " | alg=" + api.getPasswordAlgorithm()
                + " | " + api.getMonitorJson();
    }
}
```

### 9.4 Revogação de sessão entre proxies (Redis Pub/Sub + SET NX)
```java
import com.dlogin.api.SecurityAPI;
import java.util.UUID;

public final class ControleDeSessao {
    public void revogarEmTodaRede(UUID uuid, String motivo) {
        SecurityAPI sec = SecurityAPI.get();
        if (sec != null && sec.isPubSubActive()) {
            sec.invalidateSession(uuid, motivo); // local + PUBLISH
        }
    }

    public boolean adquirirTrava(String chave) {
        SecurityAPI sec = SecurityAPI.get();
        return sec != null && sec.acquireLoginLock("meuplugin:" + chave) != null;
    }

    public void liberarTrava(String chave, String token) {
        SecurityAPI sec = SecurityAPI.get();
        if (sec != null) sec.releaseLoginLock("meuplugin:" + chave, token);
    }
}
```

> Nunca armazene senhas em texto plano nem compare hashes manualmente: use `hashPassword`, `verifyPassword`, `comparePassword` ou `update`.

---

## 10. Comandos e permissões

| Comando | Permissão | Uso |
| --- | --- | --- |
| `/dlogin status`, `info`, `monitor`, `version`, `help` | `dlogin.admin` | Diagnóstico e telemetria |
| `/dlogin reload`, `sqls`, `migrate`, `update`, `list`, `unlock`, `purge`, `spawn`, `setup`, `email`, `marcaoriginal` | `dlogin.admin` (`marcaoriginal` **só console**) | Administração |
| `/register`, `/login`, `/changepassword`, `/unregister`, `/logout` | — (jogador) | Fluxo de autenticação |
| `/premium`, `/offline`, `/premiuminfo` | `dlogin.premium` | Classificação de conta |
| `/discord`, `/discordlink`, `/discordverify`, `/discordstatus`, `/dl` | `dlogin.discord` | Vínculo e 2FA |
| `/email set\|code\|reset\|confirm\|status` | — (jogador, desligado por padrão) | E-mail nativo |

---

## 11. Integração com PlaceholderAPI

Quando o servidor tem **PlaceholderAPI** instalado (`softdepend: [PlaceholderAPI]`, sem dependência obrigatória), o DLogin registra automaticamente a expansão `%dlogin_*` por reflexão — nenhuma classe de PlaceholderAPI é embarcada no JAR.

| Verificação | Retorno |
| --- | --- |
| `com.dlogin.integration.PlaceholderApiSupport.active()` | `boolean` — expansão registrada |
| `com.dlogin.integration.PlaceholderApiSupport.tryRegister(DLogin)` | `boolean` — chamado no boot; seguro sem PlaceholderAPI |
| `com.dlogin.integration.PlaceholderApiSupport.unregister()` | `void` — chamado no shutdown |

**Lista canônica de tokens**: [`PLACEHOLDERAPI.md`](PLACEHOLDERAPI.md) (é apenas a lista de 33 tokens, sem expandir). Explicações e exemplos de uso em [`PLACEHOLDERS.md`](PLACEHOLDERS.md) e [`docs/PLACEHOLDERAPI.md`](docs/PLACEHOLDERAPI.md).

---

## 12. Tabela de placeholders `%dlogin_*`

| Placeholder | Escopo | Descrição |
| --- | --- | --- |
| `%dlogin_version%` | servidor | Versão do plugin (`1.2.2`) |
| `%dlogin_prefix%` | servidor | Prefixo renderizado (`§b§lDLOGIN`) |
| `%dlogin_engine%` | servidor | `Rust+JNI+Tokio` ou `Java (fallback)` |
| `%dlogin_language%` | servidor | Arquivo de idioma ativo |
| `%dlogin_iterations%` | servidor | Iterações/configuração de hash configuradas |
| `%dlogin_database%` | servidor | Motor de banco ativo |
| `%dlogin_accounts%` | servidor | Total de contas cadastradas |
| `%dlogin_authenticated%` | ambos | No servidor: total autenticado; no jogador: `true`/`false` |
| `%dlogin_logged_in_count%` | servidor | Quantidade de jogadores autenticados agora |
| `%dlogin_uptime%` | servidor | Tempo de atividade formatado |
| `%dlogin_uptime_seconds%` | servidor | Tempo de atividade em segundos |
| `%dlogin_monitor%` | servidor | JSON do `/dlogin monitor` |
| `%dlogin_papi%` | servidor | Indicador de PlaceholderAPI |
| `%dlogin_papi_enabled%` | servidor | `true`/`false` — expansão registrada |
| `%dlogin_premium%` | jogador | `true`/`false` — conta original |
| `%dlogin_premium_enabled%` | servidor | `true`/`false` — sistema de originais ativo |
| `%dlogin_originais%` | jogador | `true`/`false` — DOriginais interno |
| `%dlogin_originais_enabled%` | servidor | `true`/`false` — DOriginais ativo |
| `%dlogin_discord%` | jogador | Status de vínculo Discord |
| `%dlogin_discord_enabled%` | servidor | `true`/`false` — Discord ativo |
| `%dlogin_logged%` | jogador | `true`/`false` — sessão ativa |
| `%dlogin_session%` | jogador | Segundos restantes da sessão |
| `%dlogin_registered%` | jogador | `true`/`false` — conta cadastrada |
| `%dlogin_player%` | jogador | Nome do jogador |
| `%dlogin_name%` | jogador | Nome normalizado |
| `%dlogin_uuid%` | jogador | UUID da conta |
| `%dlogin_ip%` | jogador | IP registrado |
| `%dlogin_original%` | jogador | `true`/`false` — conta original Mojang |
| `%dlogin_bedrock%` | jogador | `true`/`false` — conta Bedrock |
| `%dlogin_locked%` | jogador | `true`/`false` — conta bloqueada |
| `%dlogin_lock_remaining%` | jogador | Segundos restantes de bloqueio |
| `%dlogin_failed_attempts%` | jogador | Tentativas falhas acumuladas |
| `%dlogin_discord_linked%` | jogador | `true`/`false` — Discord vinculado |

> Nenhum placeholder expõe hashes de senha, códigos de verificação nem IDs Discord privados.

---

## 13. Boas práticas

1. **Nunca guarde senhas em claro** nem as envie por chat/console; use `hashPassword`, `verifyPassword`, `comparePassword` ou `update`.
2. **Respeite a main thread**: `update`, `delete`, `isAuthenticated(String)` e `getAuthenticatedPlayers()` tocam `Bukkit`; agende adequadamente (em Folia, via `FoliaCompat`/`GlobalRegionScheduler`). Gravação em BD pode ir em thread assíncrona.
3. **Cancelamento de eventos**: `AsyncDLoginLoginEvent`, `AsyncDLoginRegisterEvent`, `AsyncDLoginUnregisterEvent`. `AsyncDLoginAuthenticateEvent` é somente notificação.
4. **Pacotes internos**: `com.dlogin.jni`, `com.dlogin.doriginais`, `com.dlogin.security` são estáveis apenas dentro da mesma versão; prefira `DLoginAPI` e `SecurityAPI`.
5. **Rede multi-proxy**: ative `redis.enabled: true` em `database.yml`, configure `pubsub-enabled: true` e `forwarding-secret` para Velocity Modern Forwarding. Proteja as portas dos backends com firewall.
6. **Folia**: não assuma `Bukkit.getScheduler()` para teleporte ou operações de região; o DLogin usa agendamento adaptativo.

---

**Veja também:** [README](README-DLogin.md) · [Segurança (`security/`)](security/README.md) · [Wiki de Placeholders](PLACEHOLDERS.md) · [Lista de Placeholders](PLACEHOLDERAPI.md) · [Release Notes](RELEASE-NOTES.md) · [Contas Originais](docs/CONTAS-ORIGINAIS.md) · [Motor nativo](rust.md) · [Versões suportadas](suportadas.md)
