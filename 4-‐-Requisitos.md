# 4 - Requisitos

Esta página descreve os requisitos funcionais do sistema MedicaMais, responsáveis por definir as funcionalidades que devem ser implementadas para atender às necessidades dos usuários.

Os requisitos foram elaborados com base nas histórias de usuário e regras de negócio previamente definidas, garantindo alinhamento com os objetivos do sistema e com as demandas dos familiares e cuidadores envolvidos no acompanhamento do idoso.

Cada requisito está associado aos seus respectivos critérios de aceitação, permitindo a validação objetiva das funcionalidades durante o processo de testes.

---

## Requisitos do Sistema

### RF01 - Cadastro do idoso
**Classificação:** Funcional  
**Referência:** RdN01, HdU01  

O sistema deve permitir o cadastro das informações do idoso (nome, idade, condições de saúde e contatos de emergência), para centralizar dados importantes e facilitar o acompanhamento pelos familiares.  

Ver critério de aceitação: [CA01 – Cadastro do idoso](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF02 - Cadastro de usuários familiares
**Classificação:** Funcional  
**Referência:** RdN02, HdU02  

O sistema deve permitir o cadastro de membros da família ou cuidadores, para que possam acessar e colaborar com os cuidados do idoso.  

Ver critério de aceitação: [CA02 – Cadastro de familiares/cuidador](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF03 - Registro de medicação
**Classificação:** Funcional  
**Referência:** RdN03, HdU03  

O sistema deve permitir registrar medicamentos e horários de administração, para ajudar no controle correto das medicações.  

Ver critério de aceitação: [CA03 – Registro de medicação](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF04 - Agenda de consultas e compromissos
**Classificação:** Funcional  
**Referência:** RdN04, HdU04  

O sistema deve disponibilizar uma agenda para registrar consultas médicas, exames e outros compromissos importantes.  

Ver critério de aceitação: [CA04 – Agenda de consultas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF05 - Sistema de lembretes
**Classificação:** Funcional  
**Referência:** RdN05, HdU05  

O sistema deve enviar lembretes de medicação, consultas e tarefas, para evitar esquecimentos e melhorar a organização do cuidado.  

Ver critério de aceitação: [CA05 – Sistema de lembretes](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF06 - Histórico de atividades
**Classificação:** Funcional  
**Referência:** RdN06, HdU06  

O sistema deve registrar o histórico de atividades realizadas, permitindo acompanhar os cuidados prestados ao idoso.  

Ver critério de aceitação: [CA06 – Histórico de atividades](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

RF07 - Registro de Vacinas

Classificação: Funcional
Referência: RdN07, HdU07

O sistema deve permitir o registro das vacinas aplicadas ao idoso, armazenando informações como nome da vacina, data de aplicação e dose administrada, possibilitando o acompanhamento do histórico de imunização.

Ver critério de aceitação: CA07 – Registro de Vacinas

---

RF08 - Registro de Exames

Classificação: Funcional
Referência: RdN08, HdU08

O sistema deve permitir o registro dos exames realizados pelo idoso, armazenando informações como nome do exame, data de realização e resultado, possibilitando o acompanhamento clínico e histórico médico.

Ver critério de aceitação: CA08 – Registro de Exames

CA07 – Registro de Vacinas

Dado que o usuário esteja na tela de registro de vacinas,
Quando preencher corretamente os campos obrigatórios e confirmar o cadastro,
Então o sistema deverá registrar a vacina com sucesso.

CA08 – Registro de Exames

Dado que o usuário esteja na tela de registro de exames,
Quando preencher corretamente os campos obrigatórios e confirmar o cadastro,
Então o sistema deverá registrar o exame com sucesso.

---

### RF11 - Baixa de estoque automática
**Classificação:** Funcional  
**Referência:** RdN11, HdU11  

O sistema deve recalcular e atualizar o campo numérico de quantidade na tabela de estoque de medicamentos sempre que uma notificação de medicação for confirmada como tomada.  

Ver critério de aceitação: [CA11 – Baixa de estoque automática](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF12 - Geração de relatório semanal
**Classificação:** Funcional  
**Referência:** RdN12, HdU12  

O sistema deve extrair as métricas de atividades e sinais vitais do período dos últimos 7 dias, processá-las e formatá-las em uma interface de relatório visual e exportável.  

Ver critério de aceitação: [CA12 – Geração de relatório semanal](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF13 - Controle de acesso e permissões
**Classificação:** Funcional  
**Referência:** RdN13, HdU13  

O sistema deve verificar o nível de acesso do usuário autenticado, bloqueando exclusões de dados ou edições sensíveis para perfis sem permissão administrativa (como Cuidadores Secundários).  

Ver critério de aceitação: [CA13 – Restrição de perfil](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF14 - Módulo de sinais vitais
**Classificação:** Funcional  
**Referência:** RdN14, HdU14  

O sistema deve prover um formulário de inserção para sinais vitais (Pressão Arterial, Batimentos, Temperatura), registrando os valores no banco de dados com a data, hora e usuário responsável.  

Ver critério de aceitação: [CA14 – Registro de sinais vitais](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)

---

### RF15 - Sistema de chat interno
**Classificação:** Funcional  
**Referência:** RdN15, HdU15  

O sistema deve fornecer um ambiente de comunicação para troca de mensagens de texto entre usuários do mesmo grupo familiar, garantindo o armazenamento do remetente, destinatário e horário de envio.  

Ver critério de aceitação: [CA15 – Envio de mensagem no chat](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/5-%E2%80%90-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)