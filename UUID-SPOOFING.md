# Proteção contra UUID Spoofing

> Em servidores com `online-mode: false` atrás de proxy, um atacante pode se conectar **diretamente à porta do backend** dizendo ser qualquer UUID/nick (inclusive de uma conta original). Proteja-se com **Velocity Modern Forwarding (HMAC-SHA256)** e/ou **firewall bloqueando as portas dos backends**.

## 1. Velocity Modern Forwarding (HMAC-SHA256)

O Velocity assina o payload `velocity:player_info:v1` com HMAC-SHA256 usando a chave secreta compartilhada (`forwarding-secret`). O DLogin inspeciona esse pacote na camada Netty (`VelocityForwardingValidator.inspect`) e compara a assinatura em **tempo constante** (`MessageDigest.isEqual`).

**Configuração**

`velocity.toml` (proxy):
```toml
[player-info-forwarding-mode]
mode = "modern"
secret-file = "forwarding.secret"
```

`database.yml` (backend):
```yaml
redis:
  forwarding-secret: "<mesmo conteúdo de forwarding.secret>"
```

Quando `forwarding-secret` está **não vazio**, o modo é **fail-closed**:
- `AuthListener` exige que o canal da conexão tenha sido verificado; caso contrário, aplica `kick-direct-backend-blocked` (*"Conexao direta ao servidor bloqueada. Entre pelo proxy oficial."*).
- Após a autenticação, o UUID é marcado como verificado (`markPlayerVerified`) e limpo no logout (`forget`).

> **Mantenha o segredo idêntico no proxy e em todos os backends** e nunca o compartilhe publicamente. Se não usar Velocity Modern Forwarding, deixe `forwarding-secret: ""` e proteja os backends com o firewall abaixo.

### API de verificação

```java
import com.dlogin.api.SecurityAPI;

SecurityAPI sec = SecurityAPI.get();
if (sec != null && sec.isVelocityForwardingActive()) {
    byte[] sig = sec.hmacSha256(dados);
    boolean valido = sec.verifyForwardingSignature(sig, dados); // tempo constante
}
```

## 2. Firewall (iptables / UFW) — defesa em profundidade

Mesmo com HMAC, **bloqueie o acesso direto às portas dos backends**. Exemplo (backend escutando na `25566`, proxy na `25565`):

**UFW**
```bash
ufw allow from <IP_DO_PROXY> to any port 25566 proto tcp
ufw deny 25566/tcp
ufw enable
```

**iptables**
```bash
iptables -A INPUT -p tcp --dport 25566 -s <IP_DO_PROXY> -j ACCEPT
iptables -A INPUT -p tcp --dport 25566 -j DROP
```

Em redes Docker/VPS, combine com `bind` do `server.properties` (`server-ip=<IP_PRIVADO_DO_BACKEND>`) e regras de segurança do provedor.

## 3. Camadas complementares no DLogin

- `NetworkAuthGuard`: guarda Netty que bloqueia pacotes de movimento, interação e cliques antes da autenticação.
- `AuthManager` + `PremiumSettings`: verificação Mojang **fail-closed** em `online-mode: true` (UUID do jogador == UUID Mojang), `hashUnusable()` e `restrict-premium-nicknames`.
- `DOriginais` interno: mapeamento `original-accounts` nick → UUID público (ex.: `kalebbr: 696fad61-091b-4410-af18-9272ac9b7378`).
- Sessões IP-bound de 900 s e trava `SET NX` em UUID/nick (ver [`RACE-CONDITION.md`](RACE-CONDITION.md)).

## Checklist rápido

- [ ] `online-mode: false` no `server.properties` do backend
- [ ] `player-info-forwarding-mode: modern` no Velocity, com `forwarding.secret`
- [ ] `redis.forwarding-secret` preenchido com o mesmo segredo em todos os backends
- [ ] Firewall permitindo apenas o IP do proxy na porta do backend
- [ ] Backend vinculado a IP privado / sem exposição pública
- [ ] `network-level-guard: true` em `Settings.yml`

Teste automatizado: `AdvancedSecurityTest.velocityModernForwardingHmacSha256` valida assinatura válida, payload adulterado, segredo vazio e assinatura de tamanho inválido.
