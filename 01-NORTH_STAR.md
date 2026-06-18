# 01-NORTH_STAR.md (Estrela Guia) - SHIELD OS

---

## 📋 Identificação do Documento
*   **Projeto:** Shield OS (Gestão de Segurança da Informação e Controle de Acessos)
*   **Metodologia:** Método VEM (Viabilização de Escopo Mínimo)
*   **Responsável pela Auditoria:** Maria (Auditora)
*   **Piloto do Método:** Piloto VEM
*   **Proprietário do Projeto (Dono da Rotina):** Vicente

---

## 1. 🎯 Objetivo Central do MVP (Shield OS)
O objetivo principal do **Shield OS** é consolidar um painel (dashboard) offline-first para monitoramento de segurança cibernética local, permitindo o gerenciamento e a auditoria de privilégios de acesso (IAM), a visualização de portas locais ativas e logs de sistema, e o registro estruturado de incidentes de segurança para resposta rápida.

O sistema opera de forma local e offline-first, assegurando que o monitoramento básico e o registro de incidentes permaneçam operacionais mesmo sob severas falhas de rede ou em ambientes isolados.

---

## 2. 🚫 O que o Sistema NÃO FAZ (Limites de Escopo)
*Para garantir a viabilidade técnica e a segurança operacional do MVP, os seguintes itens estão **fora de escopo** nesta versão:*

1.  **Bloqueio Automático de Rede (IPS Ativo):** O sistema não realizará bloqueios automatizados em firewalls corporativos ou roteadores externos. A contenção é tratada em nível de registro e ações recomendadas ao administrador.
2.  **Agentes de Varredura Remota (Remotos/Agentes Distribuidos):** A análise de portas e logs é realizada de maneira local no host onde a aplicação/servidor local está rodando, sem suporte a agentes distribuídos em subredes externas.
3.  **Remediação Automatizada de Malware:** O sistema não executará exclusão de arquivos ou quarentena de processos em nível de sistema operacional (tarefa de antivírus/EDR dedicados).
4.  **Integração com Active Directory / LDAP Corporativos:** O controle de acessos (IAM) será simulado/gerenciado dentro do próprio banco de dados local do Shield OS, sem sincronização externa de credenciais nesta fase.

---

## 3. 📦 Módulos Principais (Adaptados à Rotina)

### 👤 A. Gestão de Identidade e Acesso (IAM)
*   **Propósito:** Controlar credenciais, papéis (roles) e níveis de acesso locais.
*   **Funcionalidades:**
    *   Cadastro local de usuários e atribuição de perfis de acesso (Ex: Administrador, Auditor, Operador).
    *   Painel de auditoria de privilégios concedidos.
    *   Simulação/verificação de conformidade de acessos com base em políticas de menor privilégio.

### 🔍 B. Auditoria e Varredura de Vulnerabilidades
*   **Propósito:** Auditar o estado de segurança do host local e logs relevantes.
*   **Funcionalidades:**
    *   Visualização gráfica de portas de rede locais abertas (serviços ativos locais).
    *   Importação e parsing simplificado de arquivos de log do sistema para identificação de padrões de anomalia (Ex: falhas consecutivas de login).
    *   Checklist de conformidade de segurança e avaliação de riscos de configurações locais.

### 🚨 C. Resposta a Incidentes Cibernéticos
*   **Propósito:** Registrar, classificar e guiar a contenção de incidentes de segurança.
*   **Funcionalidades:**
    *   Abertura de chamados de incidentes com classificação (Ex: Malware, Vazamento de Dados, Phishing, Tentativa de Invasão).
    *   Definição de criticidade e atribuição de planos de ação de contenção imediatos (Playbooks de resposta).
    *   Acompanhamento do ciclo de vida do incidente (Identificado, Contido, Resolvido, Lições Aprendidas).

---

## 💾 4. Diretriz Técnica: Armazenamento Offline-First
A resiliência operacional do Shield OS baseia-se em armazenamento local:

*   **Banco de Dados:** Utilização de **IndexedDB** como armazenamento principal para dados de IAM, logs auditados e registros de incidentes.
*   **Autonomia:** Toda a lógica de análise de logs, políticas de acesso e fluxos de resposta deve funcionar no navegador/ambiente local sem depender de chamadas de rede para APIs de terceiros.
*   **Sincronização Futura:** A estrutura de dados deve prever campos de metadados para futura sincronização assíncrona (timestamps de criação/modificação).
