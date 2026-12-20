# Laboratório de Segurança: Testes de Força Bruta com Kali Linux e Medusa (Ambiente Controlado)

> **Aviso Legal e Ético:** Este projeto foi desenvolvido exclusivamente para fins **educacionais e de auditoria de segurança defensiva** em um ambiente de laboratório isolado (rede local *Host-Only* no VirtualBox), utilizando máquinas virtuais intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**). Nunca execute testes de força bruta ou enumeração contra sistemas, redes ou contas sem autorização prévia e formal.

---

## Objetivo do Projeto

Documentar o estudo prático sobre ataques de força bruta (*brute force*) e *password spraying* em serviços comuns (FTP, aplicação Web/DVWA e SMB), compreendendo:

- Como configurar um laboratório isolado com **Kali Linux** e **Metasploitable 2**;
- Como identificar serviços expostos em rede local com **Nmap**;
- Como utilizar o **Medusa** e wordlists simples em testes controlados de autenticação;
- Quais **medidas de mitigação e boas práticas defensivas** impedem ou dificultam esses ataques em ambientes reais.

---

## Arquitetura do Laboratório

| Máquina Virtual | Sistema / Função | Rede (VirtualBox) | IP de Exemplo |
| --- | --- | --- | --- |
| **Atacante (Auditoria)** | Kali Linux (Nmap, Medusa) | *Host-Only Adapter* | `192.168.56.102` |
| **Alvo (Vulnerável)** | Metasploitable 2 (FTP, DVWA, SMB) | *Host-Only Adapter* | `192.168.56.101` |

> *Observação: ajuste os endereços IP conforme a saída do comando `ip a` ou `ifconfig` na sua própria rede Host-Only.*

### Configuração no VirtualBox
1. Crie uma rede exclusiva de hospedeiro (*Host-Only Network*) em **Arquivo → Ferramentas → Gerenciador de Redes**.
2. Nas configurações de rede de **ambas** as VMs (Kali Linux e Metasploitable 2), selecione **Placa em modo exclusivo de hospedeiro (Host-Only Adapter)**.
3. Esse isolamento impede que os pacotes do laboratório acessem a rede externa ou a internet durante os testes.
4. Confirme a conectividade entre as VMs com:
   ```bash
   ping -c 4 192.168.56.101
   ```

---

## Estrutura do Repositório

```text
.
├── README.md
├── wordlists/
│   ├── usuarios.txt          # Lista simples de usuários de teste para o laboratório
│   └── senhas.txt            # Lista simples de senhas fracas comuns
├── docs/
│   └── checklist-mitigacao.md # Guia prático de prevenção e hardening
└── images/
    └── .gitkeep              # Pasta reservada para capturas de tela do seu laboratório
```

---

## Passo a Passo Técnico (Ambiente Controlado)

### 1. Reconhecimento de Serviços (Nmap)
Antes de qualquer teste de autenticação, identifica-se quais serviços e portas estão ativos no alvo dentro da rede isolada:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

- **Porta 21 (FTP):** serviço de transferência de arquivos (`vsftpd`).
- **Porta 80 (HTTP):** servidor web hospedando o **DVWA** (*Damn Vulnerable Web Application*).
- **Portas 139 / 445 (SMB):** compartilhamento de arquivos e recursos em rede (`Samba`).

---

### 2. Cenário A — Força Bruta em FTP

O protocolo FTP tradicional trafega credenciais em **texto claro** e, sem proteção contra tentativas repetidas, fica exposto a ataques automatizados.

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

**Principais parâmetros do Medusa:**
- `-h`: endereço IP do host alvo (no laboratório).
- `-U`: arquivo com lista de usuários (`usuarios.txt`).
- `-P`: arquivo com lista de senhas (`senhas.txt`).
- `-M`: módulo do protocolo a ser testado (`ftp`, `http`, `smbnt`).
- `-t`: número de threads simultâneas (mantido baixo no lab para estabilidade).

**Validação no laboratório:**
```bash
ftp 192.168.56.101
```
*(No Metasploitable 2, as credenciais padrão são conhecidas para fins de estudo, demonstrando o risco de manter contas padrão e serviços legados ativos.)*

---

