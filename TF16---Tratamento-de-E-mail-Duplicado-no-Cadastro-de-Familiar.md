ID do Teste:
TF16

Tipo:
Controle de Falha

Requisito Relacionado:
R2 (RF02)

Modo de Falha Relacionado:

Descrição:
Validar a restrição do sistema ao tentar cadastrar um familiar utilizando um e-mail já existente no banco de dados.

Pré-condições:
Usuário na tela de cadastro de familiares; E-mail alvo já cadastrado no sistema por outro usuário.

Passos:

Acessar a tela de cadastro de familiares/cuidadores

Preencher os dados solicitados

Inserir o e-mail já cadastrado (ex: "filho@email.com") no campo correspondente

Tentar confirmar o cadastro

Resultado Esperado:
O sistema deve interromper o processo, não salvar os dados e exibir a mensagem de erro: "Este e-mail já está em uso. Deseja recuperar sua senha?".

Feito por: Vinícius Alves Sousa