ID do Teste:
TF19

Tipo:
Controle de Falha

Requisito Relacionado:
R6 (RF06)

Modo de Falha Relacionado:

Descrição:
Validar a capacidade do sistema de armazenar dados localmente caso o dispositivo perca a internet no momento da confirmação de um cuidado.

Pré-condições:
Usuário utilizando o aplicativo móvel; Lembrete pendente na tela; Dispositivo sem conexão com a internet (modo avião ou sem sinal).

Passos:

Visualizar o lembrete de atividade/medicação

Clicar no botão "Marcar como Concluído" estando offline

Restabelecer a conexão com a internet no dispositivo

Resultado Esperado:
O sistema não deve apresentar erro fatal; deve salvar a confirmação localmente em cache, exibindo o aviso "Salvo offline". Ao reconectar, o sistema deve sincronizar o registro automaticamente com o servidor.

Feito por: Vinícius Alves Sousa