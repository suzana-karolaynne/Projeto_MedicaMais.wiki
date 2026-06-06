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

1. Abrir a página de Vacinas.
2. Clicar no botão Registrar sem preencher os campos.
3. Verificar a mensagem de erro apresentada.

Resultado esperado:

Todos os campos são obrigatórios

---

### CT02 - Cadastro válido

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

<img width="1920" height="893" alt="ct01-vacina-campos-obrigatorios" src="https://github.com/user-attachments/assets/de79a22d-bf1c-4b02-9c86-d7ebb425ae35" />

<img width="1920" height="893" alt="ct02-vacina-valida" src="https://github.com/user-attachments/assets/bab235ab-f9f4-4eeb-b3ec-08cf4927473a" />
