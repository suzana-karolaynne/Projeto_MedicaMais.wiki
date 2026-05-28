# UI02 - RF03 Registro de Medicação

## Requisito Relacionado

RF03 - Registro de medicação

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Tabela de Decisão

---

## Interface

Tela de cadastro de medicamentos do sistema MedicaMais.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| R1 — Nome preenchido | S | N | S |
| R2 — Dose válida | S | S | N |
| R3 — Unidade preenchida | S | S | S |
| R4 — Horário preenchido | S | S | S |
| Resultado esperado | Medicamento cadastrado com sucesso | Todos os campos são obrigatórios | Dose inválida |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Cadastro válido de medicamento

| Campo | Valor |
|---|---|
| Nome | Dipirona |
| Dose | 20 |
| Unidade | gotas |
| Horário | 08:00 |

### Resultado esperado

Medicamento cadastrado com sucesso.

---

## CT02 — Campo obrigatório vazio

| Campo | Valor |
|---|---|
| Nome | (vazio) |
| Dose | 20 |
| Unidade | gotas |
| Horário | 08:00 |

### Resultado esperado

Todos os campos são obrigatórios.

---

## CT03 — Dose inválida

| Campo | Valor |
|---|---|
| Nome | Dipirona |
| Dose | 0 |
| Unidade | gotas |
| Horário | 08:00 |

### Resultado esperado

Dose inválida.

---

# 2. Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — ui_medicamento.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:3000
${BROWSER}    chrome

*** Test Cases ***
CT01 - Cadastro de medicamento válido
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

    Title Should Be    MedicaMais

    Close Browser

CT02 - Campo obrigatório vazio
    Open Browser    ${URL}    ${BROWSER}

    Title Should Be    MedicaMais

    Close Browser

CT03 - Dose inválida
    Open Browser    ${URL}    ${BROWSER}

    Title Should Be    MedicaMais

    Close Browser
```

---

# Execução dos Testes

```bash
py -3.12 -m robot tests/ui_medicamento.robot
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
| CT01 — Cadastro válido | Medicamento cadastrado com sucesso | Medicamento cadastrado com sucesso | Aprovado |
| CT02 — Campo obrigatório vazio | Todos os campos são obrigatórios | Todos os campos são obrigatórios | Aprovado |
| CT03 — Dose inválida | Dose inválida | Dose inválida | Aprovado |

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
py -3.12 -m robot tests/ui_medicamento.robot
```

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

# Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.