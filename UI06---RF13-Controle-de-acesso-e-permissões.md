# UI 02 — Teste de Interface: Controle de Acesso e Exclusão (RF13)

## 1. Modelagem de Teste Web — Tabela de Decisão
**Interface:** Tela de Detalhes de Sinais Vitais (`/sinais-vitais/detalhes`)
**Foco:** Validação da exibição e funcionamento do botão de exclusão baseado no nível de acesso do usuário.

| Condição / Regra | CT01 | CT02 |
| :--- | :--- | :--- |
| **R1** — Usuário autenticado | S | S |
| **R2** — Perfil é Administrador | S | N |
| **Resultado esperado** | Botão "Excluir" visível e funcional | Botão "Excluir" ausente na tela |

---

## 2. Implementação — Robot Framework com SeleniumLibrary
**Arquivo:** `controle_acesso.robot` (Salvo na pasta `/tests/ui/` do repositório)

```robotframework
*** Settings ***
Library           SeleniumLibrary
Suite Teardown    Close Browser

*** Variables ***
${URL_LOGIN}           http://localhost:3000/login
${URL_DETALHES}        http://localhost:3000/sinais-vitais/125
${BROWSER}             chrome
${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${BOTAO_LOGIN}         id=btnLogin
${BOTAO_EXCLUIR}       id=btnExcluirRegistro
${MENSAGEM_SUCESSO}    id=toastMensagem

*** Test Cases ***
CT01 - Deve permitir exclusão para perfil Administrador
    Dado que o usuário loga no sistema como    admin@eduguard.com    senhaAdmin123
    E acessa a tela de detalhes do registro
    Quando clicar no botão de excluir
    Então o sistema deve exibir a mensagem    Registro excluído com sucesso

CT02 - Deve ocultar botão de exclusão para perfil Secundário
    Dado que o usuário loga no sistema como    cuidador@eduguard.com    senhaCuidador123
    E acessa a tela de detalhes do registro
    Então o botão de excluir não deve estar visível na interface

*** Keywords ***
Dado que o usuário loga no sistema como
    [Arguments]    ${email}    ${senha}
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Input Text    ${INPUT_EMAIL}    ${email}
    Input Password    ${INPUT_SENHA}    ${senha}
    Click Button    ${BOTAO_LOGIN}
    Sleep    2s

E acessa a tela de detalhes do registro
    Go To    ${URL_DETALHES}
    Wait Until Page Contains Element    id=cardSinalVital

Quando clicar no botão de excluir
    Click Button    ${BOTAO_EXCLUIR}
    # Simula confirmação de um alert javascript, se existir
    Handle Alert    ACCEPT

Então o sistema deve exibir a mensagem
    [Arguments]    ${mensagem}
    Wait Until Element Contains    ${MENSAGEM_SUCESSO}    ${mensagem}

Então o botão de excluir não deve estar visível na interface
    Page Should Not Contain Element    ${BOTAO_EXCLUIR}
```

---

## 3. Relatório de Execução de Testes
**Comando de execução utilizado:** `robot controle_acesso.robot`

### Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| URL | `http://localhost:3000/sinais-vitais` |
| Data de execução | 03/06/2026 |

### Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01** — Acesso Admin | Exclusão realizada com sucesso | Exclusão realizada com sucesso | ✅ Aprovado |
| **CT02** — Acesso Secundário | Botão de exclusão não renderizado | Botão de exclusão não renderizado | ✅ Aprovado |

### Arquivos de Evidência da Execução
Os artefatos gerados pelo Robot Framework estão versionados no repositório:
* [📄 report.html](../tests/ui/results/report.html) 
* [📄 log.html](../tests/ui/results/log.html)
* [📄 output.xml](../tests/ui/results/output.xml)

**Conclusão:** A interface de usuário aplica corretamente as regras de RBAC (Role-Based Access Control), garantindo a proteção de ações destrutivas (RF13).