# Comandos e configuração

## Comandos de jogador

| Comando | Aliases | Descrição |
| --- | --- | --- |
| `/register <senha> <confirmar>` | `/reg` | Cria conta com Argon2id (ou BCrypt/PBKDF2 configurado) e autentica |
| `/login <senha>` | `/l`, `/log` | Autentica conta registrada; respeita bloqueio por falhas e sessão |
| `/logout` | — | Encerra sessão e bloqueia ações até novo `/login` |
| `/changepassword <atual> <nova> [confirmar]` | `/changepass`, `/senha` | Altera a senha (inválida sessões antigas) |
| `/unregister <senha atual>` | `/unreg` | Remove a conta e desconecta o jogador |
| `/premium` | `/original` | Verifica a conta junto à Mojang e marca como original |
| `/offline <nova senha>` | — | Converte conta original em conta offline com senha |
| `/discord <link\|verify <codigo>\|status>` | `/dvincular` | Vincula/verifica 2FA Discord (quando ativado) |
| `/email set <email>` | — | Vincula email e envia código (desligado por padrão) |
| `/email code <codigo>` | — | Confirma código de verificação |
| `/email reset <nick> <email>` | — | Solicita código para redefinir senha |
| `/email confirm <nick> <codigo> <nova_senha>` | — | Redefine a senha |
| `/email status [nick]` | — | Status da vinculação |

Permissões: `dlogin.command.<comando>` (padrão `true` para jogadores), `dlogin.premium`, `dlogin.offline`, `dlogin.discord`, `dlogin.email`.

## Comandos administrativos

| Comando | Permissão | Descrição |
| --- | --- | --- |
| `/dlogin reload` | `dlogin.admin` ou `dlogin.command.dlogin` | Recarrega `Settings.yml`, `customization.yml`, `Email.yml`, `messages.yml`, `titles_loginMessagems.yml`, `titles_messagemPremium.yml`, `spawns.yml`, `Premium/*`, banco e filtros de senha no console |
| `/dlogin info` | idem | Versão, contas, autenticados, iterações PBKDF2, idioma e banco ativo |
| `/dlogin list` | idem | Lista jogadores autenticados |
| `/dlogin unlock <jogador>` | idem | Zera tentativas/bloqueio da conta |
| `/dlogin purge <jogador>` | idem | Remove conta do banco |
| `/dlogin monitor` | idem | Métricas em tempo real do motor (`Rust+JNI+Tokio` ou `Java (fallback)`) |
| `/dlogin status` | idem | Painel organizado: versão, motor, banco, contas, automáticos, módulos e uptime |
| `/dlogin sqls [schema\|queries]` | idem | Mostra motor/tabela, destino sem credenciais, DDL completo e consultas úteis |
| `/dlogin migrate <plugin>` | idem | Importa contas da pasta do plugin antigo (48 nomes com autocomplete via TAB) |
| `/dlogin update` (ou `atualiza`) | idem | Versão atual, verificação imediata e preparo automático da atualização em `plugins/update/` (aplicada no reinício) |
| `/dlogin version` | idem | Versão do plugin |
| `/dlogin help` | idem | Ajuda resumida |
| `/premiuminfo <jogador>` | `dlogin.admin` | Consulta UUID Mojang, registro e status original |
| `/dlogin setup <chest\|dialog\|login\|titles\|bossbar\|preserver> <on\|off>` | `dlogin.admin` | Configura menus/UI em `customization.yml` (tudo `false` por padrão) |
| `/dlogin marcaoriginal <player>` | **somente console** | Confirma UUID Mojang + handshake e dispensa senha |

**Autocomplete (TAB)**: `/dlogin` completa todos os subcomandos; `migrate <TAB>` lista os 45 plugins suportados (instalados primeiro); `unlock|purge <TAB>` lista jogadores online; `sqls <TAB>` completa `schema` e `queries`.

