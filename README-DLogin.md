# DLogin (Paper / Folia)

**v1.2.2** — Plugin de autenticação para Minecraft **1.8.x, 1.21.x e 26.x+** (um único JAR, bytecode Java 8, `api-version: '1.13'`), **implementação própria e independente**.

**Documentação**: [`API.md`](API.md) (API completa + Rust/JNI + segurança), [`PLACEHOLDERAPI.md`](PLACEHOLDERAPI.md) (apenas a lista de placeholders), [`PLACEHOLDERS.md`](PLACEHOLDERS.md) (wiki de placeholders), [`RELEASE-NOTES.md`](RELEASE-NOTES.md) (pt-BR/en), [`rust.md`](rust.md) (motor nativo), [`security/`](security/README.md) (todas as proteções e checklist), [`suportadas.md`](suportadas.md) (todas as versões) e [`docs/`](docs/README.md) (comandos/configuração, API, placeholders, SQL, migração, spawn, performance, contas originais, Discord, e-mail e arquitetura).

## Download

- **CurseForge**: https://www.curseforge.com/minecraft/bukkit-plugins/dlogin/
- **GitHub**: https://github.com/davidavigg92-tech/Dlogin

Arquivos: `Dlogin.jar` (universal) ou `Dlogin-Folia.jar` (Folia, `folia-supported: true`). Coloque **apenas um** em `plugins/`.

## Novidades da v1.2.2

- **Pasta [`security/`](security/README.md) com todas as proteções**: Redis Pub/Sub para invalidação instantânea de sessões entre proxies, *distributed lock* `SET NX` no UUID/nick contra login simultâneo, auditoria forense em `auth_logs` (IP, `brand_hash` SHA-256 do `minecraft:brand`, timestamp e motivo), proteção contra UUID Spoofing com Velocity Modern Forwarding (HMAC-SHA256) ou firewall, e ocultação de inventário antes do login.
- **`Settings-version: '2' # Nunca mexa nessa parte`** no topo de `Settings.yml`, com `hide-inventory-packets`, `auth-audit-log` e `redis-session-invalidation` ativos por padrão; bloco `redis` em `database.yml` com `pubsub-enabled`, `auth-log-table` e `forwarding-secret`.
- **`SecurityAPI` + `DLoginAPI` ampliada**: mais de 50 métodos públicos cobrindo sessões, contas, política e hash de senhas, e-mail, motor Rust/JNI, monitoramento e todas as proteções. Ver [`API.md`](API.md).
- **Uso do FastLogin no servidor** documentado abaixo, sem dependência de compilação nem código de terceiros embutido.
- **Correção completa de erros** (revisão dupla): conexão JDBC cacheada não é mais fechada em `save()`, Argon2id com salt PHC válido, fallback Java honesto para PBKDF2, e-mail com código numérico válido, recarga correta de `customization.yml`/`Email.yml`, compatibilidade de versão `1.21` → `1.2.2` no auto-atualizador.
- **Argon2id + BCrypt + PBKDF2** no motor Rust/JNI (`password.algorithm: "argon2id"` em `Settings.yml`), todos com verificação em tempo constante e migração automática para o algoritmo configurado.
- **Sistema de email nativo** (`Email.yml`, desligado por padrão): `/email set <email>`, `/email code <codigo>`, `/email reset <nick> <email>`, `/email confirm <nick> <codigo> <nova_senha>`, SMTP com STARTTLS/SSL, código de 6 dígitos com expiração e limite por hora. Ver [`docs/GUIA-EMAIL.md`](docs/GUIA-EMAIL.md).
- **Congelamento apenas de contas pirata**: imobilizado, inventário e comandos travados (whitelist apenas `/login` e `/register`, mais o necessário para Discord/email), bloqueio na camada de rede (Netty) de movimentação, interação e cliques antes da autenticação.
- **Console não mostra senhas por padrão** (`hide-passwords-in-console: false` — ative quando quiser).
- **Compatibilidade com proxies de originais (DOriginais interno)**: validação na camada de rede do handshake criptografado, UUID oficial Mojang salvo, sessão temporária de 15 minutos (mesmo IP + UUID), fallback seguro para `/login` se o proxy pular criptografia e trava distribuída Redis (`SET NX`) contra login simultâneo. `/dlogin marcaoriginal <player>` somente no console.
- **Menus/UI todos desligados por padrão** em `customization.yml`, configuráveis com `/dlogin setup <chest|dialog|login|titles|bossbar|preserver> <on|off>`; **Limbo Virtual (Zero Chunks)** desligado por padrão em `spawns.yml`; timeout de login 45s; rate-limit de senhas e registros por IP.
- **Estúdio Diorkhub** e convite Discord `https://discord.gg/AtvrAFT2H`.

