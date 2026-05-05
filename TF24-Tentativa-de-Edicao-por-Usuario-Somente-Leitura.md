**ID do Teste:** 
TF24

**Tipo:** 
Controle de Falha

**Requisito Relacionado:** 
RF03

**Modo de Falha Relacionado:** 
F24

**Descrição:** 
Validar se a API bloqueia tentativas de edição enviadas por usuários sem permissão de escrita.

**Pré-condições:** 
Usuário logado com perfil de "Leitura" e ferramenta de requisição externa (Postman/Insomnia).

**Passos:** 
1. Capturar o token de acesso do usuário de leitura.
2. Tentar enviar um comando "PUT" ou "POST" para alterar a dosagem de uma medicação via API.

**Resultado Esperado:** 
O servidor deve retornar erro "403 Forbidden", impedindo a alteração dos dados.

### Técnica de Teste:
Partição de Equivalência

Feito por: Mateus Torres