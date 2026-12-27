# Motor nativo Rust do DLogin

O DLogin usa um motor nativo escrito em **Rust**, carregado via **JNI** e com runtime **Tokio**. Ele concentra o trabalho pesado e repetitivo de autenticação — criptografia, aleatoriedade, validação de senhas, proteção contra força bruta e formatação das mensagens — fora das threads do servidor.

Se o sistema não tiver o binário nativo disponível, o plugin continua funcionando com **fallback Java de comportamento idêntico**. Nenhuma funcionalidade depende de instalação extra.

## O que roda em Rust

| Área | Responsabilidade no motor nativo |
| --- | --- |
| **PBKDF2-HMAC-SHA256** | Geração e verificação de hashes (310.000 iterações por padrão), executadas em `spawn_blocking` para não travar o servidor |
| **Comparação segura** | Verificação em tempo constante (`subtle::ct_eq`), sem vazamento por timing |
| **CSPRNG do sistema** | Sal de 16 bytes por senha e entropia de 64 bytes para contas originais/Bedrock, via `getrandom` do sistema operacional |
| **Política de senhas** | Validação direta sobre `char[]` (sem copiar a senha para String), tamanho, letra + número, bloqueio de senhas iguais ao nick, lista de senhas comuns e padrões sequenciais/repetidos |
| **Limite de tentativas** | Cooldown de comandos, janela de falhas de 5 minutos, bloqueio progressivo por IP e cálculo do tempo restante — estado em memória protegido por mutex |
| **Prefixo e gradientes** | Renderização do prefixo configurado (incluindo `[gradient:A:B](gradient:A:B)...`) para códigos de cor `§` compatíveis com 1.8 até 26.x |
| **Mensagens ao jogador** | Substituição de `{prefix}` e placeholders, aplicação de cores `&` → `§`, sem vazar tags literais |
| **Validação de nicks e hashes** | Normalização, formato de nick Java/Bedrock e leitura de iterações PBKDF2 |
| **Filtro de senhas em logs** | Estado nativo que bloqueia comandos de autenticação no console |
| **Monitoramento** | Contadores atômicos de operações e tempos médios, expostos por `/dlogin monitor` |

## Por que Rust

- **Desempenho previsível**: PBKDF2 e formatação de mensagens rodam em código nativo compilado, sem pausas de garbage collector.
- **Isolamento**: o runtime Tokio tem heap próprio e executa cálculos em `spawn_blocking`, mantendo a thread principal do Minecraft livre.
- **Segurança de memória**: estados concorrentes (limite de tentativas e contadores) são protegidos por tipos e mutex do Rust.
- **Compatibilidade ampla**: a ponte JNI roda em Java 8+, cobrindo servidores de 1.8.x a 26.x+; o fallback garante execução em outros sistemas/arquiteturas.

## Fallback e paridade

A biblioteca nativa é carregada uma única vez por classloader na ativação do plugin. Caso o carregamento falhe ou uma chamada nativa lance erro, o motor alterna automaticamente para o fallback Java equivalente, sem derrubar o servidor ou interromper login/registro.

Os testes automatizados validam **paridade cruzada** entre Rust e Java: o mesmo hash gerado em um é verificado pelo outro, e prefixo, validação de senha, formatação de mensagens e limitador produzem os mesmos resultados.

## `/dlogin monitor`

Mostra o motor ativo e as métricas em tempo real:

```
DLOGIN  Rust+JNI+Tokio {"engine":"Rust+JNI+Tokio","hashes":0,"verifications":0,"prefixes":2,"validations":0,"messages":0,"random_calls":0,"rate_entries":0,"name_checks":1,"hash_checks":0,"log_checks":21,"avg_hash_ms":0.00,"avg_verify_ms":0.00,"uptime_seconds":61}
```

| Campo | Significado |
| --- | --- |
| `engine` | Motor em uso (`Rust+JNI+Tokio` ou `Java (fallback)`) |
| `hashes` / `verifications` | Total de hashes gerados e senhas verificadas |
| `avg_hash_ms` / `avg_verify_ms` | Tempo médio por operação PBKDF2 |
| `prefixes` | Prefixos renderizados com gradiente/cores |
| `validations` | Senhas avaliadas pela política |
| `messages` | Mensagens formatadas para o jogador |
| `random_calls` | Chamadas ao CSPRNG do sistema |
| `rate_entries` | Chaves ativas no limitador de tentativas |
| `name_checks` / `hash_checks` / `log_checks` | Validações de nick/normalização, leituras de hash e verificações do filtro de logs |
| `uptime_seconds` | Tempo desde a inicialização do motor |

## Boas práticas

- Mantenha `password.pbkdf2-iterations: 310000` (ou superior); o custo é intencional e roda fora da main thread.
- Habilite `settings.hide-passwords-in-console: true` para filtrar senhas em logs.
- Use `session.enabled: true` com `session.ip-bound: true` para reduzir hashes repetidos em reconexões sem abrir brecha de roubo de sessão.
