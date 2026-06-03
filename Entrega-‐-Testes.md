# Entrega - Testes

## Testes de API

- [[API01 ‐ RF01 Cadastro do Idoso]] - Suzana
- [[API02 ‐ RF03 Registro de Medicação]] - Suzana
- [[API03 - RF14 Registro de Sinais Vitais]] - Riquelme
- [[API04 - RF04 Agenda de Consultas]] - Riquelme
- [[API05 - RF12 Geração de relatório semanal]] - Vinícius
- [[API06 - RF13 Controle de acesso e permissões]] - Vinícius
- [API07 - Registro de Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/Testes-do-Yago-%E2%80%94-API#1-teste-de-api--vacinas) - Yago
- [API08 - Registro de Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/Testes-do-Yago-%E2%80%94-API#2-teste-de-api--exames) - Yago

---

## Testes de Interface (Robot Framework)

- [[UI01 ‐ RF01 Cadastro do Idoso]] - Suzana
- [[UI02 ‐ RF03 Registro de Medicação]] - Suzana
- [[UI03 - RF14 Registro de Sinais Vitais]] - Riquelme
- [[UI04 - RF04 Agenda de Consultas]] - Riquelme
- [[UI05 - RF12 Geração de Relatório semanal]] - Vinícius
- [[UI06 - RF13 Controle de acesso e permissões]] - Vinícius
- [UI07 - Interface de Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/Testes-do-Yago-%E2%80%94-Interface#1-teste-de-interface--vacinas) - Yago
- [UI08 - Interface de Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/Testes-do-Yago-%E2%80%94-Interface#2-teste-de-interface--exames) - Yago

---

## Arquivos Robot Framework

### Login
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_login.robot

### Medicamentos
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_medicamento.robot

### Sinais Vitais (Riquelme)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_sinais_vitais.robot

### Agenda (Riquelme)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_agenda.robot

### Relatório Semanal (Vinícius)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_relatorio_semanal.robot

### Controle de Acesso (Vinícius)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/tests/ui_controle_acesso.robot

### Vacinas (Yago)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_vacinas_interface.robot

### Exames (Yago)
https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_exames_interface.robot

---

## Relatórios de Execução

### Relatórios gerais

- report.html
- log.html
- output.xml

Disponíveis no repositório principal do projeto.

### Relatórios dos testes de interface do Yago

#### Vacinas
- [Report HTML - Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/report.html)
- [Log HTML - Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/log.html)
- [Output XML - Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/output.xml)

#### Exames
- [Report HTML - Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/report.html)
- [Log HTML - Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/log.html)
- [Output XML - Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/output.xml)

---

## Evidências dos Testes do Yago

### Evidências de API

- [Evidência API - Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/evidencias/ct01-api-vacina-valida.png)
- [Evidência API - Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-api/evidencias/ct01-api-exame-valido.png)

### Evidências de Interface

- [Evidência Interface - Vacinas CT01](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct01-vacina-campos-obrigatorios.png)
- [Evidência Interface - Vacinas CT02](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct02-vacina-valida.png)
- [Evidência Interface - Exames CT01](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct01-exame-campos-obrigatorios.png)
- [Evidência Interface - Exames CT02](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/evidencias/ct02-exame-valido.png)

---

## Repositório Principal

https://github.com/suzana-karolaynne/Projeto_MedicaMais

---

## Observação

Os testes foram desenvolvidos utilizando Postman para testes de API REST e Robot Framework com SeleniumLibrary para automação de testes de interface, contemplando modelagem, implementação, execução e documentação dos resultados.