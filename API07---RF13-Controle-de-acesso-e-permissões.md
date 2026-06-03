# API 06 — Teste de Controle de Acesso e Permissões (RF13)

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `DELETE /sinais-vitais/{id}`
**Foco da Validação:** Nível de acesso do usuário (bloqueio de exclusões sensíveis para perfis sem permissão administrativa).

### Partições Mapeadas
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Perfil com Permissão | Token JWT pertence a um Administrador / Cuidador Principal | `200 — OK` |
| **P2** | Perfil sem Permissão | Token JWT pertence a um Cuidador Secundário | `403 — Forbidden` |
| **P3** | Autenticação Ausente | Requisição sem o header *Authorization* | `401 — Unauthorized` |

### Casos de Teste Derivados
| ID | Descrição | Partição | Header Authorization | Saída Esperada |
| :--- | :--- | :--- | :--- | :--- |
| **CT01** | Exclusão como Admin | P1 | `Bearer token_admin` | HTTP 200 (Sucesso) |
| **CT02** | Tentativa como Secundário | P2 | `Bearer token_secundario` | HTTP 403 (Acesso Negado) |
| **CT03** | Tentativa Anônima | P3 | *(Vazio)* | HTTP 401 (Não Autorizado) |

---

## 2. Documentação da API — Controle de Acesso
* **Descrição:** Valida o perfil do usuário logado através do token e executa a exclusão de um registro apenas se possuir os privilégios necessários.
* **Headers:** `Authorization: Bearer <token>`
* **Parâmetros de Rota (Path Variables):**
```json
{
  "id": "number"
}
```
* **Respostas Esperadas:**
  * **200 OK:** `{"mensagem": "Registro excluído com sucesso."}`
  * **403 Forbidden:** `{"erro": "Acesso negado. Perfil sem permissões administrativas."}`
  * **401 Unauthorized:** `{"erro": "Acesso negado. Token não fornecido."}`

---

## 3. Implementação no Postman
**Link para a Collection exportada:** [📂 Acessar RF13_Collection.json no Repositório](../tests/postman/RF13_Controle_Acesso.postman_collection.json)

**Configuração padrão da requisição:** `DELETE http://localhost:8080/sinais-vitais/125`

**Testes (Postman - Scripts do CT01):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de confirmacao", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registro excluído com sucesso.");
});
```

**Testes (Postman - Scripts do CT02):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});
pm.test("Mensagem de erro de permissao", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("Acesso negado. Perfil sem permissões administrativas.");
});
```

**Testes (Postman - Scripts do CT03):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```

---

## 4. Relatório de Execução de Testes
* **Ambiente:** Local (Node.js) / Postman
* **Base URL:** `http://localhost:8080`
* **Data de execução:** 03/06/2026

### Evidências
**CT01 — Exclusão como Admin**
* **Resultado obtido:** `200 OK` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "mensagem": "Registro excluído com sucesso."
}
```

**CT02 — Tentativa como Secundário**
* **Resultado obtido:** `403 Forbidden` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "erro": "Acesso negado. Perfil sem permissões administrativas."
}
```

**CT03 — Tentativa Anônima**
* **Resultado obtido:** `401 Unauthorized` (Status: ✅ Aprovado)
* **Response Body:**
```json
{
  "erro": "Acesso negado. Token não fornecido."
}
```

**Conclusão:** O bloqueio de segurança operou perfeitamente. A API impediu as tentativas de exclusão sem privilégios e validou as credenciais corretas, garantindo o critério do RF13 de restrição de perfil.