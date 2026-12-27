# Ocultação de Inventário

> Envie um pacote falso de inventário vazio ao conectar e restaure o inventário real apenas no evento pós-login, impedindo que cheats leiam itens antes da senha.

## Como funciona

`InventoryHideGuard` instala um `ChannelDuplexHandler` no pipeline Netty do jogador (`addBefore("packet_handler", ...)`) assim que `NetworkAuthGuard.attach(...)` é chamado no join, desde que:

- `settings.network-level-guard: true`, e
- `settings.hide-inventory-packets: true` (ambos `true` por padrão).

Enquanto `AuthManager.isAuthenticated(uuid)` for `false`, o handler intercepta pacotes de saída de conteúdo de janela/inventário:

- `PacketPlayOutWindowItems` (1.8.x–1.12)
- `ClientboundContainerSetContentPacket` (1.13+)
- `PacketPlayOutOpenWindow`

e devolve uma cópia com a lista/array de `ItemStack` **vazio** (itens `AIR`), sem depender de classes NMS específicas (reflexão genérica sobre o pacote Netty). Assim, qualquer mod/cheat que inspecione o tráfego antes do login vê apenas um inventário vazio.

**Restauração**: no evento pós-login (`AuthManager.authenticate(...)`), `InventoryHideGuard.restore(plugin, player)` remove o handler e solicita `updateInventory()` no handle NMS quando disponível, devolvendo o inventário real. `detach(player)` também é chamado no logout e em `NetworkAuthGuard.detach`.

## Configuração

`Settings.yml`:
```yaml
  network-level-guard: true
  hide-inventory-packets: true
```

`SecurityAPI.isInventoryHideActive(uuid)` informa se o handler está ativo para aquele jogador.

## Camadas relacionadas

- `NetworkAuthGuard` bloqueia pacotes de **entrada** (movimento, interação, cliques, comandos) antes da autenticação.
- `VirtualLimbo` (desligado por padrão em `spawns.yml`) mantém o jogador em chunks vazios até o login.
- `AuthManager` congela **apenas contas pirata** (posição, inventário e comandos travados), sem interferir na sessão curta de contas originais.

## Limitações honestas

- A interceptação usa reflexão sobre nomes de classes de pacote Netty; em versões futuras com nomes diferentes, os eventos Bukkit de freeze/inventário continuam protegendo o jogador e o handler é ignorado com segurança (`catch (Throwable ignored)`), sem quebrar o servidor.
- A proteção cobre o **conteúdo enviado ao cliente antes do login**; não substitui a validação de inventário no servidor nem o firewall/forwarding descritos em [`UUID-SPOOFING.md`](UUID-SPOOFING.md).
