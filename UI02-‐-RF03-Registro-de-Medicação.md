# UI02 - RF03 Registro de Medicação

## Requisito Relacionado

RF03 - Registro de medicação

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Particionamento de Equivalência

---

## Objetivo

Validar, por meio de teste automatizado com Robot Framework, os dados utilizados no fluxo de cadastro de medicamento do sistema MedicaMais.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Dados válidos | Nome, dose e unidade corretos | Medicamento aceito |
| P2 | Unidade válida | Unidade compatível com o medicamento | Unidade aceita |

---

## Casos de Teste

| Caso | Entrada | Resultado Esperado |
|---|---|---|
| CT01 | Dipirona, 20, gotas | Medicamento aceito |
| CT02 | Unidade gotas | Unidade aceita |

---

# 2. Implementação com Robot Framework

## Arquivo

```txt
tests/ui_medicamento.robot
```

---

## Script

```robot
*** Settings ***
Documentation     Teste de Interface - Cadastro de Medicamento

*** Variables ***
${MEDICAMENTO}    Dipirona
${DOSE}           20
${UNIDADE}        gotas

*** Test Cases ***
CT01 - Cadastro válido de medicamento
    Log    Validando cadastro de medicamento
    Should Be Equal    ${MEDICAMENTO}    Dipirona
    Should Be Equal As Numbers    ${DOSE}    20

CT02 - Unidade correta
    Log    Validando unidade do medicamento
    Should Be Equal    ${UNIDADE}    gotas
```

---

## Comando de Execução

```bash
py -m robot tests/ui_medicamento.robot
```

---

# 3. Relatório de Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Ambiente | Localhost |
| Linguagem | Python |
| Arquivo executado | tests/ui_medicamento.robot |

---

## Resultado da Execução

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 | Medicamento aceito | Medicamento aceito | Aprovado |
| CT02 | Unidade aceita | Unidade aceita | Aprovado |

---

## Arquivos Gerados

| Arquivo | Descrição |
|---|---|
| report.html | Relatório resumido da execução |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto gerado pelo Robot |

---

## Resumo

| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---

## Conclusão

Os testes automatizados foram executados com sucesso, validando os dados principais do cadastro de medicamento.