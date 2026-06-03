# Testes do Yago — API

Esta página apresenta os testes de API realizados na minha parte do projeto MedicaMais.

As funcionalidades testadas foram:

- Vacinas
- Exames

A ferramenta utilizada foi o Postman.

---

## 1. Teste de API — Vacinas

### Endpoint testado

```http
POST http://localhost:3000/vacinas
```

### Objetivo do teste

Verificar se o endpoint de vacinas registra corretamente uma vacina quando os dados são válidos e se retorna erro quando há campos obrigatórios ausentes ou data inválida.

### Técnica de modelagem utilizada

Particionamento de Equivalência.

Essa técnica foi escolhida porque os dados podem ser separados em grupos:

- Dados válidos
- Campos obrigatórios ausentes
- Data inválida

---

### Casos de teste — Vacinas

| Caso de Teste | Situação testada | Resultado esperado |
|---|---|---|
| CT01 | Vacina com dados válidos | Vacina registrada com sucesso |
| CT02 | Campo obrigatório ausente | Todos os campos são obrigatórios |
| CT03 | Data inválida | Data de aplicação inválida |

---

### CT01 — Vacina válida

#### URL

```http
POST http://localhost:3000/vacinas
```

#### Body da requisição

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31",
  "dose": "Primeira dose"
}
```

#### Resultado esperado

```text
201 Created
Vacina registrada com sucesso
```

#### Resultado obtido

O sistema retornou status 201 e a mensagem esperada.

#### Evidência

![Evidência da API de Vacinas](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-api/evidencias/ct01-api-vacina-valida.png)

---

### CT02 — Campo obrigatório ausente

#### URL

```http
POST http://localhost:3000/vacinas
```

#### Body da requisição

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31"
}
```

#### Resultado esperado

```text
400 Bad Request
Todos os campos são obrigatórios
```

---

### CT03 — Data inválida

#### URL

```http
POST http://localhost:3000/vacinas
```

#### Body da requisição

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-99-99",
  "dose": "Primeira dose"
}
```

#### Resultado esperado

```text
400 Bad Request
Data de aplicação inválida
```

---

### Links relacionados — Vacinas

- [Modelagem do teste de API — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/modelagem-vacinas.md)
- [Documentação do endpoint — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/documentacao-endpoint-vacinas.md)
- [Implementação no Postman — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/implementacao-postman-vacinas.md)
- [Relatório de execução — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/relatorio-vacinas.md)

---

## 2. Teste de API — Exames

### Endpoint testado

```http
POST http://localhost:3000/exames
```

### Objetivo do teste

Verificar se o endpoint de exames registra corretamente um exame quando os dados são válidos e se retorna erro quando há campos obrigatórios ausentes ou data inválida.

### Técnica de modelagem utilizada

Tabela de Decisão.

Essa técnica foi escolhida porque o resultado depende da combinação entre várias condições:

- Nome do exame preenchido
- Data preenchida
- Resultado preenchido
- Data válida

---

### Casos de teste — Exames

| Caso de Teste | Situação testada | Resultado esperado |
|---|---|---|
| CT01 | Exame com dados válidos | Exame registrado com sucesso |
| CT02 | Campo obrigatório ausente | Todos os campos são obrigatórios |
| CT03 | Data inválida | Data do exame inválida |

---

### CT01 — Exame válido

#### URL

```http
POST http://localhost:3000/exames
```

#### Body da requisição

```json
{
  "nomeExame": "Hemograma",
  "dataExame": "2026-05-31",
  "resultado": "Normal"
}
```

#### Resultado esperado

```text
201 Created
Exame registrado com sucesso
```

#### Resultado obtido

O sistema retornou status 201 e a mensagem esperada.

#### Evidência

![Evidência da API de Exames](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-api/evidencias/ct01-api-exame-valido.png)

---

### CT02 — Campo obrigatório ausente

#### URL

```http
POST http://localhost:3000/exames
```

#### Body da requisição

```json
{
  "nomeExame": "Hemograma",
  "dataExame": "2026-05-31"
}
```

#### Resultado esperado

```text
400 Bad Request
Todos os campos são obrigatórios
```

---

### CT03 — Data inválida

#### URL

```http
POST http://localhost:3000/exames
```

#### Body da requisição

```json
{
  "nomeExame": "Hemograma",
  "dataExame": "2026-99-99",
  "resultado": "Normal"
}
```

#### Resultado esperado

```text
400 Bad Request
Data do exame inválida
```

---

### Links relacionados — Exames

- [Modelagem do teste de API — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/modelagem-exames.md)
- [Documentação do endpoint — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/documentacao-endpoint-exames.md)
- [Implementação no Postman — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/implementacao-postman-exames.md)
- [Relatório de execução — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/relatorio-exames.md)

---

## Conclusão

Os testes de API validaram os endpoints de Vacinas e Exames, verificando cenários válidos e cenários de erro.

Com isso, foi possível verificar se o sistema responde corretamente quando recebe dados completos, incompletos ou inválidos.