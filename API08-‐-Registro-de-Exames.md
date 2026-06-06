# API08 - Registro de Exames

## Objetivo do teste

Validar o endpoint responsável pelo registro de exames.

## Endpoint testado

POST http://localhost:3000/exames

## Técnica de modelagem utilizada

Tabela de Decisão.

## Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| Todos os campos preenchidos | S | N | S |
| Data válida | S | S | N |
| Cadastro realizado | S | N | N |
| Mensagem de erro | N | S | S |

Legenda:
- Regra 1: Dados válidos
- Regra 2: Campo obrigatório ausente
- Regra 3: Data inválida

## Casos de Teste

| Caso | Regra | Resultado Esperado |
|---|---|---|
| CT01 | R1 | Exame registrado com sucesso |
| CT02 | R2 | Campo obrigatório ausente |
| CT03 | R3 | Data inválida |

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

### CT02 - Campo obrigatório ausente

#### Body

```json
{
  "dataExame": "2026-05-31",
  "resultado": "Normal"
}
```

Resultado esperado:

Campo obrigatório ausente.

---

### CT03 - Data inválida

#### Body

```json
{
  "nomeExame": "Hemograma",
  "dataExame": "2026-99-99",
  "resultado": "Normal"
}
```

Resultado esperado:

Data inválida.

---

## Resultado

### CT01

201 Created

Exame registrado com sucesso

Status: APROVADO

---

## Evidências

<img width="1185" height="820" alt="ct01-api-exame-valido" src="https://github.com/user-attachments/assets/e21888b2-a1d0-42df-b55f-0cca61d06ecc" />