# DOriginais — contas originais (Premium/Mojang)

**DOriginais** é o sistema próprio do DLogin para contas originais e Bedrock: a lógica de verificação/handshake de contas Premium foi reescrita, renomeada e integrada ao DLogin (motor Rust, banco, mensagens e API). **Não existe plugin separado chamado DOriginais e nenhum plugin externo é necessário.**

O DOriginais verifica contas originais com **fail-closed** e sem exigir senha, em `online-mode: true` e `false`.

## Modo 1 — `online-mode: true`

1. `server.properties`: `online-mode=true`.
2. `Premium/settings.yml`: `mojang-api-enabled: true`, `auto-login-premium: true`, `skip-register-premium: true`.
3. O DLogin consulta a API da Mojang, confirma que o UUID do jogador é o UUID público do perfil e autentica automaticamente. **Nenhuma tela, mensagem ou contador de `/register`/`/login` aparece durante a verificação**; se a consulta falhar, o fallback fail-closed exibe a tela de conta pirata normalmente.

## Modo 2 — `online-mode: false` (crack + original juntos)

Em offline-mode o UUID entregue ao plugin é derivado do nick, não da Mojang. Para liberar um nick original sem exigir senha, cadastre o **UUID público Mojang** em `Premium/settings.yml → premium.original-accounts`:

```yaml
premium:
  mojang-api-enabled: true
  auto-login-premium: true
  skip-register-premium: true
  restrict-premium-nicknames: true
  original-accounts:
    kalebbr:
      uuid: "696fad61-091b-4410-af18-9272ac9b7378"
      ips: []
```

Também é aceito o formato curto `kalebbr: "696fad61-091b-4410-af18-9272ac9b7378"`.

Na entrada de `kalebbr`, o DLogin consulta a Mojang e só autentica automaticamente se **o UUID público retornado for exatamente o cadastrado**. Qualquer outro nick de conta original Mojang (não cadastrado) é bloqueado por `restrict-premium-nicknames`, e nenhum outro UUID pode reivindicar um nick já salvo no banco.

Para impedir que outra pessoa use o mesmo nick a partir de outro endereço em offline-mode, preencha `ips` com o IP (ou regex de IPs) autorizado, por exemplo `ips: ["179.108.57.12"]`. Com `ips: []`, qualquer origem é aceita desde que a Mojang confirme o UUID cadastrado.

## API interna do DOriginais

O DLogin expõe `plugin.getDOriginais()` com os hooks próprios do sistema (equivalentes aos de handshake, mas implementados dentro do DLogin):

- `isRegistered(String nick)` → consulta o banco do DLogin;
- `forceLogin(Player)` → autentica a conta original, negando se o nick pertence a outro UUID;
- `forceRegister(Player, String)` → cria/protege a conta com hash PBKDF2 nativo e autentica;
- `handleJoin(Player, Runnable)` → executa a verificação Mojang e o fallback.

`/dlogin status` exibe `Premium: ativo|inativo` e `Originais: ativo|inativo` refletindo o DOriginais interno.

## Redes com proxy (BungeeCord/Velocity)

- `online-mode=false` no backend, `online-mode=true` no proxy; o UUID real chega ao backend e a verificação Mojang coincide diretamente.
- `settings.cancel-external-login-kick: true` evita conflito com o kick de login externo durante a autenticação.

## Opções em `Premium/settings.yml`

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `mojang-api-enabled` | `true` | Consulta a API Mojang para confirmar contas originais |
| `auto-login-premium` | `true` | Autentica automaticamente contas originais verificadas |
| `skip-register-premium` | `true` | Cria conta protegida automaticamente na primeira entrada original |
| `original-accounts` | `kalebbr` | Nick → UUID público Mojang e `ips` opcionais para auto-login em offline-mode |
| `restrict-premium-nicknames` | `true` | Impede que um nick pertencente a uma conta original Mojang seja usado por conta offline não autorizada |
| `block-on-mojang-failure` | `true` | Em conexões classificadas como originais, nega entrada se a API Mojang estiver indisponível (fail-closed) |
| `protect-db-premium-nicknames` | `true` | Nega entrada e registro offline quando o nick já pertence a uma conta `premium`/`bedrock` salva no banco com outro UUID |
| `verify-before-offline-conversion` | `true` | Exige confirmação do UUID junto à Mojang antes de `/offline <senha>` remover o status de conta original (também bloqueia conversão de Bedrock) |
| `verify-session-for-premium` | `true` | Contas originais/Bedrock sempre verificam na Mojang, sem atalho por sessão de IP |
| `strict-mojang-name-match` | `true` | Exige que o nick atual coincida com o nome do perfil Mojang retornado |
| `bedrock.enable` | `true` | Suporte a contas Bedrock com prefixo configurável |
| `bedrock.trusted-hosts` | `[]` | Lista de hosts/IPs (regex) do proxy Floodgate autorizados a auto-autenticar contas Bedrock; vazio aceita qualquer host |

## Segurança

- **Verificação fail-closed**: se o UUID do jogador (ou o UUID cadastrado em `original-accounts`) não coincide com o da Mojang, o acesso original é negado.
- **Proteção contra roubo de nick**: `restrict-premium-nicknames`, `protect-db-premium-nicknames` e `isRegistered`/`forceLogin`/`forceRegister` do DOriginais impedem usurpação entre originais e offline, tanto na consulta à Mojang quanto no banco local (inclusive no `/register`).
- **Consultas com falha têm cache curto (10s)**: uma falha momentânea da API Mojang não abre uma janela longa de bypass para nicks originais.
- **Nicks Bedrock validados**: somente `prefixo` + 1–16 caracteres `[A-Za-z0-9_]` (espaços, cores e caracteres especiais são rejeitados); `bedrock.trusted-hosts` permite restringir o auto-login aos IPs do proxy Floodgate. Sem essa lista, o plugin exibe um aviso na inicialização.
- **Conversão para offline verificada**: `/offline <senha>` só converte uma conta original se o UUID atual for confirmado pela Mojang; sem confirmação, a conta permanece original e a senha não é alterada.
- **Sem prompt pirata durante verificação**: contas candidatas a originais/Bedrock não recebem `/register`, `/login`, tela `Autentique-se para jogar` nem contador enquanto a verificação está pendente.
