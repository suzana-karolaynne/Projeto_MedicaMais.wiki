Tipo: Controle de Falha

Requisito Relacionado: RF06 (Histórico de atividades)

Modo de Falha Relacionado: F6

Descrição: Validar se os logs de atividades permanecem acessíveis após a exclusão de um perfil de cuidador (integridade referencial).

Pré-condições: Cuidador com atividades registradas no banco de dados.

Passos:

Realizar a exclusão (soft delete) do cuidador via API.

Acessar o histórico de atividades vinculadas a esse cuidador.

Resultado Esperado: O sistema deve exibir a atividade com a etiqueta "Usuário Removido", garantindo que o log não seja perdido.

Feito por: Yago Alves