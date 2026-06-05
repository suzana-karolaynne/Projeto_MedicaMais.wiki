# API 05 — Teste de Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste de API — Particionamento e Valor Limite
**Endpoint:** `GET /relatorios/semanal`
**Foco da Validação:** Regra de negócio que categoriza o período de extração de dados em três partições lógicas na API: 0 dias (diário), 1 a 7 dias (semanal válido) e 8 ou mais dias (excede o limite).

### Partições Mapeadas
| ID | Partição Testada | Regra de Negócio | Datas de Exemplo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CT01** | 0 dias | `dataInicio` igual a `dataFim` | `2026-06-01` a `2026-06-01` | `200 — OK` |
| **CT02** | 1 a 7 dias | Diferença ≤ 7 dias | `2026-05-25` a `2026-06-01` | `200 — OK` |
| **CT03** | 8 ou mais dias | Diferença > 7 dias | `2026-05-20` a `2026-06-01` | `400 — Bad Request` |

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
  * **200 OK:** Retorna o objeto com as `"metricas"` do período solicitado.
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
* **Data de execução:** 05/06/2026

### Evidências

**CT01 e CT02 — Dentro dos Limites Permitidos (0 a 7 dias)**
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

**CT03 — Excedendo o Limite (8 ou mais dias)**
* **Resultado obtido:** `400 Bad Request` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "mensagem": "O período selecionado excede o limite máximo de 7 dias."
}
```

**Conclusão:** A técnica de Particionamento de Equivalência confirmou que a API está protegida contra extrações massivas, processando requisições no mesmo dia ou dentro da semana, e bloqueando períodos inválidos.