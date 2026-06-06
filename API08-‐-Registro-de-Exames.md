# API08 - Registro de Exames

## Objetivo do teste

Validar o endpoint responsável pelo registro de exames.

## Endpoint testado

POST http://localhost:3000/exames

## Técnica de modelagem utilizada

Tabela de Decisão.

## Tabela de Decisão

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Nome preenchido | S | N | S |
| Data válida | S | S | N |
| Resultado preenchido | S | S | S |
| Cadastro realizado | S | N | N |

Legenda:

S = Sim

N = Não

## Casos de Teste

| Caso | Regra | Resultado Esperado |
|---|---|---|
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

201 Created

Exame registrado com sucesso

Status: APROVADO

---

## Evidências

![alt](url)
<img width="1185" height="820" alt="ct01-api-exame-valido" src="https://github.com/user-attachments/assets/e21888b2-a1d0-42df-b55f-0cca61d06ecc" />
