# 🧪 Projeto de QA — SIA Bot (Sistema Inteligente de Apoio)

Portfólio prático de **Garantia da Qualidade de Software (QA)** aplicado ao **SIA Bot**, assistente técnico desenvolvido em Python para o Telegram com integração via API REST ao banco de dados Supabase.

Este repositório documenta o ciclo completo de testes funcionais (Caixa-Preta) e de integração executados sobre a versão atual da aplicação, incluindo planejamento, casos de teste em BDD/Tabular, evidências reais e reporte formal de defeitos encontrados.

---

## 📊 Resultados do Ciclo de Testes (v1.0)

| Métrica | Quantidade | Percentual |
| :--- | :---: | :---: |
| **Total de Casos Executados** | 5 | 100% |
| **Aprovados (Pass)** | 3 | 60% |
| **Falhos (Fail)** | 2 | 40% |

---

## 📂 Documentação do Projeto

* 📋 **[01 - Plano de Testes](./docs/01-plano-de-testes.md):** Escopo, estratégia, ambiente, massa de dados (`E01` a `E05`) e critérios de aceitação.
* ✅ **[02 - Casos de Teste](./docs/02-casos-de-teste.md):** Cenários escritos em Gherkin (BDD) e matriz tabular de execução.
* 🐞 **[03 - Relatório de Bugs](./docs/03-bug-reports.md):** Detalhamento técnico dos defeitos identificados (`BUG-001` e `BUG-002`) com evidências.

---

## 🛠️ Ferramentas e Técnicas Aplicadas

* **Tipos de Teste:** Funcional (Caixa-Preta), Negativo/Exceção, Integração (API REST/Supabase) e Validação de Interface (Telegram).
* **Documentação:** Markdown, Gherkin (Given/When/Then), Matriz de Rastreabilidade e Bug Report estruturado.
* **Ambiente:** Windows 11, Python 3.12, Telegram Desktop, Supabase PostgreSQL.