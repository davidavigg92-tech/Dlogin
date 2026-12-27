# Wiki de Placeholders — DLogin v1.2.2

Guia completo de todos os placeholders suportados pelo DLogin em mensagens, títulos, action bar, kicks e comandos pós-login.

---

## 1. Como funcionam

- Placeholders usam a sintaxe `{nome}` (case-sensitive, sem espaços).
- A substituição é feita pelo motor nativo **Rust + JNI** (`NativeEngine.formatMessage`), com **fallback Java idêntico** em outros sistemas.
- Cores legadas `&` são convertidas para `§` automaticamente (`&a` verde, `&c` vermelho, `&6` dourado, `&b` azul-claro, `&f` branco, `&7` cinza, `&l` negrito).
- `{prefix}` é renderizado a partir de `Settings.yml → prefix` (padrão `&B&LDLOGIN`, com gradiente) e **não precisa** ser passado em nenhum comando.
- Placeholders **não fornecidos** para determinada mensagem permanecem literais (`{exemplo}`) — por isso é importante usar apenas os placeholders listados na seção daquela mensagem.
- Não é necessário PlaceholderAPI nem qualquer plugin externo: tudo é nativo do DLogin.

### Onde cada arquivo é processado

| Arquivo | Processador | Placeholders disponíveis |
| --- | --- | --- |
| `messages.yml` / `lang/messages_en.yml` | `Settings.msg()` / `Settings.raw()` | `{prefix}` + todos os da tabela geral, por chave |
| `Premium/messages.yml` | `PremiumSettings.msg()` / `PremiumSettings.raw()` | `{prefix}` + placeholders de DOriginais/Discord |
| `titles_loginMessagems.yml` | `TitleSettings.render()` | `{prefix}`, `{seconds}`, `{player}` |
| `titles_messagemPremium.yml` | `PremiumSettings`/`TitleSettings` | `{prefix}` (campos de chat das seções `detected`, `registered`, `bedrock`) |
| `Premium/settings.yml → commands-after-login` / `commands-after-register` | `DOriginais.runAfterCommands()` | `{player}` (sanitizado para `[A-Za-z0-9_]`, com suporte a `@delay <ticks> <comando>`) |
| Mensagens de kick / log do console | `Settings.raw()` | `{prefix}` quando aplicável + placeholders da tabela |

> **Segurança**: em comandos executados após o login/registro, `{player}` é sanitizado para `[A-Za-z0-9_]` antes da substituição, impedindo injeção de argumentos extras.

---

### Suporte opcional a PlaceholderAPI

Se o servidor tiver **PlaceholderAPI** instalado, o DLogin registra automaticamente a expansao **`%dlogin_*`** (`softdepend: [PlaceholderAPI]`, sem dependencia obrigatoria). Sem o PlaceholderAPI, todos os placeholders internos `{...}` continuam funcionando normalmente e `/dlogin status` exibe `Placeholders: inativo`.

---

## 2. Placeholders globais

| Placeholder | Significado | Onde aparece |
| --- | --- | --- |
| `{prefix}` | Prefixo formatado do plugin (`Settings.yml → prefix`, padrão `&B&LDLOGIN` com gradiente) | Todas as mensagens de chat, títulos e action bar (exceto linhas puras de console `[DLogin]`) |

---

## 3. Jogador, sessão e conta

| Placeholder | Exemplo | Descrição | Mensagens / comandos que o preenchem |
| --- | --- | --- | --- |
| `{player}` | `Steve` | Nick do jogador (ou alvo do comando). Sanitizado em comandos pós-login | `join-registered`, `join-unregistered`, `admin-unlocked`, `admin-purged`, `admin-player-not-found`, `admin-list-entry`, `console-register-success`, `console-changepassword-success`, `console-unregister-success`, `console-account-locked`, `console-name-mismatch`, `admin-player-not-found`, `premium-info`, `console-premium-check`, `premium-player-not-found`, títulos e comandos pós-login |
| `{uuid}` | `696fad61-091b-4410-af18-9272ac9b7378` | UUID completo do jogador (com hífens) | `console-name-mismatch`, `premium-info` (UUID público Mojang) |
| `{ip}` | `179.108.57.12` | IP usado na tentativa/conta | `console-account-locked` |
| `{attempts}` | `5` | Número de tentativas inválidas que causaram o bloqueio | `console-account-locked` |
| `{remaining}` | `3` | Tentativas restantes antes do bloqueio | `login-wrong-password` |
| `{seconds}` | `42` | Segundos restantes (timeout de login, cooldown de bloqueio ou contagem da action bar) | `login-locked`, `timeout-warning`, `action-bar-countdown`, `titles_loginMessagems.yml → action-bar-countdown` |
| `{code}` | `A1B2C3` | Código de vinculação/verificação Discord | `discord-link-code`, `discord-status` |
| `{invite}` | `https://discord.gg/AtvrAFT2H` | Link de convite do Discord (`Premium/discord.yml → invite`) | `discord-link-code` |
| `{status}` | `vinculado` / `não vinculado` | Situação do vínculo Discord do jogador | `discord-status` |
| `{command}` | `/register` ou `dlogin` | Subcomando/label usado no console | `console-admin-usage` |