## Recursos da v1.21

- **Motor nativo Rust + JNI + Tokio** para PBKDF2, CSPRNG do sistema, política de senhas, limitador de tentativas, renderização do prefixo e formatação das mensagens, com **fallback Java idêntico** e métricas via `/dlogin monitor`. Ver [`rust.md`](rust.md).
- **`/dlogin spawn <tipo> <set|unset|teleport>`** com `firstjoin`, `join`, `register`, `login`, `respawn`, salvo em `spawns.yml` e ajustes em `Settings.yml → teleport:` (`last-location`, `safe-location`, `teleport-on-death`).
- **`database.yml` separado por motor** (`database:`, `sqlite:`, `mysql:`, `mariadb:`, `postgresql:`, `h2:`, `hsqldb:`, `duckdb:`) em um único arquivo, com compatibilidade com chaves legadas.
- **Contas originais Mojang verificadas** em `online-mode: true` e `false`, com `original-accounts` (nick → UUID público) (sistema **DOriginais** próprio do DLogin, sem plugins externos).
- **Vinculação Discord / 2FA** opcional (`/discord link|verify|status`, webhook e verificação externa).
- **Atualização automática** — verifica o GitHub ao iniciar e periodicamente, valida o JAR baixado (universal ou Folia) e o prepara em `plugins/update/` para aplicar no próximo reinício; `/dlogin update` força a checagem. Nenhuma troca de JAR em quente.
- **PlaceholderAPI opcional (`%dlogin_*`)** — expansão registrada automaticamente quando o PlaceholderAPI está instalado (`softdepend`), sem dependência obrigatória; placeholders de servidor e jogador sem expor dados sensíveis. Ver [`PLACEHOLDERAPI.md`](PLACEHOLDERAPI.md) e [`PLACEHOLDERS.md`](PLACEHOLDERS.md).
- **Banner de inicialização** estilo ASCII em azul com `DLOGIN`, tagline e `© 2026 - Powered by Diorkhub` (fallback ASCII puro em consoles sem UTF-8); `authors: [DLogin, Diorkhub]`.
- **Comandos organizados com autocomplete (TAB)**: `/dlogin migrate <plugin>` (45 plugins), `/dlogin status`, `/dlogin sqls [schema|queries]`, `/dlogin update`.

## Usando o FastLogin no servidor

O DLogin **não embute, não depende e não compila contra o FastLogin**. Ainda assim, os dois plugins podem conviver no mesmo servidor (ou em rede com proxy), cada um com um papel claro:

1. **DLogin** cuida das contas pirata/offline (`online-mode: false` no `server.properties`): `/register`, `/login`, Argon2id, freeze, rate-limit, sessões, e-mail/Discord e toda a camada `security/`.
2. **FastLogin** (instalado à parte, com o **ProtocolLib** compatível com a versão do servidor) cuida da autenticação automática de contas originais Mojang. Na configuração dele, use `autoLogin: true` e `autoRegister: true`, e escolha `premiumUuid` conforme o seu modelo de UUIDs (`true` usa o UUID oficial da Mojang; `false` mantém o UUID offline e preserva inventário/permissões existentes).
3. **Evite dois fluxos de auto-login simultâneos**: se o FastLogin já autentica as contas originais, mantenha o auto-login de originais do DLogin desligado em `Premium/settings.yml` (`auto-login: false`) e não cadastre as mesmas contas em `original-accounts` ao mesmo tempo. Assim o FastLogin autentica originais e o DLogin autentica apenas piratas, sem conflito de sessão.
4. **Rede com proxy (Velocity/BungeeCord)**: mantenha `online-mode: false` no backend, proteja as portas dos backends com firewall e configure o Velocity Modern Forwarding (`forwarding-secret` em `database.yml` + `player-info-forwarding-mode: modern` no Velocity). O DLogin valida o HMAC-SHA256 na camada de rede e o Redis Pub/Sub derruba a sessão antiga em todos os proxies quando a senha ou o 2FA muda.
5. **Atenção ao `premiumUuid`**: trocar entre UUID offline e UUID Mojang altera a pasta de dados do jogador. Defina essa escolha antes de abrir o servidor ao público.

