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

## Caso de Teste 01 — Login com credenciais válidas

### Body (Request)

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "12345678"
}
```

### Resultado esperado

```json
{
  "mensagem": "Login realizado com sucesso"
}
```

---

## Caso de Teste 02 — Credenciais inválidas

### Body (Request)

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "senhaErrada"
}
```

### Resultado esperado

```json
{
  "mensagem": "Credenciais inválidas"
}
```

---

## Caso de Teste 03 — Campos obrigatórios vazios

### Body (Request)

```json
{
  "email": "",
  "senha": ""
}
```

### Resultado esperado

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

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Login realizado com sucesso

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

## Configuração da requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

## Autenticação

Não aplicável.

---

## Caso de Teste 01 — Login com credenciais válidas

### Body (Request)

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "12345678"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
```

---

## Caso de Teste 02 — Credenciais inválidas

### Body (Request)

```json
{
  "email": "suzanakarolaynne@gmail.com",
  "senha": "senhaErrada"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de login", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

## Caso de Teste 03 — Campos obrigatórios vazios

### Body (Request)

```json
{
  "email": "",
  "senha": ""
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email e senha são obrigatórios");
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

4. Selecionar Body > raw > JSON.

5. Inserir o Body correspondente ao caso de teste.

6. Inserir os scripts na aba Scripts > Post-response.

7. Executar a requisição clicando em Send.

8. Validar os resultados na aba Test Results.

---

# 4. Relatório de Execução

## Endpoint testado

```txt
POST /login
```

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:3000 |

---

## CT01 — Login com credenciais válidas

Resultado esperado: 200 — Login realizado com sucesso  
Resultado obtido: 200 — Login realizado com sucesso  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Login realizado com sucesso"
}
```

---

## CT02 — Credenciais inválidas

Resultado esperado: 401 — Credenciais inválidas  
Resultado obtido: 401 — Credenciais inválidas  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Credenciais inválidas"
}
```

---

## CT03 — Campos obrigatórios vazios

Resultado esperado: 400 — Email e senha são obrigatórios  
Resultado obtido: 400 — Email e senha são obrigatórios  
Status: Aprovado

### Evidência

```json
{
  "mensagem": "Email e senha são obrigatórios"
}
```

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de login, sem divergências entre resultado esperado e resultado obtido.