---

## 4. Política de senhas e limites

| Placeholder | Exemplo | Descrição | Mensagens |
| --- | --- | --- | --- |
| `{min}` | `8` | Tamanho mínimo de senha (`Settings.yml → min-password-length`) | `register-password-too-short` e demais mensagens de política |
| `{max}` | `64` | Tamanho máximo de senha ou limite de contas por IP | `register-password-too-long`, `register-ip-limit` e demais mensagens de política |

---

## 5. Administração, status e diagnóstico

| Placeholder | Exemplo | Descrição | Mensagens |
| --- | --- | --- | --- |
| `{version}` | `v1.2.2` | Versão declarada no `plugin.yml` | `admin-info`, `admin-version`, `admin-status-header`, `admin-update-checking`, `admin-update-available`, `admin-update-latest`, `admin-update-current`, `console-update-available` |
| `{engine}` | `Rust+JNI+Tokio` / `Java (fallback)` | Motor nativo em uso | `admin-status-engine`, `admin-monitor` |
| `{metrics}` | `{"engine":"Rust+JNI+Tokio",...}` | JSON completo de `/dlogin monitor` | `admin-monitor` |
| `{database}` | `SQLite` / `MySQL` / `PostgreSQL` | Banco ativo | `admin-info`, `admin-status-database` |
| `{accounts}` | `128` | Total de contas no banco | `admin-info`, `admin-status-database` |
| `{authenticated}` | `3` | Jogadores autenticados no momento | `admin-info`, `admin-status-database` |
| `{iterations}` | `310000` | Iterações PBKDF2 configuradas | `admin-info`, `admin-status-security` |
| `{language}` | `messages.yml` | Arquivo de idioma selecionado | `admin-info` |
| `{premium}` | `ativo` / `inativo` | Módulo Premium ligado/desligado | `admin-status-modules`, `premium-info` (`true`/`false` na conta) |
| `{originais}` | `ativo` / `inativo` | Sistema interno **DOriginais** ligado/desligado | `admin-status-modules` |
| `{discord}` | `ativo` / `inativo` | Módulo Discord ligado/desligado | `admin-status-modules` |
| `{uptime}` | `2h 15m` | Tempo de atividade do plugin | `admin-status-uptime` |
| `{type}` | `firstjoin` / `join` / `register` / `login` / `respawn` / `SQLite` | Tipo de spawn ou do banco | `admin-spawn-set`, `admin-spawn-unset`, `admin-spawn-not-set`, `admin-spawn-teleported`, `admin-sqls-header` |
| `{types}` | `firstjoin, join, respawn` | Lista de spawns definidos | `admin-spawn-list` |
| `{table}` | `dlogin_accounts` | Nome da tabela de contas | `admin-sqls-header` |
| `{target}` | `jdbc:sqlite:...` | Destino de conexão do banco | `admin-sqls-target` |
| `{driver}` | `org.sqlite.JDBC` | Classe do driver JDBC | `admin-sqls-target` |
| `{count}` | `42` | Quantidade de jogadores na lista `/dlogin list` | `admin-list-header` |
| `{url}` | `https://github.com/davidavigg92-tech/Dlogin` | Link de atualização (`/dlogin update`) | `admin-update-current`, `admin-update-available`, `admin-update-latest` |

---

## 6. Migração e atualização

| Placeholder | Exemplo | Descrição | Mensagens |
| --- | --- | --- | --- |
| `{plugin}` | `AuthMe` | Nome do plugin de origem na migração | `admin-migrate-start`, `admin-migrate-no-data`, `admin-migrate-done`, `admin-migrate-error` |
| `{count}` | `150` | Contas migradas | `admin-migrate-done` |
| `{skipped}` | `4` | Contas ignoradas | `admin-migrate-done` |
| `{reset}` | `3` | Contas que exigem redefinição de senha | `admin-migrate-done` |

