## Critérios de Aceitação

### Introdução

Os critérios de aceitação definem as condições necessárias para validar cada requisito funcional do sistema.

Foram descritos utilizando o padrão BDD (Dado, Quando, Então), garantindo clareza e rastreabilidade com os testes.

---

### Requisito Relacionado: [RF01 - Cadastro do idoso](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)  

**CA01.1: Cadastro do idoso (Caminho Principal)** Dado que o usuário esteja logado no sistema  
Quando preencher as informações do idoso e confirmar o cadastro  
Então os dados do idoso devem ser registrados e exibidos no sistema  

**CA01.2: Campos obrigatórios (Exceção)** Dado que o usuário está na tela de cadastro  
Quando tentar salvar sem preencher o contato de emergência  
Então o sistema deve impedir o cadastro e exibir mensagem de erro  


### Requisito Relacionado: [RF02 - Cadastro de usuários familiares](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA02.1: Cadastro de familiar/cuidador (Caminho Principal)** Dado que um responsável esteja acessando o sistema  
Quando cadastrar um novo familiar ou cuidador  
Então o usuário deve ser registrado com sucesso  

**CA02.2: Validação de e-mail (Regra de Negócio)** Dado que o usuário está preenchendo os dados  
Quando inserir um e-mail inválido  
Então o sistema deve impedir o avanço e exibir mensagem de erro  


### Requisito Relacionado: [RF03 - Registro de medicação](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA03.1: Registro de medicação (Caminho Principal)** Dado que o idoso esteja cadastrado  
Quando o usuário registrar um medicamento com horário  
Então a medicação deve ser salva no sistema  

**CA03.2: Conflito de horários (Regra de Negócio)** Dado que o usuário está cadastrando um medicamento  
Quando inserir um horário já utilizado  
Então o sistema deve exibir alerta de possível conflito  


### Requisito Relacionado: [RF04 - Agenda de consultas e compromissos](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA04.1: Registro de consulta (Caminho Principal)** Dado que o usuário esteja acessando a agenda  
Quando registrar uma consulta com data e horário  
Então o compromisso deve ser registrado  

**CA04.2: Bloqueio de datas passadas (Exceção)** Dado que o usuário tenta cadastrar um compromisso  
Quando selecionar uma data passada  
Então o sistema deve impedir a ação  


### Requisito Relacionado: [RF05 - Sistema de lembretes](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA05.1: Lembrete de medicação (Caminho Principal)** Dado que exista um medicamento cadastrado  
Quando chegar o horário definido  
Então o sistema deve exibir um lembrete  

**CA05.2: Confirmação do lembrete (Fluxo Alternativo)** Dado que o lembrete está sendo exibido  
Quando o usuário confirmar  
Então o sistema deve registrar a ação  


### Requisito Relacionado: [RF06 - Histórico de atividades](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA06.1: Atualização do histórico (Caminho Principal)** Dado que uma atividade foi concluída  
Quando o usuário acessar o histórico  
Então o registro deve ser exibido  

**CA06.2: Filtro de histórico (Regra de Negócio)** Dado que o usuário está na tela de histórico  
Quando aplicar um filtro  
Então o sistema deve exibir apenas os dados correspondentes 

---

### Requisito Relacionado: [RF07 - Registro de Vacinas](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA07.1: Registro de vacina (Caminho Principal)** Dado que o usuário esteja na tela de vacinas  
Quando preencher corretamente os campos obrigatórios e confirmar o cadastro  
Então o sistema deve registrar a vacina com sucesso  

**CA07.2: Campo obrigatório ausente (Exceção)** Dado que o usuário esteja realizando o cadastro de uma vacina  
Quando deixar um dos campos obrigatórios em branco e tentar salvar  
Então o sistema deve impedir o cadastro e exibir uma mensagem de erro  

---

### Requisito Relacionado: [RF08 - Registro de Exames](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA08.1: Registro de exame (Caminho Principal)** Dado que o usuário esteja na tela de exames  
Quando preencher corretamente os campos obrigatórios e confirmar o cadastro  
Então o sistema deve registrar o exame com sucesso  

**CA08.2: Campo obrigatório ausente (Exceção)** Dado que o usuário esteja realizando o cadastro de um exame  
Quando deixar um dos campos obrigatórios em branco e tentar salvar  
Então o sistema deve impedir o cadastro e exibir uma mensagem de erro
---

### Requisito Relacionado: [RF11 - Baixa de estoque automática](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA11.1: Baixa no estoque (Caminho Principal)** Dado que o idoso possui medicamentos em estoque  
Quando o usuário marcar o lembrete da medicação como "Concluído"  
Então o sistema deve reduzir automaticamente a quantidade no estoque  

**CA11.2: Alerta de estoque crítico (Exceção)** Dado que a baixa de estoque foi realizada  
Quando a quantidade restante atingir o limite mínimo estabelecido  
Então o sistema deve emitir um alerta de estoque crítico para o responsável  


### Requisito Relacionado: [RF12 - Geração de relatório semanal](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA12.1: Exibição do relatório (Caminho Principal)** Dado que o período de domingo às 23:59 foi alcançado  
Quando o familiar acessar a aba de relatórios  
Então o sistema deve exibir o consolidado das atividades da semana  

**CA12.2: Relatório sem dados (Fluxo Alternativo)** Dado que o sistema está gerando o relatório semanal  
Quando não houver registros de atividades na semana anterior  
Então o sistema deve gerar o relatório informando "Nenhum dado registrado neste período"  


### Requisito Relacionado: [RF13 - Controle de acesso e permissões](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA13.1: Acesso de administrador (Caminho Principal)** Dado que um usuário "Familiar Administrador" está logado  
Quando ele tentar editar ou excluir um registro do histórico  
Então o sistema deve permitir a ação normalmente  

**CA13.2: Restrição de cuidador secundário (Exceção)** Dado que um usuário "Cuidador Secundário" está acessando o sistema  
Quando tentar excluir um perfil ou apagar histórico  
Então o sistema deve bloquear a ação e exibir a mensagem "Acesso Negado"  


### Requisito Relacionado: [RF14 - Módulo de sinais vitais](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA14.1: Registro válido de sinais (Caminho Principal)** Dado que o cuidador está na tela de sinais vitais  
Quando preencher dados válidos de pressão e temperatura e salvar  
Então o sistema deve registrar as aferições no histórico do idoso  

**CA14.2: Bloqueio de dados irreais (Regra de Negócio)** Dado que o cuidador está preenchendo os sinais vitais  
Quando inserir uma temperatura irreal (exemplo: abaixo de 34°C ou acima de 43°C)  
Então o sistema deve bloquear o envio e exibir mensagem de erro  


### Requisito Relacionado: [RF15 - Sistema de chat interno](https://github.com/suzana-karolaynne/Projeto_MedicaMais/wiki/4-%E2%80%90-Requisitos)

**CA15.1: Envio de mensagem (Caminho Principal)** Dado que dois usuários estão na tela de chat do paciente  
Quando um usuário enviar uma mensagem de texto  
Então a mensagem deve ser armazenada e exibida para o destinatário imediatamente  

**CA15.2: Limite de caracteres (Exceção)** Dado que o usuário está digitando uma mensagem  
Quando o texto ultrapassar o limite de 500 caracteres  
Então o sistema deve desabilitar o botão de envio e alertar sobre o limite excedido