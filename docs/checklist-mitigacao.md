# Checklist de Mitigação — Ataques de Força Bruta e Password Spraying

Use este checklist para revisar controles básicos de defesa em ambientes de estudo ou auditorias autorizadas:

## 1. Contas e Senhas
- [ ] Eliminar senhas padrão de fábrica e contas de teste/convidado (`guest`, `admin/admin`).
- [ ] Exigir senhas longas e únicas (mínimo de 12 a 16 caracteres).
- [ ] Ativar **MFA (Autenticação Multifator)** sempre que possível.
- [ ] Bloquear senhas conhecidas/vazadas em listas comuns.

## 2. Proteção de Rede e Serviços Legados
- [ ] Substituir **FTP** (texto claro) por **SFTP** ou **FTPS**.
- [ ] Desabilitar **SMBv1** e acesso anônimo / sessões nulas no SMB.
- [ ] Bloquear portas administrativas e de compartilhamento (21, 139, 445) para redes externas via firewall.
- [ ] Restringir serviços internos por VPN e princípio do menor privilégio.

## 3. Aplicações Web
- [ ] Implementar **rate limiting** por IP e por conta.
- [ ] Adicionar bloqueio temporário progressivo ou CAPTCHA após tentativas falhas consecutivas.
- [ ] Proteger formulários de autenticação com **tokens anti-CSRF**.
- [ ] Utilizar sempre **HTTPS** e cookies com flags `Secure`, `HttpOnly` e `SameSite`.

## 4. Detecção e Monitoramento
- [ ] Ativar registro centralizado de logs de falha de autenticação.
- [ ] Configurar **Fail2ban** ou equivalente em serviços expostos internamente.
- [ ] Criar alertas para picos de falhas vindas do mesmo IP ou distribuídas entre várias contas (*password spraying*).
- [ ] Revisar periodicamente permissões e contas inativas.
