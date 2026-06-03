# Testes do Yago — API e Interface

Esta página apresenta a minha contribuição nos testes do projeto MedicaMais.

Foram testadas as funcionalidades de Vacinas e Exames, utilizando testes de API com Postman e testes automatizados de interface com Robot Framework e SeleniumLibrary.

---

## 1. Teste de API — Vacinas

### Endpoint testado

POST http://localhost:3000/vacinas

### Body da requisição

{
  "nomeVacina": "Influenza",
  "dataAplicacao": "2026-05-31",
  "dose": "Primeira dose"
}

### Técnica de modelagem utilizada

Particionamento de Equivalência.

Essa técnica foi usada porque os dados podem ser separados em grupos, como dados válidos, campos obrigatórios ausentes e data inválida.

### Resultado esperado

201 Created

Mensagem esperada:

Vacina registrada com sucesso

### Resultado obtido

O teste retornou status 201 e a mensagem esperada.

### Evidência

[Print da execução da API de Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/evidencias/ct01-api-vacina-valida.png)

### Links relacionados

- [Modelagem do teste de API — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/modelagem-vacinas.md)
- [Documentação do endpoint — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/documentacao-endpoint-vacinas.md)
- [Implementação no Postman — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/implementacao-postman-vacinas.md)
- [Relatório de execução — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/relatorio-vacinas.md)

---

## 2. Teste de API — Exames

### Endpoint testado

POST http://localhost:3000/exames

### Body da requisição

{
  "nomeExame": "Hemograma",
  "dataExame": "2026-05-31",
  "resultado": "Normal"
}

### Técnica de modelagem utilizada

Tabela de Decisão.

Essa técnica foi usada porque o resultado depende da combinação entre campos preenchidos, resultado informado e data válida.

### Resultado esperado

201 Created

Mensagem esperada:

Exame registrado com sucesso

### Resultado obtido

O teste retornou status 201 e a mensagem esperada.

### Evidência

[Print da execução da API de Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/evidencias/ct01-api-exame-valido.png)

### Links relacionados

- [Modelagem do teste de API — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/modelagem-exames.md)
- [Documentação do endpoint — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/documentacao-endpoint-exames.md)
- [Implementação no Postman — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/implementacao-postman-exames.md)
- [Relatório de execução — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/relatorio-exames.md)

---

## 3. Teste de Interface — Vacinas

### Interface testada

http://localhost:3000/vacinas.html

### Ferramenta utilizada

Robot Framework com SeleniumLibrary.

### Técnica de modelagem utilizada

Particionamento de Equivalência.

### Cenários testados

| Caso de Teste | Descrição | Resultado Esperado |
|---|---|---|
| CT01 | Registrar vacina sem preencher campos obrigatórios | Todos os campos são obrigatórios |
| CT02 | Registrar vacina com dados válidos | Vacina registrada com sucesso |

### Resultado obtido

Os testes foram aprovados.

2 testes executados  
2 aprovados  
0 reprovados

### Links relacionados

- [Modelagem de interface — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/modelagem-interface-vacinas.md)
- [Script Robot — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_vacinas_interface.robot)
- [Relatório de interface — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/relatorio-interface-vacinas.md)
- [Evidência CT01 — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct01-vacina-campos-obrigatorios.png)
- [Evidência CT02 — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct02-vacina-valida.png)

---

## 4. Teste de Interface — Exames

### Interface testada

http://localhost:3000/exames.html

### Ferramenta utilizada

Robot Framework com SeleniumLibrary.

### Técnica de modelagem utilizada

Tabela de Decisão.

### Cenários testados

| Caso de Teste | Descrição | Resultado Esperado |
|---|---|---|
| CT01 | Registrar exame sem preencher campos obrigatórios | Todos os campos são obrigatórios |
| CT02 | Registrar exame com dados válidos | Exame registrado com sucesso |

### Resultado obtido

Os testes foram aprovados.

2 testes executados  
2 aprovados  
0 reprovados

### Links relacionados

- [Modelagem de interface — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/modelagem-interface-exames.md)
- [Script Robot — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_exames_interface.robot)
- [Relatório de interface — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/relatorio-interface-exames.md)
- [Evidência CT01 — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct01-exame-campos-obrigatorios.png)
- [Evidência CT02 — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct02-exame-valido.png)

---

## Conclusão

A contribuição realizada validou funcionalidades importantes do sistema MedicaMais por meio de testes de API e testes automatizados de interface.

Os testes verificaram se o sistema responde corretamente em cenários válidos e em situações de erro, como campos obrigatórios ausentes ou dados inválidos.