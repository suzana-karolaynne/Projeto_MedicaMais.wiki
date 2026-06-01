# UI04 - RF04 Agenda de Consultas

## 1. Modelagem de Teste Web — Tabela de Decisão
**Interface:** Tela de Agendamento de Consultas

| Condição / Regra | CT01 | CT02 |
| :--- | :--- | :--- |
| R1 — Campos obrigatórios preenchidos | Sim | Sim |
| R2 — Data da consulta no futuro | Sim | Não |
| **Resultado esperado** | Consulta agendada | Data inválida |

### Casos de Teste Derivados da Tabela de Decisão
**CT01 — Validação de Dados Corretos (R1 e R2)**
* **Especialidade:** Cardiologia | **Médico:** Dr. João | **Data:** 15/12/2026 | **Hora:** 14:30
* **Resultado esperado:** Mensagem "Consulta agendada".

**CT02 — Validação da Regra R2 (Data no passado)**
* **Especialidade:** Clínico Geral | **Médico:** Dra. Maria | **Data:** 01/01/2020 | **Hora:** 09:00
* **Resultado esperado:** Mensagem "Data inválida".

## 2. Implementação — Robot Framework com SeleniumLibrary
O script completo que implementa a automação deste teste está salvo no repositório do projeto:
👉 [Acessar código-fonte: ui_agenda.robot](../blob/main/tests/ui_agenda.robot)

## 3. Resultados da Execução
### Ambiente de Testes
* **Ferramenta:** Robot Framework | **Biblioteca:** SeleniumLibrary
* **Navegador:** Google Chrome | **Ambiente:** Localhost
* **Data de execução:** 31/05/2026

### Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Data Futura | Consulta agendada | Consulta agendada | **Aprovado** |
| CT02 — Data Passada | Data inválida | Data inválida | **Aprovado** |

### Arquivos de Evidência da Execução
Os relatórios detalhados gerados automaticamente pelo Robot Framework encontram-se na raiz do repositório:
* [Abrir report.html](../blob/main/report.html)
* [Abrir log.html](../blob/main/log.html)
* [Abrir output.xml](../blob/main/output.xml)

**Conclusão:** Os testes automatizados executados apresentaram conformidade com o comportamento esperado da tela de agendamento, sem divergências.