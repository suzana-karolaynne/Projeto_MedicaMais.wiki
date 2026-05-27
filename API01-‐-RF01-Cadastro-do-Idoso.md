# API01 - RF01 Cadastro do Idoso

## Requisito Relacionado

RF01 - Cadastro do idoso

---

# 1. Modelagem do Teste de API

## Técnica de Teste

Particionamento de Equivalência

---

## Endpoint

POST /login

---

## Objetivo

Validar o comportamento do endpoint responsável pela autenticação do responsável/cuidador no sistema MedicaMais.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Credenciais válidas | Email e senha corretos | Login realizado com sucesso |
| P2 | Credenciais inválidas | Senha incorreta | Credenciais inválidas |
| P3 | Campos obrigatórios vazios | Email ou senha não preenchidos | Email e senha são obrigatórios |

---

## Casos de Teste

### CT01 — Credenciais válidas

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "12345678"
}
```

Resultado esperado:

```json
{
  "mensagem": "Login realizado com sucesso"
}
```

---

### CT02 — Credenciais inválidas

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "senhaErrada"
}
```

Resultado esperado:

```json
{
  "mensagem": "Credenciais inválidas"
}
```

---

### CT03 — Campos vazios

```json
{
  "email": "",
  "senha": ""
}
```

Resultado esperado:

```json
{
  "mensagem": "Email e senha são obrigatórios"
}
```

---

# 2. Documentação do Endpoint

## Endpoint

POST /login

---

## Descrição

Endpoint responsável pela autenticação de usuários no sistema MedicaMais.

---

## Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

## Body da Requisição

```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Sucesso

```json
{
  "mensagem": "Login realizado com sucesso"
}
```

---

### 400 — Campos obrigatórios

```json
{
  "mensagem": "Email e senha são obrigatórios"
}
```

---

### 401 — Credenciais inválidas

```json
{
  "mensagem": "Credenciais inválidas"
}
```

---

# 3. Implementação do Teste no Postman

## Endpoint testado

```txt
POST http://localhost:3000/login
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
  "email": "suzanakarolaynne@gmail.com",
  "senha": "12345678"
}
```

---

## Scripts Postman (Post-response)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    const json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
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
http://localhost:3000/login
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
| CT01 | Login realizado com sucesso | Login realizado com sucesso | Aprovado |

---

## Test Results

- ✔ Status code deve ser 200
- ✔ Mensagem de sucesso

---

## Evidência da Resposta

```json
{
  "mensagem": "Login realizado com sucesso"
}
```

---

## Conclusão

O endpoint apresentou comportamento conforme o esperado durante a execução do teste de autenticação.