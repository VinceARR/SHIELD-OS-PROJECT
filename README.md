# Shield OS 🛡️

> **Gestão de Segurança da Informação e Defesa Cibernética Local**

O **Shield OS** é um painel (dashboard) de segurança cibernética local e resiliente, desenvolvido sob a premissa **Offline-First**. O foco da plataforma é fornecer visibilidade de rede, controle de acessos (IAM) e planos de resposta a incidentes críticos, operando diretamente no navegador sem depender de conectividade com a internet.

---

## 📂 Índice de Artefatos da Metodologia VEM

Este repositório segue estritamente a metodologia **VEM (Viabilização de Escopo Mínimo)**. Abaixo estão os documentos conceituais, de requisitos e modelagem que estruturam o projeto:

1.  **[README.md](file:///home/vicente/%C3%81rea%20de%20trabalho/Trabalho%20Faculdade%20Vicente/README.md) (Este Arquivo):** Página central de documentação e guia do ambiente de desenvolvimento do Shield OS.
2.  **[01-NORTH_STAR.md](file:///home/vicente/%C3%81rea%20de%20trabalho/Trabalho%20Faculdade%20Vicente/01-NORTH_STAR.md) (Estrela Guia):** Define o objetivo central do MVP, os limites rígidos do que o sistema *não faz* para proteção de cronograma e a definição dos três módulos principais.
3.  **[02-DERS_MESTRE.md](file:///home/vicente/%C3%81rea%20de%20trabalho/Trabalho%20Faculdade%20Vicente/02-DERS_MESTRE.md) (Especificação de Requisitos):** Mapeia a arquitetura técnica geral, fluxos de navegação na interface (Cyberpunk Dark Mode) e os requisitos funcionais/não-funcionais.
4.  **[SCHEMA.md](file:///home/vicente/%C3%81rea%20de%20trabalho/Trabalho%20Faculdade%20Vicente/SCHEMA.md) (Modelagem de Dados):** Especifica a estrutura detalhada das tabelas locais do IndexedDB (`Users_Privileges`, `Vulnerability_Scans` e `Security_Incidents`), incluindo as chaves de controle offline obrigatórias.

---

## ⚙️ Arquitetura e Funcionamento Offline-First

O Shield OS foi projetado para atuar como uma ferramenta de defesa tática resiliente. Sua arquitetura é baseada nos seguintes pilares:

*   **Autonomia de Rede:** Todos os parsers de logs de segurança, análises de portas e verificação de privilégios rodam localmente no cliente (JavaScript no navegador).
*   **Persistência Resiliente:** Armazenamento seguro de logs e incidentes na base de dados IndexedDB do navegador.
*   **Sincronização Assíncrona:** A modelagem prevê mecanismos que permitem posterior sincronização das ocorrências acumuladas offline assim que a conexão com o servidor de monitoramento for restabelecida.

---

## 🛠️ Ambiente e Configuração

*   **Metodologia de Desenvolvimento:** AI-First Engineering (Método VEM) para desenvolvimento ágil focado na entrega rápida de software estável.
*   **Ambiente de Desenvolvimento:** Construído e orquestrado via **Antigravity IDE**.
*   **Modelos de Inteligência Artificial:** Integração via modelos avançados do Gemini, operando como copiloto ativo no desenho de arquitetura e implementação da aplicação.
