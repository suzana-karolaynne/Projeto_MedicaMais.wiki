ID do Teste:
TF7

Tipo:
Controle de Falha

Requisito Relacionado:
R3 (RF03)

Modo de Falha Relacionado:
F7

Descrição:
Testar o tempo de resposta do banco de dados para listagens com alto volume de registros.

Pré-condições:
Simular a inserção de 1.000 registros de medicação no banco.

Passos:

Acessar a listagem de medicamentos

Medir o tempo de carregamento da página

Resultado Esperado:
A página deve carregar via paginação em menos de 2 segundos, sem gerar gargalos no servidor PostgreSQL.

Técnica de Teste:
Análise de Valor de Borda.

Feito por: Yago Alves