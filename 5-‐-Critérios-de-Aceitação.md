# Critérios de Aceitação

### RF01 - Cadastro do idoso
**Requisito Relacionado:** [RF01 - Cadastro do idoso](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

* **CA01.1: Cadastro do idoso (Happy Path)**
  * **Dado que** o usuário esteja logado no sistema
  * **Quando** preencher as informações do idoso e confirmar o cadastro
  * **Então** os dados do idoso devem ser registrados e exibidos no sistema.

* **CA01.2: Validação de campos obrigatórios vazios (Exceção)**
  * **Dado que** o usuário está na tela de "Cadastro de Idoso"
  * **Quando** ele tenta salvar deixando o campo "Contato de Emergência" em branco
  * **Então** o sistema deve impedir o cadastro, destacar o campo em vermelho e exibir a mensagem "O contato de emergência é obrigatório".

---

### RF02 - Cadastro de usuários familiares
**Requisito Relacionado:** [RF02 - Cadastro de usuários familiares](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

* **CA02.1: Cadastro de familiar/cuidador (Happy Path)**
  * **Dado que** um responsável esteja acessando o sistema
  * **Quando** cadastrar um novo familiar ou cuidador
  * **Então** o novo usuário deve ser registrado e ter acesso ao sistema.

* **CA02.2: Validação de formato de e-mail (Prevenção de Erro)**
  * **Dado que** o usuário está preenchendo os dados do familiar
  * **Quando** ele insere um e-mail sem o caractere "@" (ex: `joaogmail.com`) e tenta avançar
  * **Então** o botão de salvar deve permanecer inativo e um aviso "Insira um e-mail válido" deve aparecer.

---

### RF03 - Registro de medicação
**Requisito Relacionado:** [RF03 - Registro de medicação](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

* **CA03.1: Registro de medicação (Happy Path)**
  * **Dado que** o idoso esteja cadastrado no sistema
  * **Quando** o usuário registrar um medicamento com horário de administração
  * **Então** a medicação deve ser salva e exibida na lista de cuidados.

* **CA03.2: Conflito de horários (Regra de Negócio)**
  * **Dado que** o cuidador está registrando um novo medicamento
  * **Quando** ele tenta cadastrar o mesmo horário de um medicamento que possui restrição de interação medicamentosa
  * **Então** o sistema deve emitir um alerta visual informando: "Atenção: verifique se estes medicamentos podem ser tomados juntos."

---

### RF04 - Agenda de consultas e compromissos
**Requisito Relacionado:** [RF04 - Agenda de consultas e compromissos](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

* **CA04.1: Registro de consulta (Happy Path)**
  * **Dado que** o usuário esteja acessando a agenda
  * **Quando** registrar uma consulta médica com data e horário
  * **Então** o compromisso deve aparecer na agenda do sistema.

* **CA04.2: Bloqueio de datas passadas (Regra de Negócio)**
  * **Dado que** o usuário tenta adicionar um novo compromisso
  * **Quando** ele seleciona uma data no calendário que já passou (ex: ontem)
  * **Então** o sistema não deve permitir a seleção e deve exibir a mensagem "Não é possível agendar compromissos no passado".

---

### RF05 - Sistema de lembretes
**Requisito Relacionado:** [RF05 - Sistema de lembretes](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

* **CA05.1: Lembrete de medicação (Happy Path)**
  * **Dado que** exista um medicamento cadastrado com horário definido
  * **Quando** chegar o horário programado
  * **Então** um lembrete deve ser exibido ao usuário.

* **CA05.2: Confirmação de leitura do lembrete (Alternativo)**
  * **Dado que** o lembrete de medicação está sendo exibido na tela
  * **Quando** o idoso ou familiar clica no botão "Já tomei" ou "Confirmar"
  * **Então** o alerta deve parar e o sistema deve registrar a ação.

---

### RF06 - Histórico de atividades
**Requisito Relacionado:** [RF06 - Histórico de atividades](https://github.com/suzana-karolaynne/Projeto_EduGuard/wiki/4-‐-Requisitos)

*(Nota: Como você não tinha um CA para esse na sua lista, mantive os dois que criei para não deixar o requisito sem cobertura)*

* **CA06.1: Atualização em tempo real (Happy Path)**
  * **Dado que** uma atividade (como tomar medicação ou ir à consulta) foi concluída
  * **Quando** o usuário acessar a aba "Histórico de Atividades"
  * **Então** ele deve ver o registro da ação atualizado no sistema.

* **CA06.2: Filtro de histórico (Busca)**
  * **Dado que** o usuário está na tela de Histórico
  * **Quando** ele aplica o filtro "Apenas Consultas Médicas"
  * **Então** a lista deve ser atualizada para ocultar medicamentos e mostrar apenas as consultas realizadas.