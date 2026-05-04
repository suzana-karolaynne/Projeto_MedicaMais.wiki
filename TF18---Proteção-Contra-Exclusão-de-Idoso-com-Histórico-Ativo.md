ID do Teste:
TF18

Tipo:
Controle de Falha

Requisito Relacionado:
R1 (RF01) e R6 (RF06)

Modo de Falha Relacionado:

Descrição:
Validar o bloqueio da exclusão de um perfil de idoso que já possui registros de atividades e cuidados associados.

Pré-condições:
Usuário autenticado no sistema; Perfil do idoso com registros prévios no Histórico de Atividades.

Passos:

Acessar as configurações do perfil do idoso

Localizar e clicar no botão de "Excluir Perfil do Idoso"

Confirmar a intenção de exclusão no modal de aviso

Resultado Esperado:
O sistema deve negar a exclusão definitiva para não quebrar a integridade do banco de dados, exibindo um alerta e sugerindo, em vez disso, a opção de "Inativar/Arquivar Perfil".

Feito por: Vinícius Alves Sousa