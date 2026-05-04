ID do Teste:
TF15

Tipo:
Falha

Requisito Relacionado:
R# (Requisito de Comunicação)

Modo de Falha Relacionado:
F15

Descrição:
Validar o comportamento e o aviso do sistema caso ocorra queda de rede exatamente durante o envio de uma mensagem no chat.

Pré-condições:
Usuário logado, tela do chat aberta e uma mensagem já digitada na caixa de texto, pronta para envio.

Passos:
1. Desconectar o dispositivo da internet (ativar Modo Avião ou desligar Wi-Fi/Dados Móveis).
2. Clicar imediatamente no botão "Enviar".
3. Aguardar o tempo limite de requisição.

Resultado Esperado:
A mensagem não deve desaparecer; ela deve permanecer na tela acompanhada de um ícone de alerta vermelho indicando "Erro ao enviar a mensagem. Tentar novamente".

Feito por: Riquelme Coutinho