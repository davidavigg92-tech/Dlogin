# UUID spoofing — Velocity Modern Forwarding

**Classe:** `VelocityForwardingValidator` · **Opção:** `redis.forwarding-secret` em `database.yml`

## Problema

Se o backend aceitar conexões diretas, um cliente pode se passar por outro jogador enviando um UUID falso no handshake do proxy.

## Como funciona

Quando `forwarding-secret` está preenchido, o backend exige a assinatura do proxy Velocity:

1. O proxy envia o canal `velocity:player_info:v1` com os dados do jogador e uma assinatura HMAC-SHA256 de 32 bytes, calculada com o segredo compartilhado.
2. O DLogin recalcula o HMAC e compara com `MessageDigest.isEqual` (tempo constante).
3. Pacote sem assinatura válida é rejeitado (fail-closed).
4. Jogadores verificados ficam registrados por UUID para as etapas seguintes.

Sem segredo configurado, o validador não faz nada. A proteção não é aplicada.

## Configuração

1. Gere um segredo longo e aleatório.
2. Coloque o mesmo valor no arquivo `forwarding.secret` do Velocity (com `player-info-forwarding-mode = "modern"`) e em `redis.forwarding-secret` do DLogin em cada backend.
3. Garanta que o backend só aceite conexões vindas do proxy (firewall).

## Limites

- A assinatura prova que a conexão passou pelo proxy. Não prova que o nick pertence ao dono da conta premium; isso é checado pelo fluxo de premium.
- Use firewall junto: sem ele, quem conhece o IP do backend ainda pode tentar conectar direto.
