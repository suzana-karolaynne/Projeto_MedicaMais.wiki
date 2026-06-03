# API 01 — Teste de Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste de API — Análise de Valor Limite (BVA)
**Endpoint:** `GET /relatorios/semanal`
**Foco da Validação:** Regra de negócio que limita a geração do relatório a um período máximo de 7 dias entre a `dataInicio` e a `dataFim`.

### Limites Mapeados (Regra: Máximo de 7 dias)
| Índice | Limite Testado | Período (Exemplo) | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **L1** | Abaixo do Limite (6 dias) | `2026-05-26` a `2026-06-01` | `200 — OK` |
| **L2** | No Limite Exato (7 dias) | `2026-05-25` a `2026-06-01` | `200 — OK` |
| **L3** | Acima do Limite (8 dias) | `2026-05-24` a `2026-06-01` | `400 — Bad Request` |

### Casos de Teste Derivados
| ID | Descrição | Limite | dataInicio | dataFim | Saída Esperada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT01** | Intervalo de 6 dias | L1 | 2026-05-26 | 2026-06-01 | HTTP 200 (JSON com métricas) |
| **CT02** | Intervalo de 7 dias | L2 | 2026-05-25 | 2026-06-01 | HTTP 200 (JSON com métricas) |
| **CT03** | Intervalo de 8 dias | L3 | 2026-05-24 | 2026-06-01 | HTTP 400 (Erro de regra de negócio) |

---

## 2. Documentação da API — Relatório Semanal
* **Descrição:** Extrai as métricas de atividades e sinais vitais processadas. O sistema impõe um limite máximo de 7 dias para a extração a fim de evitar sobrecarga no banco de dados.
* **Headers:** `Content-Type: application/json`
* **Parâmetros da Requisição (Query Params):**
```json
{
  "dataInicio": "YYYY-MM-DD",
  "dataFim": "YYYY-MM-DD"
}
```
* **Respostas Esperadas:**
  * **200 OK:** Retorna o objeto com as `"metricas"` da semana.
  * **400 Bad Request:** Retorna `{"mensagem": "O período selecionado excede o limite máximo de 7 dias."}`

---

## 3. Implementação no Postman
**Link para a Collection exportada:** [📂 Acessar RF12_Collection.json no Repositório](../tests/postman/RF12_Relatorio_Semanal.postman_collection.json) 

**Configuração padrão da requisição:** `GET http://localhost:8080/relatorios/semanal`

**Testes (Postman - Scripts do CT01 e CT02 - Sucesso):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Deve retornar um objeto de relatório", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("metricas");
});
```

**Testes (Postman - Scripts do CT03 - Acima do Limite):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro de limite excedido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("O período selecionado excede o limite máximo de 7 dias.");
});
```

---

## 4. Relatório de Execução de Testes
* **Ambiente:** Local (Node.js) / Postman
* **Base URL:** `http://localhost:8080`
* **Data de execução:** 03/06/2026

### Evidências

**CT01 e CT02 — Dentro do Limite Permitido**
* **Resultado obtido:** `200 OK` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "periodo": "2026-05-25 a 2026-06-01",
  "totalRegistros": 1,
  "metricas": [
    { "id": 125, "crianca": "Maria", "temperatura": 37.1, "batimentos": 85, "data": "2026-05-26" }
  ]
}
```

**CT03 — Excedendo o Limite (8 dias)**
* **Resultado obtido:** `400 Bad Request` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "mensagem": "O período selecionado excede o limite máximo de 7 dias."
}
```

**Conclusão:** A técnica de Análise de Valor Limite confirmou que a API está protegida contra extrações massivas, respeitando rigorosamente a barreira dos 7 dias definida no RF12.