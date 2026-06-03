# API 1 — Teste de Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `GET /relatorios/semanal`
**Foco da Validação:** Parâmetros de data (`dataInicio` e `dataFim`) e retorno de métricas processadas nos últimos 7 dias.

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Período Válido (Com dados) | Parâmetros corretos (ex: 2026-05-25 a 2026-06-01) com registros existentes | `200 — OK` |
| **P2** | Formato de Data Inválido | Data enviada com formato errado (ex: 25/05/2026) | `400 — Formato de data inválido` |
| **P3** | Período Válido (Sem dados) | Parâmetros corretos, mas nenhum sinal vital registrado | `200 — OK` (Lista vazia) |

---

## 2. Documentação da API — Relatório Semanal
* **Descrição:** Extrai as métricas de atividades e sinais vitais do período de 7 dias selecionado.
* **Headers:** `Content-Type: application/json`
* **Parâmetros da Requisição (Query Params):**
```json
{
  "dataInicio": "YYYY-MM-DD",
  "dataFim": "YYYY-MM-DD"
}