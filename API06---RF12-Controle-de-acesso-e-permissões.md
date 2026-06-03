***

### Página da Wiki 2: Teste de API — Controle de Acesso

```markdown
# API 2 — Teste de Controle de Acesso e Permissões (RF13)

## 1. Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `DELETE /sinais-vitais/{id}`
**Foco da Validação:** Nível de acesso do usuário (bloqueio de exclusões para perfis sem permissão administrativa).

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Perfil com Permissão | Token JWT pertence a um Administrador | `200 — Registro excluído` |
| **P2** | Perfil sem Permissão | Token JWT pertence a um Cuidador Secundário | `403 — Acesso negado` |
| **P3** | Autenticação Ausente | Requisição sem o header *Authorization* | `401 — Token não fornecido` |

---

## 2. Documentação da API — Controle de Acesso
* **Descrição:** Valida o perfil do usuário logado e executa a exclusão do registro apenas se possuir privilégios administrativos.
* **Headers:** `Authorization: Bearer <token>`
* **Parâmetros de Rota (Path Variables):**
```json
{
  "id": "number"
}