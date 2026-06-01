# API04 - RF04 Agenda de Consultas

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `POST /agenda`  
**Foco da Validação:** Campo `data` (Não permitir agendamentos retroativos).

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Data Retroativa | Consulta agendada no passado (ex: 01/01/2020) | 400 — Data inválida |
| P2 | Data Futura Válida | Consulta agendada para data posterior (ex: 15/12/2026) | 201 — Consulta agendada |

## 2. Documentação da API — Agenda
* **Endpoint:** `POST /agenda`
* **Descrição:** Registra o agendamento de novas consultas médicas para o idoso.
* **Headers:** `Content-Type: application/json`
* **Corpo da Requisição (Body):**
```json
{
  "especialidade": "string",
  "medico": "string",
  "data": "DD/MM/YYYY",
  "hora": "HH:MM"
}