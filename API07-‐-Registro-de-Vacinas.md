# API07 - Registro de Vacinas

## Objetivo do teste

Validar o endpoint responsável pelo registro de vacinas, verificando se o sistema aceita dados válidos e trata corretamente entradas inválidas.

## Endpoint testado

POST http://localhost:3000/vacinas

## Técnica de modelagem utilizada

Particionamento de Equivalência.

## Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| Todos os campos preenchidos | S | N | S |
| Data válida | S | S | N |
| Cadastro realizado | S | N | N |
| Mensagem de erro | N | S | S |

Legenda:
- Regra 1: Dados válidos
- Regra 2: Campo obrigatório ausente
- Regra 3: Data inválida

## Casos de Teste

| Caso de Teste | Regra | Resultado Esperado |
|---|---|---|
| CT01 | R1 | Vacina registrada com sucesso |
| CT02 | R2 | Todos os campos são obrigatórios |
| CT03 | R3 | Data de aplicação inválida |

---

## Implementação

### CT01 - Vacina válida

#### Body

```json
{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31",
  "dose": "Primeira dose"
}
<img width="1111" height="942" alt="image" src="https://github.com/user-attachments/assets/27f30900-1083-4b91-b696-95d83463305d" />