> `DLoginCommand` também fornece `{source}` (origem detectada) e `{latest}` (versão mais recente do GitHub) no mapa de placeholders; eles ficam disponíveis para uso em mensagens personalizadas, embora não apareçam nos textos padrão.

---

## 7. DOriginais (contas originais Mojang / Bedrock)

| Placeholder | Exemplo | Descrição | Mensagens |
| --- | --- | --- | --- |
| `{player}` | `kalebbr` | Nick consultado | `premium-info`, `console-premium-check`, `premium-player-not-found` |
| `{mojang}` | `kalebbr` / `nao-encontrada` | Nome do perfil confirmado pela API Mojang | `premium-info` |
| `{uuid}` | `696fad61-091b-4410-af18-9272ac9b7378` | UUID público do perfil Mojang (`desconhecido` se falhar) | `premium-info` |
| `{registered}` | `true` / `false` | Se existe conta registrada no banco do DLogin | `premium-info` |
| `{premium}` | `true` / `false` | Se a conta está marcada como original/Bedrock | `premium-info` |

---

## 8. Discord

| Placeholder | Exemplo | Descrição | Mensagens |
| --- | --- | --- | --- |
| `{code}` | `7F3K9Q` | Código gerado por `/discord link` ou `/discordlink` | `discord-link-code`, `discord-status` |
| `{invite}` | `https://discord.gg/AtvrAFT2H` | Convite configurado em `Premium/discord.yml` | `discord-link-code` |
| `{status}` | `vinculado` / `não vinculado` | Situação do vínculo | `discord-status` |

---

## 9. Console / logs reservados

Estes placeholders existem nas mensagens padrão para fins de diagnóstico, mas **não são preenchidos automaticamente** pelo fluxo atual (permanecem literais se a chave for exibida):

| Placeholder | Mensagem | Observação |
| --- | --- | --- |
| `{percent}` | `action-bar-downloading` | Reservado para progresso de download (o motor nativo já vem embutido; não há download em runtime) |
| `{file}` | `console-load-error` | Reservado para diagnóstico de arquivo corrompido |
| `{result}` | `console-premium-check` | Reservado para o resultado da consulta Mojang no console |

> `{error}` em `console-storage-error` **é preenchido** pelo `AuthManager` com a mensagem da exceção de acesso ao armazenamento.

> As mensagens voltadas ao jogador **nunca** citam arquivos, pastas nem detalhes internos de implementação.

---

## 10. Exemplos de personalização

**`messages.yml`**
```yaml
join-registered: "{prefix} &eOla &f{player}&e! Use &6/login <senha> para entrar."
login-wrong-password: "{prefix} &cSenha errada! Restam &e{remaining} &c tentativas."
admin-status-modules: "{prefix} &7Originais: &f{originais} &7| Discord: &f{discord}"
```

**`titles_loginMessagems.yml`**
```yaml
action-bar-countdown: "&eAutentique-se em &c{seconds}s &8| &6/login <senha>"
```

**Comandos pós-login (`Premium/settings.yml`)**
```yaml
commands-after-login:
  - "@delay 20 say {player} entrou no servidor"
```

**Via API (placeholder próprio em mensagem personalizada)**
```java
Map<String, String> ph = new HashMap<>();
ph.put("player", "Steve");
ph.put("seconds", "30");
String texto = plugin.getSettings().msg("login-locked", ph);
```

---

## 11. Expansão PlaceholderAPI (`%dlogin_*`)

> Documentação dedicada: [PLACEHOLDERAPI.md](PLACEHOLDERAPI.md)

A expansão é registrada via reflexão apenas quando o PlaceholderAPI está presente (`PlaceholderAPI 2.11.6+`, inclusive builds com `folia-supported: true`). Nenhum arquivo extra precisa ser colocado: o DLogin já traz a integração.

### Instalação
1. Instale **PlaceholderAPI** em `plugins/` (opcional).
2. Instale **apenas um** JAR do DLogin: `Dlogin.jar` ou `Dlogin-Folia.jar`.
3. Reinicie. O console exibe `PlaceholderAPI detectado: expansão %dlogin_* registrada.` e `/dlogin status` mostra `Placeholders: ativo`.
4. Use em qualquer plugin/mensagem que suporte PlaceholderAPI: `%dlogin_authenticated%`, `%dlogin_version%`, etc.
5. A expansão é removida automaticamente quando o DLogin é desativado.

### Placeholders de servidor (funcionam sem jogador)