Nenhuma integração em código é necessária: não há bridge, nem `softdepend`, nem detecção de plugin externo. Se preferir **não** instalar o FastLogin, o sistema DOriginais interno do próprio DLogin faz a verificação de contas originais (ver [`docs/CONTAS-ORIGINAIS.md`](docs/CONTAS-ORIGINAIS.md)).

## Edição Folia
`Dlogin-Folia.jar` é marcada com `folia-supported: true` para o carregador Folia do Paper. Usa agendamento por região e `teleportAsync`, com fallback automático para Bukkit clássico. Mantém todos os recursos do DLogin.

## Instalação
1. Coloque `Dlogin.jar` (universal) ou `Dlogin-Folia.jar` (edição Folia) em `plugins/`.
2. Inicie o servidor. O plugin cria `Settings.yml`, `database.yml`, `customization.yml`, `Email.yml`, `messages.yml`, `lang/messages_en.yml`, `Premium/settings.yml`, `Premium/messages.yml`, `Premium/discord.yml`, `titles_loginMessagems.yml`, `titles_messagemPremium.yml`, `spawns.yml` e o banco `accounts.db` (SQLite).
3. Edite os arquivos: `/dlogin reload` aplica `Settings.yml`, `customization.yml`, `Email.yml`, mensagens, `Premium/settings.yml`, `Premium/messages.yml`, `Premium/discord.yml`, `spawns.yml` e os dois `titles_*.yml`; apenas `database.yml` exige reinício.

## Prefixo
`messages.yml` (e `lang/messages_en.yml`) usam o prefixo exato:
```yaml
prefix: "&B&LDLOGIN"
```
Renderizado para `§b§lDLOGIN`, idêntico em Rust e Java, sem vazar tags literais.

## Banco de dados (`database.yml`)
Todas as opções ficam em `database.yml` em blocos separados por motor; só o bloco do `database.type` ativo é usado. Drivers já embutidos no plugin; nenhuma instalação adicional é necessária.

| `database.type` | Driver | Bloco / arquivo |
|---|---|---|
| `SQLite` (padrão) | sqlite-jdbc 3.49.1.0 | `sqlite.file: accounts.db` |
| `MySQL` | mysql-connector-j 9.3.0 | `mysql.{host,port,database,username,password,use-ssl,create-database}` |
| `MariaDB` | mariadb-java-client 3.5.3 | `mariadb.*` |
| `PostgreSQL` | postgresql 42.7.5 | `postgresql.*` (porta 5432) |
| `H2` | h2 2.1.214 | `h2.file` |
| `HSQLDB` | hsqldb 2.5.2 | `hsqldb.file` |
| `DuckDB` | duckdb_jdbc 1.2.2.0 | `duckdb.file` (nativo `linux_amd64` embutido) |
| `JSON` | embutido | `accounts/<uuid>.json`, migração automática (`auto-migrate-json`) |

Bloco global: `database.type`, `database.table` (sanitizada `[A-Za-z0-9_]`), `connection-timeout-seconds`, `auto-migrate-json`. Consultas com prepared statements; DDL e queries em [`docs/SQL.md`](docs/SQL.md). Senhas protegidas com **Argon2id** (padrão; BCrypt e PBKDF2-HMAC-SHA256 disponíveis) antes de tocar o banco; credenciais nunca são logadas.

## Motor nativo e monitoramento
O motor nativo Rust acelera Argon2id, BCrypt, PBKDF2, verificação em tempo constante, CSPRNG, política de senhas, limitador de tentativas, renderização do prefixo e formatação das mensagens, com fallback Java idêntico caso o binário não esteja disponível.
`/dlogin monitor` exibe `{engine, hashes, verifications, prefixes, validations, messages, random_calls, rate_entries, avg_hash_ms, avg_verify_ms, uptime_seconds}`. Ver [`rust.md`](rust.md) e [`docs/GUIA-PERFORMANCE.md`](docs/GUIA-PERFORMANCE.md).

