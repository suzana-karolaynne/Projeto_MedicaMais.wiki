ID do Teste:
TF17

Tipo:
Controle de Falha

Requisito Relacionado:
R4 (RF04)

Modo de Falha Relacionado:

Descrição:
Validar o impedimento de registrar compromissos com datas ou horários que já passaram.

Pré-condições:
Usuário autenticado no sistema e acessando a agenda do idoso.

Passos:

Acessar a tela de nova consulta/compromisso

Preencher os dados da consulta

Inserir uma data e hora referentes a um momento passado (ex: data de ontem)

Tentar salvar o compromisso

Resultado Esperado:
O sistema deve bloquear a ação, destacar o campo de data em vermelho e exibir a mensagem de erro: "Não é possível agendar compromissos em datas passadas."

Feito por: Vinícius Alves Sousa