**ID do Teste:** 
TF23

**Tipo:** 
Controle de Falha

**Requisito Relacionado:** 
RF03

**Modo de Falha Relacionado:** 
F23

**Descrição:** 
Testar o bloqueio de confirmação dupla para a mesma dose de medicamento por dois usuários simultâneos.

**Pré-condições:** 
Dois cuidadores autenticados e visualizando a mesma tarefa de medicação.

**Passos:** 
1. Ambos os cuidadores clicam em "Confirmar" quase simultaneamente.
2. Verificar o processamento das requisições no backend.

**Resultado Esperado:** 
Apenas a primeira requisição deve ser aceita; a segunda deve retornar um erro informando que a dose já foi registrada.
### Técnica de Teste:
Análise de Valor de Borda

Feito por: Mateus Torres