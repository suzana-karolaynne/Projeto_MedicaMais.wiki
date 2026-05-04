**ID do Teste:** 
TF21

**Tipo:** 
Controle de Falha

**Requisito Relacionado:** 
RF02

**Modo de Falha Relacionado:** 
F21

**Descrição:** 
Verificar se o sistema impede que um cuidador fique isolado caso ocorra um erro na gravação da tabela de vínculo.

**Pré-condições:** 
Usuário tentando cadastrar um novo cuidador para um idoso.

**Passos:** 
1. Iniciar o cadastro do cuidador.
2. Simular uma interrupção na conexão com o banco de dados no momento da criação do vínculo.
3. Tentar finalizar o processo.

**Resultado Esperado:** 
O sistema deve realizar o rollback da transação, não criando o usuário se o vínculo falhar, e exibir mensagem de erro.

Feito por: Mateus Torres