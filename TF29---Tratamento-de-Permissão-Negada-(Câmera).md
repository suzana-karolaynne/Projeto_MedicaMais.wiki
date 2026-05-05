ID do Teste: TF29

Tipo: Controle de Falha

Requisito Relacionado: RF05 (Sistema de Timbrado)

Modo de Falha Relacionado: F29

Descrição: Verificar o ajuste e notificação de alarmes após a detecção de mudança brusca de fuso horário (viagens).

Pré-condições: Lembrete de medicação configurado para um horário fixo.

Passos:

Alterar manualmente o fuso horário do dispositivo (simulando deslocamento entre regiões).

Abrir o aplicativo e verificar o horário programado para a próxima dose.

Resultado Esperado: O sistema deve detectar a mudança de fuso, notificar o usuário e perguntar se deseja ajustar os lembretes para o novo horário local ou manter o horário de Brasília (UTC-3).

Feito por: Micael silva