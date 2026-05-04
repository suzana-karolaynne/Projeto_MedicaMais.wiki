ID do Teste:
TF20

Tipo:
Controle de Falha

Requisito Relacionado:
R3 (RF03) e R5 (RF05)

Modo de Falha Relacionado:

Descrição:
Validar se o sistema inativa corretamente todos os gatilhos de notificação futuros vinculados a um medicamento que foi removido.

Pré-condições:
Usuário autenticado no sistema; Medicamento de uso contínuo cadastrado e com lembretes futuros programados na agenda.

Passos:

Acessar a tela de medicações do idoso

Selecionar o medicamento que possui lembretes ativos

Acionar a exclusão deste medicamento

Aguardar o horário em que o próximo lembrete deveria tocar

Resultado Esperado:
O sistema deve excluir o registro do medicamento e destruir simultaneamente todos os gatilhos de notificação associados a ele, garantindo que nenhum lembrete "fantasma" seja disparado no dispositivo.

Feito por: Vinícius Alves Sousa