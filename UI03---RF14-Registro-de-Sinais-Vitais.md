# UI03 - RF14 Registro de Sinais Vitais

## 1. Modelagem de Teste Web — Tabela de Decisão
**Interface:** Tela de Registro de Sinais Vitais

| Condição / Regra | CT01 | CT02 |
| :--- | :--- | :--- |
| R1 — Campos obrigatórios preenchidos | Sim | Sim |
| R2 — Temperatura dentro da faixa fisiológica (35°C a 42°C) | Sim | Não |
| **Resultado esperado** | Salvo com sucesso | Temperatura inválida |

### Casos de Teste Derivados da Tabela de Decisão
**CT01 — Validação de Dados Corretos (R1 e R2)**
* **Pressão:** 120x80 | **Temperatura:** 36.5 | **Frequência:** 75 | **Saturação:** 99
* **Resultado esperado:** Mensagem "Salvo com sucesso".

**CT02 — Validação da Regra R2 (Temperatura fora do limite)**
* **Pressão:** 120x80 | **Temperatura:** 34.0 | **Frequência:** 75 | **Saturação:** 99
* **Resultado esperado:** Mensagem "Temperatura inválida".

## 2. Implementação — Robot Framework com SeleniumLibrary
O script completo que implementa a automação deste teste está salvo no repositório do projeto:
👉 [Acessar código-fonte: ui_sinais_vitais.robot](../blob/main/tests/ui_sinais_vitais.robot)

## 3. Resultados da Execução
### Ambiente de Testes
* **Ferramenta:** Robot Framework | **Biblioteca:** SeleniumLibrary
* **Navegador:** Google Chrome | **Ambiente:** Localhost
* **Data de execução:** 31/05/2026

### Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Sinais Válidos | Salvo com sucesso | Salvo com sucesso | **Aprovado** |
| CT02 — Temp. Inválida | Temperatura inválida | Temperatura inválida | **Aprovado** |

### Arquivos de Evidência da Execução
Os relatórios detalhados gerados automaticamente pelo Robot Framework encontram-se na raiz do repositório:
* [Abrir report.html](../blob/main/report.html)
* [Abrir log.html](../blob/main/log.html)
* [Abrir output.xml](../blob/main/output.xml)

**Conclusão:** Os testes automatizados executados apresentaram conformidade com o comportamento esperado da tela, sem divergências.