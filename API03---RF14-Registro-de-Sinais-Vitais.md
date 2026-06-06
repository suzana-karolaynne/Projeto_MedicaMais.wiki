# API03 - RF14 Registro de Sinais Vitais

**Requisito Relacionado:** RF14 - Registro de sinais vitais

---

## 1. Modelagem do Teste de API

* **Técnica de Teste:** Particionamento de Equivalência
* **Endpoint:** `POST /sinais-vitais`
* **Objetivo:** Validar o comportamento do endpoint responsável pelo registro da temperatura corporal, impedindo o envio de dados que fujam dos limites operacionais fisiológicos aceitáveis (35.0°C a 42.0°C).

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
| --- | --- | --- | --- |
| **P1** | Temperatura Insuficiente | Valor abaixo do mínimo estável (ex: 34.0) | Temperatura inválida |
| **P2** | Temperatura Válida | Valor dentro da faixa normal (ex: 36.5) | Salvo com sucesso |
| **P3** | Temperatura Excessiva | Valor acima do máximo tolerável (ex: 45.0) | Temperatura inválida |

### Casos de Teste

#### Caso de Teste 01 — Temperatura Insuficiente

**Body (Request)**

```json
{
  "pressao": "120x80",
  "temperatura": 34.0,
  "frequencia": 75,
  "saturacao": 99
}

```

**Resultado Esperado**

```json
{
  "mensagem": "Temperatura inválida"
}

```

#### Caso de Teste 02 — Temperatura Válida

**Body (Request)**

```json
{
  "pressao": "120x80",
  "temperatura": 36.5,
  "frequencia": 75,
  "saturacao": 99
}

```

**Resultado Esperado**

```json
{
  "mensagem": "Salvo com sucesso"
}

```

#### Caso de Teste 03 — Temperatura Excessiva

**Body (Request)**

```json
{
  "pressao": "120x80",
  "temperatura": 45.0,
  "frequencia": 75,
  "saturacao": 99
}

```

**Resultado Esperado**

```json
{
  "mensagem": "Temperatura inválida"
}

```

---

## 2. Documentação do Endpoint

* **Endpoint:** `POST /sinais-vitais`
* **Descrição:** Endpoint responsável por registrar os dados fisiológicos diários aferidos do paciente idoso.

### Requisição

**Headers**

| Key | Value |
| --- | --- |
| Content-Type | application/json |

**Body**

```json
{
  "pressao": "string",
  "temperatura": "number",
  "frequencia": "number",
  "saturacao": "number"
}

```

### Respostas

**201 — Salvo com sucesso**

```json
{
  "mensagem": "Salvo com sucesso"
}

```

**400 — Temperatura inválida**

```json
{
  "mensagem": "Temperatura inválida"
}

```

---

## 3. Implementação do Teste no Postman

* **Endpoint testado:** `POST http://localhost:3000/sinais-vitais`
* **Autenticação:** Não aplicável.

**Configuração da Requisição (Headers)**

| Key | Value |
| --- | --- |
| Content-Type | application/json |

#### Caso de Teste 02 — Temperatura Válida (Caminho Feliz)

**Body (Request)**

```json
{
  "pressao": "120x80",
  "temperatura": 36.5,
  "frequencia": 75,
  "saturacao": 99
}

```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 201 no cenário válido", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Salvo com sucesso");
});

```

### Procedimento de Execução

1. Iniciar a API local com:
```bash

```



node server.js

```
2. Abrir o Postman.
3. Criar uma requisição **POST** para:
   ```text
http://localhost:3000/sinais-vitais

```

4. Selecionar **Body** > **raw** > **JSON**.
5. Inserir o Body correspondente ao caso de teste.
6. Inserir os scripts na aba **Scripts** > **Post-response** (ou aba *Tests* nas versões anteriores).
7. Executar a requisição clicando em **Send**.
8. Validar os resultados na aba **Test Results**.

---

## 4. Relatório de Execução

* **Endpoint testado:** `POST /sinais-vitais`

### Ambiente de Testes

| Item | Valor |
| --- | --- |
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | `http://localhost:3000` |

### Detalhamento dos Testes

**CT01 — Temperatura Insuficiente (34.0)**

* **Resultado esperado:** 400 — Temperatura inválida
* **Resultado obtido:** 400 — Temperatura inválida
* **Status:** ✅ Aprovado
* **Evidência:**
```json

```



{
"mensagem": "Temperatura inválida"
}

```

**CT02 — Temperatura Válida (36.5)**
* **Resultado esperado:** 201 — Salvo com sucesso
* **Resultado obtido:** 201 — Salvo com sucesso
* **Status:** ✅ Aprovado
* **Evidência:**
  ```json
  {
    "mensagem": "Salvo com sucesso"
  }

```

### Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --- | --- | --- |
| **3** | **3** | **0** |

### Conclusão

> Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de sinais vitais, sem divergências entre o resultado esperado e o resultado obtido.