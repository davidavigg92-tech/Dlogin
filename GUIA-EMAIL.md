# Guia de E-mail — DLogin v1.2.2

O DLogin possui **sistema de e-mail nativo**, desligado por padrão em `Email.yml` (`email.enabled: false`). Não envia dados para serviços externos além do servidor SMTP configurado pelo administrador e nunca registra senhas ou códigos no console.

## Configuração (`Email.yml`)

```yaml
email:
  enabled: true
  smtp:
    host: "smtp.gmail.com"
    port: 587                # 587 = STARTTLS, 465 = SSL
    username: "seu@email.com"
    password: "senha-de-app"
    from: "seu@email.com"
    starttls: true
    ssl: false
    timeout-ms: 5000
  verify-on-register: false  # avisa o jogador a vincular o email após registrar
  require-verification: false # exige confirmação para contas com email vinculado
  allow-password-reset: true
  code-length: 6
  code-expiry-seconds: 600
  max-sends-per-hour: 5
```

`/dlogin reload` aplica alterações em `Email.yml` imediatamente.

## Comandos

| Comando | Função |
|---|---|
| `/email set <email>` | Vincula o endereço e envia o código de verificação |
| `/email code <codigo>` | Confirma o código (6 dígitos por padrão) |
| `/email reset <nick> <email>` | Envia código de redefinição (não revela se a conta existe) |
| `/email confirm <nick> <codigo> <nova_senha>` | Redefine a senha validando a política |
| `/email status [nick]` | Mostra se o email está verificado |

Os códigos são armazenados apenas como hash SHA-256 com expiração em `email-bindings.yml`, e a vinculação é por UUID da conta. Nenhuma senha é enviada por e-mail.
