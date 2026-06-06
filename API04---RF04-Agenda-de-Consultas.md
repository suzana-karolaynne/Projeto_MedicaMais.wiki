# API04 - RF04 Agenda de Consultas

## Requisito Relacionado

RF04 - Agenda de consultas e compromissos

---

# 1. Modelagem do Teste de API

## Técnica de Teste

Particionamento de Equivalência

---

## Endpoint

POST /agenda

---

## Objetivo

Validar o comportamento do endpoint responsável pelo agendamento de consultas médicas, impedindo o registro de datas retroativas (no passado).

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Data Retroativa | Consulta agendada no passado (ex: 01/01/2020) | Data inválida |
| P2 | Data Futura Válida | Consulta agendada para data posterior (ex: 15/12/2026) | Consulta agendada |

---

## Caso de Teste 01 — Data Retroativa (Passado)

### Body (Request)

```json
{
  "especialidade": "Clínico Geral",
  "medico": "Dra. Maria",
  "data": "01/01/2020",
  "hora": "09:00"
}
```

### Resultado esperado

```json
{
  "mensagem": "Data inválida"
}
```

---

## Caso de Teste 02 — Data Futura Válida

### Body (Request)

```json
{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}
```

### Resultado esperado

```json
{
  "mensagem": "Consulta agendada"
}
```

---

# 2. Documentação do Endpoint

## Endpoint

POST /agenda

---

## Descrição

Endpoint responsável por registrar o agendamento de novas consultas médicas para o idoso.

---

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

### Body

```json
{
  "especialidade": "string",
  "medico": "string",
  "data": "DD/MM/YYYY",
  "hora": "HH:MM"
}
```

---

## Respostas

### 201 — Consulta agendada

```json
{
  "mensagem": "Consulta agendada"
}
```

---

### 400 — Data inválida

```json
{
  "mensagem": "Data inválida"
}
```

---

# 3. Implementação do Teste no Postman

## Endpoint testado

```txt
POST http://localhost:3000/agenda
```

---

## Configuração da requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

## Autenticação

Não aplicável.

---

## Caso de Teste 02 — Data Futura Válida (Caminho Feliz)

### Body (Request)

```json
{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 201 no cenário válido", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso da agenda", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta agendada");
});
```

---

## Procedimento de Execução

1. Iniciar a API local com:

```bash
node server.js
```

2. Abrir o Postman.
3. Criar uma requisição POST para:

```txt
http://localhost:3000/agenda
```

4. Selecionar Body > raw > JSON.
5. Inserir o Body correspondente ao caso de teste.
6. Inserir os scripts na aba Scripts > Post-response.
7. Executar a requisição clicando em Send.
8. Validar os resultados na aba Test Results.

---

# 4. Relatório de Execução

## Endpoint testado

```txt
POST /agenda
```

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:3000 |

---

## CT01 — Data Retroativa (01/01/2020)

Resultado esperado: 400 — Data inválida  
Resultado obtido: 400 — Data inválida  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Data inválida"
}
```

---

## CT02 — Data Futura Válida (15/12/2026)

Resultado esperado: 201 — Consulta agendada  
Resultado obtido: 201 — Consulta agendada  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Consulta agendada"
}
```

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de agenda, sem divergências entre resultado esperado e resultado obtido.