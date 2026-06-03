# API 05 — Teste de Geração de Relatório Semanal (RF12)

## 1. Modelagem de Teste de API — Análise de Valor Limite (BVA)
**Endpoint:** `GET /relatorios/semanal`
**Foco da Validação:** Regra de negócio que limita a geração do relatório a um período máximo de 7 dias entre a `dataInicio` e a `dataFim`.

### Limites Mapeados (Regra: Máximo de 7 dias)
| Índice | Limite Testado | Período (Exemplo) | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **L1** | Abaixo do Limite (6 dias) | `2026-05-26` a `2026-06-01` | `200 — OK` |
| **L2** | No Limite Exato (7 dias) | `2026-05-25` a `2026-06-01` | `200 — OK` |
| **L3** | Acima do Limite (8 dias) | `2026-05-24` a `2026-06-01` | `400 — Bad Request` |

### Casos de Teste Derivados
| ID | Descrição | Limite | dataInicio | dataFim | Saída Esperada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT01** | Intervalo de 6 dias | L1 | 2026-05-26 | 2026-06-01 | HTTP 200 (JSON com métricas) |
| **CT02** | Intervalo de 7 dias | L2 | 2026-05-25 | 2026-06-01 | HTTP 200 (JSON com métricas) |
| **CT03** | Intervalo de 8 dias | L3 | 2026-05-24 | 2026-06-01 | HTTP 400 (Erro de regra de negócio) |

---

## 2. Documentação da API — Relatório Semanal
* **Descrição:** Extrai as métricas de atividades e sinais vitais processadas. O sistema impõe um limite máximo de 7 dias para a extração a fim de evitar sobrecarga no banco de dados.
* **Headers:** `Content-Type: application/json`
* **Parâmetros da Requisição (Query Params):**
```json
{
  "dataInicio": "YYYY-MM-DD",
  "dataFim": "YYYY-MM-DD"
}