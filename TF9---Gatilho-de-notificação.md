ID do Teste:
TF9

Tipo:
Controle de Falha

Requisito Relacionado:
R4 (RF04)

Modo de Falha Relacionado:
F9

Descrição:
Verificar se o sistema dispara um alerta quando uma consulta confirmada sofre alteração de horário sem aviso.

Pré-condições:
Consulta agendada e confirmada no sistema.

Passos:

Alterar o horário da consulta diretamente via banco ou API

Verificar se o sistema gerou a notificação de divergência para os envolvidos

Resultado Esperado:
O sistema deve detectar a alteração na rota de update e emitir um alerta de atualização pendente.

Técnica de Teste:
Tabela de Decisão.

Feito por: Yago Alves