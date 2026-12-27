# Discord e 2FA

O DLogin inclui vinculação opcional de contas ao Discord. Desativada por padrão.

## Arquivos

- `Premium/discord.yml` — configuração
- `Premium/discord-links.yml` — criado automaticamente com os vínculos `uuid: discordId`

```yaml
discord:
  enabled: false
  link-required: false
  required-for-premium: true
  account-limit: 1
  invite-url: ""
  webhook-url: ""
  bot-token: ""
  verify-url: ""
  code-ttl-seconds: 300
  notify-admin-actions: false
  notify-logins: false
```

| Chave | Significado |
| --- | --- |
| `enabled` | Ativa o subsistema Discord |
| `link-required` | Exige vínculo antes de `/register` e `/login` (2FA obrigatória; requer `verify-url`) |
| `required-for-premium` | Quando `true`, isenta contas originais/Bedrock da exigência |
| `account-limit` | Máximo de contas Minecraft por `discordId` |
| `invite-url` | Convite mostrado junto ao código de vinculação |
| `webhook-url` | Webhook do canal para avisos (admin/logins) |
| `bot-token` | Token opcional enviado como `Authorization: Bot <token>` ao `verify-url` |
| `verify-url` | Endpoint HTTP(S) externo (seu bot/serviço) que confirma o `discordId` |
| `code-ttl-seconds` | Validade do código de 8 letras (padrão 300 s) |
| `notify-admin-actions` / `notify-logins` | Habilita respectivos avisos no webhook |

## Comandos

| Comando | Efeito |
| --- | --- |
| `/discord link`, `/discordlink`, `/dl` | Gera código de vinculação |
| `/discord verify <codigo>`, `/discordverify <codigo>`, `/discordlink <codigo>` | Confirma o código |
| `/discord status`, `/discordstatus` | Mostra se a conta está vinculada |

## Fluxo do jogador

1. `/discord link` (permissão `dlogin.discord`, liberado mesmo antes do login) gera código aleatório de 8 letras válido por `code-ttl-seconds` e mostra `discord-link-code` com o convite.
2. O jogador entra no Discord do servidor e confirma o código com o bot (ou via `/discord verify <codigo>` após o bot/endpoint externo registrar o ID).
3. `/discord verify <codigo>` envia `POST {"uuid":"...","code":"..."}` a `verify-url` e espera `{"verified":true,"discordId":"..."}` (timeout 5 s). Se o endpoint não confirmar, o vínculo é recusado. **Com `link-required: true`, `verify-url` é obrigatório (fail-closed)**: o código é mostrado ao próprio jogador, então validá-lo apenas localmente não provaria a identidade Discord. Sem `link-required`, o vínculo local é apenas uma associação opcional.
4. `/discord status` mostra se a conta está vinculada.

Quando `link-required: true`, o DLogin bloqueia `/register` e `/login` com `discord-required` até o vínculo ser concluído. `/discord` permanece liberado pela `AuthListener`.

## Exemplo de endpoint `verify-url` (Node.js/Express)

```js
app.post('/dlogin/verify', (req, res) => {
  const { uuid, code } = req.body;
  const entry = pendingCodes.get(code);
  if (!entry || entry.uuid !== uuid || entry.expiresAt < Date.now()) {
    return res.json({ verified: false });
  }
  pendingCodes.delete(code);
  res.json({ verified: true, discordId: entry.discordId });
});
```

> Proteja o endpoint com `bot-token` (ou segredo compartilhado) e HTTPS. O DLogin só envia `uuid` e `code`, nunca senhas.

## Mensagens

`Premium/messages.yml`: `discord-usage`, `discord-disabled`, `discord-link-code`, `discord-linked`, `discord-not-linked`, `discord-invalid-code`, `discord-required`, `discord-status`. Todas aceitam `{prefix}` e os placeholders da ação.

## Webhooks

Com `webhook-url` preenchido, o plugin envia `POST {"content":"..."}` de forma assíncrona (não bloqueia a main thread se o Discord estiver fora do ar). Ative `notify-admin-actions` para ações administrativas e `notify-logins` para logins.