Comandos liberados antes da autenticação: apenas `settings.allowed-commands` (`/login`, `/l`, `/log`, `/register`, `/reg`) e `/discord`/`/email` quando exigidos pelo módulo. Todos os demais são bloqueados por `PlayerCommandPreprocessEvent` e na camada de rede (movimento, interação e inventário).

## `Settings.yml`

| Seção / chave | Padrão | Significado |
| --- | --- | --- |
| `settings.language-file` | `messages.yml` | Arquivo de mensagens ativo (`messages.yml` ou `lang/messages_en.yml`) |
| `settings.hide-passwords-in-console` | `false` | Filtro Log4j/console (opt-in) para não vazar senhas digitadas |
| `settings.login-timeout` | `45` | Segundos até desconectar quem não autenticou (30–60) |
| `settings.network-level-guard` | `true` | Bloqueia pacotes antes da autenticação |
| `settings.max-ip-login-attempts` | `15` | Falhas de senha por IP antes do bloqueio |
| `settings.ip-registration-window-seconds` | `300` | Janela do limite de registros por IP |
| `settings.allowed-commands` | lista | Comandos permitidos antes do login |
| `settings.freeze-on-join` | `true` | Congela posição até autenticar |
| `settings.max-login-attempts` | `5` | Falhas antes do bloqueio |
| `settings.lockout-seconds` | `120` | Duração do bloqueio |
| `settings.command-cooldown-millis` | `1000` | Cooldown entre comandos de auth |
| `settings.max-accounts-per-ip` | `3` | Contas por IP (`0` = ilimitado) |
| `settings.strict-uuid-check` | `true` | Valida UUID contra o registro da conta |
| `settings.kick-on-duplicate-account` | `true` | Expulsa sessão anterior duplicada |
| `settings.cancel-external-login-kick` | `true` | Cancela kick de login externo durante autenticação |
| `settings.hide-unauthenticated` | `false` | Oculta jogadores não autenticados na lista/tab |
| `settings.show-session-message` | `true` | Avisa sobre sessão ativa |
| `password.algorithm` | `argon2id` | Algoritmo: `argon2id`, `bcrypt` ou `pbkdf2` |
| `password.min-length` / `max-length` | `8` / `128` | Tamanho da senha |
| `password.require-letter-and-number` | `true` | Exige letra e número |
| `password.deny-username-match` | `true` | Proíbe senha igual ao nick |
| `password.deny-common-passwords` | `true` | Rejeita senhas comuns |
| `password.confirm-registration` | `true` | Exige confirmação igual no `/register` |
| `password.pbkdf2-iterations` | `310000` | Iterações PBKDF2-HMAC-SHA256 |
| `password.min-accepted-iterations` | `100000` | Piso aceito ao validar hashes antigos |
| `session.enabled` | `true` | Sessão reutilizável |
| `session.duration-seconds` | `900` | 15 minutos (mesmo IP + UUID) |
| `session.ip-bound` | `true` | Sessão vinculada ao IP |
| `session.persist-across-restarts` | `false` | Não persiste sessão entre reinícios |
| `login-screen.*` | ver arquivo | Título, subtítulo, action bar, lembretes e telas pós-auth |
| `join.remove-join-message` | `false` | Suprime mensagem de entrada global |
| `join.clean-chat-on-join` | `false` | Limpa linhas de chat no join para esconder mensagens anteriores |

Prefixo padrão: `&B&LDLOGIN` (renderizado em `§b§lDLOGIN`).

## `database.yml` (separado por motor)

Bloco `database:` com `type`, `table`, `connection-timeout-seconds`, `auto-migrate-json`; em seguida um bloco por motor (`sqlite`, `mysql`, `mariadb`, `postgresql`, `h2`, `hsqldb`, `duckdb`). Somente o bloco do motor escolhido é usado. Senhas nunca são gravadas no log.

