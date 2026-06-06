# API04 - RF04 Agenda de Consultas

**Requisito Relacionado:** RF04 - Agenda de consultas e compromissos

---

## 1. Modelagem do Teste de API

* **Técnica de Teste:** Particionamento de Equivalência
* **Endpoint:** `POST /agenda`
* **Objetivo:** Validar o comportamento do endpoint responsável pelo agendamento de consultas médicas, impedindo o registro de datas retroativas (no passado).

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Data Retroativa | Consulta agendada no passado (ex: 01/01/2020) | Data inválida |
| **P2** | Data Futura Válida | Consulta agendada para data posterior (ex: 15/12/2026) | Consulta agendada |

Resultado Esperado

{
  "mensagem": "Data inválida"
}

Caso de Teste 02 — Data Futura Válida
Body (Request)

{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}

Resultado Esperado

{
  "mensagem": "Consulta agendada"
}

2. Documentação do Endpoint
Endpoint: POST /agenda

Descrição: Endpoint responsável por registrar o agendamento de novas consultas médicas para o idoso.

Requisição
Headers

<html>
<body>
<!--StartFragment--><html><head></head><body>
Key | Value
-- | --
Content-Type | application/json

</body></html><!--EndFragment-->
</body>
</html>