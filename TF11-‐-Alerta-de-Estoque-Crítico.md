ID do Teste:
TF11

Tipo:
Falha

Requisito Relacionado:
R# (Requisito de Estoque)

Modo de Falha Relacionado:
F11

Descrição:
Verificar se o alerta de "Estoque Baixo" é disparado corretamente pelo sistema ao atingir o limite mínimo de unidades.

Pré-condições:
Usuário logado e medicamento com estoque atual registrado em exatas 6 unidades.

Passos:
1. Acessar a rotina do idoso e confirmar a administração de 1 dose deste medicamento (reduzindo o estoque para 5).
2. Retornar à tela principal do sistema ou painel de notificações.

Resultado Esperado:
O sistema deve exibir um alerta visual claro (pop-up, notificação ou badge) informando que o estoque do medicamento atingiu o nível crítico.

Feito por: Riquelme Coutinho