| Placeholder | Exemplo | Descrição |
| --- | --- | --- |
| `%dlogin_version%` | `1.21` | Versão do plugin |
| `%dlogin_prefix%` | `§b§lDLOGIN` | Prefixo do plugin |
| `%dlogin_engine%` | `Rust+JNI+Tokio` | Motor nativo ou `Java (fallback)` |
| `%dlogin_language%` | `messages.yml` | Arquivo de idioma ativo |
| `%dlogin_iterations%` | `310000` | Iterações PBKDF2 |
| `%dlogin_database%` | `SQLite` | Banco ativo |
| `%dlogin_accounts%` | `128` | Total de contas cadastradas |
| `%dlogin_authenticated%` | `3` | Quantidade de jogadores autenticados (sem jogador no contexto) |
| `%dlogin_uptime%` | `2h 15m` | Tempo de atividade |
| `%dlogin_uptime_seconds%` | `8100` | Tempo de atividade em segundos |
| `%dlogin_monitor%` | `{"engine":...}` | JSON do `/dlogin monitor` |
| `%dlogin_premium%` / `%dlogin_premium_enabled%` | `ativo` | Módulo Premium ligado/desligado |
| `%dlogin_originais%` / `%dlogin_originais_enabled%` | `ativo` | Sistema interno DOriginais ligado/desligado |
| `%dlogin_discord%` / `%dlogin_discord_enabled%` | `inativo` | Módulo Discord ligado/desligado |
| `%dlogin_papi%` / `%dlogin_papi_enabled%` | `ativo` | Expansão PlaceholderAPI registrada |

### Placeholders de jogador

| Placeholder | Exemplo | Descrição |
| --- | --- | --- |
| `%dlogin_authenticated%` / `%dlogin_logged%` / `%dlogin_session%` | `true` | Sessão autenticada ativa |
| `%dlogin_registered%` | `true` | Conta registrada no banco |
| `%dlogin_player%` / `%dlogin_name%` | `Steve` | Nick do jogador |
| `%dlogin_uuid%` | `696fad61-091b-4410-af18-9272ac9b7378` | UUID do jogador |
| `%dlogin_ip%` | `179.108.57.12` | IP resolvido do jogador |
| `%dlogin_premium%` / `%dlogin_original%` | `true` | Conta original Mojang (DOriginais ou `original-accounts`) |
| `%dlogin_originais%` | `true` | Nick cadastrado em `original-accounts` |
| `%dlogin_bedrock%` | `true` | Conta Bedrock/Floodgate |
| `%dlogin_locked%` | `false` | Conta bloqueada por tentativas |
| `%dlogin_lock_remaining%` | `0` | Segundos restantes de bloqueio |
| `%dlogin_failed_attempts%` | `0` | Tentativas inválidas acumuladas |
| `%dlogin_discord_linked%` | `false` | Vínculo Discord ativo |
| `%dlogin_discord%` | `não vinculado` | Situação do vínculo (`vinculado` / `não vinculado`) |

> **Contexto**: `%dlogin_authenticated%`, `%dlogin_premium%`, `%dlogin_originais%` e `%dlogin_discord%` mudam de significado conforme haja jogador no contexto (placeholders de jogador) ou não (placeholders de servidor). Para evitar ambiguidade em mensagens de servidor, use `_enabled` (`%dlogin_premium_enabled%`, `%dlogin_originais_enabled%`, `%dlogin_discord_enabled%`).

> **Privacidade**: a expansão **nunca** expõe hash de senha, código de vinculação nem ID Discord. Placeholders desconhecidos devolvem `null` e são deixados intactos pelo PlaceholderAPI.

---

## 12. Resumo rápido (todos os nomes)

`{prefix}`, `{player}`, `{uuid}`, `{ip}`, `{attempts}`, `{remaining}`, `{seconds}`, `{code}`, `{invite}`, `{status}`, `{command}`, `{min}`, `{max}`, `{version}`, `{engine}`, `{metrics}`, `{database}`, `{accounts}`, `{authenticated}`, `{iterations}`, `{language}`, `{premium}`, `{originais}`, `{discord}`, `{uptime}`, `{type}`, `{types}`, `{table}`, `{target}`, `{driver}`, `{count}`, `{url}`, `{plugin}`, `{skipped}`, `{reset}`, `{mojang}`, `{registered}`, `{result}`, `{source}`, `{latest}`, `{percent}`, `{file}`, `{error}`.

---

**Veja também:** [API para desenvolvedores](API.md) · [Comandos e configuração](docs/COMANDOS-E-CONFIGURACAO.md) · [Contas Originais](docs/CONTAS-ORIGINAIS.md) · [Guia Discord](docs/GUIA-DISCORD.md) · [Documentação](docs/README.md)
