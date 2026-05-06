**ID do Teste:**

 TF27

**Tipo:** Controle de Falha

Requisito Relacionado: RF03 (Segurança na Medicação)

Modo de Falha Relacionado: F27

**Descrição:** Verificar se o sistema emite um alerta impeditivo ao detectar uma interação medicamentosa grave entre um novo cadastro e um remédio já ativo.

Pré-condições: Medicamento "A" já cadastrado no perfil do idoso.

**Passos:**

Iniciar o cadastro do Medicamento "B".

Inserir uma substância ativa que possua interação química conhecida e perigosa com o Medicamento "A".

Clicar em "Salvar".

Resultado Esperado: O sistema deve exibir um pop-up de aviso crítico informando sobre o risco de interação medicamentosa antes de permitir a finalização.

**Técnica de teste:**

Tabela de Decisão

Feito por: Micael silva 