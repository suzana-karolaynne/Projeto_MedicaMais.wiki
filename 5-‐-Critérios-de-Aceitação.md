# Critérios de Aceitação


CA01 - Cadastro do idoso

Dado que o usuário esteja logado no sistema
Quando preencher as informações do idoso e confirmar o cadastro
Então os dados do idoso devem ser registrados e exibidos no sistema

CA02 - Cadastro de familiar/cuidador

Dado que um responsável esteja acessando o sistema
Quando cadastrar um novo familiar ou cuidador
Então o novo usuário deve ser registrado e ter acesso ao sistema

CA03 - Registro de medicação

Dado que o idoso esteja cadastrado no sistema
Quando o usuário registrar um medicamento com horário de administração
Então a medicação deve ser salva e exibida na lista de cuidados

CA04 - Lembrete de medicação

Dado que exista um medicamento cadastrado com horário definido
Quando chegar o horário programado
Então um lembrete deve ser exibido ao usuário

CA05 - Registro de consulta

Dado que o usuário esteja acessando a agenda
Quando registrar uma consulta médica com data e horário
Então o compromisso deve aparecer na agenda do sistema