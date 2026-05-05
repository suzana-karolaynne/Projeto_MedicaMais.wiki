**ID do Teste:** 
TF25

**Tipo:** 
Controle de Falha

**Requisito Relacionado:** 
RF05

**Modo de Falha Relacionado:** 
F25

**Descrição:** 
Verificar se os alarmes são reagendados automaticamente após o celular ser reiniciado.

**Pré-condições:** 
Lembretes pendentes configurados no dispositivo.

**Passos:** 
1. Desligar e ligar o dispositivo (Reboot).
2. Verificar a lista de alarmos ativos do sistema operacional sem abrir o app manualmente.

**Resultado Esperado:** 
O serviço de background deve reescalonar todos os lembretes pendentes assim que o sistema carregar.
Técnica de Teste:
Teste de Recuperação (Recovery Testing)


Feito por: Mateus Torres