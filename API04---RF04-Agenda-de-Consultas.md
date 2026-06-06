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

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="13" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Documentação do Endpoint</h2><ul data-path-to-node="14" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="14,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="14,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Endpoint:</b> <code data-path-to-node="14,0,0" data-index-in-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">POST /agenda</code></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="14,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="14,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Descrição:</b> Endpoint responsável por registrar o agendamento de novas consultas médicas para o idoso.</p></li></ul><h3 data-path-to-node="15" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Requisição</h3><p data-path-to-node="16" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="16" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Headers</b></p>
Key | Value
-- | --
Content-Type | application/json

<p data-path-to-node="18" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="18" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Body</b></p></body></html><!--EndFragment-->
</body>
</html>