ID do Teste:
TF8

Tipo:
Controle de Falha

Requisito Relacionado:
R1 (RF01)

Modo de Falha Relacionado:
F8

Descrição:
Validar o bloqueio de upload de arquivos com formatos não autorizados (scripts ou executáveis) no perfil do idoso.

Pré-condições:
Tela de cadastro ou edição de foto do idoso aberta.

Passos:

Selecionar um arquivo com extensão ".exe" ou ".js"

Tentar realizar o upload

Resultado Esperado:
O sistema deve rejeitar o arquivo no back-end e exibir uma mensagem de erro sobre formato inválido.

Técnica de Teste:
Partição de Equivalência.

Feito por: Yago Alves