### 3. Cenário B — Automação em Formulário Web (DVWA)

O **DVWA** permite testar falhas de autenticação web em diferentes níveis de segurança (*Low*, *Medium*, *High*).

- Em nível **Low**, não há limite de tentativas (*rate limiting*), bloqueio temporário nem proteção robusta contra automação (como tokens anti-CSRF ou CAPTCHA).
- Para automação de testes de formulário HTTP no módulo `web-form` do Medusa, define-se o caminho da página de login, os campos do formulário e uma string indicativa de falha de autenticação.

Exemplo de estrutura de comando para estudo (ajuste conforme o caminho e o token exibido no seu ambiente DVWA):

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt \
  -M web-form -m FORM:"dvwa/login.php" -m DENY-SIGNAL:"Login failed"
```

> **Lição aprendida:** Ao elevar a dificuldade no DVWA para *High*, o uso de **tokens anti-CSRF** por requisição e atrasos/validações dificulta drasticamente scripts simples de força bruta.

---

### 4. Cenário C — Password Spraying em SMB e Enumeração

No *password spraying*, em vez de testar milhares de senhas em uma única conta (o que costuma bloquear a conta rapidamente), testa-se **uma única senha comum** contra **vários usuários**.

Enumeração prévia de usuários no ambiente de laboratório (ex.: via `enum4linux`):
```bash
enum4linux -U 192.168.56.101
```

Teste de *password spraying* com o módulo SMB do Medusa (`-p` usa uma única senha por execução):
```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -p password -M smbnt -t 2
```

**Validação controlada:**
```bash
smbclient -L //192.168.56.101 -U msfadmin
```

---

## Medidas de Mitigação e Prevenção

A parte mais importante da auditoria de segurança é transformar os achados em defesas concretas. Abaixo estão as principais recomendações por serviço:

| Serviço / Vetor | Risco Identificado | Recomendação de Mitigação |
| --- | --- | --- |
| **Geral (Autenticação)** | Senhas fracas ou reutilizadas | Política de senhas fortes (mín. 12–16 caracteres), uso de gerenciador de senhas e **MFA (autenticação multifator)**. |
| **FTP (porta 21)** | Credenciais em texto claro e tentativas ilimitadas | Substituir FTP por **SFTP** ou **FTPS**; desabilitar login anônimo; restringir por firewall e aplicar **Fail2ban**. |
| **Web / DVWA (porta 80)** | Ausência de *rate limiting* e proteção contra bots | Implementar **rate limiting**, bloqueio progressivo por IP/conta, **tokens anti-CSRF**, CAPTCHA após falhas e headers/cookies seguros (`HttpOnly`, `Secure`). |
| **SMB (portas 139/445)** | Enumeração de usuários e *password spraying* | Desabilitar SMBv1 e sessões nulas; exigir **SMB Signing**; nunca expor portas 139/445 à internet; ativar política de bloqueio de conta e monitoramento de logs (**SIEM**). |
| **Monitoramento** | Falta de visibilidade sobre tentativas falhas | Centralizar logs de autenticação, criar alertas para múltiplas falhas seguidas (mesmo IP ou várias contas em curto intervalo). |

Consulte também o arquivo [`docs/checklist-mitigacao.md`](docs/checklist-mitigacao.md) para um resumo rápido de verificação.

---

## Principais Aprendizados

- A importância de **isolar completamente** o ambiente de estudo com rede *Host-Only* no VirtualBox antes de executar qualquer ferramenta de auditoria.
- Como **senhas padrão e previsíveis** continuam sendo um dos vetores mais fáceis de explorar em FTP, aplicações web e compartilhamentos SMB.
- A diferença prática entre **força bruta tradicional** (várias senhas para um usuário) e **password spraying** (uma senha comum para vários usuários).
- Como defesas em camadas (**MFA + rate limiting + monitoramento de logs + desativação de protocolos legados**) tornam ataques automatizados muito mais caros e detectáveis.

---

## Referências

- [Kali Linux — Documentação Oficial](https://www.kali.org/docs/)
- [Medusa — Parallel Network Login Auditor](https://github.com/jmk-foofus/medusa)
- [Nmap — Manual Oficial](https://nmap.org/docs.html)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
