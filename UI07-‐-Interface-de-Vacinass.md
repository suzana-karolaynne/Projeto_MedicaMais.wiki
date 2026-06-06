# UI07 - Interface de Vacinas

## Objetivo do teste

Validar o comportamento da interface de registro de vacinas, verificando se o sistema apresenta as mensagens corretas para cenários de erro e sucesso.

## Ferramenta utilizada

Robot Framework com SeleniumLibrary.

## Casos de Teste

| Caso de Teste | Situação Testada | Resultado Esperado |
|---|---|---|
| CT01 | Campos obrigatórios vazios | Exibir mensagem de erro |
| CT02 | Dados válidos | Vacina registrada com sucesso |

---

## Implementação

### CT01 - Campos obrigatórios vazios

Passos executados:

1. Abrir a página de Vacinas.
2. Clicar no botão Registrar sem preencher os campos.
3. Verificar a mensagem de erro apresentada.

Resultado esperado:

Todos os campos são obrigatórios

---

### CT02 - Cadastro válido

Passos executados:

1. Abrir a página de Vacinas.
2. Preencher os campos obrigatórios.
3. Clicar no botão Registrar.
4. Verificar a mensagem de sucesso.

Resultado esperado:

Vacina registrada com sucesso

---

## Resultado

| Caso de Teste | Resultado Obtido |
|---|---|
| CT01 | Aprovado |
| CT02 | Aprovado |

---

## Evidências

Inserir os prints gerados durante a execução do Robot Framework.