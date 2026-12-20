# Estudo Prático e Mitigação de Ataques de Força Bruta e Password Spraying

Repositório desenvolvido como entrega do desafio prático de Cibersegurança, focado na arquitetura de laboratório isolado, análise técnica de vetores de ataque baseados em credenciais (FTP, formulários web e SMB), detecção por análise de logs e medidas concretas de defesa (*hardening*).

> **Aviso Ético:** Todo o conteúdo deste repositório tem finalidade estritamente educacional e defensiva. Os arquivos de configuração, exemplos de wordlists e o script de detecção foram elaborados para estudo de segurança em ambientes controlados e isolados.

---

## 1. Arquitetura de Laboratório Isolado (VirtualBox)

Para estudos envolvendo máquinas intencionalmente vulneráveis (como **Metasploitable 2** e **DVWA**) em conjunto com uma máquina de análise (**Kali Linux**), o isolamento de rede é obrigatório para impedir exposição indevida da VM vulnerável à rede local ou à internet.

### Configuração Recomendada
- **Hypervisor:** Oracle VirtualBox
- **Tipo de Rede:** `Host-Only Adapter` (Placa exclusiva de hospedeiro, ex.: `vboxnet0` na sub-rede `192.168.56.0/24`)
- **Isolamento do Alvo:** Manter apenas a interface Host-Only ativa na VM vulnerável (desabilitar adaptadores `NAT` ou `Bridge`).
- **Validação de Conectividade:**
  - Confirmar IPs na mesma faixa via `ip a` nas duas VMs.
  - Validar comunicação interna via `ping` entre Kali e Metasploitable 2.
  - Confirmar que o alvo não possui saída para a internet (`ping 8.8.8.8` sem resposta).

---

## 2. Análise Técnica dos Cenários Estudados

| Cenário | Protocolo / Porta | Mecânica do Vetor | Principal Risco | Defesa Prioritária |
| :--- | :--- | :--- | :--- | :--- |
| **Força Bruta em FTP** | FTP (21/TCP) | Tentativas sequenciais ou paralelas de múltiplas senhas contra contas conhecidas ou padrão. | Credenciais trafegam em texto claro e serviços legados não limitam taxa de tentativas. | Migrar para SFTP/FTPS, desativar contas padrão e aplicar `Fail2Ban`. |
| **Automação em Formulário Web (DVWA)** | HTTP/HTTPS (80/443) | Envio automatizado de requisições de login analisando códigos HTTP, redirecionamentos ou tamanho da resposta. | Ausência de *rate limiting* permite milhares de tentativas em segundos. | *Rate limiting*, atraso progressivo, MFA, CAPTCHA e tokens anti-CSRF. |
| **Enumeração + Password Spraying em SMB** | SMB (139/445) | Identificação prévia de usuários válidos seguida pelo teste de poucas senhas comuns contra várias contas simultaneamente. | Contorna políticas simples de bloqueio de conta (*account lockout*). | Bloquear sessões anônimas, desativar SMBv1, exigir *SMB Signing* e monitorar logs. |

### 2.1 FTP (File Transfer Protocol)
O protocolo FTP tradicional foi projetado sem criptografia nativa. Em ambientes desatualizados ou mal configurados, a combinação de credenciais padrão, ausência de bloqueio por tentativas falhas e transmissão em texto claro torna o serviço um alvo recorrente.

### 2.2 Formulários Web (DVWA)
No *Damn Vulnerable Web Application* (DVWA), o módulo de *Brute Force* ilustra como a falta de controles no lado do servidor expõe telas de autenticação:
- **Nível Low:** Não há limite de tentativas, atraso de resposta nem validação de token por requisição.
- **Nível Medium:** Introduz um pequeno atraso (`sleep`) em falhas, reduzindo a velocidade mas sem bloquear a origem.
- **Nível High:** Adiciona tokens anti-CSRF por requisição, exigindo controle de estado, embora o ideal em produção combine **MFA + Rate Limiting + monitoramento de anomalias**.

### 2.3 SMB e Password Spraying
Diferente da força bruta tradicional (muitas senhas em um único usuário), o **Password Spraying** testa uma única senha muito comum (ex.: padrões corporativos ou senhas fracas) em dezenas ou centenas de contas. Como cada conta registra apenas 1 ou 2 falhas, o bloqueio automático por usuário não é disparado. Por isso, a defesa eficaz depende de:
1. Impedir a enumeração anônima de usuários;
2. Bloquear senhas conhecidamente fracas/vazadas já no cadastro;
3. Detectar correlação de falhas por IP de origem em múltiplas contas distintas.

---

## 3. Estrutura do Repositório

```text
.
├── README.md                           # Documentação completa do estudo e mitigações
├── configs/
│   ├── fail2ban-jail.local             # Exemplo de configuração defensiva do Fail2Ban (FTP/SSH)
│   └── smb-hardening.conf              # Parâmetros recomendados de endurecimento para Samba (SMB)
├── logs/
│   └── auth_simulado.log               # Log sintético de autenticação para testar detecção defensiva
├── scripts/
│   └── analisador_logs_defensivo.py    # Script em Python para detectar padrões de força bruta e spraying
├── wordlists/
│   ├── usuarios-exemplo.txt            # Lista educativa de contas padrão que devem ser desativadas/monitoradas
│   └── senhas-fracas-exemplo.txt       # Lista educativa de senhas fracas que devem ser barradas por política
└── images/                             # Pasta opcional para capturas de tela do laboratório
```

---

## 4. Detecção Defensiva na Prática (Script de Análise de Logs)

Para exercitar o lado de **Blue Team (Defesa)**, este repositório inclui o script `scripts/analisador_logs_defensivo.py`, que analisa registros de autenticação (`logs/auth_simulado.log`) e gera alertas automáticos para dois comportamentos distintos:

1. **Alerta de Força Bruta:** Mesmo IP acumulando múltiplas falhas contra um mesmo usuário.
2. **Alerta de Password Spraying:** Mesmo IP gerando falhas distribuídas em vários usuários diferentes.

### Como executar localmente
```bash
python3 scripts/analisador_logs_defensivo.py
```

---

## 5. Recomendações Consolidadas de Mitigação

- **Gestão de Credenciais:** Exigir senhas longas (*passphrases*), bloquear listas de senhas vazadas/comuns e remover ou desabilitar contas padrão de instalação.
- **Autenticação Multifator (MFA):** Aplicar MFA em todos os acessos administrativos, VPNs e aplicações web críticas.
- **Defesa em Profundidade na Rede:** Segmentar serviços internos (nunca expor SMB ou FTP diretamente à internet) e substituir protocolos em texto claro por equivalentes cifrados (SFTP/SSH, HTTPS com TLS atualizado).
- **Monitoramento Contínuo:** Centralizar logs de autenticação (SIEM) e configurar alertas comportamentais tanto por volume por conta quanto por dispersão de usuários por IP.

---

## 6. Reflexões e Aprendizados

O estudo desses cenários evidencia que vulnerabilidades de autenticação raramente resultam de uma única falha isolada — normalmente combinam **configurações padrão permissivas**, **senhas previsíveis** e **ausência de visibilidade nos logs**. Aplicar medidas simples de *hardening* (como `Fail2Ban`, desabilitação de sessões anônimas no SMB e *rate limiting* em aplicações web), somadas à detecção ativa de padrões de *password spraying*, eleva drasticamente o custo e a dificuldade de qualquer tentativa de acesso indevido.
