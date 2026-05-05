## Critérios de Aceitação

### Introdução

Os critérios de aceitação definem as condições necessárias para validar cada requisito funcional do sistema.

Foram descritos utilizando o padrão BDD (Dado, Quando, Então), garantindo clareza e rastreabilidade com os testes.


### Requisito Relacionado: [RF01 - Cadastro do idoso](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos) 

**CA01.1: Cadastro do idoso (Caminho Principal)**  
Dado que o usuário esteja logado no sistema  
Quando preencher as informações do idoso e confirmar o cadastro  
Então os dados do idoso devem ser registrados e exibidos no sistema  

**CA01.2: Campos obrigatórios (Exceção)**  
Dado que o usuário está na tela de cadastro  
Quando tentar salvar sem preencher o contato de emergência  
Então o sistema deve impedir o cadastro e exibir mensagem de erro  


### Requisito Relacionado: [RF02 - Cadastro de usuários familiares](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

**CA02.1: Cadastro de familiar/cuidador (Caminho Principal)**  
Dado que um responsável esteja acessando o sistema  
Quando cadastrar um novo familiar ou cuidador  
Então o usuário deve ser registrado com sucesso  

**CA02.2: Validação de e-mail (Regra de Negócio)**  
Dado que o usuário está preenchendo os dados  
Quando inserir um e-mail inválido  
Então o sistema deve impedir o avanço e exibir mensagem de erro  


### Requisito Relacionado: [RF03 - Registro de medicação](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

**CA03.1: Registro de medicação (Caminho Principal)**  
Dado que o idoso esteja cadastrado  
Quando o usuário registrar um medicamento com horário  
Então a medicação deve ser salva no sistema  

**CA03.2: Conflito de horários (Regra de Negócio)**  
Dado que o usuário está cadastrando um medicamento  
Quando inserir um horário já utilizado  
Então o sistema deve exibir alerta de possível conflito  


### Requisito Relacionado: [RF04 - Agenda de consultas e compromissos](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

**CA04.1: Registro de consulta (Caminho Principal)**  
Dado que o usuário esteja acessando a agenda  
Quando registrar uma consulta com data e horário  
Então o compromisso deve ser registrado  

**CA04.2: Bloqueio de datas passadas (Exceção)**  
Dado que o usuário tenta cadastrar um compromisso  
Quando selecionar uma data passada  
Então o sistema deve impedir a ação  


### Requisito Relacionado: [RF05 - Sistema de lembretes](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

**CA05.1: Lembrete de medicação (Caminho Principal)**  
Dado que exista um medicamento cadastrado  
Quando chegar o horário definido  
Então o sistema deve exibir um lembrete  

**CA05.2: Confirmação do lembrete (Fluxo Alternativo)**  
Dado que o lembrete está sendo exibido  
Quando o usuário confirmar  
Então o sistema deve registrar a ação  


### Requisito Relacionado: [RF06 - Histórico de atividades](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

**CA06.1: Atualização do histórico (Caminho Principal)**  
Dado que uma atividade foi concluída  
Quando o usuário acessar o histórico  
Então o registro deve ser exibido  

**CA06.2: Filtro de histórico (Regra de Negócio)**  
Dado que o usuário está na tela de histórico  
Quando aplicar um filtro  
Então o sistema deve exibir apenas os dados correspondentes  
