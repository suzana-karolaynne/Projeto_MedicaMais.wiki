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
| P2 | Campos obrigatórios vazios | Um ou mais campos obrigatórios não preenchidos | Todos os campos são obrigatórios |
| P3 | Dose inválida | Dose menor ou igual a zero | Dose inválida |

---

## Caso de Teste 01 — Cadastro válido de medicamento

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dose": 20,
  "unidade": "gotas",
  "horario": "08:00"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});

pm.test("Medicamento deve retornar com a unidade correta", function () {
    var json = pm.response.json();
    pm.expect(json.medicamento.unidade).to.eql("gotas");
});
```

---

## Caso de Teste 02 — Campos obrigatórios vazios

### Body (Request)

```json
{
  "nome": "",
  "dose": 20,
  "unidade": "gotas",
  "horario": ""
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Todos os campos são obrigatórios");
});
```

---

## Caso de Teste 03 — Dose inválida

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dose": 0,
  "unidade": "gotas",
  "horario": "08:00"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de dose", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dose inválida");
});
```

---

# 2. Documentação do Endpoint

## Endpoint

POST /medicamentos

---

## Descrição

Endpoint responsável pelo cadastro de medicamentos utilizados no cuidado do idoso.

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
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});

pm.test("Medicamento deve retornar com a unidade correta", function () {
    var json = pm.response.json();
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

4. Selecionar Body > raw > JSON.

5. Inserir o Body em formato JSON.

6. Inserir os scripts na aba Scripts > Post-response.

7. Executar a requisição clicando em Send.

8. Validar os resultados na aba Test Results.

---

# 4. Relatório de Execução

## Endpoint testado

```txt
POST /medicamentos
```

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:3000 |

---

## CT01 — Cadastro válido de medicamento

Resultado esperado: 201 — Medicamento cadastrado com sucesso  
Resultado obtido: 201 — Medicamento cadastrado com sucesso  
Status: Aprovado

### Evidência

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

## CT02 — Campos obrigatórios vazios

Resultado esperado: 400 — Todos os campos são obrigatórios  
Resultado obtido: 400 — Todos os campos são obrigatórios  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Todos os campos são obrigatórios"
}
```

---

## CT03 — Dose inválida

Resultado esperado: 400 — Dose inválida  
Resultado obtido: 400 — Dose inválida  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Dose inválida"
}
```

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de cadastro de medicamentos, sem divergências entre resultado esperado e resultado obtido.