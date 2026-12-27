# Visão geral e identidade própria

O DLogin é um projeto independente, escrito do zero para Minecraft 1.8.x, 1.21.x e 26.x+, com identidade, configuração e motor próprios. Todas as funcionalidades são implementadas de forma própria.

## O que diferencia o DLogin

| Aspecto | Recurso |
| --- | --- |
| Motor nativo Rust | Argon2id, BCrypt, PBKDF2, CSPRNG, política de senhas, limitador de tentativas, validação de nicks/hashes, filtro de senhas em logs, prefixo e mensagens, com fallback Java idêntico e métricas em `/dlogin monitor` |
| Configuração de banco | Um único `database.yml`, separado em blocos por motor |
| Bancos suportados | 8: JSON, SQLite, MySQL, MariaDB, PostgreSQL, H2, HSQLDB e DuckDB (drivers já embarcados) |
| Contas originais | Verificação Mojang **fail-closed** própria + `original-accounts` (nick → UUID público) para `online-mode: true` e `false` |
| Folia / Paper | Agendamento por região na edição Folia, com fallback automático para Bukkit clássico |
| 2FA | Vinculação Discord opcional com código com TTL, webhooks e verificação externa |
| Segurança | PBKDF2-HMAC-SHA256 `310000`, salt CSPRNG 16B, comparação em tempo constante, política de senhas, bloqueio por tentativas, limite de contas por IP e sessões vinculadas ao IP |
| API | `DLoginAPI` + 4 eventos assíncronos canceláveis para outros plugins |

## Compatibilidade

- **Bytecode Java 8** real, adequado de 1.8.x a 26.x+ (Java 25+ no Minecraft 26.x).
- `api-version: '1.13'` e dependências embarcadas: não exige plugins extras para banco ou métricas.
- Edição Folia (`Dlogin-Folia.jar`) marcada para o carregador Folia do Paper, usando agendamento por região e `teleportAsync`.
- Validado em Paper 1.8.8, Purpur 1.21.11, Folia 1.21.11 e Purpur 26.4.1, com **104/104 testes** automatizados. Lista completa em [`suportadas.md`](../suportadas.md); detalhes do motor em [`rust.md`](../rust.md).

## Boas práticas

Nunca publique credenciais de banco ou tokens do Discord no JAR nem em arquivos públicos. Use senhas fortes e mantenha o servidor e o plugin atualizados.
