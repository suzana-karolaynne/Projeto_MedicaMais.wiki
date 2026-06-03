# UI 01 — Teste de Interface: Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste Web — Tabela de Decisão
**Interface:** Tela de Geração de Relatórios (`/relatorios`)
**Foco:** Validação dos campos de data e da regra de limite máximo de 7 dias na interface.

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :--- | :--- | :--- |
| **R1** — Data Inicial preenchida | S | S | N |
| **R2** — Data Final preenchida | S | S | S |
| **R3** — Intervalo de até 7 dias | S | N | - |
| **Resultado esperado** | Relatório gerado na tela | Erro: "Período máximo de 7 dias" | Erro: "Data Inicial obrigatória" |

---

## 2. Implementação — Robot Framework com SeleniumLibrary
**Arquivo:** `relatorio_semanal.robot` (Salvo na pasta `/tests/ui/` do repositório)

```robotframework
*** Settings ***
Library           SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de relatórios
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/relatorios
${BROWSER}             chrome
${INPUT_DATA_INICIO}   id=dataInicio
${INPUT_DATA_FIM}      id=dataFim
${BOTAO_GERAR}         id=btnGerarRelatorio
${MENSAGEM_ERRO}       id=mensagemErro
${TABELA_RESULTADOS}   id=tabelaMetricas

*** Test Cases ***
CT01 - Deve gerar relatório com intervalo válido de 7 dias
    Dado que o usuário informa a data inicial    2026-05-25
    E informa a data final    2026-06-01
    Quando solicitar a geração do relatório
    Então o sistema deve exibir a tabela de resultados

CT02 - Deve bloquear relatório com intervalo superior a 7 dias
    Dado que o usuário informa a data inicial    2026-05-20
    E informa a data final    2026-06-01
    Quando solicitar a geração do relatório
    Então o sistema deve apresentar a mensagem de erro    Período máximo de 7 dias

CT03 - Deve validar campo obrigatório
    Dado que o usuário informa a data inicial    ${EMPTY}
    E informa a data final    2026-06-01
    Quando solicitar a geração do relatório
    Então o sistema deve apresentar a mensagem de erro    Data Inicial obrigatória

*** Keywords ***
Dado que o usuário acessa a tela de relatórios
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa a data inicial
    [Arguments]    ${data}
    Input Text    ${INPUT_DATA_INICIO}    ${data}

E informa a data final
    [Arguments]    ${data}
    Input Text    ${INPUT_DATA_FIM}    ${data}

Quando solicitar a geração do relatório
    Click Button    ${BOTAO_GERAR}

Então o sistema deve apresentar a mensagem de erro
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_ERRO}    ${mensagem}

Então o sistema deve exibir a tabela de resultados
    Element Should Be Visible    ${TABELA_RESULTADOS}

E fecha o navegador
    Close Browser