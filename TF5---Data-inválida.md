### ID do Teste:
TF5

### Tipo:
Controle de Falha

### Requisito Relacionado:
R4

### Modo de Falha Relacionado:
F5

### Descrição:
Validar que o sistema impede o agendamento de consultas em datas passadas.

### Pré-condições:
Usuário na tela de agenda.

### Passos:
1. Selecionar uma data anterior à atual  
2. Tentar confirmar agendamento  

### Resultado Esperado:
O sistema deve impedir o cadastro e exibir mensagem informando data inválida.

### Técnica de Teste:
Análise de Valor de Borda

Feito por: Suzana Silva