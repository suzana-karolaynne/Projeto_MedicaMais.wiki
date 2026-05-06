**ID do Teste:** 

TF26

**Tipo:** Controle de Falha

Requisito Relacionado: RF03 (Cadastro de Medicação)

Modo de Falha Relacionado: F26

**Descrição:** Validar se o sistema bloqueia o cadastro de doses inconsistentes com a forma farmacêutica selecionada (ex: comprimido medido em ml).

Pré-condições: Acesso à tela de "Novo Medicamento".

**Passos:**

Selecionar a forma farmacêutica "Comprimido".

No campo de unidade de medida, tentar selecionar "ml" ou "gotas".

Tentar salvar o formulário.

Resultado Esperado: O sistema deve exibir um alerta de inconsistência ou restringir a seleção de unidades que não condizem com a forma física do medicamento.

**Técnica de teste:**

Partição de Equivalência

Feito por: Micael silva