# UI04 - RF04 Agenda de Consultas

## Requisito Relacionado

RF04 - Agenda de consultas e compromissos

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Tabela de Decisão

---

## Interface

Tela de Agendamento de Consultas do sistema MedicaMais.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 |
|---|---|---|
| R1 — Especialidade selecionada e dados preenchidos | S | S |
| R2 — Data da consulta no futuro | S | N |
| Resultado esperado | Consulta agendada | Data inválida |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Data Futura Válida

| Campo | Valor |
|---|---|
| Especialidade | Cardiologia |
| Médico | Dr. João |
| Data | 15/12/2026 |
| Hora | 14:30 |

### Resultado esperado

Consulta agendada.

---

## CT02 — Data Retroativa

| Campo | Valor |
|---|---|
| Especialidade | Clínico Geral |
| Médico | Dra. Maria |
| Data | 01/01/2020 |
| Hora | 09:00 |

### Resultado esperado

Data inválida.

---

# 2. Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — ui_agenda.robot

O script completo que implementa a automação deste teste está salvo no repositório do projeto:

https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_agenda.robot

---

# Execução dos Testes

```bash
python -m robot tests/ui_agenda.robot