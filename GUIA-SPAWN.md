# Guia de spawn e proteção de entrada

O DLogin bloqueia ações de jogadores não autenticados sem exigir plugin de spawn separado: o jogador permanece no ponto de entrada do servidor até `/login` ou `/register`.

## O que é bloqueado antes da autenticação

- Movimentação (`PlayerMoveEvent` com `freeze-on-join: true` reposiciona o jogador no local do join)
- Teleporte, portais, troca de mundo, interfaces, itens, drop, pesca, troca de hotbar, montarias, edição de livros, consumo e chat
- Todos os comandos, exceto `settings.allowed-commands`, `/discord`, `/premium` e `/offline`
- Interação com entidades/blocks e dano/ataque

A lista padrão de `allowed-commands` pode ser ampliada em `Settings.yml` para comandos de servidor que devem funcionar na tela de login (ex.: `motd`, `rules`, `discord`).

## Tela de login

`Settings.yml → login-screen`:

```yaml
login-screen:
  title: "&b&lDLogin"
  subtitle: "&7Autentique-se para jogar"
  action-bar: "&eUse &6/register <senha> <confirmar> &eou &6/login <senha>"
  reminder-seconds: 0
  title-after-login: ""
  subtitle-after-login: "&aVoce se autenticou com sucesso!"
  title-after-register: ""
  subtitle-after-register: "&aVoce se registrou com sucesso!"
```

- `reminder-seconds: 0` desativa lembretes periódicos; valores > 0 reenviam título/action bar a cada N segundos.
- `settings.login-timeout: 60` desconecta quem não autenticar em 60 segundos (configurável).
- `join.remove-join-message: true` remove a mensagem global de entrada; `join.clean-chat-on-join: true` envia linhas em branco para limpar o chat local do jogador.

## Spawn físico e segurança

1. Defina o spawn com `/setworldspawn` ou `/spawnpoint` no mundo principal.
2. Deixe a área ao redor do spawn sem portais, alavancas ou blocos interativos: o freeze cobre movimento, mas um jogador não autenticado não pode acionar mecanismos.
3. Se usar **a mesma porta** para lobby e survival, proteja o spawn com `freeze-on-join: true` e `hide-unauthenticated: true` para que a lista de jogadores não revele quem ainda não entrou.
4. Em redes com proxy (BungeeCord/Velocity), configure `online-mode=false` no backend e ative a verificação original via [ponte de contas originais](CONTAS-ORIGINAIS.md) no proxy; `settings.cancel-external-login-kick: true` evita conflito com o kick de login externo durante a autenticação.
5. Configure spawns próprios com `/dlogin spawn <tipo> <set|unset|teleport>` (`firstjoin`, `join`, `register`, `login`, `respawn`). Com `Settings.yml → teleport.last-location: true` (padrão), o DLogin devolve o jogador à posição exata da desconexão após `/login`; com `false`, usa o spawn `login`. Se nenhum spawn estiver definido e `safe-location: true`, um local seguro é procurado. `teleport-on-death: true` faz o DLogin usar `respawn` no renascimento.
6. Contas originais/Bedrock autenticadas automaticamente não são enviadas à sala de login (`join`/`firstjoin`) nem recebem prompt pirata durante a verificação Mojang.

## Boas práticas

- Use `settings.allowed-commands` para `/rules`, `/discord` e comandos de suporte, sem liberar `/tp`, `/home` ou `/sethome`.
- Combine `settings.max-accounts-per-ip: 3` com `settings.max-login-attempts: 5` e `settings.lockout-seconds: 120`.
- Ative `settings.hide-passwords-in-console: true` para que senhas digitadas em chat/comando nunca apareçam no console ou logs.
