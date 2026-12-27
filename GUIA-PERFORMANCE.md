# Performance e motor nativo (Rust + JNI + Tokio)

O DLogin v1.2.2 executa as operações mais caras em um módulo nativo **Rust** carregado via **JNI**, com runtime **Tokio** e `spawn_blocking` para não bloquear threads do servidor. Se o binário não estiver disponível (outra arquitetura/sistema), o plugin cai automaticamente para a implementação Java equivalente, com **paridade byte a byte** de hashes, prefixos, validação de senhas, formatação de mensagens e limitador de tentativas. Detalhes em [`rust.md`](../rust.md).

## O que roda no nativo

| Operação | Implementação |
| --- | --- |
| `hashPassword` | PBKDF2-HMAC-SHA256, 310000 iterações, salt CSPRNG 16B, `spawn_blocking` |
| `verifyPassword` | PBKDF2-HMAC-SHA256 + comparação em tempo constante (`subtle::ct_eq`) |
| `renderPrefix` | Renderização do prefixo MiniMessage/legado (`&` + códigos) (`§b§lDLOGIN`) |
| `randomBytes` | CSPRNG do sistema (`getrandom`) para sal e entropia de contas originais |
| `validatePassword` | Política de senhas e detecção de padrões fracos |
| `formatMessage` | Placeholders, `{prefix}` e cores `&` → `§` de todas as mensagens |
| `RateLimiter` | Cooldown, janela de falhas e bloqueio por IP em estado nativo protegido por mutex |
| `normalizeName` / validação de nicks e hashes | Normalização de nick, regras Java/Bedrock e leitura de iterações do hash |
| `ConsolePasswordFilter` | Estado nativo de comandos protegidos no console |
| `monitor` | Contadores atômicos de operações e tempos médios |

O módulo nativo é carregado automaticamente na ativação; se não estiver disponível para o sistema, o plugin usa o fallback Java equivalente sem interromper o servidor.

## `/dlogin monitor`

Execução em tempo real inspirada em práticas de observabilidade de login: mostra o motor ativo e métricas JSON:

```
DLOGIN  Rust+JNI+Tokio {"engine":"Rust+JNI+Tokio","hashes":0,"verifications":0,"prefixes":2,"validations":0,"messages":0,"random_calls":0,"rate_entries":0,"name_checks":1,"hash_checks":0,"log_checks":21,"avg_hash_ms":0.00,"avg_verify_ms":0.00,"uptime_seconds":61}
```

Como interpretar:
- `hashes` / `verifications`: volume de `/register`, `/login`, `/changepassword` e chamadas da API.
- `avg_hash_ms`: custo médio de geração PBKDF2 — o processo de login mais caro por design (310000 iterações). Valores típicos ficam na casa de dezenas a centenas de milissegundos por operação, executados fora da main thread.
- `avg_verify_ms`: custo médio de verificação de senha.
- `prefixes`: prefixos renderizados com gradiente/cores.
- `validations` / `messages` / `random_calls` / `rate_entries`: volume de validação de senhas, formatação de mensagens, entropia do sistema e chaves ativas no limitador.
- `uptime_seconds`: tempo desde a carga do módulo nativo.

> O monitor mede apenas o motor de crypto/prefixo; não substitui profilers como Spark para gargalos de chunks/entidades.

## Ajuste de desempenho

1. **PBKDF2**: mantenha `password.pbkdf2-iterations: 310000` (equilíbrio segurança/latência). Reduzir para `100000` só em testes ou hardware muito limitado; nunca abaixo de `min-accepted-iterations`.
2. **Banco**: SQLite/H2/HSQLDB/DuckDB executam em arquivo local com baixa latência; MySQL/MariaDB/PostgreSQL são recomendados para múltiplos servidores compartilhando contas. `database.connection-timeout-seconds: 10` evita travamentos em falhas de rede.
3. **Sessões**: `session.enabled: true`, `session.duration-seconds: 1800` e `session.ip-bound: true` reduzem repetição de hashes em reconexões sem abrir brecha de roubo de sessão por troca de IP.
4. **Threads**: todo hash/verificação e a consulta Mojang já rodam assíncronos. Não increase artificialmente o pool do Bukkit para compensar hash síncrono.
5. **Logs**: `settings.hide-passwords-in-console: true` usa filtros Log4j/console sem custo perceptível.
6. **JVM**: o JAR é bytecode Java 8 e roda de 1.8.x a 26.x+ (servidores 26.x exigem Java 25+); com Java 21+ use G1GC (`-XX:+UseG1GC -XX:MaxGCPauseMillis=50`). O módulo Rust tem heap próprio e não participa do GC da JVM.
