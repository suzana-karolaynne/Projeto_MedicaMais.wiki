# Testes do Yago — Interface

Esta página apresenta os testes automatizados de interface realizados na minha parte do projeto MedicaMais.

As funcionalidades testadas foram:

- Vacinas
- Exames

A ferramenta utilizada foi o Robot Framework com SeleniumLibrary.

---

## 1. Teste de Interface — Vacinas

### Tela testada

```text
http://localhost:3000/vacinas.html
```

### Objetivo do teste

Verificar se a tela de Vacinas valida corretamente os campos obrigatórios e se permite registrar uma vacina quando os dados são válidos.

### Técnica de modelagem utilizada

Particionamento de Equivalência.

Essa técnica foi escolhida porque os dados podem ser separados em grupos:

- Campos obrigatórios vazios
- Campos preenchidos corretamente

---

### Casos de teste — Interface Vacinas

| Caso de Teste | Situação testada | Resultado esperado |
|---|---|---|
| CT01 | Registrar vacina sem preencher campos obrigatórios | Todos os campos são obrigatórios |
| CT02 | Registrar vacina com dados válidos | Vacina registrada com sucesso |

---

### CT01 — Campos obrigatórios vazios

#### Ação executada

O teste acessa a tela de Vacinas e clica no botão de registrar sem preencher os campos obrigatórios.

#### Resultado esperado

```text
Todos os campos são obrigatórios
```

#### Resultado obtido

O sistema exibiu a mensagem esperada.

#### Evidência

![Evidência CT01 Vacinas](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-interface/evidencias/ct01-vacina-campos-obrigatorios.png)

---

### CT02 — Vacina com dados válidos

#### Ação executada

O teste preenche os campos da tela de Vacinas com dados válidos e clica no botão de registrar.

#### Dados utilizados

```text
Nome da vacina: Influenza
Data de aplicação: 2026-05-31
Dose: Primeira dose
```

#### Resultado esperado

```text
Vacina registrada com sucesso
```

#### Resultado obtido

O sistema exibiu a mensagem esperada.

#### Evidência

![Evidência CT02 Vacinas](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-interface/evidencias/ct02-vacina-valida.png)

---

### Resultado da execução — Vacinas

```text
2 testes executados
2 aprovados
0 reprovados
```

### Links relacionados — Vacinas

- [Modelagem de interface — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/modelagem-interface-vacinas.md)
- [Script Robot — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_vacinas_interface.robot)
- [Relatório de interface — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/relatorio-interface-vacinas.md)
- [Report HTML — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/report.html)
- [Log HTML — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/log.html)
- [Output XML — Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/vacinas/output.xml)

---

## 2. Teste de Interface — Exames

### Tela testada

```text
http://localhost:3000/exames.html
```

### Objetivo do teste

Verificar se a tela de Exames valida corretamente os campos obrigatórios e se permite registrar um exame quando os dados são válidos.

### Técnica de modelagem utilizada

Tabela de Decisão.

Essa técnica foi escolhida porque o comportamento da tela depende da combinação entre campos preenchidos ou vazios.

---

### Casos de teste — Interface Exames

| Caso de Teste | Situação testada | Resultado esperado |
|---|---|---|
| CT01 | Registrar exame sem preencher campos obrigatórios | Todos os campos são obrigatórios |
| CT02 | Registrar exame com dados válidos | Exame registrado com sucesso |

---

### CT01 — Campos obrigatórios vazios

#### Ação executada

O teste acessa a tela de Exames e clica no botão de registrar sem preencher os campos obrigatórios.

#### Resultado esperado

```text
Todos os campos são obrigatórios
```

#### Resultado obtido

O sistema exibiu a mensagem esperada.

#### Evidência

![Evidência CT01 Exames](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-interface/evidencias/ct01-exame-campos-obrigatorios.png)

---

### CT02 — Exame com dados válidos

#### Ação executada

O teste preenche os campos da tela de Exames com dados válidos e clica no botão de registrar.

#### Dados utilizados

```text
Nome do exame: Hemograma
Data do exame: 2026-05-31
Resultado: Normal
```

#### Resultado esperado

```text
Exame registrado com sucesso
```

#### Resultado obtido

O sistema exibiu a mensagem esperada.

#### Evidência

![Evidência CT02 Exames](https://raw.githubusercontent.com/suzana-karolaynne/Projeto_MedicaMais/main/docs/yago-testes-interface/evidencias/ct02-exame-valido.png)

---

### Resultado da execução — Exames

```text
2 testes executados
2 aprovados
0 reprovados
```

### Links relacionados — Exames

- [Modelagem de interface — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/modelagem-interface-exames.md)
- [Script Robot — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/robot/yago_exames_interface.robot)
- [Relatório de interface — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/relatorio-interface-exames.md)
- [Report HTML — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/report.html)
- [Log HTML — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/log.html)
- [Output XML — Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/blob/main/docs/yago-testes-interface/resultados/exames/output.xml)

---

## Conclusão

Os testes automatizados de interface validaram as telas de Vacinas e Exames.

Os testes verificaram se o sistema apresenta mensagens corretas para campos obrigatórios vazios e se permite o registro quando os dados são válidos.

As evidências foram registradas por meio de capturas de tela e arquivos gerados automaticamente pelo Robot Framework.