# API 06 — Teste de Controle de Acesso e Permissões (RF13)

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `DELETE /sinais-vitais/{id}`
**Foco da Validação:** Nível de acesso do usuário (bloqueio de exclusões sensíveis para perfis sem permissão administrativa).

### Partições Mapeadas
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Perfil com Permissão | Token JWT pertence a um Administrador / Cuidador Principal | `200 — OK` |
| **P2** | Perfil sem Permissão | Token JWT pertence a um Cuidador Secundário | `403 — Forbidden` |
| **P3** | Autenticação Ausente | Requisição sem o header *Authorization* | `401 — Unauthorized` |

### Casos de Teste Derivados
| ID | Descrição | Partição | Header Authorization | Saída Esperada |
| :--- | :--- | :--- | :--- | :--- |
| **CT01** | Exclusão como Admin | P1 | `Bearer token_admin` | HTTP 200 (Sucesso) |
| **CT02** | Tentativa como Secundário | P2 | `Bearer token_secundario` | HTTP 403 (Acesso Negado) |
| **CT03** | Tentativa Anônima | P3 | *(Vazio)* | HTTP 401 (Não Autorizado) |

---

## 2. Documentação da API — Controle de Acesso
* **Descrição:** Valida o perfil do usuário logado através do token e executa a exclusão de um registro apenas se possuir os privilégios necessários.
* **Headers:** `Authorization: Bearer <token>`
* **Parâmetros de Rota (Path Variables):**
```json
{
  "id": "number"
}