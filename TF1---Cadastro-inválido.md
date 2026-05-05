### ID do Teste:
TF1

### Tipo:
Controle de Falha

### Requisito Relacionado:
R1

### Modo de Falha Relacionado:
F1

### Descrição:
Validar que o sistema impede o cadastro do idoso sem o preenchimento do contato de emergência.

### Pré-condições:
Usuário na tela de cadastro.

### Passos:
1. Preencher parcialmente os dados  
2. Deixar o campo "Contato de emergência" vazio  
3. Tentar salvar  

### Resultado Esperado:
O sistema deve bloquear o cadastro e exibir mensagem de erro destacando o campo obrigatório.

### Técnica de Teste:
Partição de Equivalência

Feito por: Suzana Silva