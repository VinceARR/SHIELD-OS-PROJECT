# 02-DERS_MESTRE.md (Especificação de Requisitos e Sistema) - SHIELD OS

---

## 📋 Identificação do Documento
*   **Projeto:** Shield OS (Gestão de Segurança da Informação e Controle de Acessos)
*   **Metodologia:** Método VEM (Viabilização de Escopo Mínimo)
*   **Responsável pela Auditoria:** Maria (Auditora)
*   **Piloto do Método:** Piloto VEM
*   **Proprietário do Projeto (Dono da Rotina):** Vicente

---

## 1. ⚙️ Arquitetura Geral do Sistema
O **Shield OS** será construído como uma aplicação SPA (Single Page Application) responsiva, estruturada em HTML5, CSS3 moderno (Custom Properties, Flexbox/Grid) e JavaScript ES6+. 

### 💾 Modelo de Dados e Persistência (IndexedDB)
Toda a persistência local será gerenciada usando **IndexedDB** diretamente ou através de um wrapper leve (como **Dexie.js** ou **localForage**). 
O banco local conterá os seguintes stores/tabelas estruturadas:
*   `users`: ID, Nome, Usuário, Email, Papel (role), Status, Data Criação.
*   `scan_results`: ID, Timestamp, PortasAbertas (lista de objetos com porta, protocolo, serviço), VulnerabilidadesIdentificadas, StatusGeral.
*   `incident_logs`: ID, Titulo, Tipo, Criticidade (Baixa, Média, Alta, Crítica), Descrição, Status (Aberto, Em Contenção, Resolvido), LogsAssociados, PlaybookContencao, DataRegistro.

---

## 2. 📋 Especificação Funcional por Módulo

### 🔑 Módulo 1: Gestão de Identidade e Acesso (IAM)
*   **Requisito Funcional 1 (RF01 - Cadastro de Usuários):** Permitir a criação, edição e exclusão lógica de usuários com definição de permissões via papéis:
    *   *Administrador:* Acesso total às configurações e incidentes.
    *   *Auditor:* Visualização de logs e varreduras de vulnerabilidades.
    *   *Operador:* Registro de incidentes e playbooks.
*   **Requisito Funcional 2 (RF02 - Auditoria de Acesso):** Exibir um painel comparativo das políticas locais cadastradas versus o estado atual dos usuários, sinalizando desvios de privilégio (ex: contas inativas com privilégios de administrador).

### 🔍 Módulo 2: Auditoria e Varredura de Vulnerabilidades
*   **Requisito Funcional 3 (RF03 - Varredura de Portas Locais):** Prover uma interface para iniciar uma auditoria local. Na falta de binários nativos no navegador, o sistema simulará a leitura de saídas de comandos como `netstat -tuln` ou `ss` importadas pelo usuário, ou executará uma varredura mockada baseada em serviços padrão de rede para análise de riscos.
*   **Requisito Funcional 4 (RF04 - Parser de Logs):** Permitir o upload/colagem de arquivos de texto de logs (Ex: auth.log, syslog, logs de servidores web) e realizar um parser regex básico para identificar acessos suspeitos, erros de autenticação consecutivos ou anomalias, exibindo-os de forma estatística no dashboard.

### 🚨 Módulo 3: Resposta a Incidentes Cibernéticos
*   **Requisito Funcional 5 (RF05 - Registro de Incidentes):** Permitir que operadores insiram detalhes de novos incidentes detectados de forma estruturada.
*   **Requisito Funcional 6 (RF06 - Playbooks de Contenção):** Associar a cada tipo de incidente um conjunto de passos guiados (playbook) de resposta a incidentes. 
    *   *Exemplo para Ransomware/Malware:* Isolamento de rede local, coleta de hash do arquivo, encerramento de processos suspeitos.

---

## 🎨 3. UI/UX e Fluxos de Navegação
A interface adotará uma estética premium **Cyberpunk/Sleek Dark Mode**, utilizando paletas de cores escuras de fundo (ex: `#0F172A`, `#1E293B`) contrastadas com cores vibrantes para sinalização de status (Verde Neon para normal/seguro, Amarelo/Laranja para alertas, Vermelho Neon para incidentes críticos).

### Estrutura de Telas:
1.  **Dashboard Principal (Central de Controle):** Gráficos rápidos de incidentes por status, status da última auditoria de vulnerabilidades e últimas atividades de IAM.
2.  **Painel IAM:** Tabela de gestão de usuários, botões de ação (Criar, Editar, Revogar) e relatório de privilégios.
3.  **Audit Center:** Área de importação/análise de logs e simulação de varredura de portas com pontuação de risco.
4.  **Incident Room:** Listagem de incidentes com cards interativos e visualização detalhada do playbook de contenção selecionado.

---

## 📐 4. Critérios de Homologação (Assinatura Maria)
*   **Critério 1:** Armazenamento completo dos registros simulados localmente, persistindo após reload completo da página (`F5`).
*   **Critério 2:** O parser de logs deve extrair corretamente pelo menos um padrão de erro (Ex: "Failed password" ou "Connection closed") a partir de um log simulado colado pelo usuário.
*   **Critério 3:** A alteração de privilégios no módulo de IAM deve refletir imediatamente na política de visualização simulada do usuário ativo no painel.
