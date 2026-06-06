
---

### 2️⃣ Copie e cole na página `API04 - RF04 Agenda de Consultas`

```markdown
# API04 - RF04 Agenda de Consultas

## Requisito Relacionado

RF04 - Agenda de consultas e compromissos

---

# 1. Modelagem do Teste de API

## Técnica de Teste

Particionamento de Equivalência

---

## Endpoint

POST /agenda

---

## Objetivo

Validar o comportamento do endpoint responsável pelo agendamento de consultas médicas, impedindo o registro de datas retroativas (no passado).

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Data Retroativa | Consulta agendada no passado (ex: 01/01/2020) | Data inválida |
| P2 | Data Futura Válida | Consulta agendada para data posterior (ex: 15/12/2026) | Consulta agendada |

---

## Caso de Teste 01 — Data Retroativa (Passado)

### Body (Request)

```json
{
  "especialidade": "Clínico Geral",
  "medico": "Dra. Maria",
  "data": "01/01/2020",
  "hora": "09:00"
}
Resultado esperadoJSON{
  "mensagem": "Data inválida"
}
Caso de Teste 02 — Data Futura VálidaBody (Request)JSON{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}
Resultado esperadoJSON{
  "mensagem": "Consulta agendada"
}
2. Documentação do EndpointEndpointPOST /agendaDescriçãoEndpoint responsável por registrar o agendamento de novas consultas médicas para o idoso.RequisiçãoHeadersKeyValueContent-Typeapplication/jsonBodyJSON{
  "especialidade": "string",
  "medico": "string",
  "data": "DD/MM/YYYY",
  "hora": "HH:MM"
}
Respostas201 — Consulta agendadaJSON{
  "mensagem": "Consulta agendada"
}
400 — Data inválidaJSON{
  "mensagem": "Data inválida"
}
3. Implementação do Teste no PostmanEndpoint testadoPlaintextPOST http://localhost:3000/agenda
Configuração da requisiçãoHeadersKeyValueContent-Typeapplication/jsonAutenticaçãoNão aplicável.Caso de Teste 02 — Data Futura Válida (Caminho Feliz)Body (Request)JSON{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}
Testes (Postman - Tests)JavaScriptpm.test("Status code deve ser 201 no cenário válido", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso da agenda", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta agendada");
});
Procedimento de ExecuçãoIniciar a API local com:Bashnode server.js
Abrir o Postman.Criar uma requisição POST para:Plaintexthttp://localhost:3000/agenda
Selecionar Body > raw > JSON.Inserir o Body correspondente ao caso de teste.Inserir os scripts na aba Scripts > Post-response.Executar a requisição clicando em Send.Validar os resultados na aba Test Results.4. Relatório de ExecuçãoEndpoint testadoPlaintextPOST /agenda
Ambiente de TestesItemValorFerramentaPostmanAmbienteLocalhostBase URLhttp://localhost:3000CT01 — Data Retroativa (01/01/2020)Resultado esperado: 400 — Data inválidaResultado obtido: 400 — Data inválidaStatus: AprovadoEvidênciaJSON{
  "mensagem": "Data inválida"
}
CT02 — Data Futura Válida (15/12/2026)Resultado esperado: 201 — Consulta agendadaResultado obtido: 201 — Consulta agendadaStatus: AprovadoEvidênciaJSON{
  "mensagem": "Consulta agendada"
}
Resumo dos ResultadosTotal de TestesAprovadosReprovados220ConclusãoOs testes executados apresentaram conformidade com o comportamento esperado do endpoint de agenda, sem divergências entre resultado esperado e resultado obtido.