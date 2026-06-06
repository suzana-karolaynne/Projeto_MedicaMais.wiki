# Testes de API

Esta página apresenta os testes de API realizados para as funcionalidades de Vacinas e Exames do sistema MedicaMais.

As validações foram executadas utilizando o Postman.

---

# API07 - Registro de Vacinas

## Objetivo do teste

Validar o endpoint responsável pelo registro de vacinas, verificando o tratamento de dados válidos e inválidos.

## Endpoint testado

POST http://localhost:3000/vacinas

## Técnica de modelagem utilizada

Particionamento de Equivalência.

## Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-----------|
| P1 | Dados válidos | Vacina registrada com sucesso |
| P2 | Campo obrigatório ausente | Todos os campos são obrigatórios |
| P3 | Data inválida | Data de aplicação inválida |

## Casos de Teste

| Caso | Partição | Resultado Esperado |
|--------|--------|--------|
| CT01 | P1 | Sucesso |
| CT02 | P2 | Erro de campo obrigatório |
| CT03 | P3 | Erro de data inválida |

---

## Implementação

### CT01 - Vacina válida

#### Body

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31",
  "dose": "Primeira dose"
}
```

#### Testes Postman

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem correta", function () {
    const json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Vacina registrada com sucesso");
});
```

---

### CT02 - Campo obrigatório ausente

#### Body

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31"
}
```

---

### CT03 - Data inválida

#### Body

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-99-99",
  "dose": "Primeira dose"
}
```

---

## Resultado

### CT01

Resultado obtido:

```text
201 Created
Vacina registrada com sucesso
```

Status:

```text
APROVADO
```

---

# API08 - Registro de Exames

## Objetivo do teste

Validar o endpoint responsável pelo registro de exames.

## Endpoint testado

POST http://localhost:3000/exames

## Técnica de modelagem utilizada

Tabela de Decisão.

## Tabela de Decisão

| Condições | R1 | R2 | R3 |
|------------|----|----|----|
| Nome preenchido | S | N | S |
| Data válida | S | S | N |
| Resultado preenchido | S | S | S |
| Cadastro realizado | S | N | N |

Legenda:

S = Sim  
N = Não

## Casos de Teste

| Caso | Regra | Resultado Esperado |
|--------|--------|--------|
| CT01 | R1 | Sucesso |
| CT02 | R2 | Erro |
| CT03 | R3 | Erro |

---

## Implementação

### CT01 - Exame válido

#### Body

```json
{
  "nomeExame": "Hemograma",
  "dataExame": "2026-05-31",
  "resultado": "Normal"
}
```

#### Testes Postman

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem correta", function () {
    const json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Exame registrado com sucesso");
});
```

---

## Resultado

### CT01

Resultado obtido:

```text
201 Created
Exame registrado com sucesso
```

Status:

```text
APROVADO
```