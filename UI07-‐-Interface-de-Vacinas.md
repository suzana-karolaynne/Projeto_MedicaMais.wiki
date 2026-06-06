# Testes de Interface

Esta página apresenta os testes automatizados de interface realizados utilizando Robot Framework e SeleniumLibrary.

---

# UI07 - Interface de Vacinas

## Objetivo do teste

Validar o comportamento da tela de registro de vacinas.

## Casos de Teste

| Caso | Situação | Resultado Esperado |
|--------|--------|--------|
| CT01 | Campos obrigatórios vazios | Mensagem de erro |
| CT02 | Dados válidos | Cadastro realizado |

---

## Implementação

### CT01

1. Abrir vacinas.html
2. Clicar em Registrar
3. Validar mensagem de erro

### CT02

1. Preencher todos os campos
2. Clicar em Registrar
3. Validar mensagem de sucesso

---

## Resultado

| Caso | Resultado |
|--------|--------|
| CT01 | Aprovado |
| CT02 | Aprovado |

---

# UI08 - Interface de Exames

## Objetivo do teste

Validar o comportamento da tela de registro de exames.

## Casos de Teste

| Caso | Situação | Resultado Esperado |
|--------|--------|--------|
| CT01 | Campos obrigatórios vazios | Mensagem de erro |
| CT02 | Dados válidos | Cadastro realizado |

---

## Implementação

### CT01

1. Abrir exames.html
2. Clicar em Registrar
3. Validar mensagem de erro

### CT02

1. Preencher todos os campos
2. Clicar em Registrar
3. Validar mensagem de sucesso

---

## Resultado

| Caso | Resultado |
|--------|--------|
| CT01 | Aprovado |
| CT02 | Aprovado |