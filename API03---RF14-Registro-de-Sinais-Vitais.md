# API03 - RF14 Registro de Sinais Vitais

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `POST /sinais-vitais`  
**Foco da Validação:** Campo `temperatura` (limites operacionais aceitáveis de 35.0°C a 42.0°C).

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Temperatura Insuficiente | Valor abaixo do mínimo estável (ex: 34.0) | 400 — Temperatura inválida |
| P2 | Temperatura Válida | Valor dentro da faixa normal (ex: 36.5) | 201 — Salvo com sucesso |
| P3 | Temperatura Excessiva | Valor acima do máximo tolerável (ex: 45.0) | 400 — Temperatura inválida |

## 2. Documentação da API — Sinais Vitais
* **Endpoint:** `POST /sinais-vitais`
* **Descrição:** Registra os dados fisiológicos diários aferidos do paciente idoso.
* **Headers:** `Content-Type: application/json`
* **Corpo da Requisição (Body):**
```json
{
  "pressao": "string",
  "temperatura": "number",
  "frequencia": "number",
  "saturacao": "number"
}