# UI08 - Interface de Exames

## Objetivo do teste

Validar o comportamento da interface de registro de exames, verificando se o sistema apresenta as mensagens corretas para cenários de erro e sucesso.

## Ferramenta utilizada

Robot Framework com SeleniumLibrary.

## Tabela de Decisão

| Condição | Regra 1 | Regra 2 |
|---|---|---|
| Campos preenchidos | S | N |
| Exame registrado com sucesso | S | N |
| Todos os campos são obrigatórios | N | S |

Legenda:
- Regra 1: Dados válidos
- Regra 2: Campos vazios

## Casos de Teste

| Caso de Teste | Situação Testada | Resultado Esperado |
|---|---|---|
| CT01 | Campos obrigatórios vazios | Exibir mensagem de erro |
| CT02 | Dados válidos | Exame registrado com sucesso |

---

## Implementação

### CT01 - Campos obrigatórios vazios

Passos executados:

1. Abrir a página de Exames.
2. Clicar no botão Registrar sem preencher os campos.
3. Verificar a mensagem de erro apresentada.

Resultado esperado:

Todos os campos são obrigatórios

---

### CT02 - Cadastro válido

Passos executados:

1. Abrir a página de Exames.
2. Preencher os campos obrigatórios.
3. Clicar no botão Registrar.
4. Verificar a mensagem de sucesso.

Resultado esperado:

Exame registrado com sucesso

---

## Resultado

| Caso de Teste | Resultado Obtido |
|---|---|
| CT01 | Aprovado |
| CT02 | Aprovado |

---

## Evidências

### CT01 - Campos obrigatórios

<img width="1920" height="893" alt="ct01-exame-campos-obrigatorios" src="https://github.com/user-attachments/assets/6d2ec9db-360e-4029-b249-9b7015eb957d" />

### CT02 - Cadastro válido

<img width="1920" height="893" alt="ct02-exame-valido" src="https://github.com/user-attachments/assets/75f1b87d-06f8-4abd-9abe-6d61aebccacd" />