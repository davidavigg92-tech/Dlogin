# Checklist de segurança — DLogin v1.2.2.4

Use esta lista antes de colocar um servidor em produção. Cada item aponta para a opção real do plugin.

## Autenticação e contas

- [ ] `password.secure-password-rule` decidido para contas piratas (padrão `false`).
- [ ] `password.min-length` e `password.require-letter-and-number` revisados.
- [ ] `settings.max-login-attempts` e `settings.lockout-seconds` adequados ao seu público.
- [ ] `settings.max-accounts-per-ip` definido (0 desliga o limite).
- [ ] `settings.strict-uuid-check: true`.

## Rede

- [ ] Backend aceita conexões só do proxy (firewall).
- [ ] Se usar Velocity: `redis.forwarding-secret` configurado com o mesmo segredo do proxy.
- [ ] Redis com senha (`redis.password`) e acesso restrito à rede interna.
- [ ] `redis.enabled: true` em todos os servidores que compartilham contas.

## Logs e dados

- [ ] `settings.auth-audit-log: true` e tabela `auth_logs` acompanhada.
- [ ] `settings.hide-passwords-in-console` avaliado.
- [ ] Rotina de limpeza para `auth_logs`.
- [ ] Backup do banco de contas com teste de restauração.

## Proteções de entrada

- [ ] `settings.network-level-guard: true`.
- [ ] `settings.hide-inventory-packets: true`.
- [ ] `settings.freeze-on-join: true`.

## Após atualizar

- [ ] `Settings-version` continua `'3'`.
- [ ] `/dlogin status` sem erros no console.
- [ ] Teste de login, registro e troca de senha com uma conta de teste.
