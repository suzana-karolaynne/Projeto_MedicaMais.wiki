ID do Teste:
TF13

Tipo:
Falha

Requisito Relacionado:
R# (Requisito de Segurança)

Modo de Falha Relacionado:
F13

Descrição:
Impedir que um usuário acesse rotas ou páginas bloqueadas para o seu nível de acesso forçando a URL no navegador.

Pré-condições:
Usuário autenticado no sistema apenas com permissões de "Cuidador".

Passos:
1. Clicar na barra de endereços do navegador.
2. Digitar manualmente uma rota restrita a familiares ou administradores (ex: `/pagamentos` ou `/configuracoes-conta`).
3. Apertar a tecla Enter para acessar.

Resultado Esperado:
O sistema deve bloquear o acesso e redirecionar o usuário para a página inicial (dashboard) exibindo um aviso de "Acesso Negado" ou "Permissão Insuficiente".

Feito por: Riquelme Coutinho