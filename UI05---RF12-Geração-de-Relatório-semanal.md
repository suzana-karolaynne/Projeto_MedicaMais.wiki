# UI 05 — Teste de Interface: Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste Web — Particionamento e Valor Limite
**Interface:** Tela de Geração de Relatórios (`/relatorios`)
**Foco:** Validação da regra de negócio que categoriza o período de emissão em três partições na interface: 0 dias (diário), 1 a 7 dias (semanal válido) e 8 ou mais dias (inválido).

| ID | Partição Testada | Regra de Negócio | Datas de Exemplo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CT01** | 0 dias | `dataInicio` igual a `dataFim` | 01/06/2026 a 01/06/2026 | Tabela renderizada (Relatório diário) |
| **CT02** | 1 a 7 dias | Diferença ≤ 7 dias | 25/05/2026 a 01/06/2026 | Tabela renderizada (Relatório semanal) |
| **CT03** | 8 ou mais dias | Diferença > 7 dias | 20/05/2026 a 01/06/2026 | Erro: "Período máximo de 7 dias" |

---

## 2. Implementação — Robot Framework com SeleniumLibrary
**Arquivo:** `ui_relatorio_semanal.robot` (Salvo na pasta `/tests/ui/` do repositório)

```robotframework
Language: pt-BR

*** Configurações ***
Library         SeleniumLibrary
Suite Setup     Dado que o usuario acessa a tela de relatorios
Suite Teardown  E fecha o navegador

*** Variáveis ***
${URL}                 http://localhost:3000/relatorios
${BROWSER}             chrome
${INPUT_DATA_INICIO}   id=dataInicio
${INPUT_DATA_FIM}      id=dataFim
${BOTAO_GERAR}         id=btnGerarRelatorio
${MENSAGEM_ERRO}       id=mensagemErro
${TABELA_RESULTADOS}   id=tabelaMetricas

*** Casos de Teste ***
CT01 - Deve processar relatorio com intervalo de 0 dias (mesmo dia)
    Dado que o usuario informa a data inicial    2026-06-01
    E informa a data final    2026-06-01
    Quando solicitar a geracao do relatorio
    Entao o sistema deve exibir a tabela de resultados

CT02 - Deve processar relatorio com intervalo de 1 a 7 dias
    Dado que o usuario informa a data inicial    2026-05-25
    E informa a data final    2026-06-01
    Quando solicitar a geracao do relatorio
    Entao o sistema deve exibir a tabela de resultados

CT03 - Deve bloquear relatorio com 8 ou mais dias
    Dado que o usuario informa a data inicial    2026-05-20
    E informa a data final    2026-06-01
    Quando solicitar a geracao do relatorio
    Entao o sistema deve apresentar a mensagem de erro    Período máximo de 7 dias

*** Palavras-Chave ***
Dado que o usuario acessa a tela de relatorios
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuario informa a data inicial
    [Arguments]    ${data}
    Input Text    ${INPUT_DATA_INICIO}    ${data}

E informa a data final
    [Arguments]    ${data}
    Input Text    ${INPUT_DATA_FIM}    ${data}

Quando solicitar a geracao do relatorio
    Click Button    ${BOTAO_GERAR}

Entao o sistema deve apresentar a mensagem de erro
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_ERRO}    ${mensagem}

Entao o sistema deve exibir a tabela de resultados
    Element Should Be Visible    ${TABELA_RESULTADOS}

E fecha o navegador
    Close Browser
```

---

## 3. Relatório de Execução de Testes
**Comando de execução utilizado:** `python -m robot ui_relatorio_semanal.robot`

### Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| URL | `http://localhost:3000/relatorios` |
| Data de execução | 05/06/2026 |

### Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01** — 0 dias | Tabela de resultados visível | Tabela de resultados visível | Aprovado |
| **CT02** — 1 a 7 dias | Tabela de resultados visível | Tabela de resultados visível | Aprovado |
| **CT03** — 8+ dias | Erro: "Período máximo de 7 dias" | Erro: "Período máximo de 7 dias" | Aprovado |

**Conclusão:** A interface lidou corretamente com as restrições de data, categorizando e bloqueando os períodos conforme as regras de negócio estabelecidas para o RF12.