## Sistema de contas originais
`Premium/settings.yml`: verificação Mojang **fail-closed** (UUID do jogador == UUID Mojang), `hashUnusable()` (64 B CSPRNG), Bedrock (`.`), username appender por domínio/regex, `restrict-premium-nicknames`, sessão curta de 5 min, comandos pós-login (`@delay` / `@console`).

Em `online-mode: true`, o UUID do jogador é comparado diretamente ao UUID público da Mojang. Em `online-mode: false`, cadastre `Premium/settings.yml → original-accounts` com o nick e o UUID público Mojang (ex.: `kalebbr` → `696fad61-091b-4410-af18-9272ac9b7378`), com `ips` opcional para restringir a origem. Detalhes em [`docs/CONTAS-ORIGINAIS.md`](docs/CONTAS-ORIGINAIS.md).

## Discord / 2FA
`Premium/discord.yml` (`invite-url: "https://discord.gg/AtvrAFT2H"`) + `/discord link|verify <codigo>|status`: código de 8 letras com TTL, `link-required`, limite de contas por ID, webhooks de admin/login e validação externa opcional via `verify-url`. Ver [`docs/GUIA-DISCORD.md`](docs/GUIA-DISCORD.md).

## Comandos
| Comando | Descrição |
|---|---|
| `/register <senha> <confirmar>` (`/reg`) | Cria e autentica a conta |
| `/login <senha>` (`/l`, `/log`) | Autentica conta existente |
| `/logout` | Encerra sessão e bloqueia o jogador |
| `/changepassword <atual> <nova> [confirmar]` | Altera a senha |
| `/unregister <senha atual>` | Remove a própria conta |
| `/premium`, `/offline <senha>`, `/premiuminfo <jogador>` | Sistema original |
| `/email set <email> \| code <codigo> \| reset <nick> <email> \| confirm <nick> <codigo> <nova_senha> \| status` | Email e redefinição de senha (desligado por padrão) |
| `/discord <link\|verify <codigo>\|status>`, `/discordlink [codigo]`, `/discordverify <codigo>`, `/discordstatus`, `/dl` | Vinculação/2FA Discord |
| `/dlogin reload\|info\|status\|sqls\|migrate <plugin>\|update\|list\|unlock <jogador>\|purge <jogador>\|monitor\|version\|setup\|marcaoriginal\|email\|help` | Administração (com autocomplete TAB) |

Permissões e chaves completas em [`docs/COMANDOS-E-CONFIGURACAO.md`](docs/COMANDOS-E-CONFIGURACAO.md).

## Segurança
- **Argon2id** (padrão; BCrypt e PBKDF2-HMAC-SHA256 disponíveis), salt CSPRNG, comparação em tempo constante, re-hash de senhas antigas.
- Política 8–128 caracteres, letra + número, bloqueio de senhas comuns/iguais ao nick, confirmação no registro.
- 5 falhas por conta e 15 por IP → 120 s de bloqueio, 3 contas/IP (janela de 300 s), timeout de login 45 s, cooldown de comandos, checagem estrita nick/UUID, bloqueio de pacotes na camada de rede e trava Redis `SET NX` contra login simultâneo.
- Sessões IP-bound de 900 s (15 min), freeze e bloqueio total antes do login **apenas para piratas**, menus/títulos/BossBar desligados por padrão, filtro Log4j/console de senhas (`hide-passwords-in-console: false`).
- **Redis Pub/Sub** (`dlogin:session-invalidate`), **SET NX** em UUID/nick, **auth_logs** forense, **Velocity Modern Forwarding HMAC-SHA256** e **ocultação de inventário** até o pós-login. Guia completo em [`security/`](security/README.md).
- API pública (`DLoginAPI` + `SecurityAPI` + 4 eventos assíncronos, 3 canceláveis).

## Compatibilidade e testes
Bytecode Java 8 real, `api-version: '1.13'`, dependências embarcadas. Suporta **1.8.x, 1.21.x e 26.x+** em Spigot/Paper/Purpur/Folia; tabela completa em [`suportadas.md`](suportadas.md). Compatível com **Paper 1.8.8** (`-Plegacy-api`), **Purpur 1.21.11**, **Folia 1.21.11** e **Purpur 26.4.1**. Suíte automatizada: **104/104 testes** sem falhas.