```yaml
database:
  type: SQLite
  table: dlogin_accounts
  connection-timeout-seconds: 10
  auto-migrate-json: true

  sqlite:
    file: accounts.db

  mysql:
    host: 127.0.0.1
    port: 3306
    database: dlogin
    username: dlogin
    password: ""
    use-ssl: false
    create-database: true
```

Tipos aceitos: `JSON`, `SQLite`, `MySQL`, `MariaDB`, `PostgreSQL`, `H2`, `HSQLDB`, `DuckDB`. Chaves legadas (`mysql-host`, `mysql-port`, `postgres-host`, `sqlite-file`, `file`) continuam aceitas para compatibilidade.

## `Premium/settings.yml` e `Premium/discord.yml`

Ver [Contas originais](CONTAS-ORIGINAIS.md) e [Discord e 2FA](GUIA-DISCORD.md).

## Idiomas

`messages.yml` (português) e `lang/messages_en.yml` (inglês); selecionados por `settings.language-file`. Placeholders comuns: `{prefix}`, `{player}`, `{seconds}`, `{max}`, `{code}`, `{invite}`, `{status}`, `{engine}`, `{metrics}` (lista completa em [PLACEHOLDERS.md](PLACEHOLDERS.md)). Com **PlaceholderAPI** instalado, a expansão `%dlogin_*` fica disponível automaticamente para outros plugins e Scoreboards.

## `titles_loginMessagems.yml` e `titles_messagemPremium.yml`

Arquivos personalizáveis de tela de login e tela premium (criados automaticamente, sem `#`, recarregados por `/dlogin reload`):

- `titles_loginMessagems.yml → titles-login`: `enabled`, `title`, `subtitle`, `action-bar`, `action-bar-countdown` (`{seconds}`), `fade-in`/`stay`/`fade-out` e `after-login` / `after-register` (`title`, `subtitle`, `action-bar`). Placeholders: `{prefix}`, `{seconds}`, `{player}`.
- `titles_messagemPremium.yml → titles-premium`: `enabled`, `title`, `subtitle`, `action-bar`, tempos de transição e blocos `detected`, `registered`, `bedrock` com `title`, `subtitle`, `action-bar` e `chat` (`{prefix}`). Exibidos **após** a autenticação original — nunca durante a verificação Mojang pendente.

Com `enabled: false`, o plugin volta a usar `Settings.yml → login-screen` e `Premium/messages.yml`.

## `/dlogin spawn` e `Settings.yml → teleport:`

`/dlogin spawn <tipo> <set|unset|teleport>` (a ordem `ação tipo` também é aceita; `/dlogin spawn` lista os spawns definidos; permissão `dlogin.admin`):

- `set`: define a posição exata e a direção em que você está olhando para o tipo escolhido.
- `unset`: remove o spawn configurado.
- `teleport`: teletransporta você até o spawn para testar o local.

Tipos disponíveis:

| Tipo | Quando é usado |
| --- | --- |
| `firstjoin` | Primeira entrada do jogador no servidor (antes de registrar) |
| `join` | Todos os jogadores ao entrar (sala de login/registro); contas originais não passam por ele |
| `register` | Logo após `/register` com sucesso |
| `login` | Após `/login` com sucesso, quando `last-location: false` ou sem posição anterior |
| `respawn` | Ao renascer após morrer, se `teleport-on-death: true` |

Localizações ficam em `spawns.yml` (sem `#`, com `world`, `x`, `y`, `z`, `yaw`, `pitch` e registro de primeiros acessos). Ajustes complementares em `Settings.yml`:

```yaml
teleport:
  last-location: true
  safe-location: false
  teleport-on-death: true
```

- `last-location: true`: após `/login`, volta à posição exata da desconexão; com `false`, vai sempre ao spawn `login`.
- `safe-location: false`: com `true`, procura um local seguro próximo quando nenhum spawn foi definido.
- `teleport-on-death: true`: o DLogin usa o spawn `respawn` no `PlayerRespawnEvent`; com `false`, deixa outro plugin/spawn controlar o renascimento.
