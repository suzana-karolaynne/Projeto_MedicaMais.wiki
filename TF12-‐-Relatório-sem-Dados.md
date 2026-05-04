ID do Teste:
TF12

Tipo:
Falha

Requisito Relacionado:
R# (Requisito de Relatórios)

Modo de Falha Relacionado:
F12

Descrição:
Validar o tratamento de erro do sistema ao tentar gerar um relatório para um período onde não há nenhum registro.

Pré-condições:
Usuário autenticado e idoso recém-cadastrado, sem nenhuma medição ou medicação registrada no sistema.

Passos:
1. Acessar o perfil do idoso.
2. Clicar em "Gerar Relatório de Saúde".
3. Solicitar a geração do relatório selecionando "Últimos 7 dias".

Resultado Esperado:
O sistema não deve gerar um PDF em branco nem apresentar falha crítica; deve exibir a mensagem amigável: "Não há dados suficientes para gerar o relatório neste período".

Feito por: Riquelme Coutinho