# SCHEMA.md (Modelagem de Dados Local) - SHIELD OS

---

## 📋 Identificação do Documento
*   **Projeto:** Shield OS (Gestão de Segurança da Informação e Controle de Acessos)
*   **Metodologia:** Método VEM (Viabilização de Escopo Mínimo)
*   **Responsável pela Auditoria:** Maria (Auditora)
*   **Piloto do Método:** Piloto VEM
*   **Proprietário do Projeto (Dono da Rotina):** Vicente

---

## 💾 Diretrizes Gerais de Armazenamento Local
Toda a persistência local do Shield OS é implementada sobre a API **IndexedDB** do navegador (ou abstraída por meio de wrappers como **Dexie.js** ou **localForage**). 
Para garantir a integridade da estratégia **Offline-First**, cada objeto salvo nas tabelas/coleções locais deve conter, obrigatoriamente, os seguintes metadados de controle de sincronização:

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id_local` | String (UUID v4) | Chave primária gerada no cliente/navegador para evitar colisões pós-sincronização. |
| `sincronizado` | Boolean | Sinaliza se o registro atual já foi replicado/sincronizado com um servidor remoto (`true` = sincronizado, `false` = pendente). |
| `ultima_atualizacao` | Timestamp (ISO 8601) | Registro de data/hora da última alteração local do registro para resolução de conflitos (estratégia *Last-Write-Wins*). |

---

## 🛠️ 1. Entidade: `Users_Privileges` (IAM)
Esta coleção gerencia os usuários, suas credenciais locais e perfis de privilégio configurados no sistema.

### Estrutura dos Campos:
*   **Chave Primária:** `id_local` (UUID)
*   **Índices recomendados para busca:** `username` (único), `papel`, `sincronizado`

| Campo | Tipo | Restrições / Validações | Descrição |
| :--- | :--- | :--- | :--- |
| `id_local` | String | PK (UUID v4) | Identificador único local. |
| `username` | String | Obrigatório, Único, min 3 caracteres | Nome de usuário único para login e auditoria. |
| `nome_completo` | String | Obrigatório | Nome completo do usuário. |
| `email` | String | Validação de formato de email | Endereço de correio eletrônico. |
| `papel` | String | `ADMIN`, `AUDITOR`, `OPERADOR` | Perfil de permissão que dita quais telas/ações estão liberadas. |
| `status` | String | `ATIVO`, `INATIVO`, `BLOQUEADO` | Estado atual da conta de acesso. |
| `ultimo_acesso` | Timestamp | Opcional (nulo se nunca acessou) | Data e hora do último login no host local. |
| `sincronizado` | Boolean | Padrão: `false` | Status de sincronia. |
| `ultima_atualizacao` | Timestamp | Padrão: Timestamp atual | Momento de criação ou última modificação. |

### Exemplo de JSON:
```json
{
  "id_local": "d3b07384-d113-4a15-a7b5-829d4948a435",
  "username": "vicente.admin",
  "nome_completo": "Vicente Silva",
  "email": "vicente@shieldos.local",
  "papel": "ADMIN",
  "status": "ATIVO",
  "ultimo_acesso": "2026-06-18T12:05:00-03:00",
  "sincronizado": false,
  "ultima_atualizacao": "2026-06-18T12:09:22-03:00"
}
```

---

## 🔍 2. Entidade: `Vulnerability_Scans` (Auditoria e Varredura)
Armazena o histórico e o resultado de varreduras locais de portas abertas e serviços suspeitos identificados no host.

### Estrutura dos Campos:
*   **Chave Primária:** `id_local` (UUID)
*   **Índices recomendados para busca:** `data_execucao`, `status_geral`, `sincronizado`

| Campo | Tipo | Restrições / Validações | Descrição |
| :--- | :--- | :--- | :--- |
| `id_local` | String | PK (UUID v4) | Identificador único local. |
| `data_execucao` | Timestamp | Obrigatório | Data/hora em que a varredura foi executada ou o log foi importado. |
| `tipo_auditoria` | String | `LOCAL_PORT_SCAN`, `LOG_UPLOAD` | Origem da auditoria (varredura de portas ou parser de log do sistema). |
| `status_geral` | String | `SEGURO`, `ALERTA`, `CRITICO` | Classificação geral do host baseado nos resultados. |
| `portas_abertas` | Array (Objetos) | Opcional | Lista de portas ativas detectadas. Cada objeto contém: `{"porta": 80, "protocolo": "TCP", "servico": "HTTP", "suspeito": false}`. |
| `anomalias_detectadas` | Array (Strings) | Opcional | Lista de mensagens ou assinaturas suspeitas encontradas no parser de logs. |
| `score_risco` | Inteiro | Min 0, Max 100 | Pontuação numérica de risco calculada para o scan (0 = seguro, 100 = vulnerabilidade imediata detectada). |
| `sincronizado` | Boolean | Padrão: `false` | Status de sincronia. |
| `ultima_atualizacao` | Timestamp | Padrão: Timestamp atual | Momento de criação ou alteração do registro. |

### Exemplo de JSON:
```json
{
  "id_local": "5b2f0a1c-7f4c-42b8-9333-d8c7c9bf1f7e",
  "data_execucao": "2026-06-18T11:45:00-03:00",
  "tipo_auditoria": "LOCAL_PORT_SCAN",
  "status_geral": "ALERTA",
  "portas_abertas": [
    { "porta": 22, "protocolo": "TCP", "servico": "SSH", "suspeito": false },
    { "porta": 8080, "protocolo": "TCP", "servico": "HTTP-ALT", "suspeito": true }
  ],
  "anomalias_detectadas": [
    "Serviço na porta 8080 não certificado / desconhecido"
  ],
  "score_risco": 45,
  "sincronizado": false,
  "ultima_atualizacao": "2026-06-18T11:45:30-03:00"
}
```

---

## 🚨 3. Entidade: `Security_Incidents` (Resposta a Incidentes)
Esta tabela registra os incidentes e tentativas de invasão detectados, os payloads nocivos identificados (em caso de parser de logs) e o acompanhamento de contenção.

### Estrutura dos Campos:
*   **Chave Primária:** `id_local` (UUID)
*   **Índices recomendados para busca:** `nivel_criticidade`, `status_incidente`, `sincronizado`

| Campo | Tipo | Restrições / Validações | Descrição |
| :--- | :--- | :--- | :--- |
| `id_local` | String | PK (UUID v4) | Identificador único local. |
| `titulo` | String | Obrigatório | Breve resumo da ocorrência (Ex: "Tentativa de Brute Force SSH"). |
| `tipo_incidente` | String | `BRUTE_FORCE`, `MALWARE`, `UNAUTHORIZED_ACCESS`, `OUTRO` | Categoria do incidente de segurança. |
| `nivel_criticidade` | String | `BAIXA`, `MEDIA`, `ALTA`, `CRITICA` | Gravidade do impacto do incidente. |
| `descricao` | String | Obrigatório | Detalhes do comportamento ou alertas detectados. |
| `payload_bloqueado` | String | Opcional | Trecho de código, payload HTTP ou string anômala capturada nos logs de ataque. |
| `status_incidente` | String | `ABERTO`, `EM_CONTENCAO`, `RESOLVIDO` | Estado do ciclo de vida da resposta a incidentes. |
| `playbook_aplicado` | Array (Strings) | Obrigatório | Passos de contenção e status de execução (Ex: `["Isolamento de host: Concluído", "Revogação de chave SSH: Concluído"]`). |
| `registrado_por` | String (UUID) | Chave estrangeira (`Users_Privileges.id_local`) | Operador ou Admin que realizou ou confirmou o registro do incidente. |
| `sincronizado` | Boolean | Padrão: `false` | Status de sincronia. |
| `ultima_atualizacao` | Timestamp | Padrão: Timestamp atual | Data/hora do último update no status do incidente. |

### Exemplo de JSON:
```json
{
  "id_local": "a901d8e4-53bf-4d83-9b98-382a1768c2aa",
  "titulo": "Múltiplas falhas de autenticação de admin",
  "tipo_incidente": "BRUTE_FORCE",
  "nivel_criticidade": "ALTA",
  "descricao": "Detectados 47 erros de senha na porta local 22 vindos do IP de loopback em menos de 10 segundos.",
  "payload_bloqueado": "ssh_dispatch_run_fatal: Connection from 127.0.0.1 port 54312: message authentication code incorrect",
  "status_incidente": "EM_CONTENCAO",
  "playbook_aplicado": [
    "Identificar IP de origem (Concluído)",
    "Bloquear IP local via regras locais IPTables (Concluído)",
    "Notificar administrador responsável (Pendente)"
  ],
  "registrado_por": "d3b07384-d113-4a15-a7b5-829d4948a435",
  "sincronizado": false,
  "ultima_atualizacao": "2026-06-18T12:08:15-03:00"
}
```

---

## 🛡️ 4. Regras de Integridade e Validação (Auditoria Maria)
1.  **Garantia de Não Nulidade:** Chaves locais (`id_local`) não podem ser criadas vazias ou nulas.
2.  **Imutabilidade do Histórico:** Os registros em `Vulnerability_Scans` não devem permitir edição após salvos, apenas exclusão ou inserção de novos registros históricos para auditorias cronológicas.
3.  **Rastreabilidade:** Todo incidente em `Security_Incidents` deve possuir um `registrado_por` apontando para um ID válido existente em `Users_Privileges`.
