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

<img width="1111" height="942" alt="ct01-api-vacina-valida" src="https://github.com/user-attachments/assets/831a884b-df6e-43e0-800b-58c17f058856" />
