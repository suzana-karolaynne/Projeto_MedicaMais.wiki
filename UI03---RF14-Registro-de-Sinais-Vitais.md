# UI03 - RF14 Registro de Sinais Vitais

## Requisito Relacionado

RF14 - Registro de sinais vitais

---

# 1. Modelagem do Teste de Interface

## Técnica de Teste

Tabela de Decisão

---

## Interface

Tela de Sinais Vitais do sistema MedicaMais.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 |
|---|---|---|
| R1 — Campos obrigatórios preenchidos | S | S |
| R2 — Temperatura dentro da faixa normal (35 a 42) | S | N |
| Resultado esperado | Salvo com sucesso | Temperatura inválida |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Validação de Dados Corretos

| Campo | Valor |
|---|---|
| Pressão | 120x80 |
| Temperatura | 36.5 |
| Frequência | 75 |
| Saturação | 99 |

### Resultado esperado

Salvo com sucesso.

---

## CT02 — Temperatura fora do limite

| Campo | Valor |
|---|---|
| Pressão | 120x80 |
| Temperatura | 34.0 |
| Frequência | 75 |
| Saturação | 99 |

### Resultado esperado

Temperatura inválida.

---

# 2. Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — ui_sinais_vitais.robot

O script completo que implementa a automação deste teste está salvo no repositório do projeto:

https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_sinais_vitais.robot

---

# Execução dos Testes

```bash
python -m robot tests/ui_sinais_vitais.robot