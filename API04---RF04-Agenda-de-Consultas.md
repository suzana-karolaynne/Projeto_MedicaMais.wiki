API04 - RF04 Agenda de ConsultasRequisito Relacionado: RF04 - Agenda de consultas e compromissos1. Modelagem do Teste de APITécnica de Teste: Particionamento de EquivalênciaEndpoint: POST /agendaObjetivo: Validar o comportamento do endpoint responsável pelo agendamento de consultas médicas, impedindo o registro de datas retroativas (no passado).Partições de EquivalênciaÍndicePartiçãoDescriçãoResultado EsperadoP1Data RetroativaConsulta agendada no passado (ex: 01/01/2020)Data inválidaP2Data Futura VálidaConsulta agendada para data posterior (ex: 15/12/2026)Consulta agendadaCasos de TesteCaso de Teste 01 — Data Retroativa (Passado)Body (Request)JSON{
  "especialidade": "Clínico Geral",
  "medico": "Dra. Maria",
  "data": "01/01/2020",
  "hora": "09:00"
}
Resultado EsperadoJSON{
  "mensagem": "Data inválida"
}
Caso de Teste 02 — Data Futura VálidaBody (Request)JSON{
  "especialidade": "Cardiologia",
  "medico": "Dr. João Silva",
  "data": "15/12/2026",
  "hora": "14:30"
}
Resultado EsperadoJSON{
  "mensagem": "Consulta agendada"
}
2. Documentação do EndpointEndpoint: POST /agendaDescrição: Endpoint responsável por registrar o agendamento de novas consultas médicas para o idoso.RequisiçãoHeadersKeyValueContent-Typeapplication/jsonBodyJSON{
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
3. Implementação do Teste no PostmanEndpoint testado: POST http://localhost:3000/agendaAutenticação: Não aplicável.Configuração da Requisição (Headers)KeyValueContent-Typeapplication/jsonCaso de Teste 02 — Data Futura Válida (Caminho Feliz)Body (Request)JSON{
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
2. Abrir o Postman.
3. Criar uma requisição **POST** para:
   ```text
   http://localhost:3000/agenda
Selecionar Body > raw > JSON.Inserir o Body correspondente ao caso de teste.Inserir os scripts na aba Scripts > Post-response (ou aba Tests nas versões anteriores).Executar a requisição clicando em Send.Validar os resultados na aba Test Results.4. Relatório de ExecuçãoEndpoint testado: POST /agendaAmbiente de TestesItemValorFerramentaPostmanAmbienteLocalhostBase URLhttp://localhost:3000Detalhamento dos TestesCT01 — Data Retroativa (01/01/2020)Resultado esperado: 400 — Data inválidaResultado obtido: 400 — Data inválidaStatus: ✅ AprovadoEvidência:JSON{
  "mensagem": "Data inválida"
}

**CT02 — Data Futura Válida (15/12/2026)**
* **Resultado esperado:** 201 — Consulta agendada
* **Resultado obtido:** 201 — Consulta agendada
* **Status:** ✅ Aprovado
* **Evidência:**
  ```json
  {
    "mensagem": "Consulta agendada"
  }
Resumo dos ResultadosTotal de TestesAprovadosReprovados220ConclusãoOs testes executados apresentaram conformidade com o comportamento esperado do endpoint de agenda, sem divergências entre o resultado esperado e o resultado obtido.