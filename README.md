# Documentação do DLogin v1.2.2

DLogin é um sistema de autenticação próprio para Minecraft 1.8.x, 1.21.x e 26.x+ (bytecode Java 8), com motor nativo **Rust + JNI + Tokio** (Argon2id, BCrypt, PBKDF2, CSPRNG, política de senhas, limitador de tentativas, prefixo e mensagens), 8 backends de armazenamento, verificação própria de contas originais (Mojang), e vinculação opcional com Discord e e-mail.

## Índice

| Documento | Conteúdo |
| --- | --- |
| [Comandos e configuração](COMANDOS-E-CONFIGURACAO.md) | Todos os comandos, permissões, `Settings.yml`, `messages.yml`, `database.yml`, `Premium/settings.yml`, `Premium/discord.yml`, `lang/` |
| [API para desenvolvedores](API.md) | `DLoginAPI`, `Account`, 4 eventos assíncronos, DOriginais, `NativeEngine` e exemplos em Java |
| [PlaceholderAPI](PLACEHOLDERAPI.md) | Expansão `%dlogin_*`, instalação, exemplos, segurança e solução de problemas |
| [Wiki de Placeholders](PLACEHOLDERS.md) | Todos os `{placeholders}` internos e a expansão `%dlogin_*` do PlaceholderAPI |
| [Schemas e consultas SQL](SQL.md) | DDL da tabela e queries para SQLite, MySQL, MariaDB, PostgreSQL, H2, HSQLDB e DuckDB |
| [Migração](GUIA-MIGRACAO.md) | Migration: migrar JSON → SQL, importar de AuthMe e outros plugins, trocar de banco |
| [Spawn e proteção de entrada](GUIA-SPAWN.md) | Freeze, tela de login, títulos/action bar, comandos liberados, spawn seguro |
| [Performance e motor nativo](GUIA-PERFORMANCE.md) | Rust + JNI + Tokio, `/dlogin monitor`, custo do PBKDF2, tuning de pools e JVM |
| [Contas originais](CONTAS-ORIGINAIS.md) | sistema **DOriginais** próprio do DLogin (`online-mode: true`/`false`, `original-accounts`, fail-closed) |
| [Discord e 2FA](GUIA-DISCORD.md) | `/discord link|verify|status`, `Premium/discord.yml`, webhook, verificação externa |
| [E-mail e notificações](GUIA-EMAIL.md) | Política de e-mail, verificação externa e boas práticas de recuperação |
| [Arquitetura e identidade própria](ARQUITETURA.md) | Recursos, segurança e compatibilidade |
| [Motor Rust](../rust.md) | O que roda em Rust, fallback Java e `/dlogin monitor` |
| [Versões suportadas](../suportadas.md) | Minecraft, servidores, Java, edições e bancos |

## Início rápido

1. Coloque `Dlogin.jar` (universal) ou `Dlogin-Folia.jar` (edição Folia) em `plugins/` de um servidor Spigot/Paper/Purpur/Folia 1.8.x, 1.21.x ou 26.x+.
2. Inicie uma vez para gerar `Settings.yml`, `messages.yml`, `database.yml`, `lang/messages_en.yml`, `Premium/settings.yml`, `Premium/messages.yml`, `Premium/discord.yml`, `titles_loginMessagems.yml`, `titles_messagemPremium.yml` e `spawns.yml`.
3. Edite `database.yml` (por padrão SQLite; blocos separados por motor) e reinicie.
4. Jogadores usam `/register <senha> <confirmar>` e `/login <senha>`; administradores usam `/dlogin <info|version|reload|monitor|...>`.

## Requisitos

- Spigot/Paper/Purpur 1.8.x, 1.21.x e 26.x+ (`api-version: '1.13'`)
- Java 8+ (runtime conforme a versão do servidor: Java 25+ para Minecraft 26.x)
- Opcional: Discord (bot/webhook ou endpoint próprio de verificação) para 2FA
