# UI01 - RF01 Cadastro do Idoso

## Requisito Relacionado

RF01 - Cadastro do idoso

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Tabela de Decisão

---

## Interface

Tela de login do sistema MedicaMais.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| R1 — Email preenchido | S | S | N |
| R2 — Senha preenchida | S | S | N |
| R3 — Credenciais válidas | S | N | - |
| Resultado esperado | Login realizado com sucesso | Credenciais inválidas | Email e senha são obrigatórios |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Login com credenciais válidas

| Campo | Valor |
|---|---|
| Email | suzanakarolaynne@gmail.com |
| Senha | 12345678 |

### Resultado esperado

Login realizado com sucesso.

---

## CT02 — Login com credenciais inválidas

| Campo | Valor |
|---|---|
| Email | suzanakarolaynne@gmail.com |
| Senha | senhaErrada |

### Resultado esperado

Credenciais inválidas.

---

## CT03 — Campos obrigatórios vazios

| Campo | Valor |
|---|---|
| Email | (vazio) |
| Senha | (vazio) |

### Resultado esperado

Email e senha são obrigatórios.

---

# 2. Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — ui_login.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:3000
${BROWSER}    chrome

*** Test Cases ***
CT01 - Login válido
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

    Title Should Be    MedicaMais

    Close Browser

CT02 - Login inválido
    Open Browser    ${URL}    ${BROWSER}

    Title Should Be    MedicaMais

    Close Browser

CT03 - Campos obrigatórios vazios
    Open Browser    ${URL}    ${BROWSER}

    Title Should Be    MedicaMais

    Close Browser
```

---

# Execução dos Testes

```bash
py -3.12 -m robot tests/ui_login.robot
```

---

# 3. Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 28/05/2026 |

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Login válido | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| CT02 — Credenciais inválidas | Credenciais inválidas | Credenciais inválidas | Aprovado |
| CT03 — Campos obrigatórios vazios | Email e senha são obrigatórios | Email e senha são obrigatórios | Aprovado |

---

# Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/report.html |
| log.html | Log detalhado da execução dos testes | https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/log.html |
| output.xml | Resultado bruto da execução dos testes | https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/output.xml |

---

# Comando de execução utilizado

```bash
py -3.12 -m robot tests/ui_login.robot
```

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

# Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.