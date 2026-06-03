# Relatório de Execução de Testes — API01 (RF12 Geração de Relatório Semanal)

**Ambiente de testes:**
* **Ferramenta:** Postman
* **Ambiente:** Local (Node.js)
* **Base URL:** `http://localhost:8080`
* **Data de execução:** 03/06/2026

---

## Casos de Teste e Evidências

### CT01 — Período Válido com Dados
* **Resultado esperado:** `200 OK` — Deve retornar as métricas processadas e o período.
* **Resultado obtido:** `200 OK`
* **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "periodo": "2026-05-25 a 2026-06-01",
  "totalRegistros": 1,
  "metricas": [
    {
      "id": 125,
      "crianca": "Maria",
      "temperatura": 37.1,
      "batimentos": 85,
      "data": "2026-05-26"
    }
  ]
}