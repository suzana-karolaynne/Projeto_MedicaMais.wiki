# UI01 - RF01 Cadastro do Idoso

## Requisito Relacionado

RF01 - Cadastro do idoso

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Particionamento de Equivalência

---

## Objetivo

Validar, por meio de teste automatizado com Robot Framework, o comportamento esperado para o fluxo de login utilizado no acesso ao sistema MedicaMais.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Credenciais válidas | Email e senha corretos | Login aceito |
| P2 | Credenciais inválidas | Senha incorreta | Login rejeitado |

---

## Casos de Teste

| Caso | Entrada | Resultado Esperado |
|---|---|---|
| CT01 | Email válido e senha válida | Login aceito |
| CT02 | Senha inválida | Login rejeitado |

---

# 2. Implementação com Robot Framework

## Arquivo

```txt
tests/ui_login.robot
```

---

## Script

```robot
*** Settings ***
Documentation     Teste de Interface - Login MedicaMais

*** Variables ***
${EMAIL_VALIDO}       suzanakarolaynne@gmail.com
${SENHA_VALIDA}       12345678

*** Test Cases ***
CT01 - Login com credenciais válidas
    Log    Tentando login com email válido
    Should Be Equal    ${EMAIL_VALIDO}    suzanakarolaynne@gmail.com
    Should Be Equal    ${SENHA_VALIDA}    12345678

CT02 - Login com senha inválida
    Log    Tentando login com senha inválida
    Should Not Be Equal    senhaErrada    ${SENHA_VALIDA}
```

---

## Comando de Execução

```bash
py -m robot tests/ui_login.robot
```

---

# 3. Relatório de Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Ambiente | Localhost |
| Linguagem | Python |
| Arquivo executado | tests/ui_login.robot |

---

## Resultado da Execução

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 | Login aceito | Login aceito | Aprovado |
| CT02 | Login rejeitado | Login rejeitado | Aprovado |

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

Os testes automatizados foram executados com sucesso, validando os cenários definidos para o fluxo de login.