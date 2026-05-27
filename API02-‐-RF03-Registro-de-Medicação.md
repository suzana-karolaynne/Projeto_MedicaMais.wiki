# API02 - RF03 Registro de Medicação

## Requisito Relacionado

RF03 - Registro de medicação

---

# 1. Modelagem do Teste de API

## Técnica de Teste

Particionamento de Equivalência

---

## Endpoint

POST /medicamentos

---

## Objetivo

Validar o comportamento do endpoint responsável pelo cadastro de medicamentos no sistema MedicaMais.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Dados válidos | Todos os campos preenchidos corretamente | Medicamento cadastrado com sucesso |
| P2 | Campos obrigatórios vazios | Um ou mais campos obrigatórios não informados | Todos os campos são obrigatórios |
| P3 | Dose inválida | Dose menor ou igual a zero | Dose inválida |

---

## Casos de Teste

### CT01 — Dados válidos

```json
{
  "nome": "Dipirona",
  "dose": 20,
  "unidade": "gotas",
  "horario": "08:00"
}
```

Resultado esperado:

```json
{
  "mensagem": "Medicamento cadastrado com sucesso"
}
```

---

### CT02 — Campos obrigatórios vazios

```json
{
  "nome": "",
  "dose": 20,
  "unidade": "gotas",
  "horario": ""
}
```

Resultado esperado:

```json
{
  "mensagem": "Todos os campos são obrigatórios"
}
```

---

### CT03 — Dose inválida

```json
{
  "nome": "Dipirona",
  "dose": 0,
  "unidade": "gotas",
  "horario": "08:00"
}
```

Resultado esperado:

```json
{
  "mensagem": "Dose inválida"
}
```

---

# 2. Documentação do Endpoint

## Endpoint

POST /medicamentos

---

## Descrição

Endpoint responsável pelo cadastro de medicamentos vinculados ao cuidado do idoso.

---

## Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

## Body da Requisição

```json
{
  "nome": "string",
  "dose": "number",
  "unidade": "string",
  "horario": "HH:mm"
}
```

---

## Respostas

### 201 — Medicamento cadastrado com sucesso

```json
{
  "mensagem": "Medicamento cadastrado com sucesso",
  "medicamento": {
    "nome": "Dipirona",
    "dose": 20,
    "unidade": "gotas",
    "horario": "08:00"
  }
}
```

---

### 400 — Campos obrigatórios

```json
{
  "mensagem": "Todos os campos são obrigatórios"
}
```

---

### 400 — Dose inválida

```json
{
  "mensagem": "Dose inválida"
}
```

---

# 3. Implementação do Teste no Postman

## Endpoint testado

```txt
POST http://localhost:3000/medicamentos
```

---

## Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

## Body utilizado

```json
{
  "nome": "Dipirona",
  "dose": 20,
  "unidade": "gotas",
  "horario": "08:00"
}
```

---

## Scripts Postman (Post-response)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    const json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});

pm.test("Medicamento deve retornar com a unidade correta", function () {
    const json = pm.response.json();
    pm.expect(json.medicamento.unidade).to.eql("gotas");
});
```

---

## Procedimento de Execução

1. Iniciar a API local com:

```bash
npm start
```

2. Abrir o Postman.

3. Criar uma requisição POST para:

```txt
http://localhost:3000/medicamentos
```

4. Inserir o Body em formato JSON.

5. Inserir os scripts na aba Scripts > Post-response.

6. Executar a requisição clicando em Send.

7. Validar os resultados na aba Test Results.

---

# 4. Relatório de Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:3000 |

---

## Resultado da Execução

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 | Medicamento cadastrado com sucesso | Medicamento cadastrado com sucesso | Aprovado |

---

## Test Results

- ✔ Status code deve ser 201
- ✔ Mensagem de sucesso
- ✔ Medicamento deve retornar com a unidade correta

---

## Evidência da Resposta

```json
{
  "mensagem": "Medicamento cadastrado com sucesso",
  "medicamento": {
    "nome": "Dipirona",
    "dose": 20,
    "unidade": "gotas",
    "horario": "08:00"
  }
}
```

---

## Conclusão

O endpoint apresentou comportamento conforme o esperado durante a execução do teste de cadastro de medicamento.