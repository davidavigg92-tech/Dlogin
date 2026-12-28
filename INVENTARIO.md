# Ocultação de inventário e filtro de senhas

**Classes:** `InventoryHideGuard`, `ConsolePasswordFilter`, `Log4jPasswordFilter`, `PasswordFilterManager`
**Opções:** `settings.hide-inventory-packets` (padrão `true`) em `Settings.yml`; `settings.network-level-guard` em `Settings.yml`

## Ocultação de inventário

### Problema

Antes da senha, um cliente modificado pode ler os itens do inventário do jogador pelos pacotes de container e usar essa informação antes da autenticação.

### Como funciona

1. Enquanto a conta pirata não autenticou, `InventoryHideGuard` substitui o conteúdo de containers enviado ao cliente por uma lista vazia (itens AIR).
2. O inventário real é restaurado somente depois do evento de pós-login.
3. A proteção usa reflexão genérica sobre o pacote Netty, sem depender de NMS.

### Condições para estar ativa

- `settings.network-level-guard: true`
- `settings.hide-inventory-packets: true`
- Canal de rede do jogador disponível e ativo

Se o canal não estiver disponível, a proteção não é aplicada àquele jogador.

## Filtro de senhas no console

### Problema

Comandos como `/login <senha>` e `/register <senha> <senha>` podem aparecer nos logs do servidor quando o console registra o comando executado.

### Como funciona

- `ConsolePasswordFilter` (JUL) e `Log4jPasswordFilter` (Log4j2, em Paper/Purpur) procuram a linha `issued server command` com um comando protegido e removem o conteúdo sensível.
- `PasswordFilterManager` instala o filtro disponível: Log4j2 quando existe, JUL como alternativa.
- Os comandos protegidos são registrados em `ConsolePasswordFilter.protectCommand` e a detecção principal passa pelo módulo nativo, com a versão Java como alternativa.

### Opção relacionada

`settings.hide-passwords-in-console: false` (padrão) controla a ocultação de senhas nas mensagens de console do próprio plugin. Ative se quiser ocultação mais forte.

## Limites

- Ocultação de inventário não protege contas premium nem Bedrock, que são autenticadas automaticamente.
- O filtro de console trata apenas a linha de comando emitida pelo servidor. Plugins que imprimem senhas por conta própria não são cobertos.
