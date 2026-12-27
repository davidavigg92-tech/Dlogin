# Versões suportadas

## Resumo

| Item | Suporte |
| --- | --- |
| **Minecraft** | **1.8.x, 1.21.x e 26.x+** — um único JAR, bytecode Java 8 real e `api-version: '1.13'` |
| **Servidores** | Spigot, Paper, Purpur e **Folia** |
| **Arquivos** | `Dlogin.jar` (universal) e `Dlogin-Folia.jar` (edição Folia/Paper) |
| **Java do servidor** | 8+ (1.8.x: Java 8+; 1.21.x: Java 17+; 26.x: Java 25+) |
| **Sistemas** | Linux x86_64 com motor nativo Rust; demais sistemas com fallback Java equivalente |
| **Bancos** | SQLite, MySQL, MariaDB, PostgreSQL, H2, HSQLDB, DuckDB e JSON legado |

## Versões de Minecraft

A compatibilidade não depende de selecionar um JAR por versão: o bytecode é Java 8 e a API declarada é `1.13`, aceita por todos os servidores modernos e pelos clássicos.

| Faixa | Exemplos | Status |
| --- | --- | --- |
| **1.8.x** | 1.8, 1.8.8, 1.8.9 | Suportado e testado (Paper 1.8.8 build 445) |
| **1.9 – 1.20.x** | 1.12.2, 1.16.5, 1.18.2, 1.19.4, 1.20.4, 1.20.6 | Suportado pela API `1.13` + bytecode Java 8 |
| **1.21.x** | 1.21, 1.21.1, 1.21.4, 1.21.8, 1.21.11 | Suportado e testado (Purpur 1.21.11, Folia 1.21.11 build 14) |
| **26.x+** | 26.1, 26.4.1 e posteriores | Suportado e testado (Purpur 26.4.1, Java 25) |

> Servidores 26.x exigem Java 25+ no processo do servidor; o plugin em si continua sendo bytecode Java 8.

### Testes de inicialização realizados

| Servidor | Java | JAR usado | Resultado |
| --- | --- | --- | --- |
| Paper 1.8.8 (445) | 11 | `Dlogin.jar` | OK — `/dlogin status`, `/dlogin update`, `spawn`, `reload`, `stop` |
| Purpur 1.21.11 | 21 | `Dlogin.jar` | OK |
| Folia 1.21.11 (14) | 21 | `Dlogin-Folia.jar` | OK — `/dlogin status`, `/dlogin update`, `spawn`, `reload`, `stop` |
| Purpur 26.4.1 | 25 | `Dlogin.jar` | OK |

## Edições do plugin

| Arquivo | Quando usar |
| --- | --- |
| `Dlogin.jar` | Universal: Spigot, Paper, Purpur e servidores clássicos de 1.8.x a 26.x+ |
| `Dlogin-Folia.jar` | Paper/Folia com `folia-supported: true`, agendamento por região e `teleportAsync`, com fallback para Bukkit clássico |

**Instale apenas um dos dois** na pasta `plugins/`.

## Versão do plugin

A versão do plugin é **v1.21** nas duas edições (não é a versão do Minecraft). `/dlogin update` consulta os releases em `https://github.com/davidavigg92-tech/Dlogin` e informa quando existe uma versão mais nova.

## Bancos de dados e drivers embarcados

| `database.type` | Driver | Observação |
| --- | --- | --- |
| `SQLite` (padrão) | sqlite-jdbc 3.49.1.0 | Arquivo local, sem configuração externa |
| `MySQL` | mysql-connector-j 9.3.0 | Vários servidores compartilhando contas |
| `MariaDB` | mariadb-java-client 3.5.3 | Compatível com MySQL |
| `PostgreSQL` | postgresql 42.7.5 | Porta padrão 5432 |
| `H2` | h2 2.1.214 | Java 8, arquivo local |
| `HSQLDB` | hsqldb 2.5.2 | Java 8, arquivo local |
| `DuckDB` | duckdb_jdbc 1.2.2.0 | Nativo `linux_amd64` embarcado |
| `JSON` | embutido | Migração automática para o motor SQL configurado |

## Recursos e integrações

- **Motor nativo Rust + JNI + Tokio** com fallback Java idêntico em qualquer sistema (detalhes em [`rust.md`](rust.md)).
- **Contas originais (Mojang)** fail-closed em `online-mode: true` e `false` (`original-accounts`), Bedrock e Discord/2FA com `/discordlink`, `/discordverify`, `/discordstatus`.
- **Discord / 2FA** opcional (`/discord link|verify|status`), webhooks e verificação externa.
- **Spawns configuráveis** (`firstjoin`, `join`, `register`, `login`, `respawn`) e títulos/action bar.
- **API pública** `DLoginAPI` + 4 eventos assíncronos (3 canceláveis) e expansão opcional `%dlogin_*` para PlaceholderAPI (`softdepend`, sem dependência obrigatória).
- **DOriginais**: sistema próprio e interno do DLogin para contas originais (Mojang) e Bedrock, com `original-accounts` e API interna (`isRegistered`, `forceLogin`, `forceRegister`).
- **Sem dependências obrigatórias**: nenhum plugin externo é necessário para contas originais, banco ou métricas.
