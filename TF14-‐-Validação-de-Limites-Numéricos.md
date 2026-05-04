ID do Teste:
TF14

Tipo:
Falha

Requisito Relacionado:
R# (Requisito de Monitoramento)

Modo de Falha Relacionado:
F14

Descrição:
Garantir que o sistema bloqueie a inserção de dados vitais com valores humanamente impossíveis, evitando falsos alarmes.

Pré-condições:
Cuidador autenticado e tela de "Nova Medição" de sinais vitais aberta.

Passos:
1. Selecionar o campo de medição "Frequência Cardíaca".
2. Digitar o valor extremo "999".
3. Clicar no botão "Salvar".

Resultado Esperado:
O sistema deve impedir o salvamento, não registrar o dado e destacar o campo indicando "Valor fora do limite permitido".

Feito por: Riquelme Coutinho